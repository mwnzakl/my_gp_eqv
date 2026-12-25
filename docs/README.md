# my_gp_eqv — 2-Step Medical Report Analysis System

`my_gp_eqv` is a **Go (Golang)** backend system that transforms medical reports in PDF format into verified Markdown and produces professional, plain-language clinical explanations using a **strictly local MedGemma 2 model via Ollama**.

## Core Workflow

1. **Step 1 — PDF to Markdown Conversion & Verification**
   - Ingests a medical report PDF.
   - Invokes an existing/pluggable PDF-to-Markdown conversion function packaged as a **Skill** (`pdf-to-markdown`).
   - Coordinated by an **Orchestration Agent** that may use either a **local LLM** (e.g., Ollama or an OpenAI-compatible local endpoint) or a **cloud-based LLM** (e.g., Gemini, OpenAI, Anthropic Claude) to run the conversion skill and verify conversion quality (completeness, lab tables, units, reference ranges, OCR fallback for scanned PDFs).
2. **Step 2 — Professional Medical Explanation**
   - Consumes the verified plaintext Markdown (`.md`) produced by Step 1.
   - Executed by a dedicated second agent that **exclusively runs a local MedGemma 2 model via Ollama**.
   - **Fail-closed invariant:** Step 2 never falls back to cloud LLMs or general-purpose models. If local Ollama or the configured MedGemma 2 model is unavailable, Step 2 fails explicitly.

## Dual Integration Surface

Both external interfaces share the same Go application core (`PipelineService`):

- **Standard HTTP/REST API (`/api/v1/...`)** with OpenAPI 3.1 contract, synchronous and asynchronous job endpoints, and SSE streaming — designed for future web/desktop GUIs and external services.
- **MCP Server (Model Context Protocol)** supporting both `stdio` and `Streamable HTTP` transports — enabling external AI agents (GPT, Claude, Gemini, IDE agents) to invoke Step 1, Step 2, or the full pipeline as tools, resources, and prompts.

## Documentation Map

| Document | Purpose |
| --- | --- |
| [requirements.md](./requirements.md) | System goals, actors, functional & non-functional requirements (`FR-1xx`–`FR-6xx`), privacy trade-offs, and confirmed decisions |
| [architecture.md](./architecture.md) | High-level system architecture, pipeline state machine, proposed Go layout, core interfaces, and tech stack |
| [roadmap.md](./roadmap.md) | Feature priority matrix and phased implementation plan (MVP → MCP & Verification → Hardening) |
| [swarm-implementation-plan.md](./swarm-implementation-plan.md) | Parallel multi-agent `/swarm` build plan: waves, file ownership matrix, worker briefs, gates, and launch prompt |
| [features/01-pdf-to-markdown-skill.md](./features/01-pdf-to-markdown-skill.md) | Feature 1: Pluggable PDF-to-Markdown conversion function packaged as a Skill |
| [features/02-orchestration-agent.md](./features/02-orchestration-agent.md) | Feature 2: Step 1 Orchestration Agent with local/cloud LLM quality verification |
| [features/03-medgemma2-explanation-agent.md](./features/03-medgemma2-explanation-agent.md) | Feature 3: Step 2 strict local Ollama + MedGemma 2 explanation agent |
| [features/04-standard-http-api.md](./features/04-standard-http-api.md) | Feature 4: Standard HTTP/REST API, OpenAPI 3.1, async jobs, and SSE streaming |
| [features/05-mcp-server.md](./features/05-mcp-server.md) | Feature 5: MCP Server (`stdio` and `Streamable HTTP`) tools, resources, and prompts |
| [features/06-config-security-observability.md](./features/06-config-security-observability.md) | Feature 6: Configuration schema, PHI/security guardrails, and observability |

## Key Design Invariants

- **Default Language:** Go (Golang) 1.23+.
- **Pluggable Step 1, Locked Step 2:** Step 1 supports interchangeable conversion backends and local/cloud LLM providers. Step 2 is strictly bound to local Ollama + MedGemma 2.
- **Independent & Composable Steps:** Callers can run Step 1 only, Step 2 only (allowing human or agent review/editing of Markdown in between), or the full 2-step pipeline.
- **No Clinical Fabrication:** Step 1 verification checks structural fidelity and may trigger OCR retries, but must never alter, infer, or invent clinical values.
- **Privacy-Aware Defaults:** Logs never contain raw medical report text; cloud usage in Step 1 is explicit and configurable against a `strict_local` mode.

## Glossary

| Term | Definition |
| --- | --- |
| **Orchestration Agent** | The Step 1 Go agent that calls the `pdf-to-markdown` skill, evaluates extraction signals, runs LLM-assisted quality verification, and decides whether to retry with OCR or hand off to Step 2. |
| **Skill** | A self-contained, discoverable capability unit with a manifest/schema and typed input/output contract (here, wrapping the existing PDF-to-Markdown conversion function). |
| **MedGemma 2** | The medical domain-specialized model served locally via Ollama for Step 2 clinical report explanation. |
| **Ollama** | Local model runtime used to serve MedGemma 2 (and optionally a local Step 1 LLM) over its local HTTP API. |
| **MCP (Model Context Protocol)** | Open standard protocol allowing AI clients (Claude, GPT, Gemini, IDE agents) to call tools, read resources, and use prompts exposed by `my_gp_eqv`. |
| **PHI (Protected Health Information)** | Personally identifiable medical data present in reports (names, IDs, dates of birth, lab results, diagnoses). |
| **Fail-Closed Policy** | Security/reliability rule where Step 2 returns an explicit error instead of degrading to a cloud or non-MedGemma model when local Ollama/MedGemma 2 is unavailable. |
