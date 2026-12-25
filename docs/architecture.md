# System Architecture

## 1. High-Level Architecture

`my_gp_eqv` uses a layered Go architecture where both external interfaces (**Standard HTTP/REST API** and **MCP Server**) delegate to a shared `PipelineService`. Step 1 is pluggable (local or cloud LLM + swappable PDF-to-Markdown converter skill); Step 2 is strictly locked to local Ollama serving MedGemma 2.

```mermaid
flowchart TD
    GUI["Future GUI / External Apps"] -->|"HTTP / REST + SSE"| API["Standard HTTP API (api/v1)"]
    Agents["External AI Agents (GPT / Claude / Gemini)"] -->|"stdio / Streamable HTTP"| MCP["MCP Server"]

    API --> Core["Shared PipelineService"]
    MCP --> Core

    Core --> Step1["Step 1: Orchestration Agent"]
    Core --> Step2["Step 2: MedGemma 2 Agent"]
    Core --> Store["Job & Artifact Store"]

    Step1 --> LLM["LLMProvider (Local Ollama / Cloud API)"]
    Step1 --> Registry["Skill Registry"]
    Registry --> Skill["pdf-to-markdown Skill"]
    Skill --> Conv["Pluggable PDFConverter Adapter"]
    Conv --> OCR["OCR / Fallback Adapter"]

    Step2 --> Guard["Local Policy Guard (Fail-Closed)"]
    Guard --> Ollama["Local Ollama Client"]
    Ollama --> MedGemma["MedGemma 2 (Local Only)"]
```

### Key Architectural Boundaries

- **Interface Layer (`internal/api`, `internal/mcp`):** Thin transport adapters handling serialization, validation, streaming, CORS/auth, and MCP protocol framing. Zero domain logic lives here.
- **Core Service Layer (`internal/service`):** Owns job lifecycle, state transitions, concurrency limits (e.g., Step 2 semaphore), review gating, and artifact persistence.
- **Step 1 Agentic Layer (`internal/agent/orchestrator`, `internal/skill`, `internal/converter`, `internal/llm`):** Separates the Orchestration Agent loop from the Skill contract, underlying PDF conversion implementation, and Step 1 LLM provider.
- **Step 2 Locked Layer (`internal/agent/medgemma`, `internal/ollama`):** Contains an isolated Ollama client and a hard `LocalPolicyGuard` that physically cannot invoke `internal/llm` cloud providers.

---

## 2. Pipeline Sequence & Job State Machine

### 2.1 End-to-End Sequence

```mermaid
sequenceDiagram
    participant C as Client (GUI / MCP Agent)
    participant S as PipelineService
    participant O as Step 1 Orchestration Agent
    participant K as pdf-to-markdown Skill
    participant M as Step 2 MedGemma 2 Agent
    participant L as Local Ollama (MedGemma 2)

    C->>S: Submit PDF (analyze / convert)
    S->>O: Run Step 1 (PDF bytes/path)
    O->>K: Invoke pdf-to-markdown skill
    K-->>O: Markdown + quality signals
    O->>O: LLM verify quality (retry OCR if needed)
    O-->>S: Verified Markdown + verification report

    alt Step 1 only or Needs Review gate
        S-->>C: Return Markdown + verification report
    else Continue to Step 2
        S->>M: Run Step 2 (Verified Markdown)
        M->>M: Enforce local host & MedGemma 2 allowlist
        M->>L: POST /api/chat (streaming)
        L-->>M: Explanation tokens
        M-->>S: Structured clinical explanation + disclaimer
        S-->>C: Return result / stream SSE events
    end
```

### 2.2 Job State Machine

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> CONVERTING
    CONVERTING --> VERIFYING
    VERIFYING --> CONVERTING: Retry with OCR / fallback
    VERIFYING --> NEEDS_REVIEW: Quality below threshold
    VERIFYING --> READY_FOR_ANALYSIS: Verified (Step 1 complete)
    NEEDS_REVIEW --> READY_FOR_ANALYSIS: Approved / edited Markdown
    NEEDS_REVIEW --> FAILED: Unrecoverable extraction error
    READY_FOR_ANALYSIS --> ANALYZING: Start Step 2
    READY_FOR_ANALYSIS --> COMPLETED: Step 1-only request
    ANALYZING --> COMPLETED: Explanation generated
    ANALYZING --> FAILED: Ollama / MedGemma 2 error
    PENDING --> CANCELLED
    CONVERTING --> CANCELLED
    VERIFYING --> CANCELLED
    ANALYZING --> CANCELLED
