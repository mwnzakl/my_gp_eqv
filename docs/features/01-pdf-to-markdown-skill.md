# Feature 1: PDF-to-Markdown Conversion Function & Skill

## 1. Overview & Goal

Build a **Go-native PDF-to-Markdown conversion function (`purego`)** in this repository, place it behind a pluggable Go interface (`PDFConverter`), and package it as a standardized **Skill** (`pdf-to-markdown`). Separating conversion from orchestration delivers a zero-dependency default while letting the project plug in an OCR or alternative converter later without modifying the Orchestration Agent, REST API, or MCP Server.

## 2. User Stories

- **As a developer**, I want to plug in an existing PDF-to-Markdown tool/function with minimal boilerplate so we don't reinvent complex PDF parsing from scratch.
- **As the Step 1 Orchestration Agent**, I want to invoke `pdf-to-markdown` with structured options (e.g., `ocr_mode`, `preserve_tables`) and receive Markdown plus deterministic quality signals so I can verify extraction and decide whether to retry.
- **As a patient / reviewer**, I want lab tables, units, reference ranges, and high/low flags preserved accurately in plaintext Markdown.

## 3. Functional Scope & Capabilities

### 3.1 Primary Go-Native Converter & Pluggable Adapters

The **primary converter (`purego`)** is implemented directly in Go in this repository (extracting PDF text/layout coordinates and formatting medical headings, sections, and lab tables into Markdown). The `PDFConverter` interface remains pluggable so optional OCR/fallback adapters can be added later:

| Option | Role | Example Tooling | Pros | Cons |
| --- | --- | --- | --- | --- |
| **Pure-Go Implementation (`purego`)** | **Primary (Selected)** | `ledongthuc/pdf` / `pdfcpu` + custom medical layout & table formatter | Static binary, zero external runtime, easy to ship with `cmd/server` & `cmd/mcp` | No built-in OCR for image-only scans; complex layouts need careful heuristics |
| **System CLI Wrapper** | Optional Fallback (Future) | `pdftotext -layout` + `tesseract` | Handles scanned PDFs via OCR, lightweight | Requires external binaries installed on host |
| **Python CLI Sidecar** | Optional Fallback (Future) | `docling`, `pymupdf4llm`, or `markitdown` | Strongest complex table and OCR accuracy | Requires Python runtime or sidecar container |

Any future CLI/sidecar fallback adapter must wrap `os/exec` with strict argument lists (no shell interpolation), `context.Context` timeouts, and temp-file cleanup.

### 3.2 Skill Packaging (`skills/pdf-to-markdown/`)

Package the converter as a discoverable skill containing:

- `skills/pdf-to-markdown/SKILL.md` — Human- and LLM-readable manifest describing capability, when to use OCR mode, constraints, and examples.
- JSON Input/Output schemas registered inside `internal/skill.Registry`.
- Go wrapper implementing `domain.Skill`, delegating execution to the configured primary/fallback `PDFConverter`.

### 3.3 Medical-Report-Specific Extraction Requirements

- **Table Fidelity:** Preserve Markdown tables (`| Test | Result | Unit | Reference Range | Flag |`) for pathology and biochemistry panels.
- **Header & Context Continuity:** Retain report date, ordering/collection timestamps, section headers (e.g., *Complete Blood Count*, *Lipid Panel*), and page markers (`<!-- page 2 -->` or clear section breaks).
- **Numeric Precision:** Never round, reformat, or strip decimal points, `<`/`>` comparators (e.g., `<0.5`), units (`mmol/L`, `mg/dL`, `g/L`), or abnormality markers (`H`, `L`, `*`, `HIGH`, `LOW`).
- **Scan Detection:** Compute deterministic quality signals (`text_density_per_page`, `empty_pages`, `table_count`, `garbled_char_ratio`, `likely_scanned`) so the Orchestration Agent knows immediately when OCR is needed.

## 4. Interfaces / Data Contracts

### Skill Input (`pdf-to-markdown`)

```json
{
  "file_path": "/tmp/my_gp_eqv/job-123/input.pdf",
  "ocr_mode": "auto",
  "preserve_tables": true,
  "converter_hint": "default",
  "page_range": "all"
}
```

- `ocr_mode`: `"off"` | `"auto"` | `"force"`
- `converter_hint`: `"default"` | `"fallback_ocr"` (or named registered adapter)

### Skill Output (`pdf-to-markdown`)

```json
{
  "markdown": "# Laboratory Report\n\n| Test | Result | Unit | Reference Range | Flag |\n| --- | --- | --- | --- | --- |\n| Hemoglobin | 13.8 | g/dL | 13.5-17.5 | |\n",
  "page_count": 3,
  "extraction_method": "purego",
  "ocr_applied": false,
  "quality_signals": {
    "total_chars": 4120,
    "avg_chars_per_page": 1373,
    "empty_pages": [],
    "table_count": 2,
    "garbled_char_ratio": 0.002,
    "likely_scanned": false
  },
  "warnings": []
}
```

## 5. Edge Cases & Guardrails

- **Encrypted / Password-Protected PDFs:** Detect and return a clear typed error (`ErrPDFEncrypted`) without crashing or retrying OCR.
- **Corrupted or Non-PDF Files:** Validate `%PDF-` magic bytes before invoking the converter.
- **Image-Only / Low-Resolution Scans:** Flag `likely_scanned: true` so the Orchestration Agent can retry with `ocr_mode: "force"` or emit `needs_review`.
- **Huge PDFs / Runaway Conversion:** Enforce configurable max page count, max file size, and execution timeout via `context.Context`.
- **Multi-Column & Rotated Layouts:** Record warnings when column ordering looks suspicious or page rotation metadata is present.
- **Command Injection Prevention:** Never pass user-supplied filenames into shell commands; write validated uploads to UUID-named temp files and pass explicit `exec.CommandContext` args.

## 6. Acceptance Criteria

- [ ] A `PDFConverter` interface exists in Go with at least one working adapter and a clean registration mechanism for adding a second (OCR/fallback) adapter.
- [ ] `skills/pdf-to-markdown/SKILL.md` and JSON schemas accurately reflect the Go `Skill` implementation.
- [ ] Converting a sample multi-page digital medical PDF preserves lab table rows, units, reference ranges, and page counts.
- [ ] Encrypted, corrupted, and oversized PDFs fail cleanly with descriptive error codes.
- [ ] Temporary files created during conversion are reliably deleted after execution (even on error or cancellation).
- [ ] Unit tests cover mock converters, deterministic quality-signal calculation, and invalid/non-PDF rejection.
