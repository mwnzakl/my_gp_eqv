# Requirements Specification

## 1. Executive Summary & System Goals

`my_gp_eqv` is a Go-based medical report analysis service designed to turn raw PDF medical reports into accurate plaintext Markdown and then generate professional, easy-to-understand medical explanations using a local **MedGemma 2** model running on **Ollama**.

### Goals

- **Accurate PDF Extraction:** Build a native Go PDF-to-Markdown conversion function (`purego`) and wrap it as a reusable **Skill** behind a pluggable `PDFConverter` interface so extraction can be swapped or upgraded (e.g., with an OCR fallback) without rewriting agent logic.
- **Flexible Step 1 Verification:** Orchestrate conversion and quality checking with an agent that supports **either local or cloud LLMs**.
- **Strict Local Medical Interpretation:** Ensure Step 2 interpretation runs **exclusively** on local Ollama using **MedGemma 2** — never sending the interpretation step to cloud providers.
- **Universal Integration:** Expose both a **Standard HTTP/REST API** (for future GUIs and apps) and an **MCP Server** (for external AI agents such as GPT, Claude, and Gemini).
- **Composable Execution:** Allow callers to execute Step 1 and Step 2 independently (for inspection or manual Markdown edits between steps) or together as a single pipeline.

### Out of Scope (Initial Versions)

- Building the graphical user interface (GUI) itself (only API readiness is in scope).
- Medical diagnosis, treatment prescribing, or EHR/HL7 FHIR live system integration.
- Cloud-hosted fallback for Step 2 medical explanation.

---

## 2. Actors & Consumers

| Actor | Interface | Primary Needs |
| --- | --- | --- |
| **End User (via future GUI)** | HTTP/REST API | Upload PDF reports, monitor step progress, review/edit converted Markdown, read and stream MedGemma 2 explanations. |
| **External AI Agent (GPT, Claude, Gemini, IDE)** | MCP Server (`stdio` / `Streamable HTTP`) | Invoke conversion, explanation, or full analysis tools programmatically; inspect job status and report artifacts; check system readiness. |
| **System Operator / Developer** | Config (YAML + Env), CLI, Health API | Configure Step 1 LLM providers, lock down Step 2 Ollama/MedGemma 2 settings, enforce privacy modes, monitor logs and latency. |

---

## 3. Functional Requirements

### 3.1 PDF Ingestion & Conversion Skill (`FR-1xx`)

- **`FR-101` — PDF Ingestion:** Accept medical reports in PDF format via multipart HTTP upload, raw bytes, or validated local file path (for MCP/CLI within allowed directories).
- **`FR-102` — Go-Native Converter & Pluggable Adapter:** Implement a native Go PDF-to-Markdown conversion function (`purego`) as the primary converter behind a clean Go `PDFConverter` interface so future OCR or alternative implementations can be plugged in via configuration.
- **`FR-103` — Skill Packaging:** Expose the conversion function as a standardized **Skill** (`pdf-to-markdown`) with a manifest, typed input schema (`source`, `ocr_mode`, `preserve_tables`), and typed output schema (`markdown`, `page_count`, `extraction_method`, `quality_signals`, `warnings`).
- **`FR-104` — Medical Structure Preservation:** Preserve headings, dates, patient/section boundaries, multi-page continuity, and lab result tables (test name, value, unit, reference range, abnormality flags such as `H`/`L`).
- **`FR-105` — Scanned PDF / OCR Detection:** Detect image-only or low-text-density PDFs and support an OCR conversion path (either built into the selected converter or via a fallback converter adapter).

### 3.2 Step 1 Orchestration Agent & Quality Check (`FR-2xx`)

- **`FR-201` — Agentic Skill Invocation:** Provide a Go Orchestration Agent that invokes the `pdf-to-markdown` skill and inspects its returned metadata and quality signals.
- **`FR-202` — Pluggable Local or Cloud LLM:** Support configuring Step 1's LLM backend as either:
  - **Local:** Ollama or any OpenAI-compatible local endpoint.
  - **Cloud:** Gemini, OpenAI, or Anthropic Claude.
- **`FR-203` — Conversion Quality Verification:** Evaluate converted Markdown against a structured verification rubric (page completeness, broken/flattened tables, missing units or reference ranges, garbled OCR artifacts, empty pages).
- **`FR-204` — Automated Retry / Fallback Strategy:** When deterministic signals or LLM checks indicate poor extraction (e.g., scanned page or corrupted layout), automatically retry with OCR mode or a configured secondary converter adapter up to a bounded retry limit.
- **`FR-205` — Zero Fabrication Rule:** The Orchestration Agent may flag issues and request re-extraction or light structural cleanup, but **must never alter, guess, or fabricate** lab values, units, ranges, or clinical text.
- **`FR-206` — Verification Report Output:** Emit a structured verification report alongside the Markdown (status: `passed` / `needs_review` / `failed`, quality score, detected issues, retries performed, extraction method used, provider/model metadata).

