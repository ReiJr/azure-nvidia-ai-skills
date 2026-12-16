# Azure + NVIDIA AI Engineering — Agent Skills & Plugin Pack

[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-agentskills.io-0078D4?style=flat)](https://agentskills.io)
[![NVIDIA](https://img.shields.io/badge/NVIDIA-AI%20Stack-76B900?style=flat)](https://build.nvidia.com)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](./LICENSE)

Open-source **Agent Skills & Cross-Agent Plugin Pack** built for **Platform Engineers, MLOps, SREs, and GenAI Architects** operating **Microsoft Azure AI + NVIDIA** stacks in production.

Works across **Google Antigravity**, **Gemini CLI**, **GitHub Copilot**, **Claude Code**, **Cursor**, and **Codex** via the open [Agent Skills specification](https://agentskills.io/specification).

---

## Included Skills

| Skill | Focus | Key Capabilities |
| :--- | :--- | :--- |
| **[`aks-nvidia-gpu-finops`](./skills/aks-nvidia-gpu-finops/SKILL.md)** | AKS + KAITO + NVIDIA GPU Operator + FinOps | Decision guide (AKS Managed GPU vs. KAITO vs. GPU Operator), `--gpu-driver none` guardrail, MIG vs. Time-Slicing, DCGM + `ama-metrics` keep-list, `vllm:kv_cache_usage_perc` vs. framebuffer VRAM, portable `DCGM_FI_DEV_CLOCK_THROTTLE_REASONS`, KEDA scale-to-zero, and bundled `gpu_finops_audit.py` CLI. |
| **[`foundry-nvidia-nim`](./skills/foundry-nvidia-nim/SKILL.md)** | Microsoft Foundry + NVIDIA NIM / Nemotron | Model selection matrix (Nemotron Ultra/Super/Nano, Nemotron Parse NIM, Content Safety NIM), OpenAI-compatible SDK integration, VNet/Private Link/Entra ID enterprise patterns, and serverless vs. dedicated GPU cost trade-offs. |
| **[`aks-agent-zero-trust`](./skills/aks-agent-zero-trust/SKILL.md)** | Zero-Trust Autonomous Agent Security | Confining coding/SRE agents on AKS with **NVIDIA OpenShell (CNCF)** (`default-deny` egress, secretless Gateway credential injection, formal policy checks) and **Microsoft Foundry Hosted Agents** vs. **BYO-AKS Agent Sandbox (Kata microVMs)**. |

---

## Quickstart

### Install via `npx skills` (Recommended — Works Across Agents)

```bash
# Interactive install (choose skills and target agents)
npx skills@latest add ReiJr/azure-nvidia-ai-skills

# Google Antigravity & Gemini CLI
npx skills@latest add ReiJr/azure-nvidia-ai-skills --agent antigravity --agent gemini-cli

# GitHub Copilot, Claude Code, Cursor, Codex
npx skills@latest add ReiJr/azure-nvidia-ai-skills --agent github-copilot --agent claude-code --agent cursor --agent codex
```

### Install as a Local Google Antigravity Plugin

Clone directly into your global Antigravity plugins directory (`~/.gemini/config/plugins/`):

```bash
git clone https://github.com/ReiJr/azure-nvidia-ai-skills.git ~/.gemini/config/plugins/azure-nvidia-ai-skills
```

### Install as a Gemini CLI Extension

```bash
gemini extensions install https://github.com/ReiJr/azure-nvidia-ai-skills
```

---

## Companion MCP Server (`azure-gpu-finops-mcp`)

This plugin includes [`mcp_config.json`](./mcp_config.json) pre-wired for **[ReiJr/azure-gpu-finops-mcp](https://github.com/ReiJr/azure-gpu-finops-mcp)** (live Microsoft Azure Retail Prices API lookup, DCGM + vLLM KV-Cache audits, and AKS/KAITO/MIG manifest generation):

```bash
pip install git+https://github.com/ReiJr/azure-gpu-finops-mcp.git
```

## Bundled FinOps Audit Script

The `aks-nvidia-gpu-finops` skill bundles a zero-dependency Python CLI you (or your agent) can run immediately:

```bash
# Offline demo mode
python3 skills/aks-nvidia-gpu-finops/scripts/gpu_finops_audit.py --demo --window 24h --markdown

# Live Azure Monitor Managed Prometheus query
python3 skills/aks-nvidia-gpu-finops/scripts/gpu_finops_audit.py \
  --prometheus-url "https://<your-workspace>.prometheus.monitor.azure.com" \
  --window 24h \
  --bearer-token "$AZURE_PROM_TOKEN" \
  --markdown
```

---

## Companion Series & Community Resources

- **Blog & Code Labs:** [blog-azure-nvidia-ia](https://github.com/ReiJr/blog-azure-nvidia-ia) | [Hashnode](https://azure-nvidia-ai.hashnode.dev/)
- **LinkedIn Newsletter:** [Azure & NVIDIA AI Engineering](https://www.linkedin.com/newsletters/azure-nvidia-ai-engineering-7534813328578076672/)
- **Upstream Community Contributions:**
  - [kaito-project/kaito-cookbook#15](https://github.com/kaito-project/kaito-cookbook/pull/15) (AKS DCGM & FinOps Observability Recipe)
  - [NVIDIA/skills#1103](https://github.com/NVIDIA/skills/pull/1103) & [NVIDIA/skills#1104](https://github.com/NVIDIA/skills/issues/1104) (Gemini CLI & Google Antigravity support)

## License

Licensed under the [Apache License 2.0](./LICENSE).
