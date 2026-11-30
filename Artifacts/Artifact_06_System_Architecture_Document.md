# Artifact 6 — System Architecture Document

### AI Site Reliability Agent · Layer 6 — System Architecture

> **What components do we need?**

| | |
|---|---|
| **Built from** | Artifact 4 — Requirements Specification (`Artifacts/Artifact_04_Requirements_Specification.md`), Artifact 5 — Threat Model (`Artifacts/Artifact_05_Threat_Model.md`) |
| **Source answers** | `Question_Answer_Workflow/Layer_06/04_Final_Answers.md` |
| **Conversation log** | `Question_Answer_Workflow/Layer_06/05_Conversation_Log.md` |
| **Author** | Parteek |
| **Agent used** | Claude only (from my past experience, Claude has been better in a lot of things) |

The architecture comes from the responsibilities first and the technologies second. The API only receives and passes the work on; a background worker does the actual stuff; only the executor can touch production. Everything is one codebase, a modular monolith, with no microservices.

The views go from top to bottom like a story: the context (6.1), the processes that run (6.2), and the modules inside them (6.3). Every component has a short "why".

---

## 6.1 Context diagram

**Answers:** Q6.34, Q6.9

The platform and everything around it.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    MON["External monitoring<br/>detects the incident, sends the alert"]:::step
    ENG["Engineers, owner and on-call<br/>CLI + HTTP API"]:::human
    SSO["Organisation's login<br/>single sign-on + second factor"]:::step
    P["AI SRE platform<br/>investigates, diagnoses, tests fixes,<br/>asks for approval, verifies recovery"]:::agent
    TOOLS["Organisation's tools<br/>logs, metrics, traces, deployments, code"]:::step
    LLM["Model providers<br/>Anthropic primary, OpenAI backup"]:::step
    CH["Notification channels"]:::step
    PIPE["Organisation's pipeline"]:::step
    APP["Production web shop"]:::good

    MON -->|"alert"| P
    ENG <-->|"incidents, status, approvals"| P
    SSO -->|"identity"| P
    P -->|"read-only, through connectors"| TOOLS
    P -->|"masked prompts only"| LLM
    P -->|"initial message, updates"| CH
    P -->|"approved changes only"| PIPE
    PIPE --> APP

    classDef step  fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef good  fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

| Outside the platform | What crosses the line |
|---|---|
| External monitoring | Alerts come in; received by the incident receiver (Q6.9). |
| Engineers (owner, on-call) | Incidents, status, the timeline and approvals, through the CLI and HTTP API (D-8). |
| Organisation's login | Identity with a second factor (D-55). |
| Organisation's tools | Read-only evidence through connectors (D-30). |
| Model providers | Masked prompts out, structured answers back (R-49). |
| Notification channels | The initial message and updates. |
| Organisation's pipeline | Approved changes only, sent by the executor (R-34, R-52). |

---

## 6.2 Container/process diagram

**Answers:** Q6.1, Q6.2, Q6.3, Q6.4, Q6.5, Q6.6, Q6.7, Q6.8, Q6.35, Q6.38

### The work leaves the request (Q6.1, Q6.2)

The whole investigation takes minutes, so it never runs inside the HTTP request.

| Synchronous: inside the request (D-38: p95 ≤ 5 s) | Asynchronous: in the background |
|---|---|
| ① authenticate the caller | priority, notifications, the initial message |
| ② validate the incident | evidence collection |
| ③ duplicate check (R-25) | model calls, diagnosis, the review |
| ④ save the incident record | writing fixes, sandbox tests |
| ⑤ start the background work | waiting for approval |
| ⑥ return the incident ID ("got it") | execution and verification |

The caller checks progress with `GET /incidents/{id}` or gets notified.

### The processes

One codebase, a **modular monolith** (D-10): three folders (`api`, `worker`, `shared`) and separate entry points for each of the platform's own processes. Each process has its own settings (request timeouts for the API, concurrency for the worker). The process box edge is the deployment boundary: everything inside it is deployed and restarted together.

