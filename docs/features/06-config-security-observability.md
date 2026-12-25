# Feature 6: Configuration, Privacy/Security Guardrails, & Observability

## 1. Overview & Goal

Provide a unified, safe-by-default configuration system, explicit privacy and PHI guardrails around the Step 1/Step 2 boundary, input/filesystem security hardening, and zero-PHI observability so `my_gp_eqv` is reliable and trustworthy to operate locally or alongside a future GUI.

## 2. User Stories

- **As an operator**, I want a single clear YAML config file (with environment variable overrides for secrets) that visibly separates pluggable Step 1 LLM settings from locked-down Step 2 Ollama/MedGemma 2 settings.
- **As a privacy-focused user**, I want confidence that raw medical reports are never logged, temporary files expire automatically, and cloud access in Step 1 cannot happen accidentally.
- **As a developer debugging a slow run**, I want structured logs with correlation IDs, step timings, and Ollama diagnostics without exposing sensitive patient data.

## 3. Functional Scope & Capabilities

### 3.1 Unified Configuration Schema (YAML + Env Overrides)

Precedence order: **Defaults < YAML file (`--config`) < Environment variables (`MY_GP_EQV_*`)**. Secrets (API keys, bearer tokens) should be loaded from environment variables rather than committed to YAML.

```yaml
server:
  http_addr: "127.0.0.1:8080"
  cors_allowed_origins:
    - "http://localhost:3000"
  max_upload_mb: 25
  auth:
    enabled: false            # false for localhost dev; set true for FE integration / online deployment
    # token loaded from MY_GP_EQV_API_TOKEN

mcp:
  # Note: cmd/mcp is built as a separate binary from cmd/server
  transport: "stdio" # "stdio" | "http" | "both"
  http_path: "/mcp"
  allowed_file_dirs:
    - "/path/to/reports"

privacy:
  strict_local: true          # When true, Step 1 cloud providers are hard-blocked
  allow_cloud_step1: false    # Must be explicitly true to permit cloud Step 1 LLMs
  redact_pii_before_cloud: true
  delete_pdf_after_step1: true # Delete uploaded PDF immediately after Step 1 completes
  artifact_ttl: "24h"
  cleanup_interval: "15m"

step1:
  converter:
    primary: "purego"         # Go-native converter (default)
    fallback_ocr: ""          # Optional OCR fallback adapter (e.g., "tesseract")
    max_pages: 100
    timeout: "120s"
  max_retries: 1
  llm:
    provider: "ollama"        # Local default ("ollama" | "openai_compat" | "gemini" | "openai" | "anthropic")
    model: "qwen2.5:7b-instruct"
    base_url: "http://127.0.0.1:11434"
    timeout: "60s"
    # Cloud API keys from env: GEMINI_API_KEY, OPENAI_API_KEY, ANTHROPIC_API_KEY

step2:
  ollama:
    base_url: "http://127.0.0.1:11434"
    allowed_hosts:
      - "127.0.0.1"
      - "localhost"
      - "::1"
    medModel: "medgemma2:latest" # Env override: MY_GP_EQV_STEP2_OLLAMA_MEDMODEL
    allowed_models:
      - "medgemma2"
      - "medgemma2:latest"
    timeout: "300s"
    max_concurrency: 1
  default_audience: "patient_friendly"
  default_language: "en"

logging:
  level: "info"               # "debug" | "info" | "warn" | "error"
  format: "json"              # "json" | "text"
```

### 3.2 Security & Privacy Guardrails

- **Hard `strict_local` Gate:** If `privacy.strict_local: true` (or `privacy.allow_cloud_step1: false`), reject any configuration where `step1.llm.provider` is non-local (`gemini`, `openai`, `anthropic`, or non-local `openai_compat` host).
- **Step 2 Isolation Validation:** Always validate `step2.ollama.base_url` against `step2.ollama.allowed_hosts` and `step2.ollama.medModel` (`medModel`) against `step2.ollama.allowed_models` — regardless of `privacy.strict_local`.
- **Optional PII/PHI Redaction Hook (Phase 3):** Pluggable interface (`Redactor.Redact(text string) (redacted string, stats RedactionStats)`) invoked before any cloud Step 1 LLM call (masking patterns such as names, DOBs, phone numbers, emails, national/patient IDs, addresses).
- **PDF & Upload Hardening:**
  - Validate `%PDF-` magic bytes.
  - Enforce `server.max_upload_mb` via `http.MaxBytesReader`.
  - Sanitize/ignore user-supplied filenames; write to UUID-named files under a dedicated temp directory with restrictive permissions (`0700` dir, `0600` files).
