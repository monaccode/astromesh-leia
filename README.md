<div align="center">

<img src="assets/leia-logo.png" alt="Leia, a lemon beagle in an astronaut helmet" width="200">

# Astromesh Leia

**Agent operations in plain English, from inside Claude Code.**

[![Astromesh · Author](https://img.shields.io/badge/astromesh-author-8b5cf6?labelColor=161b22)](https://monaccode.github.io/astromesh/#ecosystem)
[![Version](https://img.shields.io/badge/version-v0.13.0-8b5cf6?labelColor=161b22)](https://github.com/monaccode/astromesh-leia/releases/tag/v0.13.0)
[![Validate Plugin](https://github.com/monaccode/astromesh-leia/actions/workflows/validate.yml/badge.svg)](https://github.com/monaccode/astromesh-leia/actions/workflows/validate.yml)
[![Install Test](https://github.com/monaccode/astromesh-leia/actions/workflows/install-test.yml/badge.svg)](https://github.com/monaccode/astromesh-leia/actions/workflows/install-test.yml)
[![Release](https://github.com/monaccode/astromesh-leia/actions/workflows/release.yml/badge.svg)](https://github.com/monaccode/astromesh-leia/releases)
[![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-8b5cf6)](https://claude.com/claude-code)
[![Docs](https://img.shields.io/badge/docs-leia-8b5cf6?labelColor=161b22)](https://monaccode.github.io/astromesh/leia/introduction/)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

[Documentation](https://monaccode.github.io/astromesh/leia/introduction/) ·
[Quick Start](https://monaccode.github.io/astromesh/leia/quickstart/) ·
[Command Reference](https://monaccode.github.io/astromesh/leia/commands/) ·
[Templates & Agents](https://monaccode.github.io/astromesh/leia/templates/)

</div>

---

A Claude Code plugin that provides a natural-language interface for creating, deploying, and managing AI agents on astromesh-nexus clusters. Named after Leia, a lemon beagle, this plugin takes you from business idea to deployed WhatsApp agent in minutes -- no Kubernetes expertise required.

Leia is a real dog: a lemon beagle, the author's. Beagles are scent hounds, bred to follow a trail
until they find what they were sent for. That is the job here too: you say what you need, in Spanish
or English, and Leia tracks down the part of the ecosystem that does it — or tells you it is not
there yet.

## Architecture

```mermaid
graph LR
    subgraph "Claude Code CLI"
        subgraph "astromesh-leia Plugin"
            CMD[Commands]
            AGT[Agents]
            TPL[Templates]
            SCH[Schemas]
        end
    end

    subgraph "Kubernetes Cluster"
        API[Nexus API]
        TNS[Tenant Namespaces]
        NOD[astromesh-nodes]
        API --> TNS
        TNS --> NOD
    end

    subgraph "External Services"
        WA[Meta WhatsApp]
        OLL[Ollama]
        LLM[Cloud LLMs]
    end

    CMD --> API
    AGT --> API
    TPL --> CMD
    SCH --> CMD
    NOD --> WA
    NOD --> OLL
    NOD --> LLM
```

## Install

```bash
# Clone and install
git clone https://github.com/monaccode/astromesh-leia.git
claude plugins add ./astromesh-leia

# Or install from a release
curl -L https://github.com/monaccode/astromesh-leia/releases/latest/download/astromesh-leia-v0.13.0.tar.gz | tar xz
claude plugins add ./astromesh-leia
```

## Quick Start

```bash
# 1. Bootstrap a local nexus cluster
/leia bootstrap local

# 2. Create your first WhatsApp agent
/leia I need a customer support bot for my coffee shop

# 3. Check status
/leia status

# 4. Test it
/leia test coffee-support
```

## Command Reference

| Command | Description |
|---------|-------------|
| `/leia` | Conversational entry point |
| `/leia create` | Create agent (wizard or NL) |
| `/leia deploy` | Deploy agent YAML to nexus |
| `/leia status` | CLI dashboard |
| `/leia logs` | Agent log viewer |
| `/leia test` | Interactive agent testing |
| `/leia templates` | Browse templates |
| `/leia config` | Connection management |
| `/leia bootstrap` | Cluster lifecycle |
| `/leia teardown` | Destroy cluster |

## Templates

| Template | Description |
|----------|-------------|
| `customer-support` | Customer support agent with FAQ handling and escalation |
| `restaurant-booking` | Restaurant reservation and menu inquiry agent |
| `ecommerce-assistant` | Product search, cart management, and order tracking agent |
| `appointment-scheduler` | Calendar-aware appointment booking agent |
| `lead-qualifier` | Lead scoring and qualification conversational agent |
| `onboarding-guide` | User onboarding and product walkthrough agent |

## Subagents

| Agent | Model | Role |
|-------|-------|------|
| `interpreter` | Sonnet | Parses natural-language intent into structured specs |
| `architect` | Opus | Designs agent architecture and generates manifests |
| `operator` | Sonnet | Executes kubectl and Nexus API operations |
| `tester` | Sonnet | Runs conversation simulations and validates behavior |
| `doctor` | Sonnet | Diagnoses failures and suggests remediation |

## Documentation

| Document | Path |
|----------|------|
| Tutorials | [docs/tutorials/](docs/tutorials/) |
| Plugin Development | [docs/](docs/) |

## Version Compatibility

| Leia | Nexus | Astromesh |
|------|-------|-----------|
| 0.13.x | 0.26 – 0.31.x ² | 0.29 – 0.76.x ³ ⁴ |
| 0.12.x | 0.26 – 0.31.x ² | 0.29 – 0.75.x ³ |
| 0.11.x | 0.26 – 0.28.x ² | 0.29 – 0.74.x |
| 0.10.x | 0.26 – 0.28.x ² | 0.29 – 0.74.x |
| 0.9.x | 0.26.x | 0.29 – 0.71.x |
| 0.8.x | 0.26.x | 0.29 – 0.70.x |
| 0.7.x | 0.3.x ¹ | 0.29 – 0.70.x |
| 0.6.x | 0.3.x ¹ | 0.29 – 0.68.x |
| 0.5.x | 0.3.x | 0.29 – 0.38.x |
| 0.4.x | 0.3.x | 0.29 – 0.36.x |
| 0.2.x | 0.3.x | 0.18 – 0.28.9 |
| 0.1.x | 0.1.x | 0.18+ |

¹ Leia 0.7 and earlier sent API keys as `Authorization: Bearer` (rejected by Nexus 0.26) and described the Nexus 0.3.0 API. Leia 0.8 uses `X-API-Key` and the 0.26.11 API. Eval authoring needs core 0.67+, knowledge bundles 0.68+, guardrails 0.70+, standalone reload astromesh-node 0.1.4+ (core 0.60+).

² A2A publishing (`spec.a2a.publicar`) needs Nexus 0.27+, background tasks / `SubscribeToTask` / `ListTasks` 0.28+, and the run usage part 0.28.2. `spec.skills` needs core 0.73+ and `type: a2a` tools core 0.74+ (Nexus pool 0.28.1+). The rest of Leia works against any 0.26.x.

³ `headers` on a model block needs core 0.75+: a standalone node, or Nexus 0.31.2+ (its pool runs core 0.75.0; there `${VAR}` reaches only the pool's shared variables). Image generation needs Nexus 0.29.1+.

⁴ `source: shockfront`, `confirm` on `mcp` tools and `backend: sqlite` need core 0.76+ (Nexus 0.31.4+ for the pool). On Nexus a Shockfront key resolves only from the pool's shared variables, so per-tenant Shockfront agents go on a standalone node.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.