| # | Process | Responsibility | Runs from |
|---|---|---|---|
| PR-1 | **API process** | Receive, validate, record, start the investigation, show status and the timeline, accept approvals. Never calls models, collects logs or executes patches. | Platform codebase, `api` entry point |
| PR-2 | **Worker process** | The actual work: investigations, evidence, model calls, diagnosis, the review, fixes, sandbox tests, verification. 10 slots, one kept for P0 (R-43, D-42). Asks the executor for production changes. | Platform codebase, `worker` entry point |
| PR-3 | **Executor process** | The only process with production write access (R-52); kept apart because it holds those credentials (Q6.39). | Platform codebase, `executor` entry point |
| PR-4 | **Sandbox containers** | One disposable container per test; destroyed after (R-54). | Started by the worker |
| PR-5 | **Temporal server** | Durable workflow progress: saved history, retries, timers, "wait for approval". | Temporal |
| PR-6 | **PostgreSQL** | The incident record store; Temporal's own database lives on the same server, separately. | PostgreSQL |
| PR-7 | **Artifact store** | Large logs, diffs and test outputs. | Object storage |
| PR-8 | **Observability** | Metrics and dashboards for the platform's own health. | Prometheus + Grafana |

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    MON["External monitoring"]:::step
    ENG["Engineers (CLI)"]:::human
    API["API process<br/>receive, validate,<br/>record, approvals"]:::agent
    PG[("PostgreSQL<br/>incident record store<br/>and Temporal's own database")]:::step
    TMP["Temporal server<br/>workflow progress"]:::check
    WRK["Worker process<br/>the actual investigation"]:::agent
    EXE["Executor process<br/>only production write access"]:::agent
    SBX["Sandbox container<br/>disposable, no network"]:::check
    ART[("Artifact store<br/>large files")]:::step
    LLM["Model providers"]:::step
    TOOLS["Organisation's tools"]:::step
    PIPE["Organisation's pipeline"]:::step

    MON -->|"alert"| API
    ENG -->|"incidents, approvals"| API
    API -->|"saves incident"| PG
    API -->|"starts investigation"| TMP
    TMP -->|"saves workflow progress"| PG
    TMP <-->|"next step, result"| WRK
    TMP <-->|"approved actions"| EXE
    WRK -->|"writes evidence and stages"| PG
    EXE -->|"checks approval and fingerprint"| PG
    WRK -->|"runs generated code"| SBX
    WRK -->|"stores large files"| ART
    WRK -->|"masked model calls"| LLM
    WRK -->|"read-only, through connectors"| TOOLS
    EXE -->|"deploys through"| PIPE

    classDef step  fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
```

Every box is a process and every arrow is labelled with what it does. Temporal is a box, not the arrows (Q6.35). The API, worker and executor also send their telemetry to Prometheus + Grafana (PR-8); those arrows are left out to keep the diagram readable.

---

## 6.3 Component diagram

**Answers:** Q6.9, Q6.10, Q6.11, Q6.12, Q6.13, Q6.14, Q6.15, Q6.16, Q6.17, Q6.18, Q6.19, Q6.20, Q6.21, Q6.22, Q6.36, Q6.38

Every component is named by its responsibility, not by a product. Processes are the large boxes; the logical modules are the smaller boxes inside them (Q6.38).

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    subgraph APIP["API process"]
        direction TB
        R["Incident receiver"]:::agent
        AP["Approval service"]:::check
    end
    subgraph WP["Worker process"]
        direction TB
        O["Investigation orchestrator"]:::agent
        EC["Evidence collector"]:::agent
        CN["Connectors<br/>read-only"]:::step
        KR["Knowledge retriever"]:::agent
        RC["Root cause finder"]:::agent
        DR["Diagnosis reviewer"]:::check
        FW["Fix writer"]:::agent
        TR["Sandbox test runner<br/>and verifier"]:::check
        RV["Recovery verifier"]:::check
        NT["Notifier"]:::step
        MK["Masking layer"]:::check
        MG["Model gateway"]:::agent
        O --> EC --> CN
        O --> KR
        O --> RC --> DR
        DR --> FW --> TR
        O --> RV
        O --> NT
        RC --> MK
        FW --> MK
        MK --> MG
    end
    subgraph EP["Executor process"]
        PE["Production executor"]:::agent
    end
    R -->|"starts"| O
    AP -->|"approval signal"| O
    O -->|"approved action"| PE

    classDef step  fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style APIP fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style WP fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style EP fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
```

