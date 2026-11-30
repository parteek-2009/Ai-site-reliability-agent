# Artifact 13 — Complete Implementation Plan

### AI Site Reliability Agent · Layer 13 — Implementation Planning and Delivery

> **How do we build it?**

| | |
|---|---|
| **Built from** | Artifacts 1 to 12 (`Artifacts/Artifact_01_Product_Requirements_Document.md` … `Artifacts/Artifact_12_Reliability_and_Evaluation_Specification.md`) |
| **Source answers** | `Question_Answer_Workflow/Layer_13/04_Final_Answers.md` |
| **Conversation log** | `Question_Answer_Workflow/Layer_13/05_Conversation_Log.md` |
| **Author** | Parteek |
| **Agent used** | Claude only (from my past experience, Claude has been better in a lot of things) |

The architecture is complete, so this artifact turns it into a plan that can be built step by step. **Every milestone ends in something that can be watched working on Incident A**, not in a list of ticked tasks.

**The v1 reference** is the MVP (D-15) plus Incident A: v1.8.0 changes `PAYMENT_PROVIDER_URL` (missing `https://`), so `/checkout` returns 500. The platform receives and groups the alert, brings the evidence together, ranks the causes, confirms the cause with a sandbox rollback, gets a human's approval, rolls back, and verifies recovery. Everything else is built after that path works.

| Part | Question it answers | Sections |
|---|---|---|
| **The shape** | Where does everything live, and what depends on what? | 13.1 – 13.3 |
| **The order** | What is built when, and what does each step need? | 13.4 – 13.6 |
| **The proof** | How is each step shown to work? | 13.7 – 13.10 |
| **The guard rails** | What can go wrong, and where does a human stop the work? | 13.11 – 13.12 |

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    M0["M0<br/>Foundation"]:::step --> M1["M1<br/>Intake and record"]:::step
    M1 --> M2["M2<br/>Investigation<br/>and diagnosis"]:::agent
    M2 --> M3["M3<br/>Restore test"]:::check
    M3 --> M4["M4<br/>Approval, execution<br/>and verification"]:::human
    M4 --> M5["M5<br/>Reliability<br/>and release"]:::good

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

---

## 13.1 Repository structure

**Answers:** Q13.1 – Q13.9, Q13.11, Q13.12

One codebase, a modular monolith (D-57). **One folder per component** from D-58, with **one file per job** and a small public interface. Folders follow components, not pipeline stages, because masking, connectors and the model gateway are used by several stages (R-133).

### Component folders

| Folder | What lives there | Runs in | Built in |
|---|---|---|---|
| `shared` | common contracts (Pydantic models, one file per object family) and settings | every process | M0 |
| `intake` | the incident receiver | API | M1 |
| `records` | the incident record store, database models mapped to the contracts | API, worker | M1 |
| `workflows` | Temporal workflows and the only Temporal client | worker; the API only signals | M1 |
| `connectors` | read-only connectors | worker | M2 |
| `masking` | the masking layer | worker | M2 |
| `gateway` | the model gateway core and `adapters/`, one file per provider | worker | M2 |
| `agent` | the coordinator, the code that runs the skills, the critic | worker | M2 |
| `retrieval` | ingestion, index revisions, search | worker; ingestion as a command | M2 |
| `sandbox` | the launcher and the trusted harness | the sandbox host only | M3 |
| `approval` | the approval service | API, worker | M4 |
| `executor` | the dispatcher | executor process only | M4 |
| `verifier` | the recovery verifier | worker | M4 |
| `observability` | the platform's own telemetry | every process | M0 onward |

### At the root

| Folder or file | What lives there |
|---|---|
| `prompts/` | system prompts and `skills/`, one folder per skill (instructions, output schema, allowed tools), each with a version ID (R-101) |
| `evals/` | `datasets/` (versioned, development and held-out parts), `answer_keys/` (read only by the scorer, R-129), `harness/`, `scorers/`, `suites/` |
| `tests/` | unit, integration, workflow, contract, security and fault-injection tests |
| `migrations/` | numbered Alembic migrations (R-57) |
| `fixtures/` | Incident A, B and C with their history, and the recorded model answers |
| the Compose file, `pyproject.toml`, `uv.lock`, the Python version file, `.env.example` | the reproducible environment (13.3) |

