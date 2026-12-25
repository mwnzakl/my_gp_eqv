# Feature 3: Step 2 Local MedGemma 2 Explanation Agent

## 1. Overview & Goal

Implement the dedicated Step 2 medical interpretation agent responsible for reading the verified Markdown report from Step 1 and generating a clear, accurate, professional explanation. **This agent runs strictly and exclusively on a local Ollama server serving a MedGemma 2 model.**

## 2. User Stories

- **As a privacy-conscious user**, I want absolute certainty that medical report interpretation happens locally on MedGemma 2 via Ollama and never leaves my machine to a cloud LLM.
- **As a patient**, I want a structured, plain-language explanation of my report — highlighting abnormal values, defining medical jargon, and suggesting smart questions for my doctor.
- **As a developer / GUI consumer**, I want token streaming during Step 2 so users see immediate progress during local model inference.

## 3. Functional Scope & Capabilities

### 3.1 Strict Local Ollama & MedGemma 2 Enforcement (Fail-Closed)

This is a **non-negotiable system invariant**, enforced both at compile time and runtime:

- **Compile-Time Isolation:** `internal/agent/medgemma` accepts `*ollama.Client` directly — never the pluggable `domain.LLMProvider` used by Step 1.
- **Host Allowlist Guard (`LocalPolicyGuard`):** Default allowed hosts are loopback addresses (`127.0.0.1`, `localhost`, `::1`). Non-loopback private LAN Ollama hosts require explicit operator opt-in via `step2.ollama.allowed_hosts`. Public/cloud endpoints are rejected.
- **Model Allowlist Guard:** Every inference call validates that the target model tag matches `step2.ollama.medModel` (`medModel`) and appears in `step2.ollama.allowed_models` (enforcing a MedGemma 2 model family policy, e.g., prefix/exact match configured by operator).
- **Zero Cloud Fallback:** If Ollama is down, times out, runs out of memory, or does not have the configured MedGemma 2 model pulled, Step 2 returns a typed error (`ErrOllamaUnavailable`, `ErrModelNotInstalled`, `ErrPolicyViolation`) — never rerouting to another model or cloud API.

### 3.2 Pre-Flight Readiness Check

- Calls Ollama `GET /api/tags` to verify reachability and confirm the configured MedGemma 2 model tag exists locally.
- Exposed via `CheckReadiness(ctx)` for startup diagnostics, `GET /api/v1/health`, `GET /api/v1/models`, and MCP `check_system_readiness`.

### 3.3 Structured Professional Explanation Output

Step 2 uses a carefully engineered medical-communication system prompt to produce:

1. **Executive Summary** — Concise overview of what kind of report this is and the key takeaways.
2. **Detailed Findings & Lab Interpretation** — Section-by-section walkthrough referencing exact values, units, and reference ranges from the Markdown.
3. **Abnormal / Flagged Results** — Dedicated summary calling out out-of-range or flagged items (`H`, `L`, `*`) and general clinical context.
4. **Medical Terminology Glossary** — Plain-language definitions of technical terms found in the report.
5. **Questions for Your Healthcare Provider** — Practical, report-specific follow-up questions.
6. **Mandatory Clinical Disclaimer** — Clear statement that the explanation is educational and not a medical diagnosis or substitute for professional medical advice.

*(Always appended or enforced even if the model omits it.)*

### 3.4 Streaming, Cancellation, & Long-Report Handling

- **Streaming:** Calls Ollama `POST /api/chat` with `stream: true`, forwarding incremental tokens via callback to HTTP SSE or buffered MCP responses.
- **Cancellation:** Honors Go `context.Context` so cancelled client requests stop Ollama generation cleanly.
- **Long-Report Chunking (Phase 3):** When a report exceeds a configurable token/character threshold, split along Markdown headings or page markers (`<!-- page N -->`), extract per-section observations with exact numeric values, and run a final synthesis pass.

### 3.5 Tone & Language Options

Optional request parameters:

- `audience`: `"patient_friendly"` (default) | `"clinician_concise"`
- `language`: BCP-47 / language name (default `"en"`, e.g., `"zh-CN"`, `"en-NZ"`)
- `output_format`: `"markdown"` (default) | `"markdown_and_json"`

## 4. Interfaces / Data Contracts

### Input (`ExplainRequest`)

```json
{
  "markdown": "# Laboratory Report\n...",
  "audience": "patient_friendly",
  "language": "en",
  "output_format": "markdown",
  "verification_warnings": []
}
```

### Output (`ExplanationResult`)

```json
{
  "explanation_markdown": "## Executive Summary\n...\n\n## Disclaimer\n...",
  "structured": null,
  "model": {
    "runtime": "ollama",
    "endpoint": "http://127.0.0.1:11434",
    "model_tag": "medgemma2:latest",
    "is_local": true
  },
  "metrics": {
    "duration_ms": 18420,
    "prompt_tokens": 1240,
    "completion_tokens": 680,
    "chunked": false
  },
  "disclaimer_present": true,
  "warnings": []
}
```

## 5. Edge Cases & Guardrails

- **Ollama Not Running:** Return clear actionable error referencing the configured local endpoint and suggesting starting Ollama.
- **MedGemma 2 Not Pulled:** Return error naming the missing tag and referencing `ollama pull <model>`.
- **Empty or Unverified Markdown Input:** Reject empty/whitespace-only Markdown immediately before hitting Ollama. If `verification_warnings` contains severe issues, instruct MedGemma 2 to explicitly note possible extraction uncertainty near affected sections.
- **Hallucinated Values / Safety:** System prompt explicitly forbids diagnosing definitively, prescribing medications/dosages, or fabricating lab values not present in the Markdown.
- **Resource Saturation:** Controlled by `PipelineService`'s Step 2 semaphore (default concurrency `1`) so concurrent requests queue gracefully instead of causing OOM crashes.

## 6. Acceptance Criteria

- [ ] `internal/agent/medgemma` has zero compile-time dependency on `internal/llm` cloud providers.
- [ ] `LocalPolicyGuard` rejects non-allowlisted hosts and non-MedGemma 2 model tags with `ErrPolicyViolation`.
- [ ] `CheckReadiness` accurately reports Ollama reachability and whether the configured MedGemma 2 tag is installed (tested against `httptest` mock Ollama).
- [ ] Streaming generation forwards tokens in order and aborts promptly when `ctx` is cancelled.
- [ ] Every returned explanation is guaranteed to include the non-diagnostic medical disclaimer.
- [ ] When Ollama fails or returns HTTP 500, Step 2 fails closed with zero fallback calls.