| # | Component | Responsibility | Why it's there | Process | Q |
|---|---|---|---|---|---|
| CO-1 | **Incident receiver** | Authenticates, validates, duplicate-checks and records the incoming incident; returns the ID | The quick "got it" without keeping the request open | API | 6.9 |
| CO-2 | **Incident record store** | Incidents, stages and stage history (D-28), evidence references, the append-only hash-chained record (R-53) | Information survives restarts and every action is provable | PostgreSQL (module in `shared`) | 6.10 |
| CO-3 | **Investigation orchestrator** | Runs the steps in order, saves progress after every step, resumes after a crash (R-38), runs the timers (D-48), pauses a P2 for a P0 (R-43) | No progress lost | Worker + Temporal | 6.11 |
| CO-4 | **Model gateway** | Owns every model call: providers, large and small models, the 3 attempts (D-47), timeouts (D-46), an adapter per provider | One format inside; providers can change behind it | Worker | 6.12, 6.28, 6.36 |
| CO-5 | **Knowledge retriever** | Finds relevant runbooks and past incidents with BM25 | The AI uses what engineers did before | Worker | 6.13 |
| CO-6 | **Evidence collector** | Decides what evidence to collect next (R-27) and coordinates the connectors | Collection is planned, not random | Worker | 6.14 |
| CO-7 | **Connectors** | Read-only access to each tool; hold the read credentials; translate into the common format (D-30) | The model never touches a tool or a credential | Worker | 6.14, 6.39 |
| CO-8 | **Masking layer** | Hides secrets and personal data before the model and the record; scans the model's output (R-40, R-49) | Nothing sensitive leaves or gets stored | Worker | 6.12, 6.39 |
| CO-9 | **Root cause finder** | Compares evidence with history and ranks causes with probabilities (R-28) | Possible causes, each tied to evidence | Worker | 6.15 |
| CO-10 | **Diagnosis reviewer** | Independent check before any fix: every claim cites real evidence, probabilities follow the rules, other causes ruled out | A confident diagnosis isn't proof | Worker | 6.16 |
| CO-11 | **Fix writer** | Writes the restore step and 2–3 smallest-change patch candidates (R-20, R-31) | Small, tested, reversible changes | Worker | 6.4 |
| CO-12 | **Sandbox test runner + verifier** | Runs the code in a disposable sandbox from different angles; deterministic code decides pass or fail with tests the model can't change (R-52) | The model never marks its own work | Worker + sandbox | 6.17 |
| CO-13 | **Approval service** | Second factor, owner or on-call check, the fingerprint of the exact change, no self-approval or requester approval (R-48) | Only the right human approves what they saw | API | 6.18 |
| CO-14 | **Production executor** (trusted dispatcher) | Checks approval, fingerprint and unchanged production; deploys through the pipeline with an idempotency key (R-34, R-50, R-52) | The single guarded path to production | Executor | 6.19 |
| CO-15 | **Recovery verifier** | Alert signals and synthetic requests over the 15-minute window: recovered / not recovered / can't tell (R-5, R-35, D-49) | "Fixed" must be proven on the live service | Worker | 6.20 |
| CO-16 | **Artifact store** | Large logs, diffs, test outputs; PostgreSQL keeps a link and a hash of each | Files too big for database records, and proof they weren't changed | Object storage | 6.21 |
| CO-17 | **Platform health monitor** | Telemetry from every process; R-44 bands (early / ideal / late); uptime, queue length, latency, model errors, cost | Shows whether the AI SRE itself is healthy and when it needs maintenance | Every process → Prometheus + Grafana | 6.22 |
| CO-18 | **Notifier** | The initial message and updates to the owner and on-call | The engineer isn't sitting blank | Worker | 6.2 |

### The model gateway (Q6.36)

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    A["Agent modules<br/>root cause finder, reviewer, fix writer"]:::agent
    MK["Masking layer"]:::check
    G["Model gateway<br/>one request format, 3 attempts, timeouts"]:::agent
    AA["Anthropic adapter<br/>primary"]:::step
    OA["OpenAI adapter<br/>backup"]:::step
    AL["Anthropic large model<br/>big reasoning tasks"]:::step
    AS["Anthropic small model<br/>small tasks"]:::step
    OL["OpenAI large model<br/>big reasoning tasks"]:::step
    OS["OpenAI small model<br/>small tasks"]:::step

    A --> MK --> G
    G --> AA
    G -. "only on failure" .-> OA
    AA --> AL
    AA --> AS
    OA --> OL
    OA --> OS

    classDef step  fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
