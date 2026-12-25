# Swarm Implementation Plan — `my_gp_eqv`

This document is a ready-to-execute multi-agent **Swarm** blueprint for building `my_gp_eqv` in **Go (1.26+)** across Phase 1 and Phase 2 of [roadmap.md](./roadmap.md). It partitions the repository into **zero-overlap file ownership slices** arranged into four gated waves so parallel workers never collide on `go.mod`, shared contracts, or package files.

---

## 1. Overview & Scope

### Target Deliverables

- **Separate Binaries:**
  - `cmd/server` — Standard HTTP/REST API (`/api/v1/...`), SSE streaming, OpenAPI 3.1 contract, and Bearer / `X-API-Key` auth middleware (`enabled: false` default for localhost dev, flip `true` for FE integration / online deployment).
  - `cmd/mcp` — Model Context Protocol server (`stdio` and `Streamable HTTP`) exposing 5 tools, `report://` resources, and `review_medical_report` prompt.
- **Step 1 (`purego` PDF-to-Markdown Skill + Orchestration Agent):**
  - Native Go PDF-to-Markdown converter (`purego`) behind `domain.PDFConverter`, wrapped as the `pdf-to-markdown` Skill (`skills/pdf-to-markdown/SKILL.md`).
  - Step 1 Orchestration Agent supporting local Ollama (default) and optional cloud providers (Gemini, OpenAI, Anthropic, OpenAI-compatible) gated behind `privacy.strict_local` / `privacy.allow_cloud_step1`.
- **Step 2 (Strict Local MedGemma 2 Explanation Agent):**
  - Dedicated agent wired exclusively to `*ollama.Client` and configured via `step2.ollama.medModel` (`MY_GP_EQV_STEP2_OLLAMA_MEDMODEL`).
- **Storage & Privacy:**
  - Ephemeral TTL `JobStore` (in-memory metadata + `0700`/`0600` local artifact directory) with `privacy.delete_pdf_after_step1: true` and automatic TTL cleanup.

### Non-Negotiable Architectural Invariants

Every worker **must** preserve these rules:

1. **Compile-time Step 2 isolation:** `internal/agent/medgemma` must **never** import `internal/llm`. It accepts only `*ollama.Client`.
2. **Fail-closed Step 2:** Host allowlist (`step2.ollama.allowed_hosts`) and model allowlist (`step2.ollama.medModel` ∈ `step2.ollama.allowed_models`) are always enforced — zero cloud or general-model fallback.
3. **Exact config key:** Always use `step2.ollama.medModel` (`medModel`), env override `MY_GP_EQV_STEP2_OLLAMA_MEDMODEL`.
4. **Safe defaults:** `privacy.strict_local: true`, `privacy.delete_pdf_after_step1: true`, `server.auth.enabled: false` (exempting `GET /api/v1/health` when enabled).
5. **Zero-PHI `stderr` logging:** Never log raw PDF bytes, extracted Markdown, or medical explanations. Always write logs to `stderr` so MCP `stdio` `stdout` frames stay clean.
6. **Zero fabrication:** Step 1 verification checks quality and triggers retries; it never alters or invents numeric lab values, units, or reference ranges.
7. **Strict ownership:** Workers edit only their assigned paths. Any needed contract change goes through the coordinator.

---

## 2. Pre-Flight Setup (Before Spawning Swarm Workers)

Run these steps once as the coordinator before launching Wave 0:

1. **Initialize Git repository:** `/home/mingwu/work/my_gp_eqv` currently has no `.git` directory. Workers using `workspace: "share"` require a committed Git repo:
   ```bash
   git init
   printf "bin/\ntmp/\n*.env\n.DS_Store\n" > .gitignore
   git add .gitignore docs/
   git commit -m "chore: initial docs and gitignore"
   ```
2. **Verify Go toolchain:** Confirmed `go1.26.3 linux/amd64`.
   - Note: Live Ollama is **not** required during swarm implementation — all unit and integration tests run deterministically against `httptest` mock Ollama and mock LLM servers.
