# Layer 6 — Final Answers (agreed after review)

These are the agreed answers after I reviewed the AI's recommendations (`03_AI_Answers.md`) against my originals (`02_Original_Answers.md`). They are the input for **Artifact 6 — System Architecture Document**.

No owner names are recorded.

### Review decisions
| Q | Decision |
|---|---|
| 6.1 | My correct points and the AI's merged; the work leaves the request; my split into parts kept as the worker's code organisation |
| 6.2 | AI answer approved (I asked for it); the acknowledgement is synchronous |
| 6.3 | My correct points and the AI's merged; model calls and log collection moved out of the API |
| 6.4 | My answer and the AI's merged; the worker asks the executor for production changes |
| 6.5 | My answer and the AI's merged |
| 6.6, 6.7, 6.8 | My answer and the AI's merged; named a modular monolith |
| 6.9, 6.14, 6.15, 6.19 | My names kept, with the AI's details |
| 6.10, 6.11, 6.13 | AI names approved (I asked for better names) |
| 6.12 | AI answer approved; the model gateway, not MCP |
| 6.16 | AI answer approved; the diagnosis reviewer, not testing or the human |
| 6.17 | AI name approved; my testing points kept |
| 6.18 | AI answer approved (not answered) |
| 6.20 | My answer and the AI's merged |
| 6.21 | AI answer approved; object storage, not PostgreSQL |
| 6.22 | My answer and the AI's merged; the timeline I remembered is R-44 |
| 6.23, 6.24, 6.26, 6.32 | My answer and the AI's merged |
| 6.25 | My answer and the AI's merged |
| 6.27 | My correct points and the AI's merged; Tinker replaced; a large and a small model on both Anthropic and OpenAI, same-size failover |
| 6.28 | My answer, with the AI's name for it |
| 6.29 | AI answer approved; BM25 first |
| 6.30, 6.31, 6.33 | My answer and the AI's merged |
| Candidate stack | My views and the AI's merged; Tinker replaced by OpenAI |
| 6.34 | My answer and the AI's merged |
| 6.35 | AI answer approved; Temporal is a box, not the arrows |
| 6.36 | My drawing kept; "MCP" dropped |
| 6.37 | My correct points and the AI's merged; no arrow from the sandbox to the dispatcher |
| 6.38 | My shapes idea kept; logical modules are code folders |
| 6.39 | My answer and the AI's merged |

---

## A. Decompose the System

### Q6.1 The team implements the entire incident lifecycle inside one Python function. An investigation takes 10 minutes, and the HTTP request times out. How should responsibilities be separated to avoid keeping the request open?
- The caller sends the incident through the HTTP API and waits for the reply. The whole investigation (evidence and everything) takes 10 minutes, the request has a time-out limit of seconds, and everything is wrapped inside one function, so it times out.
- The fix is **not doing the work inside the request**:
  1. The API receives the incident, checks it, saves it and **answers immediately** with an incident ID ("got it").
  2. A **background worker** runs the investigation separately.
  3. The caller checks progress later (`GET /incidents/{id}`) or gets notified.
- The investigation has a lot of parts that do different, different things, so each part gets its own file: fetching the incident, gathering evidence, diagnosis, testing, the sandbox. That's how the worker's code is organised.

### Q6.2 The API needs to acknowledge an incident immediately, but investigation requires several minutes. Which operations should happen synchronously and which should happen asynchronously?
- **Synchronous**: inside the request, the quick "got it" the caller waits for (D-38: p95 ≤ 5 s):
  1. authenticate the caller
  2. validate the incident
  3. duplicate check (R-25)
  4. save the incident record
  5. start the background work
  6. return the incident ID
- **Asynchronous**: everything else, in the background: priority, notifications and the initial message, evidence collection, model calls, diagnosis, sandbox tests, waiting for approval, execution and verification.

### Q6.3 The API process currently receives requests, collects logs, calls models and executes patches. How would you separate its responsibilities?
- The API is there to say "okay, do it" and pass the work on. It doesn't wait for the work to complete.
- Collecting logs takes a lot of time, so it isn't the API's job; model calls take seconds to minutes, so they aren't either. And the API is never used for executing patches, even if it could.
- The separation:

| Part | Responsibility |
|---|---|
| **API** | Receive, validate, record, start the investigation, show status and the timeline, accept approvals |
| **Worker** | Evidence collection through the read-only connectors (D-30), model calls through the model gateway, diagnosis, writing fixes |
| **Sandbox runner** | Runs the generated code in the isolated sandbox |
| **Executor** | The only part that writes to production (R-52) |

- The model doesn't collect logs: it has no access to anything (R-45, R-46). The connectors collect, and the model reads a masked copy.