### 3.3 Step 2 Local MedGemma 2 Explanation Agent (`FR-3xx`)

- **`FR-301` — Strict Local Ollama Execution:** Run Step 2 exclusively against a configured **local Ollama** instance using a **MedGemma 2** model.
- **`FR-302` — Fail-Closed Model & Host Enforcement:** Reject non-local Ollama URLs (unless explicitly allowlisted by operator) and reject model tags that do not match the configured `medModel` (`step2.ollama.medModel`) and its allowlist. Never fall back to cloud APIs or general-purpose models.
- **`FR-303` — Pre-Flight Readiness Check:** Verify Ollama reachability and confirm the configured `medModel` tag is installed locally (via Ollama `/api/tags`) before running inference and on health checks.
- **`FR-304` — Structured Professional Explanation:** Generate a clear, well-organized explanation containing:
  1. Executive Summary
  2. Detailed Findings & Lab Interpretation
  3. Abnormal / Flagged Results Breakdown
  4. Plain-Language Medical Terminology Glossary
  5. Suggested Follow-Up Questions for a Healthcare Provider
  6. Mandatory Non-Diagnostic Medical Disclaimer
- **`FR-305` — Output Formats & Streaming:** Return human-readable Markdown by default, optionally support a structured JSON summary, and support token-by-token streaming for responsive UX.
- **`FR-306` — Long-Report Handling:** Handle reports that exceed the local model's practical context window via safe section/page-aware chunking with a final synthesis pass that preserves numeric fidelity.
- **`FR-307` — Configurable Tone & Language:** Allow optional parameters for audience style (e.g., `patient_friendly`, `clinician_concise`) and output language.

### 3.4 Pipeline Orchestration & Job Lifecycle (`FR-4xx`)

- **`FR-401` — Three Execution Modes:** Support:
  - Step 1 only (`convert`)
  - Step 2 only (`explain` — accepting user- or agent-verified Markdown)
  - Full 2-step pipeline (`analyze`)
- **`FR-402` — Sync & Async Execution:** Support synchronous execution for quick calls and asynchronous job execution with trackable states (`PENDING`, `CONVERTING`, `VERIFYING`, `NEEDS_REVIEW`, `READY_FOR_ANALYSIS`, `ANALYZING`, `COMPLETED`, `FAILED`, `CANCELLED`).
- **`FR-403` — Review Gate Option:** Allow callers to pause after Step 1 if verification returns `needs_review` (or when `pause_after_step1` is requested), enabling human or external-agent confirmation before Step 2.
- **`FR-404` — Artifact Management:** Temporarily store job metadata, converted `.md`, verification report, and Step 2 explanation with configurable TTL and deletion endpoints.

### 3.5 Standard HTTP/REST API (`FR-5xx`)

- **`FR-501` — Versioned REST Endpoints:** Expose `/api/v1/...` endpoints for conversion, explanation, full analysis, job status, artifact retrieval, health, and model readiness.
- **`FR-502` — Real-Time Progress & Streaming:** Provide Server-Sent Events (SSE) on `/api/v1/jobs/{id}/events` for pipeline state transitions and Step 2 token streaming.
- **`FR-503` — OpenAPI 3.1 Contract:** Maintain a machine-readable `api/openapi.yaml` specification for GUI client generation and integration testing.
- **`FR-504` — GUI Readiness:** Support configurable CORS origins, consistent structured JSON error responses (RFC 7807 style), and optional API key / bearer token authentication middleware.

### 3.6 MCP Server (`FR-6xx`)

- **`FR-601` — Dual Transport Support:** Expose the MCP server over `stdio` (for local desktop/CLI agents like Claude Desktop, Gemini CLI, and IDE agents) and `Streamable HTTP` (for remote/web orchestrators).
- **`FR-602` — MCP Tools:** Provide tools for `convert_medical_pdf`, `explain_medical_markdown`, `analyze_medical_report`, `get_analysis_job`, and `check_system_readiness`.
- **`FR-603` — MCP Resources:** Expose generated artifacts as readable resources (`report://{job_id}/markdown`, `report://{job_id}/explanation`).
- **`FR-604` — MCP Prompts:** Provide reusable prompt templates (e.g., `review_medical_report`) to standardize external agent workflows.
- **`FR-605` — External Client Compatibility:** Ensure tool schemas, descriptions, and error payloads work reliably across Claude, GPT, and Gemini MCP clients.