3. **`go.mod` Conflict Prevention Rule:**
   - Only **Wave 0 (`foundation`)** edits `go.mod` and `go.sum`.
   - `foundation` pre-adds and pins all required dependencies upfront:
     - `gopkg.in/yaml.v3` (YAML config parsing)
     - `github.com/google/uuid` (job & request IDs)
     - `github.com/ledongthuc/pdf` (pure-Go PDF text/layout extraction for `purego` converter)
     - `github.com/modelcontextprotocol/go-sdk` (official Go MCP SDK for `stdio` + `Streamable HTTP`)
   - Wave 1, Wave 2, and Wave 3 workers **must not** run `go get` or modify `go.mod`/`go.sum`. If a dependency is genuinely missing, escalate to the coordinator.

---

## 3. Execution Waves & Dependency Graph

```mermaid
flowchart TD
    Pre["Pre-Flight: git init + commit docs/"] --> W0["Wave 0: foundation (Contracts, Config, Logging, go.mod)"]

    W0 --> G0{"Gate 0: Merge + go test -race ./..."}

    G0 --> W1A["Wave 1: pdf-skill (purego Converter + Skill)"]
    G0 --> W1B["Wave 1: step1-agent (LLM Providers + Orchestrator)"]
    G0 --> W1C["Wave 1: step2-medgemma (Ollama Client + Policy Guard)"]
    G0 --> W1D["Wave 1: job-store (Ephemeral TTL Store)"]

    W1A --> G1{"Gate 1: Merge All + go test -race ./..."}
    W1B --> G1
    W1C --> G1
    W1D --> G1

    G1 --> W2A["Wave 2: pipeline-core (PipelineService + SSE PubSub)"]
    G1 --> W2B["Wave 2: http-api (REST v1 + Auth + OpenAPI 3.1)"]
    G1 --> W2C["Wave 2: mcp-server (stdio + Streamable HTTP MCP)"]

    W2A --> G2{"Gate 2: Merge All + go test -race ./..."}
    W2B --> G2
    W2C --> G2

    G2 --> W3A["Wave 3: integrator (cmd/server + cmd/mcp + E2E Tests)"]
    W3A --> W3B["Wave 3: verifier (Read-Only Security & Spec Audit)"]
```

### Swarm Roster & File Ownership Matrix

| Wave | Worker Name | Model Tier | Workspace | Exclusive File / Package Ownership | Depends On |
| --- | --- | --- | --- | --- | --- |
| 0 | `foundation` | Execution | `share` | `go.mod`, `go.sum`, `Makefile`, `configs/config.example.yaml`, `internal/domain/*.go`, `internal/config/*.go`, `internal/logging/*.go` | Pre-Flight |
| 1 | `pdf-skill` | Execution | `share` | `internal/converter/...`, `internal/skill/...`, `skills/pdf-to-markdown/SKILL.md` | Wave 0 |
| 1 | `step1-agent` | Execution | `share` | `internal/llm/...`, `internal/agent/orchestrator/...` | Wave 0 |
| 1 | `step2-medgemma` | Execution | `share` | `internal/ollama/...`, `internal/agent/medgemma/...` | Wave 0 |
| 1 | `job-store` | Execution | `share` | `internal/store/...` | Wave 0 |
| 2 | `pipeline-core` | Execution | `share` | `internal/service/...` | Wave 1 |
| 2 | `http-api` | Execution | `share` | `internal/api/...`, `api/openapi.yaml` | Wave 1 |
| 2 | `mcp-server` | Execution | `share` | `internal/mcp/...` | Wave 1 |
| 3 | `integrator` | Execution | `share` | `cmd/server/...`, `cmd/mcp/...`, `tests/integration/...`, `README.md` | Wave 2 |
| 3 | `verifier` | Planning | `inherit` | *(Read-only audit — no edits)* | `integrator` |