- **MCP File Path Sandbox:** Canonicalize paths with `filepath.Abs` + `filepath.EvalSymlinks` and enforce prefix containment inside `mcp.allowed_file_dirs`.
- **Artifact TTL & Deletion:** Background reaper removes expired jobs/files every `privacy.cleanup_interval`; explicit `DELETE /api/v1/jobs/{id}` removes artifacts immediately.
- **No Secrets in Errors/Logs:** Never log API keys, bearer tokens, or raw report contents.

### 3.3 Observability

- **Structured Logging (`log/slog`):** JSON output to `stderr` (critical for MCP `stdio` compatibility).
- **Correlation IDs:** Attach `request_id` and `job_id` to every log line across HTTP/MCP, Step 1, and Step 2.
- **Operational Metrics (In-Memory / Future Prometheus/OTel hook):**
  - `jobs_total{step, status}`
  - `step1_duration_ms`, `step1_retries_total`, `step1_verification_status`
  - `step2_duration_ms`, `step2_prompt_tokens`, `step2_completion_tokens`, `step2_queue_depth`
  - `ollama_health_status`
- **Zero-PHI Log Policy:** Custom safe logging helpers record only counts, byte sizes, page counts, durations, error codes, and model/provider identifiers.

### 3.4 Online Deployment Readiness

When moving `my_gp_eqv` from `localhost` to an online environment (VPS, cloud GPU VM, or private container stack), apply these configuration switches without changing the core Go architecture:

- **Transport & Auth:** Terminate **HTTPS/TLS** at a reverse proxy (Caddy/Nginx/cloud LB), set `server.auth.enabled: true` with a strong `MY_GP_EQV_API_TOKEN`, and restrict `server.cors_allowed_origins` to the exact frontend origin.
- **Step 2 Private Ollama:** Self-host Ollama + MedGemma 2 on a **private internal network** (never expose port `11434` publicly) and add that internal hostname (e.g., `ollama`) to `step2.ollama.allowed_hosts`. Keep `max_concurrency` low (`1`–`2`).
- **MCP Server (`cmd/mcp`):** Use `transport: "http"` (`Streamable HTTP`) behind HTTPS + auth, and set `mcp.allowed_file_dirs: []` so remote callers cannot read server filesystem paths.
- **Storage Upgrade Path:** Keep ephemeral TTL (`delete_pdf_after_step1: true`) for single-node minimal-footprint deployments; for multi-user or multi-replica deployments, swap the `JobStore` implementation to PostgreSQL + encrypted object storage (with TTL lifecycle rules and per-user ownership checks).

## 4. Edge Cases & Guardrails

- **Invalid Startup Config:** Fail fast with clear, field-specific validation errors before binding any port or starting MCP `stdio`.
- **Partial Secret Exposure:** Do not dump the full config struct at debug level; mask/omit secret fields (`String()` redaction).
- **Temp Dir Leftovers After Crash:** Clean orphaned temp directories older than `artifact_ttl` on startup.
- **Concurrent Cleanup & Reads:** Use mutex/state checks in `JobStore` so the TTL reaper never deletes an artifact belonging to an actively running job.

## 5. Acceptance Criteria

- [ ] Config loader merges defaults, YAML file, and environment overrides deterministically.
- [ ] Startup validation rejects: cloud Step 1 when `strict_local: true`, non-allowlisted Step 2 Ollama host, non-allowlisted Step 2 model, and negative/zero timeouts.
- [ ] Logs always write to `stderr` in structured JSON/text format and contain zero raw PDF, Markdown, or explanation text.
- [ ] Temp directories use restrictive permissions and expired artifacts are purged automatically by the TTL reaper.
- [ ] Secret values (API keys/tokens) are never emitted in logs, `/api/v1/models`, or error responses.
- [ ] `configs/config.example.yaml` documents safe defaults clearly.
