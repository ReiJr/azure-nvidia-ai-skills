---
name: foundry-nvidia-nim
description: >-
  Architect, deploy, and integrate NVIDIA NIM microservices and NVIDIA Nemotron models on
  Microsoft Foundry (Azure AI Foundry). Use when selecting Nemotron models (Ultra, Super, Nano,
  Parse, Content Safety), calling NIM endpoints via OpenAI-compatible SDKs, designing enterprise
  networking (VNet, Private Link, Entra ID), or evaluating serverless vs. dedicated GPU serving.
---

# Microsoft Foundry + NVIDIA NIM & Nemotron Skill

Use this skill when building or reviewing applications that combine **Microsoft Foundry (Azure AI Foundry)** with **NVIDIA NIM** microservices and the **NVIDIA Nemotron** model family.

## 1. Why NVIDIA NIM on Microsoft Foundry

NVIDIA NIM packages optimized inference engines (**TensorRT-LLM**, **vLLM**, **Triton**) with matched CUDA libraries and standardized **OpenAI-compatible REST APIs** (`/v1/chat/completions`, `/v1/embeddings`). On Microsoft Foundry, teams gain:
- Enterprise Azure governance: **Microsoft Entra ID (Managed Identity)**, RBAC, **Azure VNet / Private Link**, and Azure Monitor telemetry.
- Consistent OpenAI SDK surface, allowing seamless switching between closed models and open-weight NVIDIA NIMs without rewriting application code.

## 2. NVIDIA Nemotron Model Selection Guide

Recommend the right model/NIM for each agent role instead of defaulting to the largest model everywhere:

| Model / NIM | Architecture & Strength | Recommended Role |
| :--- | :--- | :--- |
| **Nemotron-3 Ultra / Super** | Hybrid Mamba-2 + Attention + MoE, configurable reasoning traces, strong tool-calling & coding. | Complex multi-step SRE/coding agents, planning, and deep synthesis. |
| **Nemotron-3 Nano** | Compact, ultra-low-latency & cost-efficient (reasoning toggleable). | Fast **UX / Triage Agent**, intent routing, classification, and high-volume sub-agents. |
| **NVIDIA Nemotron Parse NIM** | Specialized VLM for PDFs, complex tables, document layouts, and bounding boxes. | Enterprise document ingestion feeding **Foundry IQ** / Azure AI Search RAG pipelines. |
| **NVIDIA Nemotron Content Safety NIM** | Dedicated text/multimodal safety classifier. | Defense-in-depth input/output guardrails paired with **Azure AI Content Safety**. |

## 3. OpenAI-Compatible Client Pattern (Zero Hardcoded Secrets)

Always use environment variables or Entra ID tokens—never hardcode API keys in source code:

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url=os.environ["FOUNDRY_NIM_BASE_URL"],  # e.g. https://<endpoint>.eastus2.inference.ml.azure.com/v1
    api_key=os.environ["FOUNDRY_NIM_API_KEY"],    # or Entra ID bearer token / Gateway-injected secret
)

response = client.chat.completions.create(
    model=os.environ.get("NIM_MODEL", "nvidia/nemotron-3-super"),
    messages=[
        {"role": "system", "content": "You are an Azure + NVIDIA Platform Engineering assistant."},
        {"role": "user", "content": "Summarize how Private Link secures NIM inference traffic."},
    ],
    temperature=0.2,
    max_tokens=400,
)
print(response.choices[0].message.content)
```

## 4. Enterprise Production Checklist

Before approving a Foundry + NIM deployment for production, verify:
1. **Network isolation:** Use Private Endpoints + private DNS zones so prompts and RAG context never traverse the public internet.
2. **Tiered model routing (FinOps):** Route simple triage/classification to **Nemotron Nano** and escalate only complex reasoning/coding steps to **Nemotron Super/Ultra**.
3. **Observability:** Track **TTFT** (Time to First Token), **TPOT** (Time Per Output Token), token consumption, and error rates in **Application Insights / OpenTelemetry**.
4. **Right-sizing compute:** Compare serverless/pay-per-token APIs (variable or low traffic) against dedicated GPU NIM/AKS endpoints (predictable high throughput, custom fine-tunes, or strict residency).