*(For this repository's dual-model swarm setup: use the execution model `gemini-helium-high` for `foundation` through `integrator`, and the planning model `gemini-4-neon-high` for `verifier`.)*

---

## 4. Detailed Wave-by-Wave Worker Briefs

Each brief below is self-contained and ready to pass to `swarm add`.

### Wave 0 — `foundation`

- **Source Docs to Read:**
  - `docs/architecture.md`
  - `docs/requirements.md`
  - `docs/features/06-config-security-observability.md`
- **Owned Paths (Do Not Edit Outside):**
  - `go.mod`, `go.sum`, `Makefile`, `configs/config.example.yaml`
  - `internal/domain/*.go`
  - `internal/config/*.go`
  - `internal/logging/*.go`
- **Deliverables:**
  1. Initialize `go.mod` (Go 1.26) and fetch/pin `gopkg.in/yaml.v3`, `github.com/google/uuid`, `github.com/ledongthuc/pdf`, and `github.com/modelcontextprotocol/go-sdk`. Run `go mod tidy` only if needed while keeping dependencies clean.
  2. `internal/domain/`:
     - Define all shared interfaces so Wave 1 and Wave 2 build independently against stable contracts:
       - `PDFConverter` (`Name`, `Convert`)
       - `Skill` (`Name`, `Description`, `InputSchema`, `Execute`)
       - `LLMProvider` (`Name`, `IsLocal`, `Chat`) — **documented as Step 1 only**
       - `MedicalExplanationAgent` (`CheckReadiness`, `Explain`)
       - `JobStore` (`Create`, `Get`, `Update`, `SaveArtifact`, `GetArtifact`, `DeleteArtifact`, `Delete`, `DeleteExpired`)
       - `PipelineService` (`Convert`, `Explain`, `Analyze`, `GetJob`, `SubscribeEvents`, `GetArtifact`, `CancelJob`, `DeleteJob`, `CheckReadiness`, `GetModels`)
     - Define domain models: `Job`, `JobState`, `ArtifactKind` (`ArtifactPDF`, `ArtifactMarkdown`, `ArtifactVerification`, `ArtifactExplanation`), `ConvertRequest`, `ConvertResult`, `QualitySignals`, `VerificationReport`, `VerificationIssue`, `VerificationStatus`, `ChatRequest`, `ChatMessage`, `ChatResponse`, `ExplainRequest`, `ExplanationResult`, `ExplanationMetrics`, `ModelInfo`, `ReadinessStatus`, `ModelsInfo`, `PipelineEvent`, `AnalyzeRequest`, `SubmitConvertRequest`.
     - Define typed sentinel errors: `ErrPDFInvalid`, `ErrPDFEncrypted`, `ErrPDFTooLarge`, `ErrOllamaUnavailable`, `ErrModelNotInstalled`, `ErrPolicyViolation`, `ErrJobNotFound`, `ErrArtifactNotFound`, `ErrUnauthorized`, `ErrInvalidRequest`.
  3. `internal/config/`:
     - Unified YAML + `MY_GP_EQV_*` env override loader (precedence: Defaults < YAML < Env).
     - Exact keys matching `docs/features/06-config-security-observability.md`:
       - `privacy.strict_local: true` (default)
       - `privacy.allow_cloud_step1: false` (default)
       - `privacy.delete_pdf_after_step1: true` (default)
       - `privacy.artifact_ttl: "24h"`, `privacy.cleanup_interval: "15m"`
       - `step1.converter.primary: "purego"`, `step1.llm.provider: "ollama"`
       - `step2.ollama.medModel: "medgemma2:latest"` (env: `MY_GP_EQV_STEP2_OLLAMA_MEDMODEL`)
       - `step2.ollama.allowed_hosts: ["127.0.0.1", "localhost", "::1"]`
       - `step2.ollama.allowed_models: ["medgemma2", "medgemma2:latest"]`
       - `step2.ollama.max_concurrency: 1`
       - `server.auth.enabled: false` (env token: `MY_GP_EQV_API_TOKEN`)
       - `mcp.transport`, `mcp.http_path`, `mcp.allowed_file_dirs`
     - Strict validation rejecting: cloud Step 1 provider when `strict_local: true` or `allow_cloud_step1: false`; non-allowlisted Step 2 Ollama host; `step2.ollama.medModel` not in `allowed_models`; non-positive timeouts/limits; secret fields redacted in `String()`.
  4. `internal/logging/`:
     - `NewLogger(cfg)` returning a structured `log/slog` logger writing exclusively to `os.Stderr` (JSON or text format).
     - Context helpers for `request_id` and `job_id` + zero-PHI safe logging helper note/docs.
  5. `configs/config.example.yaml` and base `Makefile` (`build`, `test`, `vet`).
  6. Comprehensive unit tests for `internal/config` (precedence, validation failures, `medModel` env override, secret redaction) and `internal/logging`.
- **Verification Commands:** `go vet ./... && go test -race ./...`
- **Done Criteria:** All contracts compile cleanly, all config/logging tests pass with `-race`, and all Wave 1/2 external dependencies are pinned in `go.mod`/`go.sum`.

---

### Wave 1 — Parallel Workers (Launch All 4 After Gate 0)

#### 1A. `pdf-skill`
- **Source Docs to Read:**
  - `docs/features/01-pdf-to-markdown-skill.md`
  - `internal/domain/`
- **Owned Paths (Do Not Edit Outside):**
  - `internal/converter/...`
  - `internal/skill/...`
  - `skills/pdf-to-markdown/SKILL.md`
- **Deliverables:**
  1. `internal/converter/purego.go` implementing `domain.PDFConverter` (`Name() == "purego"`):
     - Validate `%PDF-` magic bytes (`domain.ErrPDFInvalid`), detect encrypted PDFs (`domain.ErrPDFEncrypted`), enforce max pages & `ctx` timeout.
     - Extract page text with row/column awareness using `github.com/ledongthuc/pdf`.
     - Format medical report headings, page markers (`<!-- page N -->`), and aligned lab tables into Markdown (`| Test | Result | Unit | Reference Range | Flag |`) without altering numeric values, `<`/`>` comparators, units, or flags.
     - Compute deterministic `QualitySignals` (`total_chars`, `avg_chars_per_page`, `empty_pages`, `table_count`, `garbled_char_ratio`, `likely_scanned`).
     - Support a `Registry` mapping converter names (`"purego"`, optional fallback OCR name) so future adapters plug in cleanly.
  2. `internal/skill/`:
     - `Registry` (`Register`, `Get`, `List`).
     - `PDFToMarkdownSkill` implementing `domain.Skill` (`Name() == "pdf-to-markdown"`), marshaling typed JSON input/output matching `docs/features/01-pdf-to-markdown-skill.md`.
  3. `skills/pdf-to-markdown/SKILL.md` documenting capability, schema, OCR flags, and constraints.
  4. Unit tests using programmatically built valid/invalid/encrypted PDF fixtures, verifying quality signals, table formatting, magic-byte rejection, and skill JSON round-trip.
- **Verification Commands:** `go vet ./internal/converter/... ./internal/skill/... && go test -race ./internal/converter/... ./internal/skill/...`
- **Done Criteria:** All tests pass with `-race`; no edits outside owned paths or `go.mod`.

#### 1B. `step1-agent`
- **Source Docs to Read:**
  - `docs/features/02-orchestration-agent.md`
  - `internal/domain/`, `internal/config/`
- **Owned Paths (Do Not Edit Outside):**
  - `internal/llm/...`
  - `internal/agent/orchestrator/...`
- **Deliverables:**
  1. `internal/llm/` implementing `domain.LLMProvider`:
     - Factory respecting `privacy.strict_local` and `privacy.allow_cloud_step1` (hard-errors on cloud providers when disallowed).
     - Local adapters: Ollama (`/api/chat`, `IsLocal() == true`) and OpenAI-compatible local endpoint.
     - Cloud adapters: Gemini, OpenAI, Anthropic Claude (`IsLocal() == false`, API keys read from env vars `GEMINI_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`).
  2. `internal/agent/orchestrator/`:
     - Invokes `pdf-to-markdown` exclusively via `domain.Skill` (never importing `internal/converter`).
     - Deterministic check on `QualitySignals` + bounded retry loop (`step1.max_retries`) retrying with `ocr_mode: "force"` or `converter_hint: "fallback_ocr"` when `likely_scanned` or garbled ratio exceeds threshold.
     - LLM-assisted verification using the structured rubric (completeness, table/lab integrity, OCR cleanliness) with a strict **zero-fabrication** system prompt.
     - Parses structured JSON verification result; retries once on malformed JSON before returning `needs_review`.
     - Handles Step 1 LLM timeout cleanly by returning `needs_review` with warning `LLM_CHECK_SKIPPED`.
     - Emits `domain.VerificationReport` with checker metadata (`provider`, `model`, `is_local`).
  3. Unit tests using `httptest` mock LLM servers and a mock `domain.Skill` covering: `strict_local` blocking cloud, OCR retry loop, malformed JSON recovery, timeout fallback to `needs_review`, and zero-fabrication preservation.
- **Verification Commands:** `go vet ./internal/llm/... ./internal/agent/orchestrator/... && go test -race ./internal/llm/... ./internal/agent/orchestrator/...`
- **Done Criteria:** All tests pass with `-race`; no edits outside owned paths or `go.mod`.

#### 1C. `step2-medgemma`
- **Source Docs to Read:**
  - `docs/features/03-medgemma2-explanation-agent.md`
  - `internal/domain/`, `internal/config/`
- **Owned Paths (Do Not Edit Outside):**
  - `internal/ollama/...`
  - `internal/agent/medgemma/...`
- **Deliverables:**
  1. `internal/ollama/`:
     - Dedicated local Ollama HTTP client supporting `GET /api/tags` (`ListModels`) and `POST /api/chat` (`ChatStream` with NDJSON streaming, token callback, token counts, and `context.Context` cancellation).
     - Maps connection failures to `domain.ErrOllamaUnavailable` and missing models to `domain.ErrModelNotInstalled`.
  2. `internal/agent/medgemma/`:
     - **CRITICAL:** Zero imports of `internal/llm`. Accepts only `*ollama.Client`.
     - `LocalPolicyGuard` validating:
       - Endpoint host is in `step2.ollama.allowed_hosts` (rejects public/non-allowlisted hosts with `domain.ErrPolicyViolation`).
       - Target model matches `step2.ollama.medModel` and appears in `step2.ollama.allowed_models` (`domain.ErrPolicyViolation`).
     - Implements `domain.MedicalExplanationAgent`:
       - `CheckReadiness(ctx)` checking Ollama reachability + `medModel` presence in `/api/tags`.
       - `Explain(ctx, req, onToken)` rejecting empty Markdown, applying the 6-section structured medical prompt (Executive Summary, Detailed Findings, Abnormal/Flagged Results, Terminology Glossary, Questions for Healthcare Provider, Mandatory Clinical Disclaimer), respecting `audience` (`patient_friendly` / `clinician_concise`) and `language`, appending a guaranteed non-diagnostic disclaimer if omitted, and forwarding streamed tokens in order.
       - Includes extraction uncertainty guidance if `req.VerificationWarnings` is non-empty.
  3. Unit tests against `httptest` mock Ollama covering: host/model policy violations, missing `medModel`, unreachable Ollama (fail-closed, zero fallback), streaming token ordering, context cancellation, and forced disclaimer presence.
- **Verification Commands:** `go vet ./internal/ollama/... ./internal/agent/medgemma/... && go test -race ./internal/ollama/... ./internal/agent/medgemma/...`
- **Done Criteria:** All tests pass with `-race`; `grep -rn "internal/llm" internal/agent/medgemma/` returns empty.

#### 1D. `job-store`
- **Source Docs to Read:**
  - `docs/features/06-config-security-observability.md`
  - `docs/architecture.md`
  - `internal/domain/`
- **Owned Paths (Do Not Edit Outside):**
  - `internal/store/...`
- **Deliverables:**
  1. `internal/store/ephemeral.go` implementing `domain.JobStore`:
     - Thread-safe in-memory metadata map (`sync.RWMutex`) returning defensive copies so callers cannot mutate shared state.
     - Local artifact storage under a configurable base dir (`os.MkdirAll` with `0700`, files written with `0600`).
     - Strict `jobID` / path sanitization preventing path traversal.
     - `DeleteArtifact(ctx, jobID, kind)` supporting immediate PDF deletion (`domain.ArtifactPDF`).
     - `Delete(ctx, jobID)` removing metadata + artifact directory immediately.
     - `DeleteExpired(ctx)` skipping actively running jobs (`PENDING`, `CONVERTING`, `VERIFYING`, `ANALYZING`).
     - Startup orphan cleanup helper (`CleanupOrphans(maxAge)`) + background TTL reaper (`StartReaper(ctx, interval)`).
  2. Unit tests with `-race` verifying concurrent read/write safety, restrictive permissions, active-job skip during TTL expiry, immediate PDF deletion, orphan cleanup, and path-traversal rejection.
- **Verification Commands:** `go vet ./internal/store/... && go test -race ./internal/store/...`
- **Done Criteria:** All tests pass with `-race`; zero edits outside owned paths.

---

### Wave 2 — Parallel Workers (Launch All 3 After Gate 1)

#### 2A. `pipeline-core`
- **Source Docs to Read:**
  - `docs/architecture.md`
  - `docs/requirements.md`
  - `internal/domain/`, `internal/agent/orchestrator/`, `internal/agent/medgemma/`, `internal/store/`
- **Owned Paths (Do Not Edit Outside):**
  - `internal/service/...`
- **Deliverables:**
  1. Implement `domain.PipelineService`:
     - State machine transitions: `PENDING → CONVERTING → VERIFYING → NEEDS_REVIEW | READY_FOR_ANALYSIS → ANALYZING → COMPLETED | FAILED | CANCELLED`.
     - Step 1-only (`Convert`), Step 2-only (`Explain` — accepts raw Markdown or `job_id` + optional edited Markdown override), and full 2-step (`Analyze` — sync or async).
     - `pause_after_step1` and `needs_review` review gating.
     - Immediate PDF artifact deletion after Step 1 finishes when `privacy.delete_pdf_after_step1: true` (always deleting temp PDF even on Step 1 error if configured/owned by job).
     - Bounded Step 2 concurrency semaphore (`step2.ollama.max_concurrency`, default `1`) honoring `ctx` cancellation while waiting.
     - Per-job SSE event broker (`SubscribeEvents`) broadcasting `status`, `step1_complete`, `token`, `done`, and `error` events with clean unsubscribe and no goroutine leaks.
     - `CancelJob`, `DeleteJob`, `GetJob`, `GetArtifact`, `CheckReadiness`, and `GetModels`.
     - Zero-PHI structured logging using `internal/logging`.
  2. Unit tests with mock Step 1 agent, mock Step 2 agent, and real ephemeral `JobStore` covering sync/async runs, `delete_pdf_after_step1`, `NEEDS_REVIEW` pause/resume, cancellation, concurrency cap, and SSE event delivery.
- **Verification Commands:** `go vet ./internal/service/... && go test -race ./internal/service/...`
- **Done Criteria:** All tests pass with `-race`.

#### 2B. `http-api`
- **Source Docs to Read:**
  - `docs/features/04-standard-http-api.md`
  - `docs/features/06-config-security-observability.md`
  - `internal/domain/`
- **Owned Paths (Do Not Edit Outside):**
  - `internal/api/...`
  - `api/openapi.yaml`
- **Deliverables:**
  1. HTTP router using Go standard `net/http` (`ServeMux` patterns) exposing every endpoint in `docs/features/04-standard-http-api.md`:
     - `POST /api/v1/reports/convert`
     - `POST /api/v1/reports/explain`
     - `POST /api/v1/reports/analyze`
     - `GET /api/v1/jobs/{id}`
     - `GET /api/v1/jobs/{id}/events` (SSE)
     - `GET /api/v1/jobs/{id}/artifacts/markdown`
     - `GET /api/v1/jobs/{id}/artifacts/explanation`
     - `POST /api/v1/jobs/{id}/cancel`
     - `DELETE /api/v1/jobs/{id}`
     - `GET /api/v1/health` (liveness/readiness; returns `503` when Step 2 unavailable)
     - `GET /api/v1/models`
     - `GET /api/v1/openapi.yaml` (embedded via `//go:embed` or served cleanly)
  2. Middleware stack:
     - `X-Request-ID` injection & `slog` correlation (zero-PHI access logs).
     - CORS middleware matching `server.cors_allowed_origins`.
     - Constant-time Bearer / `X-API-Key` auth middleware (`crypto/subtle.ConstantTimeCompare`), active when `server.auth.enabled: true`, **exempting `GET /api/v1/health`**.
     - `http.MaxBytesReader` enforcing `server.max_upload_mb`.
     - Panic recovery returning clean 500 RFC 7807 JSON envelope.
  3. Consistent RFC 7807 JSON error envelopes mapping typed `domain.Err*` errors to exact HTTP status codes (`400`, `401`, `404`, `413`, `422`, `503`).
  4. Content negotiation on artifact endpoints (`text/markdown` default, JSON wrapper if `Accept: application/json`).
  5. Complete OpenAPI 3.1 contract in `api/openapi.yaml`.
  6. `httptest` test suite against a mock `domain.PipelineService` covering all routes, SSE streaming, auth `401`/`200`/`/health` exemption, upload size limit `413`, content negotiation, and CORS headers.
- **Verification Commands:** `go vet ./internal/api/... && go test -race ./internal/api/...`
- **Done Criteria:** All tests pass with `-race` and `api/openapi.yaml` is valid YAML matching every route.

#### 2C. `mcp-server`
- **Source Docs to Read:**
  - `docs/features/05-mcp-server.md`
  - `internal/domain/`
- **Owned Paths (Do Not Edit Outside):**
  - `internal/mcp/...`
- **Deliverables:**
  1. MCP server built with `github.com/modelcontextprotocol/go-sdk` supporting both `stdio` and `Streamable HTTP` transports.
  2. 5 registered MCP tools with clear JSON Schemas and privacy notices:
     - `convert_medical_pdf`
     - `explain_medical_markdown`
     - `analyze_medical_report` (supports `async: true`)
     - `get_analysis_job`
     - `check_system_readiness`
  3. 3 MCP resources:
     - `report://{job_id}/markdown` (`text/markdown`)
     - `report://{job_id}/explanation` (`text/markdown`)
     - `report://{job_id}/verification` (`application/json`)
  4. 1 MCP prompt:
     - `review_medical_report` guiding external agents (GPT, Claude, Gemini) through readiness → convert → inspect → local MedGemma 2 explain.
  5. Input security:
     - `file_path` canonicalized with `filepath.Abs` + `filepath.EvalSymlinks` and strictly confined to `mcp.allowed_file_dirs` (empty slice disables `file_path` ingestion for remote HTTP deployments).
     - `pdf_base64` decoded with max size cap matching `max_upload_mb`.
     - Rejects when neither or both inputs are provided.
  6. Zero writes to `os.Stdout` outside MCP protocol frames; errors returned as `isError: true` tool results.
  7. Unit tests covering all 5 tools, resource reads/not-found, prompt rendering, symlink/traversal rejection, `pdf_base64` validation, and invalid-input errors against a mock `domain.PipelineService`.
- **Verification Commands:** `go vet ./internal/mcp/... && go test -race ./internal/mcp/...`
- **Done Criteria:** All tests pass with `-race`.

---

### Wave 3 — Integration & Independent Audit

#### 3A. `integrator`
- **Source Docs to Read:**
  - `docs/architecture.md`
  - `docs/features/04-standard-http-api.md`
  - `docs/features/05-mcp-server.md`
  - `docs/features/06-config-security-observability.md`
- **Owned Paths (Do Not Edit Outside):**
  - `cmd/server/...`
  - `cmd/mcp/...`
  - `tests/integration/...`
  - `Makefile`
  - `README.md`
- **Deliverables:**
  1. `cmd/server/main.go`: separate HTTP/REST API binary supporting `--config`, startup config validation, orphan cleanup + TTL reaper, graceful `SIGINT`/`SIGTERM` shutdown, proper HTTP timeouts (no short `WriteTimeout` blocking SSE streaming).
  2. `cmd/mcp/main.go`: separate MCP server binary supporting `--config` and `--transport` (`stdio` | `http`), writing all logs exclusively to `stderr`, graceful shutdown on `SIGINT`/`SIGTERM`/`stdin` EOF.
  3. Update `Makefile` targets (`build`, `build-server`, `build-mcp`, `test`, `vet`).
  4. End-to-end integration tests (`tests/integration/`) with an in-process mock Ollama server covering:
     - Full 2-step sync & async/SSE pipeline via HTTP API.
     - `privacy.delete_pdf_after_step1: true` removes stored PDF after Step 1.
     - `server.auth.enabled: true` returns `401` without token, `200` with token, and `GET /api/v1/health` works unauthenticated.
     - Step 2 fail-closed (`503`) when mock Ollama is down or `medModel` is missing.
     - MCP `stdio` JSON-RPC round-trip (`check_system_readiness`, `convert_medical_pdf`, `explain_medical_markdown`).
     - Zero-PHI log check verifying raw sentinel report strings never appear in captured `stderr` logs.
  5. Root `README.md` with quickstart, config example (`medModel`, `strict_local`, `auth.enabled`), build/run commands for both binaries, and Claude/Gemini/GPT MCP client config snippets.
- **Verification Commands:** `go build ./cmd/server ./cmd/mcp && go vet ./... && go test -race -count=1 ./...`
- **Done Criteria:** Both binaries compile cleanly and every unit + integration test passes with `-race`.

#### 3B. `verifier` (Read-Only Audit — Strong / Planning Model)
- **Workspace:** `inherit` (read-only; reports findings back to coordinator without editing code).
- **Checks to Run & Audit:**
  1. Build & test gate: `go build ./cmd/server ./cmd/mcp && go vet ./... && go test -race -count=1 ./...`
  2. Step 2 compile-time isolation: `grep -rn "internal/llm" internal/agent/medgemma/` must return **0 matches**.
  3. Step 2 runtime policy: Confirm `LocalPolicyGuard` enforces both `allowed_hosts` and `step2.ollama.medModel` (`allowed_models`) with zero cloud fallback.
  4. Privacy defaults: Confirm `strict_local: true`, `delete_pdf_after_step1: true`, `server.auth.enabled: false` (exempting `/api/v1/health`), and constant-time token comparison.
  5. Security checks: Confirm `%PDF-` magic byte validation, `http.MaxBytesReader`, `EvalSymlinks` sandbox on MCP `file_path`, restrictive `0700`/`0600` artifact permissions, and zero-PHI logging on `stderr` only.
  6. Spec parity: Confirm `api/openapi.yaml` matches registered routes in `internal/api`, and MCP tool/resource/prompt names match `docs/features/05-mcp-server.md`.
- **Done Criteria:** Clear PASS/FAIL checklist report posted to the swarm board. Any FAIL item is routed back to the owning worker for a targeted fix and re-verified before declaring complete.

---

## 5. Coordinator Merge & Gate Protocol

Between every wave, the coordinator performs these checks before starting the next wave:

1. **Ownership check:** Verify each worker's diff touches **only** its assigned paths (`git diff --name-only main...<worker-branch>`).
2. **Merge sequentially** into `main` from each completed worker's branch/workspace.
3. **Run gate verification:**
   ```bash
   go vet ./... && go test -race -count=1 ./...
   ```
4. **On failure:** Send the failing output to the responsible worker to fix inside its branch — do not patch across ownership boundaries blindly.
5. **Cleanup:** Kill completed workers only **after** their branch is merged cleanly into `main`.

---

## 6. Ready-to-Use `/swarm` Launch Prompt

Invoke `/swarm` and paste the following prompt to execute this plan:

```text
Execute the swarm implementation plan in docs/swarm-implementation-plan.md to build my_gp_eqv in Go.

Follow these rules strictly:
1. Run Pre-Flight first (git init, .gitignore, commit docs/, confirm go version).
2. Execute wave by wave with zero-overlap file ownership exactly as specified in the Swarm Roster matrix:
   - Wave 0: foundation (owns go.mod/go.sum, internal/domain, internal/config, internal/logging)
   - Wave 1 (parallel): pdf-skill, step1-agent, step2-medgemma, job-store
   - Wave 2 (parallel): pipeline-core, http-api, mcp-server
   - Wave 3: integrator -> verifier (read-only audit on the planning model)
3. Enforce every non-negotiable invariant (compile-time Step 2 isolation from internal/llm, exact key step2.ollama.medModel, privacy.strict_local: true, privacy.delete_pdf_after_step1: true, separate cmd/server and cmd/mcp binaries, Bearer/X-API-Key auth middleware with /api/v1/health exempt, zero-PHI stderr logging).
4. Between each wave, merge worker branches, verify ownership diffs, and run `go vet ./... && go test -race -count=1 ./...` before launching the next wave.
5. Finish only after verifier reports PASS on `go build ./cmd/server ./cmd/mcp`, `go vet ./...`, `go test -race -count=1 ./...`, and the full security & architecture checklist.
```