```

- The agent sends one request to the gateway and never connects to a provider directly.
- Both providers use the same split: a **large model for big reasoning tasks** (diagnosis, patch writing) and a **smaller, cheaper model for small tasks** (sorting, summaries, formatting). This matches the two call classes already set in D-46 (small calls 30 s, large reasoning calls 120 s).
- **If the primary fails, each task goes to the same-size OpenAI model.** The attempts stay as D-47: ① normal call on Anthropic, ② Anthropic again with the error fed back, ③ the same-size OpenAI model.

---

## 6.4 Technology selection

**Answers:** Q6.23, Q6.24, Q6.25, Q6.26, Q6.27, Q6.28, Q6.29, Q6.30, Q6.31, Q6.32, Q6.33

Each technology is chosen against a responsibility already identified in 6.2 and 6.3.

| Responsibility (component) | Technology | Q |
|---|---|---|
| HTTP endpoints, request validation (CO-1, CO-13) | **FastAPI** with **Pydantic** | 6.23 |
| Structured records, transactional state (CO-2) | **PostgreSQL** | 6.24 |
| Database access and schema changes (CO-2) | **SQLAlchemy** and **Alembic** migrations | 6.25 |
| Durable workflow progress (CO-3) | **Temporal** | 6.26 |
| Model inference (CO-4) | **Anthropic** (primary) and **OpenAI** (backup), each with a large and a small model; an adapter per provider | 6.27, 6.28 |
| Knowledge retrieval (CO-5) | **BM25** keyword search | 6.29 |
| Isolated code execution (CO-12) | **Hardened disposable container**; a stronger runtime (gVisor or a micro-VM) where the host supports it | 6.30 |
| Platform telemetry (CO-17) | **OpenTelemetry**, **Prometheus**, **Grafana** | 6.31 |
| Large files (CO-16) | **Object storage** (product chosen with the hosting) | 6.21 |
| Local development | **Docker Compose** | 6.32 |
| Dependencies | **uv** | — |

**Schema changes (Q6.25):** each change is a numbered migration script kept in Git; tested on a copy of the database first; backed up before it's applied (D-43); written so the old code still works while the update rolls out.

**Retrieval (Q6.29):** runbooks and incidents depend on exact strings like `PAYMENT_PROVIDER_URL` and error codes, which keyword search finds best; the runbook set is small; BM25 needs no embedding model or vector database. Vector search comes in only if testing shows misses.

**Avoided in v1 (Q6.33):** technologies not needed in v1 are avoided; simple technologies are worth it.

| Avoid in v1 | Evidence that would justify it later |
|---|---|
| Kubernetes | Measured incident volume or deployment needs (D-9) |
| Microservices | A part that needs to scale or deploy separately (D-10) |
| Message brokers (e.g. Kafka) | Queue load beyond what Temporal and PostgreSQL handle |
| Vector database | Retrieval misses in testing |
| A separate cache (e.g. Redis) | A measured slowdown |
| Fine-tuning (e.g. Tinker) | D-11's condition is met |

---

## 6.5 Architecture Decision Records (ADRs)

**Answers:** the candidate stack; Q6.23 – Q6.32

| ADR | Responsibility | Candidate | Decision | Why | Trade-off | Log |
|---|---|---|---|---|---|---|
| ADR-1 | Backend API | FastAPI | **Accept** | Async, validation built in, automatic API documentation | Async code needs care | D-59 |
| ADR-2 | Validation | Pydantic | **Accept** | FastAPI is built on it; the API edge is untrusted until checked (D-56) | — | D-59 |
| ADR-3 | Database | PostgreSQL | **Accept** | Transactions, structured records, mature (D-53) | One more server to run and back up | D-60 |
| ADR-4 | ORM | SQLAlchemy | **Accept** | The standard Python database layer; raw SQL still possible | A learning curve | D-60 |
| ADR-5 | Migrations | Alembic | **Accept** | Numbered, reversible schema changes in Git; made for SQLAlchemy | — | D-60 |
| ADR-6 | Workflow engine | Temporal | **Accept** | Resume after a crash, retries, timers, "wait for approval" (R-38, R-43, D-48) without writing it by hand | An extra server; a PostgreSQL outage also pauses workflows (see Consistency) | D-61 |
| ADR-7 | Model providers | Claude and Tinker | **Replace:** Anthropic (primary) and OpenAI (backup), each with a large model for big reasoning tasks and a smaller, cheaper model for small tasks; on failure each task goes to the same-size OpenAI model | Tinker is for training and fine-tuning, which conflicts with D-11; the backup needs a general provider (D-13) | Two providers to keep set up to behave similarly (A-11) | D-62 |
| ADR-8 | Retrieval | BM25 | **Accept** | Exact strings, small runbook set, no extra parts | Misses matches with different wording | D-63 |
| ADR-9 | Execution | Restricted sandbox | **Accept**, as a hardened disposable container (R-54) | Isolation for untrusted code | A container shares the host's core; stronger runtime where possible | D-64 |
| ADR-10 | Metrics | Prometheus | **Accept** | The standard for metrics over time and alerts | — | D-65 |
| ADR-11 | Dashboard | Grafana | **Accept**, for internal platform health only | Dashboards from Prometheus; not the product interface, so D-8 holds | — | D-65 |
| ADR-12 | Tracing | OpenTelemetry | **Accept** | Already the expected standard (D-32); not tied to a vendor | — | D-65 |
| ADR-13 | Development environment | Docker Compose | **Accept** | One file, one command, the whole system locally | Development only, not production | D-66 |
| ADR-14 | Dependency management | uv | **Accept** | Fast, locks exact versions everywhere | Newer than pip | D-66 |

---

## 6.6 Component ownership

**Answers:** Q6.3, Q6.4, Q6.9 – Q6.22

Ownership here means which component owns which data and which actions. Each piece of data has exactly one writer.

| Component | Owns (writes) | Can do | Can never do |
|---|---|---|---|
| Incident receiver | New incidents, duplicate links | Accept, validate, record, start an investigation | Investigate, call models |
| Approval service | Approvals and their fingerprints | Record a decision from an authenticated owner or on-call | Approve by itself; accept an approval from the requester |
| Investigation orchestrator | Workflow progress, stage changes | Run steps, retry within limits, wait, hand off | Write to production |
| Evidence collector + connectors | Evidence records (masked) | Read-only calls to the organisation's tools | Write anywhere outside the platform |
| Model gateway | Model call records (attempt, provider, model size, tokens, cost) | Send masked prompts, return validated structured output | Send unmasked data; act on malformed output |
| Knowledge retriever | — (reads only) | Search runbooks and past incidents | — |
| Root cause finder | Ranked causes | Propose causes with evidence | Mark its own diagnosis as reviewed |
| Diagnosis reviewer | Review results | Pass or send back a diagnosis | Write fixes |
| Fix writer | Patch candidates (branches or pull requests) | Propose the smallest change | Edit existing tests or rules (R-10) |
| Sandbox test runner + verifier | Test results, pass or fail | Run code in a disposable sandbox | Reach production; let the model decide pass or fail |
| Production executor | Execution records, idempotency keys | Deploy an approved, fingerprint-matching change through the pipeline | Run without a valid approval; repeat a key |
| Recovery verifier | Verification results | Read signals, send synthetic requests | Change production |
| Artifact store | Large files | Store and return files by link | — |
| Platform health monitor | Platform metrics | Collect and show telemetry | Touch incidents |
| Notifier | Notification records | Send messages to owner and on-call | — |

---

## 6.7 Trust boundaries

**Answers:** Q6.37, Q6.39

This keeps D-56: the model and its outputs, incoming data, generated code and the inside of the sandbox are untrusted; deterministic platform code and the append-only record are trusted; production is the protected asset, reached only by the executor.

### Sandbox, approval service and trusted dispatcher (Q6.37)

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    FW["Fix writer: model output<br/>untrusted"]:::agent
    SB["Sandbox container<br/>untrusted inside, no network, fake credentials"]:::check
    VF["Verifier<br/>trusted deterministic code"]:::step
    REC[("Append-only record<br/>trusted")]:::step
    H["Owner or on-call<br/>second factor"]:::human
    AP["Approval service<br/>trusted"]:::check
    EX["Production executor<br/>trusted dispatcher"]:::agent
    PROD["Production<br/>protected asset"]:::good

    FW --> SB
    SB -->|"test results only"| VF
    VF -->|"fail, with the reason"| FW
    VF -->|"pass + fingerprint"| REC
    REC --> AP
    H -->|"approves the exact fingerprint"| AP
    AP -->|"rejected, with the reason"| FW
    AP -->|"valid approval + fingerprint"| EX
    EX -->|"checks the fingerprint, then deploys"| PROD
    SB -. "never" .-x EX

    classDef step  fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good  fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

- There is **no path from the sandbox to the executor**. The sandbox only produces test results, which go to the verifier and the record.
- Tests fail → back to the fix or the diagnosis with the context of why it failed. Approval rejected → back to the investigation or the fix, depending on the reason.
- The executor accepts only a valid approval plus the matching fingerprint (R-48), checked at the moment of use.

### Which components get a separate security boundary (Q6.39)

A component gets its own boundary if it passes any of three tests.

| Component | ① Untrusted code or data | ② Holds credentials | ③ Can change production | Boundary |
|---|---|---|---|---|
| Sandbox containers | ✅ generated code | fake only | ❌ | Own disposable container, no network (R-54) |
| Model gateway | ✅ model output | provider keys only | ❌ | Masked input only; output validated before use |
| Evidence collector + connectors | ✅ logs and incoming data | ✅ read | ❌ | Read-only accounts, limited to the incident's services |
| Executor process | ❌ | ✅ production write | ✅ | Own process with its own credentials; the only path to production |
| API process | ✅ until authenticated | ❌ | ❌ | Authentication and validation at the edge |
| Append-only record | ❌ | ❌ | ❌ | Append-only, hash-chained, encrypted at rest (R-53) |

The agent itself works inside boundaries: read-only tools, no credentials, no power to act (R-45, R-46).

---

## 6.8 Alternatives and trade-offs

**Answers:** Q6.5, Q6.7, Q6.26, Q6.27, Q6.29, Q6.30, Q6.33

| Decision | Alternative considered | Why not now | Trade-off accepted |
|---|---|---|---|
| Modular monolith (D-57) | A separate deployable service per module | Errors show up in another component; hard to manage; network calls, versions, distributed debugging, data consistency, cost; one person runs it all | Everything restarts together; a module can't scale on its own |
| Executor as its own process | The executor inside the worker | The worker reads untrusted data; production credentials must not sit in the same process | One more process to run |
| Temporal (D-61) | Own checkpoints in PostgreSQL (R-38) or a simple task queue | Hand-built resume, timers and approval waits are hard to get right | An extra server; it shares PostgreSQL's outages |
| Anthropic + OpenAI, large and small models (D-62) | Claude and Tinker's open-source models | Tinker is for fine-tuning (D-11) | Two providers to keep behaving similarly |
| BM25 (D-63) | Vector search / embeddings | Extra model and database for a small runbook set | Misses matches with different wording |
| Hardened container (D-64) | A full virtual machine per test | Heavier and slower for every test | Weaker isolation than a VM unless a stronger runtime is available |
| Object storage for large files | Large files in PostgreSQL | Too big for database records | A second storage place; the link and hash keep them tied |
| Grafana for platform health | No dashboard at all (strict reading of D-8) | Engineers need to see the platform's own health | An internal tool, not the product interface |

---

## Open unknowns

| # | Unknown | Why it matters |
|---|---|---|
| U1 | Where v1 is hosted | Decides the object storage product, the sandbox runtime and how the processes are run (D-9). |
| U2 | Whether the hosting provides object storage | Needed by the artifact store (A-32). |
| U3 | Whether the organisation's data policy allows masked incident data to go to both Anthropic and OpenAI | Needed by the backup provider (A-33). |
| U4 | Which exact large and small model is used on each provider | Chosen by running the same fixtures on both (D-62). |
| U5 | Whether the host supports a stronger sandbox runtime (gVisor or a micro-VM) | Decides how strong the isolation is (A-31). |
| U6 | Whether Temporal's database stays on the same PostgreSQL server or gets its own | A shared server means a PostgreSQL outage also pauses workflows (R-39). |
| U7 | The format and number of the organisation's runbooks | Decides whether BM25 is enough (D-63). |

## Assumptions

All provisional.

| # | Assumption | Validated when |
|---|---|---|
| A1 | The hosting provides S3-compatible object storage, or one can be run beside the platform (A-32). | The hosting is chosen. |
| A2 | The organisation allows masked incident data to go to both Anthropic and OpenAI (A-33). | The organisation's data policy is checked. |
| A3 | The host can run the Temporal server and PostgreSQL beside the platform's processes (A-34). | The whole system runs with Docker Compose and on the v1 host. |
| A4 | OpenAI's large and small models give results close enough to Anthropic's same-size models (A-11). | The same fixtures are run on both. |
| A5 | The sandbox host can run network-free, disposable containers (A-31). | A sandbox copy of the reference application runs with no network. |

---

## Consistency with Artifacts 4 and 5

It stays consistent with Artifacts 4 and 5:
- **One program, no microservices, no Kubernetes** (D-9, D-10): one codebase with separate entry points.
- **CLI + HTTP API only** (D-8); Grafana is internal platform health, not the product interface.
- **Primary + backup provider** (D-13), with the **3 attempts** (D-47): ① Anthropic, ② Anthropic with the error fed back, ③ the same-size OpenAI model.
- **The executor is the only write access** and **the verifier owns the tests** (R-52); the sandbox has no path to production.
- **Masking before the model and the record** (R-40, R-49); **read-only connectors** (D-30).
- **Trust boundaries** (D-56) are unchanged.

Explicit decisions where they touch:
- **Checkpoints (R-38)** are implemented by Temporal's saved workflow history; the worker heartbeat (D-49) becomes Temporal's activity heartbeat. The context file goes to the artifact store.
- **PostgreSQL down (R-39):** Temporal's database is on the same server, so workflows pause during an outage too. R-39's local buffer keeps step results that are in flight, and workflows resume when PostgreSQL is back; no stage change, approval or production action happens while it's down, as R-39 already says. Whether Temporal gets its own database server stays open (U6).
- **D-53** named PostgreSQL provisionally; ADR-3 confirms it (D-60).
- **D-25** (specific tools open) is now decided for the platform's own stack by the ADRs; the organisation's tools stay whatever it already uses, reached through connectors.
- **D-11** (an existing general model) is why Tinker is replaced in ADR-7.
- **The executor gets its own process.** D-10's "one program" is kept as one codebase; the executor runs from a separate entry point because it holds production credentials.

---

## Where Claude and I disagreed

Only Claude was used (no ChatGPT), so this records where **my original answer and Claude's answer differed**, and how I resolved it.

| Q | My original view | Claude's view | My resolution |
|---|---|---|---|
| 6.1 | Split the investigation into separate files | Files organise the code but don't stop the timeout | Took Claude's; kept my split as the worker's code organisation |
| 6.2 | The acknowledgement is async | The acknowledgement is synchronous | Took Claude's |
| 6.3 | The API can call models; models collect the logs | Model calls belong in the worker; connectors collect | Took Claude's; kept "receive and pass on" and "never execute patches" |
| 6.4 | The background component also executes patches | The worker asks the executor | Took Claude's |
| 6.12 | The model gateway is MCP | MCP connects a model to tools | Took Claude's |
| 6.16 | Full stack testing, or the human | A diagnosis reviewer | Took Claude's |
| 6.21 | PostgreSQL | Object storage with a link and hash | Took Claude's |
| 6.27 | Claude for big tasks, Tinker for small tasks | Tinker is for fine-tuning (D-11) | Took Claude's; kept my cheap-small-tasks idea as a large and a small model on both providers, with same-size failover |
| 6.29 | Simple RAG or a vector database | BM25 first | Took Claude's |
| 6.35 | Temporal is the arrows; the API is a dot | Temporal is a box; arrows labelled | Took Claude's |
| 6.36 | The gateway is MCP | Same drawing, not MCP | Kept my drawing, dropped "MCP" |
| 6.38 | Logical modules are the company's data | Logical modules are code folders | Took Claude's; kept my different shapes and short notes |

---

**Reviewed by:** Parteek
**Date:** 2026-11-20