```

---

## 3. Proposed Go Project Structure

```text
my_gp_eqv/
├── cmd/
│   ├── server/                 # Standard HTTP/REST API binary
│   └── mcp/                    # Separate MCP server binary (stdio / Streamable HTTP)
├── api/
│   └── openapi.yaml            # OpenAPI 3.1 contract for GUI & third-party clients
├── skills/
│   └── pdf-to-markdown/
│       └── SKILL.md            # Skill manifest, schema, and usage contract
├── internal/
│   ├── config/                 # YAML + env loader, validation, strict_local checks
│   ├── domain/                 # Core models: Job, Report, Verification, Explanation
│   ├── service/                # PipelineService, job runner, concurrency limiter
│   ├── converter/              # PDFConverter interface + concrete adapters (CLI/Go/OCR)
│   ├── skill/                  # Skill registry, manifest loader, pdf-to-markdown wrapper
│   ├── llm/                    # Step 1 LLMProvider interface + Ollama/Gemini/OpenAI/Claude
│   ├── ollama/                 # Dedicated local Ollama client (/api/tags, /api/chat)
│   ├── agent/
│   │   ├── orchestrator/       # Step 1 Orchestration Agent & quality verifier
│   │   └── medgemma/           # Step 2 local MedGemma 2 agent + LocalPolicyGuard
│   ├── store/                  # JobStore & ArtifactStore (memory/filesystem, SQLite later)
│   ├── api/                    # HTTP handlers, SSE streamer, middleware, RFC 7807 errors
│   └── mcp/                    # MCP tools, resources, prompts, transport wiring
├── docs/                       # Project documentation and feature specs
├── configs/
│   └── config.example.yaml     # Example configuration with safe defaults
├── go.mod
└── go.sum
```

---

## 4. Core Go Interfaces (Contracts)

These interfaces keep the system modular and testable without coupling domain logic to any specific converter, cloud vendor, or transport:

```go
package domain

import "context"

// PDFConverter wraps an existing PDF-to-Markdown conversion function or tool.
type PDFConverter interface {
	Name() string
	Convert(ctx context.Context, req ConvertRequest) (*ConvertResult, error)
}

// Skill represents a discoverable, typed capability invoked by the Orchestration Agent.
type Skill interface {
	Name() string
	Description() string
	InputSchema() []byte
	Execute(ctx context.Context, input []byte) ([]byte, error)
}

// LLMProvider is ONLY used by Step 1 (Orchestration & Verification).
// Implementations may target local (Ollama/OpenAI-compat) or cloud (Gemini/OpenAI/Claude).
type LLMProvider interface {
	Name() string
	IsLocal() bool
	Chat(ctx context.Context, req ChatRequest) (*ChatResponse, error)
}

// MedicalExplanationAgent is strictly backed by local Ollama + MedGemma 2.
type MedicalExplanationAgent interface {
	CheckReadiness(ctx context.Context) (*ReadinessStatus, error)
	Explain(ctx context.Context, req ExplainRequest, onToken func(token string)) (*ExplanationResult, error)
}

// JobStore persists job metadata and step artifacts with TTL support.
type JobStore interface {
	Create(ctx context.Context, job *Job) error
	Get(ctx context.Context, id string) (*Job, error)
	Update(ctx context.Context, job *Job) error
	SaveArtifact(ctx context.Context, jobID string, kind ArtifactKind, data []byte) error
	GetArtifact(ctx context.Context, jobID string, kind ArtifactKind) ([]byte, error)
	DeleteExpired(ctx context.Context) (int, error)
}
```

### Design Note on Step 2 Isolation

`internal/agent/medgemma` accepts `*ollama.Client` (never `llm.LLMProvider`). This enforces the architectural rule **at compile time**: Step 2 cannot accidentally be wired to a cloud provider even through misconfiguration.

---

## 5. Dual Interface Architecture

Both `cmd/server` and `cmd/mcp` are **separate binaries** that construct the exact same dependency graph from `internal/`:

1. Load and validate `config.Config`.
2. Initialize `store.JobStore`, `converter.PDFConverter` (primary Go-native `purego`), `skill.Registry`, `llm.LLMProvider` (Step 1), and `medgemma.Agent` (Step 2).
3. Construct `service.PipelineService`.
4. Attach its transport:
   - `cmd/server` → `internal/api.Server` (HTTP/REST + SSE + OpenAPI)
   - `cmd/mcp` → `internal/mcp.Server` (`stdio` or `Streamable HTTP`)

When `cmd/mcp` runs in remote mode alongside an existing `cmd/server` instance, it can alternatively operate as a thin HTTP client against `/api/v1/...` if centralized job state is preferred.

---

## 6. Technical Stack Recommendations

| Layer | Recommended Choice | Rationale |
| --- | --- | --- |
| **Language** | Go 1.23+ | Strong concurrency, static binaries, great `net/http` routing, clean interface design. |
| **HTTP Router** | Standard `net/http` (`ServeMux` patterns) or `go-chi/chi/v5` | Minimal dependencies, idiomatic middleware support, clean SSE streaming. |
| **API Contract** | OpenAPI 3.1 (`api/openapi.yaml`) | Standard contract for future GUI generation (TypeScript/Flutter/etc.) and testing. |
| **MCP SDK** | `github.com/modelcontextprotocol/go-sdk` | Official Go MCP SDK supporting tools, resources, prompts, `stdio`, and `Streamable HTTP`. |
| **Local Model Runtime** | Ollama REST API (`/api/tags`, `/api/chat`) | Direct HTTP calls with streaming NDJSON support; zero heavyweight SDK dependency. |
| **Step 1 Cloud LLMs** | Provider adapters (Gemini, OpenAI, Anthropic, OpenAI-compat) | Isolated behind `LLMProvider`; easily disabled via `privacy.strict_local: true`. |
| **Storage (MVP → Prod)** | In-memory + local temp dir → SQLite (`modernc.org/sqlite`) | Fast start with zero CGO; clean migration path for durable history. |
| **Logging & Metrics** | Standard `log/slog` + lightweight counters/OTel hook | Built-in structured JSON logging with strict PHI-redaction helpers. |
| **Testing** | `testing`, `httptest`, mock Ollama & mock LLM servers | Fast deterministic CI tests without requiring a live GPU or cloud key. |
