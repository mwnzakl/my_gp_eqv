# Feature 4: Standard HTTP/REST API (GUI & Integration Layer)

## 1. Overview & Goal

Expose a clean, versioned **HTTP/REST API (`/api/v1/...`)** with an OpenAPI 3.1 contract so a future web, desktop, or mobile GUI — as well as external backend services — can integrate with `my_gp_eqv` cleanly.

## 2. User Stories

- **As a GUI developer**, I want a well-documented OpenAPI 3.1 REST API supporting file upload, status polling, and live SSE token streaming.
- **As a user**, I want to run Step 1 first, review/edit the converted Markdown in the UI, and then submit the edited Markdown to Step 2.
- **As an automated client**, I want a single endpoint to run the full 2-step pipeline synchronously or asynchronously.

## 3. Functional Scope & Capabilities

### 3.1 Endpoints Summary

| Method | Path | Purpose | Sync / Async |
| --- | --- | --- | --- |
| `POST` | `/api/v1/reports/convert` | Step 1 only: upload PDF (`multipart/form-data`), convert via skill, and run quality check | Sync (`?async=true` optional) |
| `POST` | `/api/v1/reports/explain` | Step 2 only: submit verified/edited Markdown (`application/json`), run local MedGemma 2 | Sync or Async / SSE |
| `POST` | `/api/v1/reports/analyze` | Full 2-step pipeline: upload PDF → Step 1 → Step 2 | Sync or Async (`?async=true`) |
| `GET` | `/api/v1/jobs/{id}` | Retrieve job state, Step 1 verification report, timestamps, and error details | Sync |
| `GET` | `/api/v1/jobs/{id}/events` | Stream job state transitions and Step 2 MedGemma 2 tokens via SSE | Streaming (`text/event-stream`) |
| `GET` | `/api/v1/jobs/{id}/artifacts/markdown` | Fetch converted `.md` (`text/markdown` or JSON wrapper) | Sync |
| `GET` | `/api/v1/jobs/{id}/artifacts/explanation` | Fetch Step 2 explanation (`text/markdown` or JSON wrapper) | Sync |
| `POST` | `/api/v1/jobs/{id}/cancel` | Cancel an in-progress job | Sync |
| `DELETE` | `/api/v1/jobs/{id}` | Delete job metadata and all stored artifacts immediately | Sync |
| `GET` | `/api/v1/health` | Liveness and dependency readiness (API, Step 1 provider, local Ollama + MedGemma 2) | Sync |
| `GET` | `/api/v1/models` | Report active Step 1 LLM config (`is_local`) and locked Step 2 MedGemma 2 status | Sync |
| `GET` | `/api/v1/openapi.yaml` | Serve the OpenAPI 3.1 specification | Sync |

### 3.2 Request / Response Semantics

- **Multipart Upload (`convert` & `analyze`):**
  - Field `file`: PDF report (validated magic bytes & max size, e.g., 25 MB default).
  - Optional form fields: `ocr_mode`, `pause_after_step1`, `audience`, `language`, `output_format`.
- **JSON Body (`explain`):**
  - Accepts either raw `markdown` string or a `job_id` referencing a previously completed Step 1 job (allowing optional edited `markdown` override).
- **Async Response (`202 Accepted`):**
  - Returns `{ "job_id": "...", "status": "PENDING", "events_url": "/api/v1/jobs/.../events" }`.

### 3.3 SSE Event Protocol (`/api/v1/jobs/{id}/events`)

Event types:

- `status`: `{ "job_id": "...", "state": "CONVERTING" | "VERIFYING" | "ANALYZING" | "COMPLETED" | "FAILED", "message": "..." }`
- `step1_complete`: `{ "verification": { ... }, "markdown_artifact_url": "..." }`
- `token`: `{ "delta": "..." }` (incremental MedGemma 2 text chunks)
- `done`: `{ "job_id": "...", "state": "COMPLETED", "metrics": { ... } }`
- `error`: `{ "code": "...", "detail": "..." }`

### 3.4 Standard Error Envelope (RFC 7807 Style)

```json
{
  "type": "urn:my-gp-eqv:error:medgemma-unavailable",
  "title": "Local MedGemma 2 model unavailable",
  "status": 503,
  "detail": "Ollama at http://127.0.0.1:11434 is unreachable. Step 2 does not fall back to cloud models.",
  "request_id": "req_01J..."
}
```

### 3.5 GUI-Readiness Middleware

- Configurable CORS origins, methods, and allowed headers (restrictive by default; easy dev preset for `http://localhost:*`).
- Request ID injection (`X-Request-ID` header + `slog` correlation).
- **API Key / Bearer Token Authentication Middleware (Phase 1):** Built in from Phase 1 so frontend integration and online deployments can turn auth on without code changes. Accepts `Authorization: Bearer <token>` or `X-API-Key` (secret loaded from `MY_GP_EQV_API_TOKEN`), uses constant-time comparison, exempts `GET /api/v1/health` for liveness probes, and defaults to `server.auth.enabled: false` only for local `127.0.0.1` dev.
- Request body size limits (`http.MaxBytesReader`).
- Panic recovery returning clean 500 JSON envelopes without leaking stack traces.

## 4. Edge Cases & Guardrails

- **Client Disconnects During SSE:** Cancel downstream streaming listener cleanly without leaking goroutines; optionally allow background job completion or cancel per client preference.
- **Idempotency / Unknown Job ID:** Return `404 Not Found` with standard error envelope for expired or unknown job IDs.
- **Step 1 `needs_review` Gate:** If `pause_after_step1=true` or verification returns `needs_review` under strict mode, transition job to `NEEDS_REVIEW` and await explicit `POST /api/v1/reports/explain` call.
- **HTTP Timeouts:** Configure read/header timeouts safely and disable rigid short `WriteTimeout` for SSE / long local MedGemma 2 streaming endpoints (rely on `context.Context` per-step timeouts).
- **Content Negotiation:** Artifact endpoints return `text/markdown; charset=utf-8` by default, or JSON if `Accept: application/json` is requested.

## 5. Acceptance Criteria

- [ ] All endpoints match `api/openapi.yaml` (OpenAPI 3.1 validated with no schema errors).
- [ ] `POST /api/v1/reports/convert`, `POST /api/v1/reports/explain`, and `POST /api/v1/reports/analyze` work end-to-end against `PipelineService`.
- [ ] Async jobs emit accurate SSE state transitions and incremental Step 2 tokens.
- [ ] Error responses consistently use the RFC 7807 JSON envelope with correct HTTP status codes (`400`, `401`, `404`, `413`, `422`, `503`).
- [ ] `GET /api/v1/health` reflects real Ollama + MedGemma 2 readiness (returning `degraded` / `503` for readiness when Step 2 model is unavailable).
- [ ] When `server.auth.enabled: true`, requests without a valid Bearer / API key token receive `401 Unauthorized` (with `GET /api/v1/health` exempt for probes).
- [ ] No raw medical report content is written to HTTP access logs or error logs.
