# Feature 2: Step 1 Orchestration Agent & Conversion Quality Check

## 1. Overview & Goal

Implement the Step 1 **Orchestration Agent** in Go. It coordinates calling the `pdf-to-markdown` skill, inspecting deterministic extraction signals, running an LLM-assisted quality check using **either a local LLM or a cloud LLM**, and deciding whether to accept the Markdown, retry with OCR/fallback conversion, or flag the report as `needs_review`.

## 2. User Stories

- **As a user**, I want the system to automatically catch bad PDF conversions (missing pages, garbled scans, broken lab tables) before Step 2 interprets the report.
- **As an operator**, I want to choose a local LLM (e.g., Ollama) for maximum privacy or a cloud LLM (Gemini, OpenAI, Anthropic Claude) when I want stronger structural checking on messy reports.
- **As a future GUI or MCP agent**, I want a clear verification report (`passed` / `needs_review` / `failed`) so I know whether it is safe to proceed directly to MedGemma 2 or ask the user to inspect the Markdown first.

## 3. Functional Scope & Capabilities

### 3.1 Orchestration Loop

1. Receive validated PDF input and Step 1 options (`ocr_mode`, `max_retries`, `strict_verify`).
2. Select and invoke the `pdf-to-markdown` skill from `internal/skill.Registry`.
3. Run fast deterministic checks on `quality_signals` (empty pages, low text density, `likely_scanned`, high `garbled_char_ratio`).
4. If deterministic checks trigger a retryable issue and retries remain, re-invoke the skill with `ocr_mode: "force"` or `converter_hint: "fallback_ocr"`.
5. Run the configured Step 1 `LLMProvider` to verify conversion quality against the verification rubric.
6. Emit the final Markdown + structured `VerificationReport` (`passed`, `needs_review`, or `failed`).

### 3.2 Pluggable Step 1 `LLMProvider` Layer

Supported backends behind `domain.LLMProvider`:

- **Local Providers (`IsLocal() == true`):**
  - Ollama (configurable model, e.g., local general-purpose instruct model)
  - OpenAI-compatible local server (e.g., vLLM, llama.cpp, LM Studio)
- **Cloud Providers (`IsLocal() == false`):**
  - Google Gemini
  - OpenAI
  - Anthropic Claude
  - Generic OpenAI-compatible cloud endpoint

### 3.3 Conversion Quality Verification Rubric

The Step 1 LLM evaluates the extracted Markdown against:

- **Completeness:** Does extracted content plausibly cover all reported pages without abrupt cutoffs or missing sections?
- **Table & Lab Integrity:** Are test names, numeric values, units, reference ranges, and flags clearly aligned? Are columns merged or scrambled?
- **OCR / Text Cleanliness:** Are there gibberish tokens, broken Unicode, repeated headers drowning content, or suspected misread digits/units?
- **Actionable Recommendation:** Return `pass`, `retry_ocr`, `retry_fallback`, or `needs_review` with structured issue entries.

### 3.4 Zero Fabrication Rule

The Orchestration Agent **must never**:

- Change, round, or "correct" a numeric lab value, unit, or reference range based on medical guesswork.
- Invent missing rows or missing reference ranges.
- Silently discard pages or footnotes.

It may only assess quality, trigger re-extraction via the skill, and optionally perform strictly verified non-semantic whitespace cleanup (if enabled).

### 3.5 Privacy Mode Interaction

- When `privacy.strict_local: true`: Any non-local `LLMProvider` is **rejected at startup and per-request**.
- When `privacy.allow_cloud_step1: true`: A cloud provider may be selected explicitly for Step 1; startup logs emit a clear notice that Step 1 sends extracted text externally, and an optional PII redaction hook (Feature 6) runs prior to the cloud API call if enabled.

## 4. Interfaces / Data Contracts

### Verification Report Schema

```json
{
  "status": "passed",
  "quality_score": 0.94,
  "extraction_method": "pymupdf4llm",
  "ocr_applied": false,
  "retries_performed": 0,
  "checker": {
    "provider": "ollama",
    "model": "qwen2.5:7b-instruct",
    "is_local": true
  },
  "issues": [
    {
      "code": "MINOR_LAYOUT_WRAP",
      "severity": "info",
      "page": 2,
      "message": "Reference range column wrapped onto a second line on one row."
    }
  ],
  "warnings": [],
  "checked_at": "2026-12-24T21:30:00Z"
}
```

- `status`: `"passed"` | `"needs_review"` | `"failed"`
- `severity`: `"info"` | `"warning"` | `"error"`

## 5. Edge Cases & Guardrails

- **Step 1 LLM Unavailable / Timeout:** If deterministic checks pass and the Step 1 LLM times out, fail gracefully or mark `status: "needs_review"` with warning `LLM_CHECK_SKIPPED` (configurable fail-open vs fail-closed policy for Step 1 check only — never affecting Step 2's fail-closed rule).
- **Malformed LLM Output:** Request JSON-mode/structured output from the LLM verifier; validate JSON schema in Go and retry once on parse error before falling back to deterministic status + `needs_review`.
- **Retry Loops:** Enforce a hard cap (`step1.max_retries`, default `1`) so a bad PDF never loops indefinitely.
- **Large Markdown Verification:** If extracted text exceeds the Step 1 verifier's context window, verify page-by-page or sample key pages plus deterministic full-document metrics, recording a warning if partial verification occurred.
- **Cloud Provider Misconfiguration:** Missing API key or disallowed cloud provider under `strict_local` fails fast at startup with a clear error message.

## 6. Acceptance Criteria

- [ ] Orchestration Agent invokes `pdf-to-markdown` through the `Skill` interface rather than calling a converter implementation directly.
- [ ] Step 1 works with both a local `LLMProvider` (Ollama) and at least one cloud `LLMProvider` interface adapter (mock-tested in CI).
- [ ] Setting `privacy.strict_local: true` hard-blocks configuring a cloud provider for Step 1.
- [ ] A simulated `likely_scanned` extraction triggers an automatic retry with `ocr_mode: "force"` up to `max_retries`.
- [ ] Verification prompt and output handling preserve numeric lab values verbatim without modification.
- [ ] Returns a structured `VerificationReport` matching the schema above.
