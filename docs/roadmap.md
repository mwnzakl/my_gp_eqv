# Implementation Roadmap

## 1. Feature Priority Matrix

| ID | Feature | Specification | Priority | Phase | Depends On |
| --- | --- | --- | --- | --- | --- |
| **F6 (Core)** | Configuration & Guardrails (base) | [06-config-security-observability.md](./features/06-config-security-observability.md) | P0 | Phase 1 | — |
| **F1** | PDF-to-Markdown Conversion Skill | [01-pdf-to-markdown-skill.md](./features/01-pdf-to-markdown-skill.md) | P0 | Phase 1 | F6 (Core) |
| **F2 (Core)** | Step 1 Orchestration Agent (local LLM check) | [02-orchestration-agent.md](./features/02-orchestration-agent.md) | P0 | Phase 1 | F1 |
| **F3** | Step 2 Local MedGemma 2 Agent | [03-medgemma2-explanation-agent.md](./features/03-medgemma2-explanation-agent.md) | P0 | Phase 1 | F6 (Core) |
| **F4 (Core)** | Standard HTTP/REST API (sync + health) | [04-standard-http-api.md](./features/04-standard-http-api.md) | P0 | Phase 1 | F2, F3 |
| **F2 (Ext)** | Cloud LLM Providers + OCR Retry Rubric | [02-orchestration-agent.md](./features/02-orchestration-agent.md) | P1 | Phase 2 | F2 (Core) |
| **F4 (Ext)** | Async Jobs, SSE Streaming, OpenAPI 3.1 | [04-standard-http-api.md](./features/04-standard-http-api.md) | P1 | Phase 2 | F4 (Core) |
| **F5** | MCP Server (`stdio` + `Streamable HTTP`) | [05-mcp-server.md](./features/05-mcp-server.md) | P1 | Phase 2 | F2, F3, F4 (Ext) |
| **F3 (Ext)** | Long-Report Chunking & Structured JSON Output | [03-medgemma2-explanation-agent.md](./features/03-medgemma2-explanation-agent.md) | P2 | Phase 3 | F3 |
| **F6 (Ext)** | PII Redaction Hook, Auth, TTL Cleanup, Metrics | [06-config-security-observability.md](./features/06-config-security-observability.md) | P2 | Phase 3 | F4, F5 |

---

## 2. Phase 1 — MVP: End-to-End Local Core

**Goal:** Run a complete PDF → verified Markdown → local MedGemma 2 explanation pipeline in Go via HTTP API, with strict local fail-closed behavior for Step 2.

### Deliverables

- Initialize Go module (`go.mod`), directory layout from [architecture.md](./architecture.md), and `configs/config.example.yaml`.
- Implement `internal/config` with validation, `privacy.strict_local: true` default, and `step2.ollama.medModel` (`medModel`) configuration.
- Implement the Go-native `purego` `PDFConverter` (behind the pluggable `PDFConverter` interface) and wrap it as the `pdf-to-markdown` Skill (`skills/pdf-to-markdown/SKILL.md`).
- Implement `internal/agent/orchestrator` with deterministic quality checks and a local Ollama `LLMProvider` verifier as the Step 1 default.
- Implement `internal/ollama` and `internal/agent/medgemma` with `LocalPolicyGuard` (host & `medModel` allowlist + `/api/tags` readiness check).
- Implement `PipelineService` with ephemeral TTL job/artifact storage (`privacy.delete_pdf_after_step1: true`) and concurrency limiting.
- Build `cmd/server` as its own binary with Bearer / API-key auth middleware (`server.auth.enabled`, `GET /api/v1/health` exempt) exposing core REST endpoints: `POST /api/v1/reports/convert`, `POST /api/v1/reports/explain`, `POST /api/v1/reports/analyze`, `GET /api/v1/health`, and `GET /api/v1/models`.
- Unit tests using `httptest` mock Ollama and sample PDF fixtures.

### Exit Criteria

- A sample digital medical PDF converts cleanly to Markdown with preserved lab tables.
- Step 2 fails closed if Ollama is stopped or configured with a non-MedGemma 2 model.
- End-to-end local API call produces a structured medical explanation containing a disclaimer.

---

## 3. Phase 2 — MCP Integration & Agentic Verification

**Goal:** Make the system directly usable by external AI agents (Claude, GPT, Gemini) and future GUIs needing real-time feedback and scanned-PDF resilience.

### Deliverables

- Add cloud `LLMProvider` adapters for Step 1 (Gemini, OpenAI, Anthropic Claude, plus generic OpenAI-compatible endpoints) gated behind `privacy.allow_cloud_step1`.
- Add OCR fallback adapter and bounded retry loop inside Step 1 Orchestration Agent.
- Add structured verification report output (`passed` / `needs_review` / `failed`, quality score, issue list) and optional `pause_after_step1` review gate.
- Add async job lifecycle (`GET /api/v1/jobs/{id}`), artifact endpoints, and SSE progress + token streaming (`GET /api/v1/jobs/{id}/events`).
- Finalize `api/openapi.yaml` (OpenAPI 3.1) and verify schema accuracy.
- Implement `cmd/mcp` as a separate binary (MCP Server over both `stdio` and `Streamable HTTP`) exposing all 5 tools, `report://` resources, and `review_medical_report` prompt.

### Exit Criteria

- An external MCP client (Claude Desktop, Gemini CLI, or MCP inspector) can run `check_system_readiness`, `convert_medical_pdf`, `explain_medical_markdown`, and `analyze_medical_report`.
- A scanned/image-only PDF automatically triggers the OCR fallback path in Step 1.
- GUI-like consumers can stream Step 2 MedGemma 2 tokens via SSE in real time.

---

## 4. Phase 3 — GUI Readiness, Privacy & Hardening

**Goal:** Prepare `my_gp_eqv` for daily real-world use with strong privacy defaults, durable storage options, and smooth deployment.

### Deliverables

- Optional persistent `JobStore` adapters (SQLite via `modernc.org/sqlite` for single-node history, or PostgreSQL + encrypted object storage for multi-user online deployments).
- Pluggable PII/PHI redaction hook before Step 1 cloud LLM verification calls.
- Section/page-aware chunking + synthesis pass for very long multi-page medical reports in Step 2.
- Optional structured JSON output schema alongside Markdown for rich GUI rendering (charts/highlighted abnormal values).
- Advanced auth & abuse protection (multi-user JWT/OAuth, per-user job ownership, rate limiting) and strict CORS presets for online deployment.
- Automated artifact TTL reaper and explicit `DELETE /api/v1/jobs/{id}` endpoint.
- Correlation IDs, latency/token metrics, and container/Docker Compose deployment docs (Go service + Ollama setup guide).

### Exit Criteria

- Zero raw medical content appears in logs across full pipeline runs.
- Expired artifacts are automatically purged according to configured TTL.
- Multi-page reports beyond single-pass context limits are summarized accurately without losing abnormal values.
