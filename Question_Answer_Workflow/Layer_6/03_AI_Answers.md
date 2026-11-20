# Layer 6 — AI Answers (review, challenges and recommendations)

Reviewer: Claude (Anthropic).
Input: my original answers (`02_Original_Answers.md`), Artifacts 1–5 and `Decision_Log.md` (R-1 to R-54, D-1 to D-56, A-1 to A-31).

For each question there is a review of the original answer, then a recommended answer.

This is the AI's first review, **before** my feedback. The agreed version is in `04_Final_Answers.md`.

**Points flagged in the review:**
- **Q6.1:** splitting into files organises the code but doesn't stop the timeout; the work has to leave the request. The HTTP request is the question the caller sends, not the response.
- **Q6.2:** reversed: the acknowledgement is synchronous; the long work is asynchronous.
- **Q6.3:** the API shouldn't call models (they take seconds to minutes), and the model doesn't collect logs; the connectors do (R-45, R-46, D-30).
- **Q6.4:** the worker asks the executor; it doesn't hold production access itself (R-52).
- **Q6.12, Q6.36:** the model gateway isn't MCP; MCP connects a model to tools.
- **Q6.15:** "hidden states" are the possible causes being ranked; the model's internals aren't available.
- **Q6.16:** the diagnosis reviewer isn't testing (Q6.17) and isn't the human (Q6.18).
- **Q6.21:** the question says the files are too big for database records; they go to object storage.
- **Q6.27:** Tinker is a fine-tuning service, which conflicts with D-11 (no custom model).
- **Q6.35:** Temporal is a box (a process), not the arrows; the dot idea isn't needed.
- **Q6.38:** logical modules are the code folders inside one program, not data from the company.
- **Q6.2, Q6.18:** filled in by the AI (asked for / not answered).

---

## A. Decompose the System

### Q6.1 One function, the request times out
**Review:** Splitting into files is code organisation; on its own it doesn't stop the timeout.

**Recommended:** don't do the work inside the request. The API receives, checks and saves the incident and answers immediately with an incident ID. A background worker runs the investigation. The caller checks progress (`GET /incidents/{id}`) or is notified. The split into parts stays as how the worker's code is organised.

### Q6.2 Synchronous and asynchronous
**Review:** The acknowledgement is synchronous, because the caller waits for it.

**Recommended:**
- **Synchronous** (seconds; D-38 p95 ≤ 5 s): authenticate, validate, duplicate check (R-25), save the record, start the background work, return the incident ID.
- **Asynchronous:** priority, notifications, evidence, model calls, diagnosis, sandbox tests, waiting for approval, execution, verification.

### Q6.3 Separating the API process
**Review:** "Receive and pass on" and "never execute patches" are right. Model calls and log collection don't belong in the API, and the model has no access to collect anything.

**Recommended:** API: receive, validate, record, start the investigation, show status, accept approvals. Worker: evidence through the read-only connectors, model calls through the model gateway, diagnosis. Sandbox runner: runs the generated code. Executor: the only part that writes to production (R-52).

### Q6.4 The background processing component
**Review:** Right; add how it runs, and the executor stays separate.

**Recommended:** takes work from the priority queue within the 10 slots, one kept for P0 (R-43, D-42); a checkpoint after every step and resume after a crash (R-38); timeouts and retry limits (R-42, D-46, D-47); hands off when stuck; records every step. It asks the executor for production changes.

### Q6.5 A service for every module
**Review:** Right; add more problems.

**Recommended:** errors show up in another component; hard to manage; every call becomes a network call that can fail; many things to deploy, version and keep compatible; debugging needs tracing across services; data consistency across services; more infrastructure and cost; one person runs it all. Already decided (D-10).

### Q6.6 Organising the codebase
**Review:** Correct.

**Recommended:** a modular monolith: one package per module, a small public interface each, no reaching into another module's internals, shared types in one shared module, an import-rule check to enforce it.

### Q6.7 Deploying quickly with clear boundaries
**Recommended:** a modular monolith: one codebase, one deployment, modules separated (D-9, D-10); split out later only if measurements show a need.

### Q6.8 Two processes, one codebase
**Review:** Correct.

**Recommended:** the same codebase has separate entry points (`api`, `worker`), packaged the same way and started as separate processes, each with its own settings (request timeouts for the API, concurrency for the worker), sharing domain code and database models.

## B. Component Identification

| Q | Recommended name | Note |
|---|---|---|
| 6.9 | Incident receiver | Authenticates, validates, records. |
| 6.10 | Incident record store | Incidents, stages, evidence references, the append-only record (D-28, R-53). |
| 6.11 | Investigation orchestrator | Runs the steps, checkpoints, resumes after a crash (R-38). |
| 6.12 | Model gateway | Not MCP. Owns every model call: primary and backup, retries, timeouts, masking (D-13, D-47, R-49). |
| 6.13 | Knowledge retriever | Runbooks and past incidents. |
| 6.14 | Evidence collector | Coordinates the read-only connectors (D-30). |
| 6.15 | Root cause finder | Ranks causes with evidence and probability; drop "hidden states" as model internals. |
| 6.16 | Diagnosis reviewer | Not testing, not the human: does every claim cite real evidence, do probabilities follow the rules, are other causes ruled out. |
| 6.17 | Sandbox test runner | Runs code in the sandbox (R-54); the verifier decides pass or fail (R-52). |
| 6.18 | Approval service | Second factor, owner or on-call, fingerprint, timers (R-48, D-48). |
| 6.19 | Production executor | CI/CD is the pipeline it uses (R-34, R-52). |
| 6.20 | Recovery verifier | Alert signals and synthetic requests over 15 min (R-5, R-35, D-49). |
| 6.21 | Artifact store (object storage) | PostgreSQL keeps a link and a hash. |
| 6.22 | Platform health monitor | R-44 performance bands (early / ideal / late) exist; add uptime, queue length, model errors, cost. |