---

## 4. Non-Functional Requirements

### 4.1 Privacy & PHI Boundary

- **Cloud Step 1 Trade-off:** Allowing a cloud LLM in Step 1 introduces a potential PHI egress boundary. The system **must** make this explicit via configuration:
  - `privacy.strict_local: true` hard-disables all cloud providers in Step 1.
  - Cloud Step 1 providers require explicit opt-in (`privacy.allow_cloud_step1: true`) and log a startup warning.
  - Optional pre-flight PII/PHI redaction (masking names, IDs, addresses, phone numbers) should be designed as a pluggable hook before Step 1 cloud verification calls.
- **Zero-PHI Logging:** Structured logs must record job IDs, timings, status codes, byte sizes, and provider names — **never** raw PDF bytes, extracted Markdown, or medical explanations.
- **Retention & Cleanup:** Temporary uploads and stored artifacts must enforce a configurable TTL with automatic cleanup and explicit delete support.

### 4.2 Reliability & Guardrails

- **Fail-Closed Step 2:** Errors from local Ollama (unreachable, timeout, missing model) must fail cleanly with actionable diagnostics — never reroute to a cloud provider.
- **Timeouts & Cancellation:** Every external call (converter process, LLM API, Ollama inference) must honor Go `context.Context` cancellation and configurable per-step timeouts.
- **Input Validation:** Validate PDF magic bytes (`%PDF-`), enforce max upload sizes, and confine MCP local file path reads to configured allowed directories (preventing path traversal).

### 4.3 Performance & Resource Awareness

- **Async & Streaming UX:** Local MedGemma 2 inference can take tens of seconds to minutes depending on hardware; API and MCP must support async job polling and SSE streaming.
- **Bounded Concurrency:** Enforce a configurable concurrency limit (default `1` for Step 2 local GPU/RAM inference) with queueing to avoid overwhelming Ollama memory.

### 4.4 Medical Safety & Framing

- Every Step 2 explanation must include a clear non-diagnostic disclaimer advising review with a qualified healthcare professional.
- Prompts must instruct MedGemma 2 to ground statements in the provided report text, distinguish normal vs out-of-range findings clearly, and avoid fabricating missing clinical context.

### 4.5 Maintainability

- Idiomatic Go architecture with strict interface boundaries separating agents, skills, converters, LLM providers, storage, HTTP handlers, and MCP handlers.
- Both REST API and MCP Server share the same `PipelineService` so business logic and guardrails are never duplicated.

---

## 5. Confirmed Decisions

1. **PDF-to-Markdown Converter:** Build a native **Go** PDF-to-Markdown conversion function (`purego`) as the primary implementation behind `PDFConverter`, packaged as the `pdf-to-markdown` Skill. The interface stays pluggable so an OCR/CLI fallback adapter can be added later for scanned PDFs.
2. **Step 1 Privacy & LLM Default:** `privacy.strict_local` defaults to `true`, preferring a **local model (Ollama)** for Step 1 as well. Cloud LLM providers remain supported for Step 1 only via explicit opt-in (`privacy.allow_cloud_step1: true`).
3. **MedGemma 2 Config Key:** The Step 2 Ollama model tag is configured under key `medModel` (`step2.ollama.medModel`, env override `MY_GP_EQV_STEP2_OLLAMA_MEDMODEL`).
4. **Binary Packaging:** Build **separate Go binaries**: `cmd/server` (Standard HTTP/REST API) and `cmd/mcp` (MCP Server), both sharing the core logic in `internal/`.
5. **Storage & Persistence (Option A — Ephemeral TTL + Immediate PDF Deletion):** Keep job metadata in memory behind the `JobStore` interface, delete uploaded PDFs immediately after Step 1 completes (`privacy.delete_pdf_after_step1: true`), and store converted `.md`, verification reports, and Step 2 explanations in a restrictive local directory with TTL auto-cleanup (`artifact_ttl: "24h"`) and explicit `DELETE /api/v1/jobs/{id}`. (Swappable to SQLite / PostgreSQL + encrypted object storage later via `JobStore` without changing API contracts.)
6. **API Authentication (Phase 1 Ready for FE Integration & Online Deployment):** Include Bearer / API-key auth middleware (`server.auth.enabled`, secret from `MY_GP_EQV_API_TOKEN`, with `GET /api/v1/health` exempt for probes) starting in **Phase 1**. Defaults to `enabled: false` on `127.0.0.1` for local dev convenience, and can be switched on immediately when integrating the frontend or deploying online.