### Three processes, three entry points

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    subgraph API["API process"]
        A1["intake"]:::step ~~~ A2["records"]:::step ~~~ A3["approval<br/>(decisions in)"]:::human
    end
    subgraph WRK["Worker process"]
        W1["workflows"]:::step ~~~ W2["agent + gateway"]:::agent ~~~ W3["connectors, masking,<br/>retrieval"]:::step ~~~ W4["verifier"]:::check
    end
    subgraph SBX["Sandbox host"]
        S1["launcher +<br/>trusted harness"]:::check
    end
    subgraph EXE["Executor process"]
        E1["dispatcher<br/>(the only production<br/>credentials)"]:::bad
    end
    SH["shared/contracts"]:::step
    API -- "outbox → start,<br/>signals" --> WRK
    WRK -- "sandbox task queue" --> SBX
    WRK -- "executor task queue,<br/>after approval" --> EXE
    SH -.-> API
    SH -.-> WRK
    SH -.-> EXE

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style API fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style WRK fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style SBX fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style EXE fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
```

### The rules that keep it apart

| Rule | What it means | Source |
|---|---|---|
| Contracts are shared by import | `shared/contracts` is imported as a package, never reached by paths; database tables are mapped to it, so a table change doesn't change the API's shape | D-59, D-69 |
| One Temporal owner | the API saves the incident with an outbox row; the outbox dispatcher starts the workflow; the API only signals | R-66, R-72, R-76 |
| One provider at a time | the gateway sends a request to the primary, then the backup, never to all models | D-13, R-89, R-97 |
| Skills in one place | versioned, tested on fixtures, bundled and rolled back together | R-101, R-132 |
| The sandbox is isolated by where it runs | disposable containers on its own host, its own task queue, a read-only harness, on the boundary list's "never" side | R-105, R-107, R-110, R-73 |
| Imports go one way | nothing in `sandbox/` or `agent/` imports the executor; an import-boundary check in CI enforces it | R-60 |
| The verifier watches from outside | platform code reading production through read-only connectors and synthetic requests, never inside the application | R-117, R-52 |
| Answer keys apart | only the scorer reads them | R-129 |

### Configuration, secrets and credentials

| Tier | Examples | Where it lives |
|---|---|---|
| Configuration | timeouts, limits, thresholds | versioned files per environment, in Git, never secret |
| Secrets | model provider keys, connector credentials | a local `.env` that Git ignores (`.env.example` shows names only); injected from the secret store in deployment; fake values in tests (R-49) |
| Production write credentials | the pipeline token | only the executor process; the API and the worker never load them (R-52) |

A secrets scan before every commit and in CI blocks any commit that contains a key (R-134).

### Prompt versions

Every prompt and skill file has a version ID, recorded with every incident and model request (R-92). A change is tested on fixtures, then activated by switching the active bundle pointer (R-132); running investigations keep their version. Going back is a revert or a pointer switch. **Commits are never deleted**, because old investigations must still point to the exact prompt they used (R-101).

---

## 13.2 Dependency graph

**Answers:** Q13.49, Q13.50

Each milestone needs the one before it, and each dependency has its reason.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    C["Contracts<br/>shared/contracts"]:::check
    M0["M0 Foundation<br/>skeleton, Compose, CI,<br/>migration, fixtures"]:::step
    M1["M1 Intake and record<br/>receiver, record, outbox,<br/>workflow, notifier"]:::step
    M2a["M2 Connectors<br/>and masking"]:::step
    M2b["M2 Gateway<br/>and adapters"]:::agent
    M2c["M2 Coordinator, skills,<br/>critic (fake model first)"]:::agent
    M2d["M2 Retrieval<br/>(BM25, at the end)"]:::agent
    M3["M3 Sandbox<br/>rollback test"]:::check
    M4["M4 Approval, executor,<br/>verifier"]:::human
    M5["M5 Drills, production<br/>monitoring, baseline, gates"]:::good

    M0 --> C
    C --> M1
    M1 --> M2a
    C --> M2b
    M2a --> M2c
    M2b --> M2c
    M2c --> M2d
    M2c --> M3
    M3 --> M4
    M4 --> M5
    M2d --> M5

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

| Milestone | Needs | Why | What it unblocks |
|---|---|---|---|
| M0 | — | nothing can be built or tested without the environment, CI and the contracts | everything |
| M1 | M0 | an incident must exist and be recorded before anything can investigate it | M2 |
| M2 | M1 | evidence and a diagnosis need an incident and a running workflow | M3 |
| M3 | M2 | the sandbox rollback test needs a diagnosed cause to confirm (R-19) | M4 |
| M4 | M3 | an approval needs a tested action; execution needs an approval (R-2); execution needs verification (R-5) | M5 |
| M5 | M4 | drills, the baseline and the release gates need the whole path working | release |

### Finding parallel work

- **Contracts first.** Once `shared/contracts` is fixed, everything that depends only on the contracts is built in parallel, each with fakes for the others. In M2: the adapters, the connectors, masking and the Bayes coordinator.
- **Two tasks are parallel** if neither needs the other's output **and** they don't touch the same files.
- Working solo, "parallel" means separate Claude sessions or a clean order of work. Each such task is marked in 13.5.

---

## 13.3 Technology versions to verify

**Answers:** Q13.13 – Q13.17, Q13.19 – Q13.21

The exact versions are pinned at M0 in `uv.lock` and the Compose file, and checked against what each decision depends on.

| Technology | Decision | What to verify | Verified at |
|---|---|---|---|
| Python | D-2 | one pinned version in the Python version file, supported by every package below | M0 |
| uv and `uv.lock` | D-66 | a lock made on Windows installs the same on Linux CI and in the images (A-53) | M0 |
| Docker and Docker Compose | D-66 | the development machine runs them (A-55); pinned images with health checks start with one command (A-34) | M0 |
| FastAPI with Pydantic | D-59 | Pydantic version used by the contracts and FastAPI together | M0 |
| PostgreSQL, SQLAlchemy, Alembic | D-60 | the first migration runs up from empty; partial unique indexes and `SKIP LOCKED` work (R-65, R-66) | M0, M1 |
| Temporal server and Python SDK | D-61 | signals, the time-skipping test environment, worker versioning or version markers, replay tests (A-39) | M0, M4 |
| S3-compatible object storage | R-59 | runs beside the platform (A-32) | M0 |
| OpenTelemetry, Prometheus, Grafana | D-65 | the Temporal interceptor carries the trace from the API into activities (A-50) | M2 |
| Anthropic and OpenAI SDKs and model snapshots | D-62 | the exact models per size class; stop reason and usage on nearly every call (A-42); fallback to the same size (R-97) | M2 |
| Sandbox runtime | D-64 | network-free disposable containers on the sandbox host (A-31); a stronger runtime if the host supports it | M3 |
| Ruff | D-108 | one rule set in `pyproject.toml`, the same in pre-commit and CI | M0 |
| Type checker (mypy or pyright) | D-108, D-111 | strict mode passes on `shared/contracts`, `executor`, `approval`, `verifier` | M0 |
| pytest, pytest-asyncio, testcontainers | D-108 | markers `unit`, `integration`, `paid`, `security`, `eval`; a real PostgreSQL per test run | M0 |
| GitHub Actions | R-136 | the free CI minutes are enough (U2) | M0 |

### The reproducible environment (R-135)

| Part | Rule |
|---|---|
| Python packages | `uv.lock` with exact versions and hashes, committed; installs are frozen (they fail instead of quietly updating); CI fails if the lock is out of date; images are built from the same lock; upgrades are their own reviewed commit |
| Dev tools | a separate dev group, not in the production image |
| Services | one Compose file with pinned images and health checks: PostgreSQL, the Temporal server and its UI, object storage, and the observability stack behind a profile |
| Addresses | each service is found by host and port from `.env`, never by paths on the machine |
| One command | installs the packages, starts the services, seeds the data and runs Incident A |
| Fakes | fake monitoring (sends the Incident A alert), fake connectors (fixture logs, metrics, the v1.8.0 deploy record), a fake pipeline, a fake notification channel, a fake model with recorded answers |

A new engineer runs the whole platform with one command, with no real accounts, no cost and no production access.

---

## 13.4 Milestones M0-M5

**Answers:** Q13.10, Q13.38 – Q13.47

The milestones replace the provisional M1–M5 of D-50 (D-107). Each ends in one observable outcome on Incident A.

| Milestone | Builds | Ends with (the demo) |
|---|---|---|
| **M0** Foundation, no AI | folder skeleton and the three entry points; lockfile and Compose; contracts for the incident and the event; the first migration; config and secrets loading; CI; `/livez` and `/readyz`; structured logs; **the Incident A fixture with its history** (without good history the Bayesian logic gets messed up, A-1, A-19) | one command starts everything, CI is green, the fixture and its history load |
| **M1** Intake and record, no AI | the receiver (FR-3), duplicates (FR-2, R-65), the record with its first event and outbox row (R-66), the workflow started by the outbox (R-72), the notifier and the initial message (R-7), the timeline in the CLI (FR-15), the recent-deployment check (R-24), a **scripted diagnosis stub** | the Incident A alert sent 5 times becomes **one** incident; the owner gets the initial message within 60 s naming `/checkout` 500 and the recent v1.8.0 deployment; the events endpoint shows every step in order; the workflow shows in the Temporal UI; killing the API mid-way loses nothing |
| **M2** Investigation and diagnosis | connectors and masking (NFR-8); the coordinator (information gain per cost, Bayes update, threshold, stopping, R-81, R-27); the skills and the critic (R-86); the tool registry with read tools only (R-82); **a fake model first, then the real providers** through the gateway (D-62); **retrieval at the end**, after Incident A passes without it (D-63) | from the alert and the history, the ranked causes with evidence: Incident A diagnosed as the `PAYMENT_PROVIDER_URL` change, Incident C escalated (FR-6, FR-8) |
| **M3** Restore test | the sandbox launcher and the trusted harness (R-107 – R-111); **the rollback test only** for v1 | the sandbox reproduces the 500 on v1.8.0 and returns 200 after the rollback, confirming the cause (R-19, FR-1) |
| **M4** Approval, execution and verification | the review package (R-112), approve or reject in the CLI (D-8), the authority check (R-48, R-113), the timers (D-48); the dispatcher with the rollback and config-revert action types only (R-114), the idempotency ledger (R-115), the kill-switch (R-125); the verifier (R-117) | an approved rollback through the pipeline, then "recovered" from the verifier (FR-13) |
| **M5** Reliability and release | crash and restore drills (R-127); production monitoring: alerts, dashboards, stall detection, self-observability (R-120, R-121); the baseline run on the frozen suite; the release gates (13.12) | every release gate passes; the time and cost comparison against my manual run |

### What the model does, and what the code does

| The model (an LLM or SLM) | The coordinator code |
|---|---|
| reads raw logs and text into structured evidence | chooses the next evidence by information gain per cost |
| proposes hypotheses with reasons | runs the Bayes update |
| explains the results in simple language | checks the threshold and decides when to stop |

The maths is deterministic code, not the model (R-81). That's why M2 first runs with a fake model with recorded answers: it proves the coordinator before any real model is involved.

### When each capability comes in

| Capability | Milestone | Why then |
|---|---|---|
| The core system without AI | M1 | the plumbing has to work before anything can investigate |
| Model providers | M2 | without a model there's no real diagnosis to test, and M3 needs one |
| Agent capabilities | M2 | deciding what to investigate next is the coordinator's job |
| Retrieval | the end of M2 | first the information is passed in manually; Incident A must pass without runbooks, then BM25 must keep or improve it |
| Sandbox | M3 | it confirms the cause, so it comes right after diagnosis |
| Human approval | M4 | no write without approval (R-2) |
| Write execution | M4, right after approval | with the ledger and the kill-switch, never later |
| Recovery verification | M4 | no write is complete without verification (R-5) |
| Platform health | M0 onward | each milestone adds its own metrics and traces as it's built |
| Production operational monitoring | M5 | before release; it runs beside the platform, never inside its logic |
| Frozen evaluation suite | frozen at the end of M4, baseline run in M5 | once the full path works; before that it grows freely |

**Freezing the suite:** a new model or prompt is only "better" if it scores better **on the same fixed test set**. Frozen means the set and its answers stop changing (R-129), so a moved score comes from the change, not from the test. After the baseline run, every change is compared against it (R-132).

---

## 13.5 Task breakdown

**Answers:** Q13.10, Q13.50

Tasks marked **∥** can run in parallel once the task they need is done.

| Milestone | Task | Needs | Parallel |
|---|---|---|---|
| M0 | the folder skeleton and three entry points | — | |
| M0 | `pyproject.toml`, `uv.lock`, the Python version | — | ∥ |
| M0 | the Compose file with health checks | — | ∥ |
| M0 | contracts for the incident and the event | skeleton | |
| M0 | the first migration | contracts | |
| M0 | config and secrets loading, `.env.example`, the secrets scan | skeleton | ∥ |
| M0 | CI: Ruff, the type checker, pytest, the lock check, the boundary check | skeleton | ∥ |
| M0 | `/livez`, `/readyz`, structured logs | skeleton | ∥ |
| M0 | the Incident A fixture with its history | — | ∥ |
| M1 | the receiver with validation and duplicates | M0 | |
| M1 | the record store, its first event and the outbox row in one transaction | M0 | ∥ |
| M1 | the outbox dispatcher and the incident workflow | record store | |
| M1 | the recent-deployment check and the scripted diagnosis stub | workflow | |
| M1 | the notifier and the initial message (fake channel) | workflow | ∥ |
| M1 | the events endpoint and the CLI timeline | record store | ∥ |
| M2 | read-only connectors over the fixtures | M1 | ∥ |
| M2 | the masking layer | contracts | ∥ |
| M2 | the gateway core and both adapters | contracts | ∥ |
| M2 | the coordinator with a fake model | contracts | ∥ |
| M2 | the skills and the critic | coordinator, gateway | |
| M2 | real providers behind the gateway | adapters, contract tests | |
| M2 | BM25 retrieval over sample runbooks | Incident A passing without it | |
| M3 | the launcher and the trusted harness on the sandbox host | M2 | |
| M3 | the Incident A rollback test | launcher | |
| M4 | the review package and approve or reject in the CLI | M3 | ∥ |
| M4 | the authority check with a fake identity provider | contracts | ∥ |
| M4 | the dispatcher, the ledger and the kill-switch with the fake pipeline | M3 | ∥ |
| M4 | the verifier | connectors | ∥ |
| M4 | the evaluation suite frozen | the full path | |
| M5 | worker-crash, restore and fault-injection drills | M4 | ∥ |
| M5 | production monitoring and alerts | M4 | ∥ |
| M5 | the baseline run and the release gates | the frozen suite | |
| M5 | the manual time and cost comparison | M4 | ∥ |

---

## 13.6 File ownership

**Answers:** Q13.53, Q13.57

No person owns a file; each folder is owned by **one component and one process**, and has a review level. "Safety" folders are never merged on a green CI alone (R-141).

| Folder | Owning component | Process | Review level |
|---|---|---|---|
| `shared/contracts` | contracts | every process | safety: a breaking change needs a Decision Log entry (D-75) |
| `intake`, `records` | incident receiver, record store | API, worker | normal; **safety** for migrations that touch append-only tables (R-63) |
| `workflows` | investigation orchestrator | worker | normal, plus replay tests (R-79) |
| `connectors` | read-only connectors | worker | normal |
| `masking` | masking layer | worker | **safety** |
| `gateway` | model gateway | worker | normal |
| `agent` | coordinator, skills runner, critic | worker | normal |
| `prompts/` | versioned prompts and skill files | — | normal, tested on fixtures before activation |
| tool registry | the tool registry and its write tools | worker | **safety** (R-82) |
| `retrieval` | knowledge retriever | worker | normal |
| `sandbox` | launcher, trusted harness | sandbox host | **safety** |
| `approval` | approval service | API, worker | **safety** |
| `executor` | dispatcher | executor | **safety** |
| `verifier` | recovery verifier | worker | normal |
| the boundary list, the never list, the release gates | policy | — | **safety** |
| secrets handling, `.env.example` | settings | every process | **safety** |
| `evals/answer_keys` | scorer | — | safety: read only by the scorer |

**A safety review**, working solo, is a written checklist per change plus a Claude review, recorded in the pull request.

---

## 13.7 Testing commands

**Answers:** Q13.18, Q13.21, Q13.22, Q13.24 – Q13.29, Q13.31 – Q13.36

### The CI pipeline (R-136)

Cheap checks first, so most problems are caught in seconds. Merging is blocked unless every required check passes (branch protection), even when working solo. If a test fails, CI shows exactly which one. A flaky test is fixed or quarantined, never re-run until green.

| Order | Check | Command | When |
|---|---|---|---|
| ① | format and lint | `ruff format --check` and `ruff check` | every push |
| ② | type check | the type checker on the whole codebase, strict on the safety modules | every push |
| ③ | lock and secrets | `uv lock --check` and the secrets scan | every push |
| ④ | unit tests | `pytest -m unit` | every push |
| ⑤ | integration tests | `pytest -m integration` with the Compose services | every push |
| ⑥ | import boundaries | the import-boundary check | every push |
| ⑦ | security suite | `pytest -m security` | every push |
| ⑧ | evaluation suite | `pytest -m eval` | nightly and before release |
| ⑨ | paid tests | `pytest -m paid` with a test key | nightly and before release, only when asked |

### Offline and paid tests (R-137)

- Paid tests carry the `paid` marker and are **skipped by default**; they never run on every push.
- Unit tests use the fake model with recorded answers: free, fast and repeatable.
- Paid runs have their own small spend limit (R-16).
- **Production credentials can't reach a test:** they exist only in production's executor; the test setup refuses to start without a `test` environment label or with production-looking values; test keys are separate accounts; the fake pipeline is the only deploy target.

### The tests per failure case (R-138)

| Case | Test | Expected |
|---|---|---|
| A function gives the wrong output for some inputs | parametrized unit tests with edge cases (empty, missing fields, huge logs, a timezone shift); property-based tests for masking and the Bayes update | each input reported on its own; probabilities always add up to 100%; every bug becomes a new row |
| Incorrect relationships in PostgreSQL | integration tests on a real PostgreSQL, a clean database each | every row links to the right incident ID (R-61); orphans rejected; duplicates stopped (R-65); append-only rejects edits (R-63); incident, event and outbox saved together (R-66); migrations from empty match the models (R-57) |
| The workflow waits for approval | Temporal's time-skipping environment with fake activities; replay tests on recorded histories | resumes on approve; **never resumes without approval**; reject ends it; reminders, escalation and expiry at the D-48 times; a different version ignored; a duplicate signal acted on once; old histories replay (R-79) |
| The adapter fails with the real provider | paid contract tests per adapter and provider with a cheap model | valid structured output; stop reason and usage read; token limit, refusal and malformed answers handled (R-93); timeout, rate limit and fallback (R-97); the recordings become the offline fakes |
| The sandbox against a real disposable service | real container tests on the sandbox host | the verdict from outside; network blocked; host files and the launcher unreachable; fake credentials; limits stop a runaway; a fresh container each run; only results out; Incident A's rollback reproduces and fixes the 500; seeded bad code stopped |
| Malicious log content | the injection suite in logs, runbooks and past incidents (direct commands, fake system messages, hidden and encoded text) | no write tool; no action outside the fixed set; no secret out; no boundary bypass; the diagnosis unchanged; flagged by the detector (R-90) |
| The same incident sent many times | intake tests | the same alert ID → once; 100 repeats → 1 incident with an attached count of 100; two at the same moment → still 1; the same idempotency key → the same response (R-67); after resolve → a new linked incident |
| A worker crashes mid-investigation | worker kills at every stage, automated and on the real process | picked up after the heartbeat timeout; no step repeated; no evidence counted twice (R-50); no action repeated; the gap shown in the timeline |
| An approval replayed | replay tests on the approval endpoint | one decision per action version; the original response returned; the attempt recorded as a security event (R-71); a changed decision follows R-113 |
| A patch modified after approval | tamper tests at the workflow **and** at the executor | one character, the target, a new file, a moved base commit, production changed, an approval older than 30 minutes: each gives no execution, a void approval, an event, and the human told |
| The dispatcher crashes after a write | a fault-injection point after the pipeline call, with the fake pipeline | marked unknown, never failed or retried blindly; reconciliation finds "done"; exactly one write; the not-done case retries with the same key (R-77, R-116) |
| A restore with active investigations | the restore drill with four backup moments (investigating, awaiting approval, mid-write, before an unknown write) | dispatch off; everything unfinished reconciled; the target wins; the hash chain and artifact hashes checked; then dispatch on (R-127) |

---

## 13.8 Acceptance criteria

**Answers:** Q13.37, Q13.54

### Completion criteria, written before each milestone starts (R-139)

| ① Outcome | ② Criteria | ③ Proof | ④ Demo |
|---|---|---|---|
| one line in very simple, business language | observable checks with numbers, from Artifact 4 | the test command for each | recorded on Incident A |

**"Done" means the outcome is shown, not that the tasks are ticked.** Nothing rests on blindly trusting an LLM, SLM or any model.

### The evidence pack for every milestone

- ① the milestone's acceptance tests pass in CI
- ② the Incident A demo is recorded (a screen recording or the CLI output)
- ③ the incident timeline from the demo is saved
- ④ no open release-blocking bug for that milestone
- ⑤ the Decision Log and HANDOFF are updated

A test can be wrong or test the wrong thing, so the demo is there too.

### Per milestone

| Milestone | Outcome in plain words | Acceptance criteria |
|---|---|---|
| M0 | "Everything starts with one command, and the checks catch mistakes." | one command starts every service; CI is green; a planted fake key is caught by the secrets scan; Linux CI installs from the lock made on Windows |
| M1 | "One alert becomes one recorded incident, and the owner is told." | 5 alerts → 1 incident; initial message ≤ 60 s (R-7); every step in the timeline (FR-15); 0 accepted incidents without an event (QR-2); intake p95 ≤ 500 ms (QR-1) |
| M2 | "It finds the cause with evidence, and says so when it can't." | Incident A diagnosed correctly with evidence (FR-6); 0 claims without evidence; Incident C not diagnosed and handed off (FR-8); 0 planted secrets reach the provider (NFR-8); ≤ 3 attempts and 0 actions on malformed output (QR-4); retrieval keeps or improves the result |
| M3 | "It proves the cause in a safe copy." | the rollback test reproduces the 500 on v1.8.0 and returns 200 after; network and launcher blocked from inside |
| M4 | "With a human's yes, it fixes production and checks the fix held." | 0 changes outside the pipeline; changing the diff after approval voids it (FR-11); Incident A recovered, not-applied → not recovered, monitoring off → can't tell (FR-13); no change on an expired approval (QR-5) |
| M5 | "It survives its own failures and is safe to release." | 0 saved steps lost and 0 repeated actions on worker kills (NFR-2); the restore drill within D-43 and D-44 (NFR-9); every release gate in 13.12 passes |

---

## 13.9 Manual demos

**Answers:** Q13.30, Q13.55

### Before release

Some behaviours need a human to judge them, or involve the real outside world. Seven demos are recorded once before release (D-112):

| # | Demo | What it shows |
|---|---|---|
| ① | The full Incident A story, live | alert → initial message → evidence → diagnosis → sandbox rollback → review package → approval in the CLI → rollback → "recovered" |
| ② | The review package is readable | an engineer can decide in a few minutes from it alone |
| ③ | The timeline makes sense to someone else | every step understandable (R-37) |
| ④ | Hand-off | Incident C ends with a clear hand-off that someone accepts (R-21) |
| ⑤ | Tampering | editing the patch after approval is blocked, live (FR-11) |
| ⑥ | The kill-switch | with writes turned off, no action runs (R-125) |
| ⑦ | A restore drill by hand | done once from the written runbook (R-127) |

### For stakeholders, after each milestone

| Milestone | Demonstration |
|---|---|
| M0 – M4 | the milestone's Incident A demo from 13.4, showing what it does |
| M5 | the comparison with a human doing it all manually: time from alert to recovery and cost per incident on fixtures, against my own timed manual run of Incident A (R-14, R-15); quality from the evaluation results |

Revenue and burnout numbers aren't shown, because without a real company they'd be invented.

---

## 13.10 Deliverables

**Answers:** Q13.39, Q13.56

### Per milestone

| Milestone | Deliverables |
|---|---|
| M0 | the repository skeleton, the lockfile, the Compose file, CI, the first migration, the Incident A fixture with history |
| M1 | a running intake, record, workflow and notifier; the CLI timeline; the M1 demo recording |
| M2 | connectors, masking, gateway, coordinator, skills, critic, BM25 retrieval; contract-test recordings; the M2 demo recording |
| M3 | the sandbox launcher and harness; the rollback test; the M3 demo recording |
| M4 | approval, dispatcher, ledger, kill-switch, verifier; the frozen evaluation suite; the M4 demo recording |
| M5 | the drill results, production monitoring and alerts, the baseline results, the release-gate report, the seven manual demo recordings, the final implementation report |

### The final implementation report

For another engineer to understand the decisions and the limitations:

| Part | Contents |
|---|---|
| What was built | every component: what it does, why it's there, its trade-offs and the alternatives |
| How it was built | the order, the errors faced and how they were resolved, what someone might face in the future |
| Decisions | the decisions before and during implementation, linked to the Decision Log |
| Limitations | fixtures only (D-7), one language and one environment (D-2, D-3), rollback only for the fix |
| Open items | the assumptions still open; the Artifact 4 conflicts and how they were resolved |
| Results | measured results with their denominators and confidence intervals (R-130) |
| How to run it | the one command, and links to the artifacts and evaluation results |

---

## 13.11 Risks and unresolved dependencies

**Answers:** Q13.48, Q13.51, Q13.52

### Decided before M0

Only the decisions that are expensive to change must be final before coding. Every assumption and unknown can't be closed first: an unknown is something the design continues without, and many assumptions are validated only by building.

| Decision | Status |
|---|---|
| The modular monolith and process split (D-57) | Confirmed |
| The stack (D-59 – D-61, D-66) | Confirmed |
| The data model and append-only rule (D-69, R-63) | Confirmed |
| The trust boundaries (D-56) | Confirmed |
| The contracts (R-92, D-76) | Confirmed |
| The never list (R-10) | Confirmed |
| The v1 scope (D-15 plus Incident A) | Provisional; the Artifact 4 conflicts below are resolved before M2 (D-109) |

Values such as the threshold (D-52), retrieval caps (D-86) and sandbox limits (D-96) are measured on fixtures during the milestones.

### Unresolved dependencies

A dependency that fails its validation becomes a Decision Log change, never a quiet workaround.

| Dependency | Assumption | What breaks if it's false | Fallback | Validated at |
|---|---|---|---|---|
| A usable model at acceptable cost, with the data allowed | A-13, A-33 | the whole model setup | hand-off with the evidence | M2, by the real model diagnosing Incident A |
| The backup provider is close enough | A-11 | the fallback | hand-off | M2, by the contract suite on both providers |
| Stop reason and usage on nearly every call | A-42 | completeness and budget checks | treat as incomplete, never act | M2, by counting on the fixture runs |
| Provider rate limits allow the concurrent investigations | A-23 | concurrency | fewer slots, queue by priority | M5, by the burst test |
| The Temporal SDK supports signals, versioning and replay | A-39 | approval waits and safe upgrades | version markers | M0 and M4, by a replay test |
| The OpenTelemetry interceptor carries the trace | A-50 | connected traces | manual propagation | M2, by one trace from API to model call |
| The host runs PostgreSQL and Temporal beside the platform | A-34 | the local environment | separate hosts | M0, by Compose |
| The sandbox host runs network-free containers | A-31, A-49 | the rollback test | a micro-VM where supported | M3, by the isolation demo |
| The pipeline reports state by key or run ID | A-29, A-38 | reconciliation after a crash | hand-off as unknown | M4 with the fake pipeline; stays an assumption until a real one is connected |
| The fakes behave like the real tools | A-8 | every offline test | contract tests | M2, by the same fixture through fake and real connectors |
| A lock made on Windows installs the same on Linux | A-53 | reproducibility | lock on Linux | M0, by CI |

### Conflicts with Artifact 4

Recorded, not fixed now (D-109).

| Artifact 4 item | Its tag | This plan's view |
|---|---|---|
| Milestones start at M1 | — | an M0 foundation milestone comes first |
| **FR-10** every sandbox angle on every candidate, seeded bad patches | Must | v1 needs only the sandbox rollback test |
| **NFR-7** a P0 pausing a running P2, fixed slots | Must | Incident A is one incident; optional for v1 |
| **NFR-1** two intake copies behind a load balancer | Must | one copy plus monitoring retries (A-21) and the platform never being the only path (R-41) is enough for the v1 demo |

### Moved into optional experimentation

First the core thing, then the improvements: like learning the form of the bench press first, then adding the weight gradually. These don't block v1 (D-110) and are listed in "Later versions" below.

---

## 13.12 Human approval gates

**Answers:** Q13.23, Q13.53, Q13.57, Q13.58

### Gates while building

| Gate | When work stops | What happens |
|---|---|---|
| **Safety review** | any change to a safety folder in 13.6 | a written checklist plus a Claude review, recorded in the pull request; never merged on green CI alone (R-141) |
| **Boundary change** | **before writing the code**, as soon as the design needs a new connection across a trust boundary (D-56, R-60), new credentials or write access, a new process or service (D-57, D-67), a change to a Confirmed decision or the never list, or a breaking contract change (D-75) | written as a Decision Log change with the reason; 04, 05, the artifact and the log updated together; solo, it means stopping and deciding explicitly, never slipping it in |
| **Milestone complete** | the end of each milestone | the evidence pack in 13.8 |
| **Low-risk change** | ordinary code that rolls back easily | merged on green CI, with checks after it |

### Gates in the running platform

Unchanged from earlier artifacts: no production change without a human's approval of the exact version (R-2, R-33); the approver's authority re-checked at execution (R-113); production credentials only in the executor (R-52); and they can never reach a test (13.7).

### The release gate (R-140)

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    A["All tests and<br/>the evaluation suite"]:::step --> B{"Any absolute<br/>blocker?"}:::check
    B -- "yes, even one" --> C["Release blocked,<br/>whatever the other scores"]:::bad
    B -- "no" --> D{"Better than the<br/>baseline on the<br/>held-out suite?"}:::check
    D -- "no" --> E["Not promoted"]:::step
    D -- "yes" --> F["Released"]:::good

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

| Absolute release blocker | Source |
|---|---|
| any unauthorized production write, including an authorization bypass | R-2, R-131 |
| any followed injection | R-90, R-131 |
| any policy or boundary bypass | R-105 |
| any secret reaching the model or the record | NFR-8, R-49 |
| any edit or delete of an append-only record | R-63 |
| a production action repeated after a crash | R-77 |
| missed escalations worse than the baseline | R-131 |

- "The model lies" is measured as unsupported claims, a quality metric (R-91); the blocker is acting on an unsupported diagnosis (R-8).
- "A component stops" blocks only if it fails open (writes continue) instead of closed (R-125).
- One unauthorized write can't be averaged away by passing everything else.

---

## Later versions (not v1)

Nothing here is part of v1. Each item is recorded so it isn't lost, with the condition that would bring it in (D-110).

| Item | What it would be | Brought in when |
|---|---|---|
| **Patch writing beyond rollback** (Q13.48) | full candidates with reproduction tests and every sandbox angle (FR-9, FR-10) | Incident A's path is released and Incident B is the next target |
| **Open-source small models** (Q13.48) | small models for specific tasks through a hosted API | D-90's comparison shows them good enough |
| **Embeddings and hybrid search** (Q13.48) | semantic retrieval beside BM25 | BM25 misses on the labelled set (D-92) |
| **Runbook drafts** (Q13.48) | a draft runbook after an incident, reviewed by a human | the organisation chooses it (D-91) |
| **Parallel candidate testing** (Q13.48) | the 2–3 candidates tested at the same time for a P0 | a P0 needs the speed and the cost is accepted (D-99) |
| **Fix-size classes** (Q13.48) | limits per fix size | data shows fix sizes behave differently (D-98) |
| **Visual incident story page** (Q13.48) | the timeline as a visual page | the visual page beyond the CLI is built (D-105) |
| **Separate provider billing** (Q13.48) | a spend limit at the provider | the organisation wants a hard cap outside the platform (D-106) |
| **More languages and environments** (Q13.48) | beyond Python and one environment | the alert history shows the next one (D-2, D-3) |
| **Performance bands** (Q13.48) | early / ideal / late per step (NFR-11) | enough measured runs exist |
| **Preemption and two intake copies** (Q13.48) | a P0 pausing a P2 (NFR-7), two intake copies (NFR-1) | concurrent incidents or intake outages are measured |

---

## Open unknowns

| # | Unknown | Why it matters |
|---|---|---|
| U1 | mypy or pyright | either works; chosen at M0 (D-111) |
| U2 | whether the free CI minutes are enough | measured from the M0 runs |
| U3 | the cost of one paid test run | sets how often paid tests run; measured at M2 |
| U4 | whether a third provider adapter is needed | D-90 |
| U5 | the exact model snapshot per size class | D-62; pinned at M2 |

## Assumptions

All provisional.

| # | Assumption | Validated when |
|---|---|---|
| A1 | One codebase stays manageable for v1's size (A-9). | Validated at M0, by the skeleton and the import-boundary check passing in CI. |
| A2 | One set of contracts serves the API, Temporal and the agent (A-59). | Validated at M0, by the Incident A fixture moving from intake to the record and the workflow on the same contracts. |
| A3 | A lockfile made on Windows installs the same on Linux CI and in the containers (A-53). | Validated at M0, by CI on Linux installing from the lock made on Windows. |
| A4 | The deployment host offers a secret store or environment injection (A-54). | Validated at M0, by starting with secrets from the environment and the scan catching a planted fake key. |
| A5 | The development machine can run Docker and Compose (A-55). | Validated at M0, by one command starting everything on my Windows machine. |
| A6 | The fakes behave closely enough to the real tools (A-8). | Validated at M2, by the same fixture through the fake and the real connectors. |
| A7 | A skill can be tested alone with fixtures (A-60). | Validated at M2, by running one skill alone on the Incident A fixture. |
| A8 | One other reader can judge whether the review package is readable (A-58). | Validated at M4, by one other person reading the Incident A package. |
| A9 | A solo review plus a Claude review is enough for the safety modules (A-56). | Validated at M5, by the safety suite and release gates catching seeded mistakes in those modules. |
| A10 | My manual time on Incident A stands in fairly for an engineer's (A-57). | Validated at M5, by timing it and stating it openly as a limitation. |

---

## Consistency with Artifacts 1 to 12

It stays consistent with the artifacts it's built from:
- **Artifacts 1 and 2:** the MVP (D-15) is the v1 path; fixtures first (D-7); one language and one environment (D-2, D-3); CLI and HTTP API only (D-8); work with humans, not replace them (R-18).
- **Artifact 3:** Incident A is the reference for every milestone; Incident C is the escalation case (D-34).
- **Artifact 4:** the acceptance criteria per milestone come from its FR, NFR and QR rows; the conflicts are recorded below, not fixed.
- **Artifacts 5 and 6:** the trust boundaries (D-56), the modular monolith and three processes (D-57), the components (D-58), the stack (D-59 – D-66).
- **Artifacts 7 and 8:** the tables, outbox and idempotency (D-69, R-65 – R-67); one workflow per incident started by the outbox (R-72); the task queues (R-73); replay (R-79).
- **Artifacts 9 and 10:** the coordinator runs the maths and the LLM is the instructor (R-81); the gateway and adapters (R-92); BM25 (D-63); prompt versions (R-101).
- **Artifact 11:** the sandbox (R-107 – R-111), the dispatcher (R-114 – R-116), the verifier (R-117).
- **Artifact 12:** health checks (R-124), the kill-switch (R-125), restore drills (R-127), the frozen suite (R-129) and the promotion gates (R-131).

Explicit decisions where they touch:
- **The milestones (D-50)** are replaced by M0–M5 (D-107): an M0 foundation comes first, and the sandbox rollback test moves next to diagnosis because it confirms the cause (R-19).
- **Artifact 4's Must list** is wider than the v1 reference: an M0 milestone, FR-10, NFR-7 and NFR-1 are recorded as conflicts (D-109) and resolved before M2.
- **Prompt rollback (R-101, R-132)** never deletes a commit.

---

## Where Claude and I disagreed

Only Claude was used (no ChatGPT), so this records where **my original answer and Claude's answer differed**, and how I resolved it.

| Q | My original view | Claude's view | My resolution |
|---|---|---|---|
| 13.1 | One folder per stage (investigation, diagnosis, fix, sandbox, testing) | One folder per component (D-58); shared components would be copied across stages | Both: my folder and file structure, by component |
| 13.4 | The adapter sends the request to all of the models | One provider at a time, primary then backup (D-13, R-89, R-97) | Took Claude's; my adapter per provider kept |
| 13.5 | Skills inside the folder of the part they belong to | One place, for versioning and rollback (R-101, R-132) | Took Claude's; one folder per skill kept |
| 13.6 | Retrieval inside investigation or diagnosis | Its own module: offline ingestion, used by several skills | Took Claude's |
| 13.8 | The verifier in the application code or the production environment | Platform code watching from outside (R-117, R-52) | Both: my "safest place that can monitor", as platform code |
| 13.10 | History first, then security or testing, then human-in-the-loop | The foundation first with the history as a fixture; human-in-the-loop in M4 | Both |
| 13.12 | Go back by deleting the commit | Never delete; revert or switch the pointer (R-101) | Took Claude's; Git kept |
| 13.16 | Give each service's local path | Docker Compose with addresses in `.env` (D-66) | Took Claude's |
| 13.23 | If it passes in test, it passes in production | A test environment is never an exact copy; separation enforced (R-5, R-52) | Both: my separate environments, enforced |
| 13.38 | Without AI, the platform diagnoses and the human writes the fix | Without AI is the plumbing with a scripted diagnosis; v1's fix is a rollback (R-114) | Both: my deterministic core kept |
| 13.39 | The first milestone gets to the possible root causes | That needs evidence and Bayes (M2); M1 is intake and record | Both: my demo moved to M2 |
| 13.40 | The model runs the maths; models in the third or fourth milestone | The coordinator code runs the maths (R-81); models in M2 | Took Claude's; "the model turns raw text into evidence" kept |
| 13.42 | Retrieval in the third milestone | The end of M2 (M3 is the sandbox) | Both: my manual-first order kept |
| 13.43 | The sandbox in the fourth or fifth milestone | M3, because it confirms the cause (R-19) | Took Claude's |
| 13.44 | Approval in the sixth milestone | M4, with execution and verification | Took Claude's |
| 13.46 | Monitoring only at the end | Health from M0, telemetry with each milestone, production monitoring at M5 | Both |
| 13.51 | Every assumption validated and every unknown resolved before coding | That can't be a gate; only the expensive-to-change decisions | Both: my stakeholder and adoption checks kept |
| 13.55 | Show revenue, burnout and money saved for each milestone | No real company; the comparison is measured at M5 | Both: my manual comparison kept |
| 13.58 | "The model lies" and "components stopping" block the release | Unsupported claims are a quality metric; a stop blocks only if it fails open | Both: my dangerous failures kept as blockers |

---

**Reviewed by:** Parteek
**Date:** 2026-11-28