### Q6.4 Several investigations need to run independently while the API continues accepting new requests. What should a background processing component be responsible for?
The background processing component (the worker) does the actual work while the API only says "okay, do it":
- the actual investigations: collecting evidence, making the diagnosis, writing the fixes, running the sandbox tests, verifying recovery
- taking work from the priority queue within the 10 slots, one kept for P0 (R-43, D-42)
- a checkpoint after every step, resuming after a crash (R-38)
- timeouts and retry limits (R-42, D-46, D-47)
- handing off when stuck, and recording every step
- for a production change, it **asks the executor**; it doesn't hold production access itself (R-52)

### Q6.5 The team proposes creating a separate deployable service for every module. What operational problems could this introduce?
- One thing fails in one component and the error shows up in another, so you check this one while the error actually came from that one.
- It's hard to manage:
  - every call between parts becomes a network call that can fail or be slow
  - many things to deploy, version and keep compatible
  - debugging needs tracing across services
  - keeping data consistent across services is hard
  - more infrastructure and cost
  - one person runs all of it
- Already decided: no microservices in v1 (D-10).

### Q6.6 A growing application contains many unrelated responsibilities inside a single codebase. How could the code be organized without introducing distributed service complexity?
A **modular monolith**:
- a different folder for each module, with different files for each operation inside it, so getting to a particular component is very easy
- each module offers a small public interface; no module reaches into another module's internals
- shared types live in one shared module
- an import-rule check enforces these boundaries automatically

### Q6.7 A small engineering team wants to deploy its initial platform quickly while retaining clear module boundaries. Which architectural approach would support this?
- A **modular monolith**: one codebase and one deployment, with the code split into modules as in Q6.6 (D-9, D-10).
- The module boundaries are clear, and the first version is easy to deploy.
- A module is split out later only if measurements show a need.

### Q6.8 The API and background processing systems need different runtime behavior, but share domain logic and database contracts. How could they run as separate processes while sharing one codebase?
- A clear boundary between them: the API ones on one side, the background processing on the other, and the things they share in the middle. Three folders: `api`, `worker` and `shared`.
- The same codebase has **separate entry points** (separate start commands: `api`, `worker`), packaged the same way and started as **separate processes**.
- Each process has its own settings: request timeouts for the API, concurrency for the worker.
- Both use the same domain code and database models from `shared`.

## B. Component Identification

### Q6.9 An external monitoring system detects an incident. Which component should receive and validate the incoming incident?
**Incident receiver.** It authenticates the caller, validates the incident, runs the duplicate check and records it.

### Q6.10 The platform needs to preserve incident information across restarts. Which component should manage persistent incident records?
**Incident record store.** It keeps the incidents, their stages and stage history (D-28), evidence references and the append-only record (R-53), so everything survives restarts.

### Q6.11 An investigation needs to resume after a worker crashes. Which component should manage durable workflow progress?
**Investigation orchestrator.** It runs the steps in order and saves the information after every step. After a crash it catches up that information, gets the context and resumes from the part where it crashed (R-38).

### Q6.12 The agent needs to communicate with multiple AI providers. Which component should own model inference requests?
**Model gateway.** Every model call goes through it: the primary and backup providers, the large and small models, retries, timeouts, and masking before anything leaves (D-13, D-47, R-49).

### Q6.13 Engineers have internal runbooks that the AI needs during investigations. Which component should retrieve relevant knowledge?
**Knowledge retriever.** It finds the relevant runbooks (what engineers did at that point of time) and past incidents.

### Q6.14 The platform needs to collect logs and metrics from customer applications. Which component should coordinate evidence collection?
**Evidence collector.** It coordinates the read-only connectors (D-30), which hold the credentials and translate every tool's data into the common format.

### Q6.15 The agent has collected evidence and needs to identify possible causes. Which component should generate diagnoses?
**Root cause finder.** It compares the collected evidence with the history and ranks the possible causes (the hidden states, R-28), each tied to its evidence and probability.

### Q6.16 A diagnosis needs independent review before becoming an actionable recommendation. Which component should evaluate it?
**Diagnosis reviewer.** A separate check before any fix is written:
- does every claim cite real evidence
- do the probabilities follow the rules
- are the other causes ruled out

It isn't the testing (Q6.17) and isn't the human (Q6.18).

### Q6.17 AI-generated code needs to be executed against a test suite. Which component should own this operation?
**Sandbox test runner.** It runs the code in the isolated sandbox (R-54) and tests it from different angles: is the error really solved, and is nothing else broken. Deterministic code decides pass or fail with tests the model can't change (the verifier, R-52).

### Q6.18 A production repair requires human authorization. Which component should manage approval?
**Approval service.** It handles the second factor, checks the approver is the owner or on-call, stores the fingerprint of the exact change, and runs the approval timers (R-48, D-48).

