---
name: aks-nvidia-gpu-finops
description: >-
  Architect, troubleshoot, and optimize NVIDIA GPU workloads on Azure Kubernetes Service (AKS).
  Use when choosing between AKS Managed GPU pools, KAITO (AI toolchain operator), and NVIDIA GPU Operator,
  configuring MIG vs. Time-Slicing, setting up NVIDIA DCGM + Azure Monitor Managed Prometheus / Grafana,
  writing vLLM KV-Cache and FinOps alerts, or auditing GPU waste and Xid errors.
---

# AKS + NVIDIA GPU Engineering & FinOps Skill

Use this skill when designing, deploying, monitoring, or reducing costs for NVIDIA GPU workloads on **Azure Kubernetes Service (AKS)**.

## 1. Decision Matrix: Choosing the Right GPU Stack on AKS

Always help the user pick the right layer first (note that they can coexist in separate node pools on the same AKS cluster):

1. **AKS Managed GPU Node Pool** (Default baseline)
   - Best when running **1 Pod = 1 full GPU** with minimal operational overhead.
   - AKS manages NVIDIA drivers, Kubernetes device plugin, and `dcgm-exporter` out of the box.
   - Supports static MIG profiles via `--gpu-instance-profile` at node pool creation time.
2. **KAITO (Kubernetes AI Toolchain Operator — CNCF / AKS Add-on)**
   - Best when a lean team wants to serve open-weight LLMs (e.g., `microsoft/Phi-4-mini-instruct`, Llama, Qwen, DeepSeek) via **vLLM** with an OpenAI-compatible API in minutes.
   - Enable via `az aks update -g <rg> -n <aks> --enable-ai-toolchain-operator`.
   - Uses `kaito.sh/v1beta1` `Workspace` (or `InferenceSet` for native autoscaling) and triggers Karpenter / Node Auto-Provisioning (NAP).
   - **Critical detail:** KAITO `inference.preset.name` uses full model identifiers such as `"microsoft/Phi-4-mini-instruct"`. Tune vLLM via a `ConfigMap` containing `inference_config.yaml` (`enable-prefix-caching: true`, `gpu-memory-utilization: 0.88`, `max-model-len`).
3. **NVIDIA GPU Operator** (Maximum FinOps density & driver control)
   - Best for multi-tenant platforms requiring **Time-Slicing** (dev/QA/bursty), **dynamic MIG (`single`/`mixed`)** on A100/H100/H200/Blackwell, or strict CUDA/driver pinning.
   - **Mandatory AKS Guardrail:** ALWAYS create GPU Operator node pools with `--gpu-driver none` (`az aks nodepool add ... --gpu-driver none --node-taints sku=gpu:NoSchedule`) before installing `nvidia/gpu-operator` via Helm. Omitting `--gpu-driver none` causes conflicts between AKS pre-installed drivers and the GPU Operator daemonset.

## 2. GPU Sharing Rules (Time-Slicing vs. MIG)

- **Time-Slicing (Software context switching):**
  - Works on any NVIDIA GPU (T4, A10, L4, A100, H100).
  - **No hardware VRAM or fault isolation** (an OOM in one pod can crash neighbor pods on the same GPU).
  - Use for **Dev, QA, interactive notebooks, and lightweight bursty embeddings**. Always set `failRequestsGreaterThanOne: true` in the Time-Slicing `ConfigMap`.
- **MIG — Multi-Instance GPU (Hardware partitioning):**
  - Requires Ampere or newer datacenter GPUs (A100, H100, H200, B200; **not supported on T4**).
  - Physically isolates Streaming Multiprocessors (SMs), L2 cache, and VRAM (zero noisy-neighbor risk).
  - Use for **multi-tenant production, regulated industries, and predictable SLAs** (e.g., `nvidia.com/mig.config=all-balanced` on A100 80GB: 2x `1g.10gb`, 1x `2g.20gb`, 1x `3g.40gb`).

## 3. Production Observability & Alerting Pitfalls (DCGM + vLLM)

When setting up **Azure Monitor Managed Service for Prometheus** (`ama-metrics-settings-configmap` in `kube-system`):
1. Enable `dcgmexporter = true` with a **curated `default-targets-metrics-keep-list`** to prevent Prometheus ingestion cost spikes:
   `DCGM_FI_DEV_GPU_UTIL|DCGM_FI_DEV_MEM_COPY_UTIL|DCGM_FI_DEV_FB_USED|DCGM_FI_DEV_FB_FREE|DCGM_FI_DEV_GPU_TEMP|DCGM_FI_DEV_POWER_USAGE|DCGM_FI_DEV_XID_ERRORS|DCGM_FI_DEV_CLOCK_THROTTLE_REASONS|DCGM_FI_PROF_GR_ENGINE_ACTIVE`
2. **Do NOT alert on raw `DCGM_FI_DEV_FB_USED` for vLLM pods:** vLLM preallocates GPU memory up to `gpu-memory-utilization` (e.g., 88–90%) on startup, so healthy vLLM pods always look "nearly full" in framebuffer metrics. Use **`vllm:kv_cache_usage_perc`** (`> 0.90` for saturation, `< 0.15` while active for underutilization) instead.
3. **Separate "Loaded & Idle" from "Empty Idle" GPUs:**
   - *Loaded & Idle:* `DCGM_FI_DEV_GPU_UTIL < 5` + VRAM `>= 5%` + `vllm:num_requests_running == 0` -> consolidate or scale to zero.
   - *Empty Idle Node:* `DCGM_FI_DEV_GPU_UTIL < 5` + VRAM `< 5%` -> verify Karpenter/NAP or Cluster Autoscaler reclaims the VM.
4. **Use SKU-portable throttling detection:** Prefer checking the NVML bitmask `DCGM_FI_DEV_CLOCK_THROTTLE_REASONS` for hardware/thermal slowdown bits (`8` = `hw_slowdown`, `32` = `sw_thermal_slowdown`, `64` = `hw_thermal_slowdown`) rather than hard-coding a single °C threshold across T4/A100/H100.
5. **Hardware reliability:** Alert immediately on `increase(DCGM_FI_DEV_XID_ERRORS[5m]) > 0` to trigger preventive node `cordon` and `drain`.
6. **KAITO ServiceMonitor quirk:** KAITO's `GenerateServiceManifest` creates the ClusterIP `Service` on port `http` (`80 -> 5000`) without custom metadata labels. Label the `Service` (`kubectl label svc <workspace> kaito.sh/workspace=<workspace>`) before targeting it with a Prometheus `ServiceMonitor`.
7. **KEDA Scale-to-Zero guardrail:** Do not point a generic KEDA `ScaledObject` directly at a StatefulSet/Deployment owned by a KAITO `Workspace` reconciler. Use `InferenceSet` + KEDA KAITO Scaler for native KAITO autoscaling, and generic KEDA `ScaledObject` only for standalone vLLM deployments.

## 4. Bundled FinOps Audit CLI

When asked to audit GPU utilization or demonstrate a FinOps report, run the bundled zero-dependency script:

```bash
python3 scripts/gpu_finops_audit.py --demo --window 24h --markdown
```

For live clusters with Azure Managed Prometheus:

```bash
python3 scripts/gpu_finops_audit.py \
  --prometheus-url "https://<workspace>.prometheus.monitor.azure.com" \
  --window 24h \
  --bearer-token "$AZURE_PROM_TOKEN" \
  --markdown
```
