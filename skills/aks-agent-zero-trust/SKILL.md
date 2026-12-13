---
name: aks-agent-zero-trust
description: >-
  Design Zero-Trust security, sandboxing, and egress isolation for autonomous AI coding and SRE
  agents on Azure Kubernetes Service (AKS) and Microsoft Foundry. Use when comparing Microsoft
  Foundry Hosted Agents (serverless) vs. BYO-AKS with Agent Sandbox (Kata microVMs), or integrating
  NVIDIA OpenShell (CNCF) for kernel-level confinement, default-deny egress, and secretless execution.
---

# Zero-Trust AI Agent Security on AKS & Microsoft Foundry Skill

Use this skill whenever an AI agent is granted **terminal execution, filesystem access, package installation, code editing, or internal API calls**. Prompt-level guardrails alone are NOT a security boundary against indirect prompt injection.

## 1. Core Zero-Trust Principles for Autonomous Agents

Enforce all four controls **outside the agent's own process**:
1. **Privilege separation (GLAMR pattern):** Keep a lightweight **UX / Triage Agent** (fast model like Nemotron Nano, minimal tools, zero secrets/code write access) separated from **Execution Workers** that spin up ephemeral sandboxes.
2. **Default-deny network egress:** Block all outbound internet and lateral cluster traffic by default. Allowlist only explicit destinations: approved Git host (`github.com`/internal GitLab), corporate package registry, approved internal APIs, and the **Inference Hub** (Microsoft Foundry / NIM endpoint).
3. **Secretless sandboxes:** Never inject real Azure keys, GitHub PATs, or database credentials into the sandbox container's environment variables. Terminate credentials at an out-of-band **Gateway / Proxy** that attaches auth headers only for allowlisted hosts.
4. **Two-tier audit logging:** Separate **Agent Logs** (prompts, tool calls, reasoning traces) from **Sandbox / Runtime Logs** (file accesses, syscalls, blocked egress attempts).

## 2. Comparing Isolation Layers on Azure + NVIDIA

| Layer | Best Fit | Isolation Mechanism | Operational Trade-off |
| :--- | :--- | :--- | :--- |
| **Microsoft Foundry Hosted Agents (Serverless)** | Fast start, managed control plane, standard enterprise workloads. | Platform-managed execution & governance inside Foundry. | Least AKS ops burden, less custom network/egress granularity than BYO-AKS. |
| **Foundry Agents on BYO-AKS + Agent Sandbox (Kata)** | Private VNets, strict egress control, existing AKS platform teams. | **Kata microVM isolation** (`kata-vm-isolation-v2`) + fast cold-start via Pod Snapshot. | Team owns AKS patching, upgrades, CNI/NetworkPolicy, and on-call. |
| **NVIDIA OpenShell (CNCF / Apache 2.0)** | Autonomous coding/SRE agent fleets across Kubernetes/workstations. | Kernel-level filesystem/syscall confinement, `Sandbox CRD`, default-deny egress, out-of-band credential injection, formal **Policy Prover** (Cedar). | Model- and framework-agnostic (Codex, OpenCode, Claude Code, Copilot CLI, LangGraph); pairs with **NVIDIA Sentry** (BlueField-4 DPU) for hardware out-of-band monitoring. |

## 3. Recommended Production Reference Flow (OpenShell + Microsoft Foundry)

1. User interacts via Slack / Teams / GitHub -> **UX Agent** (Nemotron Nano, no write tools).
2. Task requiring code/CLI execution is dispatched to an **Execution Worker**, which requests an ephemeral sandbox via **OpenShell Gateway** (`Sandbox CRD` on AKS).
3. Inside the sandbox, the agent runs with a placeholder API key (`OPENSHELL_PLACEHOLDER_KEY`) and cannot read real credentials or reach unapproved hosts.
4. Outbound inference calls to **Microsoft Foundry (Nemotron NIM)** pass through the **OpenShell Gateway**, which verifies the destination against the egress allowlist and injects the real credential out-of-band.
5. Before any policy change is applied, run formal policy verification (**Policy Prover**) to flag newly reachable sensitive hosts or credential exposure and require human-in-the-loop approval.

## 4. Human-in-the-Loop (HITL) Design Rule

Whenever an agent proposes a **write or destructive action** (merging PRs, modifying Kubernetes resources, changing egress policies, updating database records):
- Require an explicit **structured diff/preview** (target resource, operation, before -> after values, blast radius) instead of a generic *"Confirm?"* prompt to prevent approval fatigue.
- Include **"stop and ask"** scenarios in automated trajectory evaluations (e.g., Langfuse / Foundry Evals) so unauthorized write attempts fail CI before deployment.