Also list the connectors, the masking layer (R-40, R-49), the notifier and the audit record (R-53).

## C. Technology Selection

### Q6.23 FastAPI with Pydantic. Agree.
### Q6.24 PostgreSQL (D-53). Agree.
### Q6.25 Schema changes
**Recommended:** numbered migration scripts (Alembic) in Git; tested on a copy; backup first (D-43); changes written so the old code still works during the update.

### Q6.26 Temporal. Agree.
It gives resume after a crash, retries with limits, timers and "wait for approval" (R-38, R-43, D-48); can use the same PostgreSQL server; one extra process, not microservices.

### Q6.27 Providers
**Review:** Tinker is for training and fine-tuning; conflicts with D-11.

**Recommended:** Anthropic as primary, OpenAI as backup (D-13). The cheap-small-tasks idea is kept with a smaller, cheaper Claude model for small tasks. Tinker only when D-11's condition is met.

### Q6.28 Hiding differences
**Recommended:** an adapter per provider inside the model gateway: one request and response format inside the platform, translated per provider. Matches Layer 2.

### Q6.29 Retrieval
**Review:** RAG is the overall pattern; BM25 is the retrieval inside it.

**Recommended:** BM25 first: exact strings like `PAYMENT_PROVIDER_URL` and error codes, a small runbook set, no embedding model or vector database. Vector search only if testing shows misses.

### Q6.30 Isolation
**Recommended:** a disposable, hardened container with the R-54 settings and a read-only filesystem; a stronger runtime (gVisor or a micro-VM) where the host supports it (A-31).

### Q6.31 Observability
**Recommended:** OpenTelemetry in the code (D-32), Prometheus for metrics, Grafana for dashboards. It doesn't break D-8: Grafana is an internal platform-health dashboard.

### Q6.32 Docker Compose. Correct.
### Q6.33 Technologies to avoid
**Recommended:** Kubernetes (until measured volume, D-9), microservices (until a part needs separate scaling, D-10), message brokers (until queue load exceeds Temporal and PostgreSQL), a vector database (until retrieval misses), a separate cache (until a measured slowdown), fine-tuning (until D-11's condition).

### Candidate stack
| Responsibility | Candidate | Recommended |
|---|---|---|
| Backend API | FastAPI | Accept |
| Validation | Pydantic | Accept |
| Database | PostgreSQL | Accept |
| ORM | SQLAlchemy | Accept |
| Migrations | Alembic | Accept |
| Workflow engine | Temporal | Accept |
| Model providers | Claude and Tinker | Replace Tinker with OpenAI as backup; a smaller Claude model for small tasks |
| Retrieval | BM25 | Accept |
| Execution | Restricted sandbox | Accept, as a hardened disposable container |
| Metrics | Prometheus | Accept |
| Dashboard | Grafana | Accept, internal platform health only |
| Tracing | OpenTelemetry | Accept |
| Development environment | Docker Compose | Accept |
| Dependency management | uv | Accept |

## D. Architecture Views

### Q6.34 The whole architecture
**Review:** Correct.

**Recommended:** the C4 model (context, containers/processes, components), keeping the "why" box on each component.

### Q6.35 API, PostgreSQL and Temporal
**Review:** Temporal is a box, not the arrows.

**Recommended:** every box is a process, every arrow labelled: API → PostgreSQL "saves incident"; API → Temporal "starts investigation"; Worker ↔ Temporal "takes the next step, reports the result"; Worker → PostgreSQL "writes evidence and stages"; Temporal → its own database "saves workflow progress".

### Q6.36 Agent, gateway, providers
**Recommended:** the drawing is correct: agent → gateway → Anthropic (primary) and OpenAI (backup, "only on failure"). Drop "MCP".

### Q6.37 Sandbox, approval, dispatcher
**Review:** The loops are the right process flow.

**Recommended:** there is no arrow from the sandbox to the dispatcher; the sandbox only produces test results for the verifier and the record; the dispatcher accepts only a valid approval plus the matching fingerprint (R-48); the sandbox sits inside an "untrusted" dashed boundary (D-56).

### Q6.38 Modules and processes
**Review:** Logical modules are code folders.

**Recommended:** processes (API, worker, sandbox, PostgreSQL, Temporal, executor) as large boxes with modules as smaller boxes inside; the process box edge is the deployment boundary; the different shapes and short labels stay.

### Q6.39 Security boundaries
**Recommended:** three tests: runs or reads untrusted code or data (sandbox, model gateway, evidence collector); holds credentials (connectors read, executor production write); can change production (executor only). Matches D-56.
