# Graviton CPU vs x86 GPU LLM Benchmark on EKS (inference-charts)

Reproducible benchmark for serving `Qwen/Qwen3-8B` on Amazon EKS with the
[ai-on-eks-charts](https://github.com/awslabs/ai-on-eks-charts) Helm charts and
prebuilt public AWS Deep Learning Container (DLC) images. The model servers are
deployed with `charts/inference-charts`, and load is generated in-cluster with
`charts/benchmark-charts` (a Kubernetes Job running
[inference-perf](https://github.com/kubernetes-sigs/inference-perf)).

The sample compares two engines on two devices, with Graviton as the common point:

- **llama.cpp** serving GGUF quants (Q4_K_M, Q8_0, BF16) on Graviton and on GPU.
- **vLLM** serving the native bf16 checkpoint on Graviton and on GPU.

It ships the cluster definition, one values file per cell, the inference-perf
configs, and the helper scripts. Reference numbers from one run are in
[RESULTS.md](RESULTS.md); run the sample to produce your own.

## Test Matrix

| Engine | Graviton CPU (`m8g.4xlarge`) | x86 GPU (`g6e.xlarge`, 1x L40S) |
|---|---|---|
| llama.cpp (`unsloth/Qwen3-8B-GGUF`) | Q4_K_M, Q8_0, BF16 | Q4_K_M, Q8_0, BF16 |
| vLLM (`Qwen/Qwen3-8B`) | bf16 | bf16 |

The workload is fixed-length: 512 input tokens, 128 output tokens, `ignore_eos: true`,
streaming completions. The inference-perf client runs on a separate untainted `system`
node (`m7i.xlarge`) so it never shares CPU with the server, and only one engine runs on
each bench node at a time.

**llama.cpp request slots.** The llama.cpp values files set `--parallel 8` with
`--ctx-size 8192`, so `llama-server` runs 8 slots of 1024 tokens each, enough for one
512 + 128 token request per slot. Without `--parallel`, `llama-server` defaults to 4 slots.
Above concurrency 8, llama.cpp stages measure queueing in `llama-server`, not larger
batches. To change the slot count, keep `ctx-size / parallel` above 640:

- Graviton values files: `parallel` and `ctxSize` under `modelParameters`.
- GPU values files: `--parallel` and `--ctx-size` in `llamaCpp.command`, before the
  trailing `#`.

## Images

All images are pulled from `public.ecr.aws/deep-learning-containers/` and need no
registry login.

| Cell | Image |
|---|---|
| llama.cpp Graviton | `public.ecr.aws/deep-learning-containers/llama-cpp-arm64:server-cpu-v1.0.6` |
| llama.cpp GPU | `public.ecr.aws/deep-learning-containers/llama-cpp:server-cuda-v1.0.6` |
| vLLM Graviton | `public.ecr.aws/deep-learning-containers/vllm-arm64:server-cpu-v1.1.0` |
| vLLM GPU | `public.ecr.aws/deep-learning-containers/vllm:server-cuda-v2.8.1` |

The values files pin full version tags so runs are repeatable. Floating major-version
tags (for example `server-cpu-v1`) also exist if you want the latest patch.

For arm64 GPU instances such as GB200 (`p6e-gb200`), there is also a
`vllm-arm64:server-cuda` image. This sample does not cover it: `p6e-gb200` is only
available through Capacity Blocks, and the image targets Hopper and Blackwell GPUs, not the
T4G GPU in `g5g`.

## Prerequisites

- An AWS account with permission to create EKS clusters and EC2 instances
  (`m8g.4xlarge`, `g6e.xlarge`, `m7i.xlarge`) in your chosen Region.
- Local tools: AWS CLI v2, `eksctl`, `kubectl`, Helm, `git`, `jq`, `envsubst` (from
  `gettext`), and `python3` for `bench/parse.py`.
- Hugging Face access to `Qwen/Qwen3-8B` and `unsloth/Qwen3-8B-GGUF`. Both are ungated, so
  no token is needed. For a gated model, create the `hf-token` secret (key `token`) in the
  `benchmarking` namespace.

## Directory Structure

```
graviton-vs-gpu-eks-inference-charts/
├── README.md
├── RESULTS.md                        # reference numbers from one run
├── cluster.yaml                      # eksctl cluster (render with envsubst)
├── values/                           # one inference-charts values file per cell
│   ├── llamacpp-graviton-{q4-k-m,q8-0,bf16}.yaml
│   ├── llamacpp-gpu-{q4-k-m,q8-0,bf16}.yaml
│   ├── vllm-graviton-bf16.yaml
│   └── vllm-gpu-bf16.yaml
├── bench/
│   ├── cpu-concurrent.yaml           # concurrency sweep for Graviton cells
│   ├── cpu-bf16-short.yaml           # optional two-stage sweep for cells with high per-request latency
│   ├── gpu-concurrent.yaml           # concurrency sweep for GPU cells
│   ├── gpu-rate.yaml                 # Poisson rate sweep for the vLLM GPU cell
│   ├── run-bench.sh                  # install benchmark-charts, wait, save logs, uninstall
│   ├── parse.py                      # job log to per-stage markdown table
│   ├── curl-decode.sh                # isolated single-stream decode tokens/s
│   └── peakmem.sh                    # server peak RSS, plus GPU memory on GPU nodes
```

Run all commands from this directory (`inference/graviton-vs-gpu-eks-inference-charts/`).

## Step 1: Create the Cluster

Pick a Region and one Availability Zone that offers all three instance types:

```bash
export AWS_REGION=us-west-2          # your Region
export CLUSTER_NAME=llm-bench        # any name
export EKS_VERSION=1.35              # a version supported by EKS and your eksctl

aws ec2 describe-instance-type-offerings --region "$AWS_REGION" \
  --location-type availability-zone \
  --filters Name=instance-type,Values=m8g.4xlarge,g6e.xlarge,m7i.xlarge \
  --query 'InstanceTypeOfferings[].[Location,InstanceType]' --output text | sort

export AWS_AZ=<zone offering all three>     # all nodegroups go here
export AWS_AZ_2=<any other zone>            # only used for control plane subnets
```

Create the cluster:

```bash
envsubst < cluster.yaml | eksctl create cluster -f -
```

`cluster.yaml` creates three managed nodegroups in `$AWS_AZ`:

| Nodegroup | Instance | Taint | Runs |
|---|---|---|---|
| `graviton` | `m8g.4xlarge` | `bench=graviton:NoSchedule` | Graviton model servers |
| `gpu` | `g6e.xlarge` | `bench=gpu:NoSchedule` | GPU model servers |
| `system` | `m7i.xlarge` | none | add-ons, inference-perf job, curl pod |

The taints keep the benchmark client off the bench nodes. eksctl installs the NVIDIA
device plugin for the GPU nodegroup; confirm the GPU is schedulable:

```bash
kubectl get nodes -l bench=gpu -o jsonpath='{.items[0].status.allocatable.nvidia\.com/gpu}{"\n"}'
```

## Step 2: Prepare the Cluster

Clone the charts at the pinned commit (`inference-charts` 0.2.9, `benchmark-charts` 0.2.8) inside this
directory, which is where `bench/run-bench.sh` looks by default (override with `CHARTS_DIR`):

```bash
git clone https://github.com/awslabs/ai-on-eks-charts.git
git -C ai-on-eks-charts checkout e0eed4c
export CHARTS_DIR=$PWD/ai-on-eks-charts
```

Create the namespace:

```bash
kubectl create namespace benchmarking

# Client pod for health checks and single-stream decode measurements. The bench nodes
# are tainted, so it lands on the system node.
kubectl -n benchmarking run curlpod --image=public.ecr.aws/amazonlinux/amazonlinux:2023 \
  --restart=Never --command -- sleep infinity
kubectl -n benchmarking wait --for=condition=Ready pod/curlpod --timeout=5m
```

## Step 3: Deploy a Cell

Each cell is one Helm release of `inference-charts`. Use the service name as the release
name:

| Cell | Values file | Service (`SVC`) | Model name (`MODEL`) | Bench config |
|---|---|---|---|---|
| llama.cpp Graviton Q4_K_M | `values/llamacpp-graviton-q4-k-m.yaml` | `llamacpp-grv-q4-k-m` | `unsloth/Qwen3-8B-GGUF:Q4_K_M` | `bench/cpu-concurrent.yaml` |
| llama.cpp Graviton Q8_0 | `values/llamacpp-graviton-q8-0.yaml` | `llamacpp-grv-q8-0` | `unsloth/Qwen3-8B-GGUF:Q8_0` | `bench/cpu-concurrent.yaml` |
| llama.cpp Graviton BF16 | `values/llamacpp-graviton-bf16.yaml` | `llamacpp-grv-bf16` | `unsloth/Qwen3-8B-GGUF:BF16` | none by default; see [Cells with high per-request latency](#cells-with-high-per-request-latency) |
| llama.cpp GPU Q4_K_M | `values/llamacpp-gpu-q4-k-m.yaml` | `llamacpp-gpu-q4-k-m` | `unsloth/Qwen3-8B-GGUF:Q4_K_M` | `bench/gpu-concurrent.yaml` |
| llama.cpp GPU Q8_0 | `values/llamacpp-gpu-q8-0.yaml` | `llamacpp-gpu-q8-0` | `unsloth/Qwen3-8B-GGUF:Q8_0` | `bench/gpu-concurrent.yaml` |
| llama.cpp GPU BF16 | `values/llamacpp-gpu-bf16.yaml` | `llamacpp-gpu-bf16` | `unsloth/Qwen3-8B-GGUF:BF16` | `bench/gpu-concurrent.yaml` |
| vLLM Graviton bf16 | `values/vllm-graviton-bf16.yaml` | `vllm-grv-bf16` | `Qwen/Qwen3-8B` | `bench/cpu-concurrent.yaml` |
| vLLM GPU bf16 | `values/vllm-gpu-bf16.yaml` | `vllm-gpu-bf16` | `Qwen/Qwen3-8B` | `bench/gpu-concurrent.yaml`, `bench/gpu-rate.yaml` |

### vLLM cells

The vLLM values files set the bench-node toleration and a startup probe. The GPU image is
about 10 GB, and on a fresh node the pull can outlast the Deployment's 10 minute progress
deadline, so `rollout status` may fail while the pod is still starting. Poll `/health`
before benchmarking:

```bash
SVC=vllm-gpu-bf16 MODEL=Qwen/Qwen3-8B VALUES=values/vllm-gpu-bf16.yaml BENCH=bench/gpu-concurrent.yaml
# Graviton: SVC=vllm-grv-bf16 MODEL=Qwen/Qwen3-8B VALUES=values/vllm-graviton-bf16.yaml BENCH=bench/cpu-concurrent.yaml
helm install "$SVC" "$CHARTS_DIR/charts/inference-charts" -n benchmarking -f "$VALUES"
kubectl -n benchmarking rollout status "deploy/$SVC" --timeout=30m
until kubectl -n benchmarking exec curlpod -- curl -sf "http://$SVC:8000/health"; do sleep 15; done; echo
```

### llama.cpp cells

The llama.cpp values files set the bench-node toleration. The chart's llama.cpp startup
and readiness probes check `/health`, so `rollout status` returns once the GGUF download
finishes and the server is ready:

```bash
SVC=llamacpp-grv-q4-k-m MODEL=unsloth/Qwen3-8B-GGUF:Q4_K_M
VALUES=values/llamacpp-graviton-q4-k-m.yaml BENCH=bench/cpu-concurrent.yaml
# GPU cells: BENCH=bench/gpu-concurrent.yaml, with the matching SVC, MODEL, VALUES
helm install "$SVC" "$CHARTS_DIR/charts/inference-charts" -n benchmarking -f "$VALUES"
kubectl -n benchmarking rollout status "deploy/$SVC" --timeout=30m
```

Uninstall a cell (`helm uninstall "$SVC" -n benchmarking`) before deploying the next one
on the same node.

## Step 4: Run the Benchmark

`bench/run-bench.sh <release> <config> <service> <model>` renders the config template,
installs `benchmark-charts` with it as `benchmark.config`, waits for the Job, saves its log,
and uninstalls the release:

```bash
bench/run-bench.sh "b-$SVC" "$BENCH" "$SVC" "$MODEL"
```

The script waits up to `BENCH_TIMEOUT` seconds (default 3600) for the Job, prints
`kubectl describe` output if the deadline passes, and exits non-zero unless the Job
succeeded. For the vLLM GPU cell, also run the rate sweep under a distinct release name:

```bash
bench/run-bench.sh "b-$SVC-rate" bench/gpu-rate.yaml "$SVC" "$MODEL"
```

The benchmark pod has no toleration for the bench taints, so it lands on the `system`
node. It also sets a preferred same-zone pod affinity to the server; set `AFFINITY=false`
to turn that off.

### Config choice

- Graviton cells use `cpu-concurrent.yaml`, a fixed-**concurrency** sweep (1, 2, 4, 8), so
  every stage has a bounded number of in-flight requests.
- GPU cells use `gpu-concurrent.yaml`, a fixed-concurrency sweep up to 64.
- The vLLM GPU cell also runs `gpu-rate.yaml`, a Poisson arrival-rate sweep.

### Cells with high per-request latency

The llama.cpp Graviton BF16 cell is measured without a load sweep:

- **Single-stream decode:** `bench/curl-decode.sh` (Step 5).
- **Prefill:** the timings `llama-server` logs after each request. The `prompt eval time`
  line gives prompt tokens and prefill time, and the `eval time` line gives decode time:

  ```bash
  kubectl -n benchmarking logs "deploy/$SVC" | grep -E 'prompt eval time|eval time'
  ```

  The `curl-decode.sh` prompt is only a few tokens long. For prefill at the benchmark's
  512-token prompt length, read the timings of a request from `bench/cpu-bf16-short.yaml`.

`bench/cpu-bf16-short.yaml` (concurrency 1, then 4) is optional for this cell. A full
512 + 128 token request takes several minutes there, so set `BENCH_TIMEOUT` accordingly.

## Step 5: Collect Results

Each run writes `results/<release>/` with `config.yml`, `values.yml`, `helm-install.txt`,
and `job.log`. The Job prints every inference-perf JSON report from `/tmp/reports` into its
log after the run. Summarize one run as a markdown table:

```bash
bench/parse.py "results/b-$SVC/job.log"
```

Columns are p50 TTFT, p50 inter-token latency, per-user tokens/s (`1 / ITL`), aggregate
output tokens/s, and p50 request latency, one row per stage.

With the cell still deployed, take two more measurements from the system node:

```bash
# Isolated single-stream decode: times a 1-token and a 129-token completion and reports
# 128 / (t129 - t1). For llama.cpp it also prints .timings.predicted_per_second.
bench/curl-decode.sh "$SVC" "$MODEL" 3 | tee "results/curl-$SVC.txt"

# Peak server memory (VmHWM), plus GPU memory used on GPU nodes. Run after the load test.
bench/peakmem.sh "$SVC" | tee "results/mem-$SVC.txt"
```

For cost comparisons, compute `instance $/hr / (output tokens/s * 3600) * 1e6` for dollars
per 1M output tokens using your Region's on-demand price.

## Step 6: Teardown

```bash
helm -n benchmarking list -q | xargs -r -n1 helm -n benchmarking uninstall
kubectl delete namespace benchmarking
eksctl delete cluster --name "$CLUSTER_NAME" --region "$AWS_REGION"
```

Between sessions you can keep the cluster and scale the bench nodegroups to zero instead:

```bash
eksctl scale nodegroup --cluster "$CLUSTER_NAME" --region "$AWS_REGION" --name gpu --nodes 0
eksctl scale nodegroup --cluster "$CLUSTER_NAME" --region "$AWS_REGION" --name graviton --nodes 0
```

## References

- ai-on-eks-charts: https://github.com/awslabs/ai-on-eks-charts
- inference-perf: https://github.com/kubernetes-sigs/inference-perf
- eksctl: https://eksctl.io/
- vLLM: https://docs.vllm.ai/
- llama.cpp: https://github.com/ggml-org/llama.cpp
- Qwen3-8B: https://huggingface.co/Qwen/Qwen3-8B
- Qwen3-8B GGUF: https://huggingface.co/unsloth/Qwen3-8B-GGUF