### Q6.19 An approved action needs to modify an external system. Which component should execute that operation?
**Production executor.** It is the only part with write access to production (R-52). CI/CD is the organisation's pipeline that the executor uses (R-34).

### Q6.20 A repair has been applied, but its effectiveness is unknown. Which component should independently verify recovery?
**Recovery verifier.** After the change, it monitors production: the alert's own signals and synthetic requests over the 15-minute window (R-5, R-35, D-49), ending in recovered / not recovered / can't tell.

### Q6.21 Large logs, diffs and test outputs exceed the practical size of database records. Where should these artifacts be stored?
In an **artifact store** (object storage). PostgreSQL keeps only a link and a hash of each file, so the record proves the file wasn't changed.

### Q6.22 Engineers need to understand whether the AI SRE platform itself is healthy. Which component should collect and expose platform telemetry?
**Platform health monitor.**
- It uses the timelines decided earlier: **R-44 performance bands**, with early / ideal / late per step and class, recalculated on live data, showing where the platform is slow and when it needs maintenance.
- Plus uptime, queue length, latency, model errors and cost.

## C. Technology Selection

### Q6.23 The platform needs to expose HTTP endpoints and validate incoming requests. Which Python framework would satisfy these requirements?
**FastAPI**, with **Pydantic** for validation. FastAPI is built on Pydantic, so every request is checked against its shape before the code runs.

### Q6.24 The system stores structured incident records and transactional state. Which database technology should be evaluated?
**PostgreSQL** (D-53): transactions, structured records, mature.

### Q6.25 Multiple engineers modify database schemas over time. How should schema changes be tracked and applied safely?
- Tracked in **Git**: each change is a numbered **migration script** (Alembic).
- Applied safely:
  - tested on a copy of the database first
  - the database is backed up before it's applied (D-43)
  - changes are written so the old code still works while the update rolls out

### Q6.26 Investigations can take several minutes or hours, and must survive process crashes. Which workflow technology supports this requirement?
**Temporal.** It allows complex workflows and gives what R-38, R-43 and D-48 need: resume after a crash, retries with limits, timers and "wait for approval". It can use the same PostgreSQL server, and it's one extra process, not microservices.

### Q6.27 The platform needs to communicate with multiple model providers. Which providers should be supported initially?
- v1 uses external models (D-11). **Anthropic is the primary, OpenAI the backup** (D-13).
- **Both providers use the same split:** a large model for big reasoning tasks, and a smaller, cheaper model for small tasks, because several short tasks should be done cheaply.
- **If the primary fails, each task goes to the same-size OpenAI model:** a big task to OpenAI's large model, a small task to OpenAI's smaller model.
- **Tinker isn't used in v1:** it's a service for training and fine-tuning models, and v1 uses an existing general model (D-11). It comes in only when D-11's condition is met.

### Q6.28 Different providers expose different request and response formats. How should the platform hide these differences?
- Build something around each provider, because they behave differently: an **adapter per provider inside the model gateway**, one around Anthropic and one around OpenAI, so they both come to one particular behaviour.
- The platform uses one request and response format inside; each adapter translates it for its provider.
- OpenAI isn't made to behave like Anthropic; both are made to behave like the platform's format.

### Q6.29 The agent needs access to internal runbooks. Which retrieval strategy would be appropriate for the first implementation?
- **BM25** keyword search. RAG is the overall pattern (retrieve, then give it to the model); BM25 is the retrieval inside it.
- Runbooks and incidents depend on exact strings like `PAYMENT_PROVIDER_URL` and error codes, which keyword search finds best. The runbook set is small, and BM25 needs no embedding model and no vector database.
- Vector search is added only if testing shows BM25 is missing relevant documents.

### Q6.30 AI-generated code needs to be executed in an isolated environment. Which execution isolation approach should be used?
- A **sandbox**: a disposable, hardened container with exactly the R-54 settings (no network or an allowlist, fake credentials, no host files, a non-administrator user, CPU, memory and time limits, destroyed after each test), plus a read-only filesystem.
- A stronger runtime (gVisor, or a micro-VM) where the host supports it, because a container shares the host's operating-system core (A-31).

### Q6.31 The platform needs to expose metrics and dashboards. Which observability technologies should be considered?
- **OpenTelemetry** in the code (D-32), **Prometheus** for metrics, **Grafana** for dashboards.
- Grafana is an internal dashboard for watching the platform's own health, not the product's user interface, so D-8 still holds.

### Q6.32 Engineers need to run the entire system locally without deploying every component independently. How should the development environment be assembled?
**Docker Compose**: one file and one command start the API, worker, executor, PostgreSQL, Temporal, the artifact store, Prometheus and Grafana in Docker containers, already connected.

### Q6.33 The team is considering additional technologies that introduce operational overhead. Which technologies should be avoided initially, and what evidence would justify introducing them later?
Technologies not needed in v1 are avoided; simple technologies are worth it for v1.

| Avoid in v1 | Evidence that would justify it later |
|---|---|
| Kubernetes | Measured incident volume or deployment needs (D-9) |
| Microservices | A part that needs to scale or deploy separately (D-10) |
| Message brokers (e.g. Kafka) | Queue load beyond what Temporal and PostgreSQL handle |
| Vector database | Retrieval misses in testing |
| A separate cache (e.g. Redis) | A measured slowdown |
| Fine-tuning (e.g. Tinker) | D-11's condition is met |

### Candidate stack
| Responsibility | Candidate | Decision |
|---|---|---|
| Backend API | FastAPI | Accept |
| Validation | Pydantic | Accept |
| Database | PostgreSQL | Accept |
| ORM | SQLAlchemy | Accept |
| Migrations | Alembic | Accept |
| Workflow engine | Temporal | Accept |
| Model providers | Claude and Tinker | **Replace:** Anthropic (primary) and OpenAI (backup), each with a large model for big reasoning tasks and a smaller, cheaper model for small tasks; on failure each task goes to the same-size OpenAI model |
| Retrieval | BM25 | Accept |
| Execution | Restricted sandbox | Accept, as a hardened disposable container (R-54) |
| Metrics | Prometheus | Accept |
| Dashboard | Grafana | Accept, for internal platform health only |
| Tracing | OpenTelemetry | Accept (D-32) |
| Development environment | Docker Compose | Accept |
| Dependency management | uv | Accept |

## D. Architecture Views

### Q6.34 A new engineer joins the project and cannot understand how the platform's major components communicate. How would you represent the complete architecture visually?
- Not one diagram but several, from top to bottom, like storytelling. This is the **C4 model**:
  1. **Context:** a very high-level diagram: the platform and what's around it (monitoring, engineers, model providers, the pipeline).
  2. **Containers/processes:** the more detailed version: the processes that run and how they talk.
  3. **Components:** the very detailed one: the modules inside each process.
- Every component has a short box on why it's there, so a new engineer starts from the very top and goes to the bottom, understanding why each and every component was introduced.

### Q6.35 The API, PostgreSQL and Temporal each have different responsibilities. How would you represent their communication and dependencies in an architecture diagram?
- Temporal is a **box**, a separate process, not the arrows. Every box is a process, and every arrow is labelled with what it does:
  - API → PostgreSQL: "saves incident"
  - API → Temporal: "starts investigation"
  - Worker ↔ Temporal: "takes the next step, reports the result"
  - Worker → PostgreSQL: "writes evidence and stages"
  - Temporal → its own database: "saves workflow progress"
- PostgreSQL is for saving information; Temporal is the orchestration; the API gives the requests.

### Q6.36 The agent needs to communicate with a model gateway, which communicates with multiple model providers. How would you represent this relationship?
- The agent, one arrow to the model gateway box, and from the gateway arrows to the provider boxes: Anthropic (primary) and OpenAI (backup), each with its large and small model.
- The backup arrow is labelled "only on failure, same-size model".
- The agent sends one request and never connects to a provider directly.

### Q6.37 The sandbox must never directly authorize production actions. How would you represent the relationship between sandbox, approval service and trusted dispatcher?
- The process flow: tests pass in the sandbox → the approval service. Tests fail → back to the diagnosis or the code with the context of why it failed. Approval yes → the trusted dispatcher (the production executor). Approval no → back to the investigation or the fix, depending on the reason.
- The architecture point: there is **no arrow from the sandbox to the dispatcher at all**:
  - the sandbox only produces test results, which go to the verifier and the record
  - the dispatcher accepts only a valid approval plus the matching fingerprint (R-48)
  - the sandbox sits inside an "untrusted" dashed boundary (D-56)

### Q6.38 The architecture contains logical modules and independently deployed processes. How would you distinguish them visually and explain their deployment boundaries?
- **Logical modules** are the code folders inside one program (incident receiver, evidence collector, root cause finder…). **Deployed processes** are what actually runs: the API, worker, executor, sandbox, PostgreSQL and Temporal.
- Different shapes: processes as large boxes, modules as smaller boxes inside them, with a short note on top of what each does.
- The process box edge is the deployment boundary: everything inside it is deployed and restarted together.

### Q6.39 Some components process untrusted code or hold production credentials. How would you identify which components need separate security boundaries?
A component gets its own security boundary if it passes any of three tests:
1. **Runs or reads untrusted code or data:** the sandbox, the model gateway, the evidence collector. Untrusted logs go through the masking layer before the model uses them.
2. **Holds credentials:** the connectors (read) and the executor (production write).
3. **Can change production:** the executor only.

The agent itself works inside boundaries: read-only tools, no credentials, no power to act (D-56).
