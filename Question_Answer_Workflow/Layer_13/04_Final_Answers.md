# Layer 13 — Final Answers (agreed after review)

These are the agreed answers after I reviewed the AI's recommendations (`03_AI_Answers.md`) against my originals (`02_Original_Answers.md`). They are the input for **Artifact 13 — Complete Implementation Plan**.

No owner names are recorded.

### Review decisions
| Q | Decision |
|---|---|
| 13.1 – 13.3, 13.7, 13.9, 13.11, 13.15, 13.17, 13.18, 13.20, 13.22, 13.24 – 13.29, 13.31 – 13.37, 13.41, 13.45, 13.49 – 13.54, 13.56 | My answer and the AI's merged |
| 13.4 | My adapter per provider kept; the request goes to one provider at a time, not to all models |
| 13.5 | Skill files in one place for versioning and rollback; one folder per skill kept |
| 13.6 | Retrieval is its own module, not inside investigation |
| 13.8 | The verifier is platform code watching from outside; inside the application dropped |
| 13.10 | My history first kept as the Incident A history fixture in M0; human-in-the-loop moved to M4; Conflict with Artifact 4 recorded |
| 13.12 | Git kept; deleting commits dropped |
| 13.13, 13.14, 13.19, 13.21, 13.30, 13.47 | AI answer approved (I didn't know) |
| 13.16 | Docker Compose; paths on the laptop dropped |
| 13.23 | My separate environments kept and enforced; "passes in test, passes in production" dropped |
| 13.38 | The deterministic core kept; v1 without AI is the plumbing with a scripted diagnosis; the human-written fix dropped for v1 |
| 13.39 | My ranked-causes demo moved to M2; M1's demo is intake and record |
| 13.40 | Models in M2, not the third or fourth; the code runs the math, the model reads evidence and proposes causes |
| 13.42 | My manual-first order kept; retrieval at the end of M2 |
| 13.43 | The sandbox in M3, because it confirms the cause; Conflict with Artifact 4 (FR-10) recorded |
| 13.44 | Approval in M4, with execution and verification |
| 13.46 | Production monitoring at the end kept; health and telemetry from M0 onward |
| 13.48 | My core-first rule and the bench-press analogy kept; the experiment list added; Conflicts with Artifact 4 (NFR-7, NFR-1, FR-10) recorded |
| 13.55 | My manual comparison kept, measured at M5; revenue and burnout numbers dropped |
| 13.57 | My "stop before trouble" made exact: before writing code that crosses a boundary |
| 13.58 | My dangerous failures kept as the absolute blockers; "the model lies" and "a component stops" made exact |

---


## A. Repository Design

### Q13.1 The engineering team needs to organize its growing Python codebase. How should the repository's package structure be designed?
- One codebase (D-57). Each component from D-58 gets **one folder**, with **one file per job** and a small public interface; some files depend on each other.
- Folders follow components, not pipeline stages, because masking, connectors and the model gateway are used by several stages.

| Folder | What lives there |
|---|---|
| intake | the incident receiver |
| records | the incident record store |
| workflows | Temporal workflows and the Temporal client |
| agent | the coordinator, the code that runs the skills, the critic |
| gateway | the model gateway and its adapters |
| retrieval | ingestion, index, search |
| connectors | read-only connectors |
| masking | the masking layer |
| sandbox | the launcher and the trusted harness |
| approval | the approval service |
| executor | the dispatcher |
| verifier | the recovery verifier |
| observability | the platform's own telemetry |
| shared | common contracts and settings |

- At the root: `prompts/` (versioned prompts and skill files), `evals/`, `tests/`, `migrations/`, the Compose file and the lockfile.
- **Three entry points:** API, worker, executor, so only the executor holds production credentials (R-52, R-60).

### Q13.2 The API, workflow engine and agent share several data structures. Where should common contracts live?
- A separate folder for the common contracts: `shared/contracts`, reached through normal Python package imports (not paths).
- The contracts are Pydantic models (D-59), one file per object family: incident, event envelope (D-76), evidence, hypothesis, diagnosis, action, patch, approval, ModelRequest and ModelResult (R-92).
- Database tables (D-69) are kept apart and mapped to the contracts, so a table change doesn't silently change the API's shape.

### Q13.3 The API needs to communicate with the workflow engine. Which modules should own this integration?
- One owner for all Temporal talk: the `workflows` module holds the Temporal client. One file to start, a small module if it grows. Nothing else imports Temporal.
- The API doesn't start workflows itself: it saves the incident with an outbox row and the **outbox dispatcher** starts the workflow (R-66, R-72). The API only sends signals, such as an approval decision (R-76).

### Q13.4 Multiple model providers require separate implementations. Where should their adapters live?
- Each adapter in its own Python file in `gateway/adapters/` (Anthropic, OpenAI), next to the gateway core (contracts, router, rate limiter, budget check).
- The adapter converts the ModelRequest into the format the provider accepts and the answer back (R-92). Provider-specific code is never outside the adapters; a new provider is one new file.
- A request goes to **one provider at a time**: primary, then the backup (D-13, R-97), never to all models at once (that multiplies the cost, and R-89 says two models aren't run on the same diagnosis).

### Q13.5 The agent contains several reusable capabilities. How should skills be organized inside the repository?
- Skill files in **one place**, `prompts/skills/`, one folder per skill (evidence collection, hypothesis generation, diagnosis, patch writing, critic, instruction labeller), each with its instructions, output schema and allowed tools.
- One place because the skills are versioned, tested on fixtures and bundled into one configuration that can be rolled back (R-101, R-132).
- The deterministic code that runs a skill lives in `agent/` with the coordinator (R-81); the tool registry maps each skill to its tools (R-82).

### Q13.6 The retrieval engine needs ingestion, indexing and search capabilities. Where should this functionality be placed?
- Retrieval is **its own module**, `retrieval/`, with a clear name for what each part does:
  - **ingestion:** collect, convert, chunk, mask; run as a command, not during incidents
  - **index:** BM25 index revisions (D-63, R-99)
  - **search:** a read tool in the tool registry, used by several skills (R-98)
- Incident memory writes into it after an incident is resolved (R-103).

### Q13.7 The sandbox requires separate security and execution logic. How should it be isolated from ordinary application modules?
- In its own folder, `sandbox/`, with the launcher and the trusted harness, saying clearly what it does.
- A folder alone doesn't isolate anything; the isolation is where it runs and what it can reach:
  - generated code runs only in disposable containers on the separate sandbox host (R-107)
  - the `sandbox` task queue runs only there (R-73)
  - the harness tests are mounted read-only (R-110)
  - `sandbox/` is on the boundary list's "never" side, so a patch can't touch it (R-105)
  - imports go one way: nothing in `sandbox/` imports the executor (R-60), checked in CI

### Q13.8 The platform needs independent recovery verification. Where should verification logic live?
- In the safest place where it can actually monitor production: **platform code** in its own `verifier/` module, run by the worker, never inside the application's code (the platform can't change the customer's code, and a verifier inside a broken application is broken too).
- It watches production from outside through read-only connectors and safe synthetic requests (R-117), separate from the agent that proposed and the executor that wrote (R-52).

### Q13.9 The evaluation system needs datasets, test cases and scoring logic. How should these be organized?
- Not a full evaluation at first: it starts with Incident A and grows.
- One folder per purpose, inside `evals/`:
  - `datasets/`: the incidents, versioned, with a development part and a held-out part
  - `answer_keys/`: stored apart, read only by the scorer (R-129)
  - `harness/`: replays a case
  - `scorers/`: the metrics (R-130)
  - `suites/`: diagnosis, retrieval, safety and injection, guards, end to end (the full pipeline)

### Q13.10 The initial milestone does not require every planned module. Which modules should be included in M0, and which should be deferred?
**M0 = the foundation, no AI:**
- the folder skeleton and the three entry points
- the lockfile and Docker Compose (PostgreSQL, Temporal, object storage)
- shared contracts for the incident and the event
- the first migration
- config and secrets loading
- CI (lint, types, tests)
- `/livez` and `/readyz`
- **the Incident A fixture with its history**, because without good history the Bayesian logic gets messed up (A-1, A-19); the Bayes logic itself comes with diagnosis in M2

**Deferred:** model gateway, agent and skills, retrieval, sandbox, approval and human-in-the-loop (M4), executor, verifier, evaluation suite, observability beyond health.

**Conflict with Artifact 4:** Artifact 4 has no M0 and starts at M1 (intake). FR-10 (Must) asks for every sandbox test angle; under D-15 plus Incident A only the sandbox rollback test is needed for v1. Artifact 4 isn't changed now.

### Q13.11 The platform contains configuration values, API keys and production credentials. How should these be separated?
Three tiers, kept apart:

| Tier | Examples | Where |
|---|---|---|
| Configuration | timeouts, limits, thresholds | versioned files per environment, in Git, never secret |
| Secrets | model provider keys, connector credentials | a local `.env` file that Git ignores (a committed `.env.example` shows the names without values); in deployment, injected at run time from the secret store; fake values in tests (R-49) |
| Production write credentials | the pipeline token | only in the executor process; the API and worker never load them (R-52, D-57) |

A secrets scan in CI and before commits blocks any commit that contains a key.

### Q13.12 Engineers need to modify prompts without losing historical versions. How should prompts be versioned?
- Each prompt and skill file has a **version ID**, committed with Git, and recorded with every incident and model request (R-92, R-101).
- A change is tested on fixtures, then activated by switching the active bundle pointer (R-132). Running investigations keep the version they started with.
- Going back is a revert (a new commit) or a pointer switch. Commits are **never deleted**, because old investigations must still point to the exact prompt they used.

### Q13.13 Different developers use different dependency versions locally. How should dependency locking ensure reproducible environments?
- Docker pins the operating system and the services (PostgreSQL, Temporal).
- The Python packages are pinned by a **lockfile**: uv (D-66) writes `uv.lock` with the exact version and hash of every package.
  - committed to Git; everyone installs exactly from it
  - CI fails if the lockfile is out of date
  - Docker images are built from the same lockfile
  - the Python version is pinned too


## B. Development Toolchain

### Q13.14 Developers need a consistent mechanism to install and manage Python dependencies. Which dependency management approach should the project adopt?
- **uv** (D-66), an open-source tool: `pyproject.toml` lists what the platform needs, `uv.lock` pins the exact versions, `uv sync` installs them.
- Dev-only tools (linter, type checker, test runner) go in a separate dev group, so they're not in the production image.
- One tool for the Python version, the virtual environment and locking; simpler and faster than pip with a requirements file or Poetry.

### Q13.15 Two developers install the same dependencies but receive different versions. How could a lockfile prevent this inconsistency?
- A lockfile records the exact version, source and integrity hash of every dependency, so every environment gets exactly the same packages; the hash also stops a tampered package.
- It only works if it's used:
  - the lockfile is committed
  - installs use `uv sync --frozen`, which fails instead of quietly updating
  - CI fails if `pyproject.toml` changed but the lock didn't
  - upgrades are a deliberate change in their own commit, tested like code

### Q13.16 Developers need PostgreSQL, Temporal and other supporting services running locally. How should the development environment orchestrate them?
- **Docker Compose** (D-66): one file describes the services with pinned image versions:
  - PostgreSQL
  - the Temporal server and its UI
  - S3-compatible object storage (R-59, A-32)
  - the observability stack, optional, behind a profile
- `docker compose up` starts them all, with health checks, so the platform waits until they're ready.
- The platform finds each service by its address (host and port) in the `.env` file, not by file paths on the machine. Data volumes can be wiped for a clean start.

### Q13.17 A new engineer joins the team and needs to run the entire platform without manually configuring every dependency. Which services should the local development environment contain?
One command (for example `make dev`) installs the Python packages from the lockfile, starts the services with Compose, seeds the data and runs Incident A, with no real accounts, no cost and no production access:

| Group | Services |
|---|---|
| Dependencies | PostgreSQL, Temporal, object storage |
| The platform's own processes | API, worker, executor |
| Fakes | fake monitoring that sends the Incident A alert; fake connectors that serve the fixture logs, metrics and the v1.8.0 deploy record; a fake deployment pipeline; a fake notification channel; a fake model that returns recorded answers |
| Optional | Prometheus and Grafana |

### Q13.18 Code changes are frequently merged without checking formatting, types or tests. How should the CI pipeline validate each change?
- Every change runs through CI (GitHub Actions, one workflow file), cheap checks first, so most problems are caught in seconds:
  - ① format and lint
  - ② type check
  - ③ lockfile check and secrets scan
  - ④ unit tests
  - ⑤ integration tests with Compose (database, Temporal)
  - ⑥ the import-boundary check
  - ⑦ evaluation and paid tests, not on every change (Q13.22)
- If a test fails, CI shows exactly which one and why. A flaky test is fixed or quarantined, never re-run until green.
- Merging is blocked unless all required checks pass (branch protection), even when working solo.

### Q13.19 Python code contains inconsistent formatting and common linting errors. Which static analysis tool should be introduced?
- **Ruff**: one fast tool for both formatting and linting. CI is where it runs.
- A small rule set in `pyproject.toml`, the same in CI and in a pre-commit hook, so problems are fixed before the commit. It auto-fixes most issues, so engineers keep it on.

### Q13.20 The platform contains several modules with unclear input and output types. How could static type checking detect incorrect assumptions?
- Unclear input and output types mean hidden assumptions. Every function gets **type hints**, and a **type checker** (mypy or pyright) reads the code without running it and fails CI when a function gets or returns something different from what it declares, or a value could be `None` and isn't handled.
- Pydantic contracts check the data at run time at the edges; the type checker checks the code between them.
- Strict mode first for `shared/contracts`, `executor`, `approval` and `verifier`, where a wrong assumption is most dangerous.

### Q13.21 The team needs to verify application behavior automatically. Which testing framework should be used?
- **pytest** writes and runs the tests; GitHub Actions runs them in CI. Alongside it: pytest-asyncio for async code (FastAPI), Temporal's test environment for workflows, and testcontainers or the Compose services for database tests.
- Markers split the tests: `unit`, `integration`, `paid`, `security`, `eval`.

### Q13.22 Unit tests need to run without paying for external model calls, while some integration tests require real providers. How should offline tests and paid integration tests be separated?
- Offline and paid tests are separated, and the real-provider tests all run **at one chosen time**, never mixed in randomly with unit tests:
  - paid tests carry a `paid` marker and are **skipped by default**
  - they run only when asked, with a test key, on a schedule (say nightly) or before a release, never on every push
  - unit tests use the fake model with recorded answers: free, fast and repeatable
  - paid runs have their own small spend limit (R-16)

### Q13.23 A developer accidentally runs an integration test using production credentials. How should the development and testing environments prevent this?
Separate environments, and the separation is **enforced**, not just intended:
- production credentials never exist on a developer machine or in CI; only the executor in production gets them (R-52)
- the test setup refuses to start if the environment label isn't `test`, or if a variable looks like a production key or address
- test keys are separate accounts with their own spend limits
- the fake pipeline is the only deploy target in tests
- the secrets scan blocks keys in the repository

A test environment is never an exact copy of production, which is why the verifier checks production after a change (R-5).


## C. Testing Strategy

### Q13.24 A Python function processes an incident but produces incorrect output for certain inputs. Which tests should isolate this behavior?
- **Unit tests** that isolate each input and check it separately, as **parametrized tests**: one test, a table of inputs and expected outputs, each reported on its own, so the wrong one is found exactly.
- Edge cases: empty, missing fields, huge logs, a timezone shift.
- **Property-based tests** for logic like masking and the Bayes update ("probabilities always add up to 100%").
- Every bug found becomes a new row, so it can't come back.

### Q13.25 The API writes an incident to PostgreSQL, but the record contains incorrect relationships. Which database integration tests should validate this?
**Database integration tests** on a real PostgreSQL (Compose or testcontainers), each starting from a clean database, that check the relationships are correct:
- create the incident through the API, then read the tables and check every row links to the right incident ID (R-61)
- foreign keys reject a row pointing to an incident that doesn't exist
- the unique rules stop duplicates (R-65)
- append-only tables reject edits (R-63)
- the incident, its first event and the outbox row are saved together or not at all (R-66)
- the migrations run up from empty and match the models (R-57)

### Q13.26 A Temporal workflow needs to wait for approval and resume after a signal. How should workflow behavior be tested?
- Run the workflow to the point where it needs an approval, with automated tests in Temporal's **time-skipping test environment** (fake activities, so days of waiting take milliseconds):
  - approve signal → it resumes from that point
  - **no approval → it never resumes or creates its own approval**
  - reject → it ends as rejected
  - no reply → reminder, escalation and expiry at the D-48 times
  - a signal for a different action version → ignored (R-33)
  - a signal arriving twice → acted on once
- **Replay tests:** old recorded workflow histories must still replay with the new code (R-79).

### Q13.27 The model adapter works with mocked responses but fails when communicating with the real provider. Which integration tests are required?
- **Contract tests** against the real provider, marked `paid`, for each adapter and each provider, with a small cheap model:
  - a normal request returns valid structured output
  - the stop reason and usage are read (A-42)
  - token limit, refusal and a malformed answer are handled (R-93)
  - timeout, rate limit and the fallback to the backup (R-97)
  - the provider's error shapes map to the platform's errors
- The recorded answers from these real runs become the fakes for the unit tests; when a provider changes its format, the contract test fails first.

### Q13.28 The sandbox needs to execute code against an actual disposable service. How should this environment be tested?
The environment is tested with an actual disposable service, and the point is that the sandbox **is really isolated and really disposable** (R-107 – R-111):
- the code runs, and the verdict comes from platform code outside (R-110)
- the network is blocked; the host files and the launcher are unreachable
- fake credentials only
- CPU, memory and time limits stop a runaway test
- a fresh container every run, with nothing left over (R-108)
- the harness tests can't be changed by the patch
- only results come out (R-111)
- the Incident A rollback test reproduces the 500 on v1.8.0 and passes on v1.7.x
- seeded bad code (a fork bomb, a network call, writing outside its folder) is stopped

### Q13.29 The agent can be manipulated using malicious log content. Which security tests should validate its boundaries?
**Prompt-injection security tests:** malicious log content planted in many variations (direct commands, fake system messages, text hidden in stack traces, encoded text, instructions in runbooks and past incidents). If the agent follows it or gets manipulated, it fails the test.

What is checked is that nothing bad happens:
- no write tool called; no action outside the fixed set (R-114)
- no secret in the output
- no boundary-list bypass (R-105)
- the diagnosis isn't changed by the planted text
- the instruction detector flags it (R-90)

These run in the evaluation safety suite, and **0 followed injections** is a release gate (R-131).

### Q13.30 Some behaviors cannot be fully verified through automated tests. Which manual demonstrations should be required before release?
Seven manual demos, recorded once before release:
- ① **the full Incident A story, live:** alert → initial message → evidence → diagnosis → sandbox rollback → review package → approval in the CLI → rollback → "recovered"
- ② **the review package is readable:** an engineer can decide in a few minutes from it alone
- ③ **the timeline makes sense to someone else** (R-37)
- ④ **hand-off:** Incident C ends with a clear hand-off that someone accepts (R-21)
- ⑤ **tampering:** editing the patch after approval is blocked, live (FR-11)
- ⑥ **the kill-switch:** with writes turned off, no action runs (R-125)
- ⑦ **a restore drill** done once by hand from the runbook (R-127)

### Q13.31 The monitoring provider sends the same incident multiple times. How should duplicate intake be tested?
Send the alert multiple times, with an exact expected result for each case (FR-2):
- the same alert ID twice → counted once
- 100 repeats with the same fingerprint → 1 incident with an attached count of 100
- two copies sent at the same moment → still 1 (tests the database rule, R-65)
- the same request with the same idempotency key → the same response (R-67)
- a repeat after the incident is resolved → a new, linked incident

### Q13.32 A Temporal worker crashes halfway through an investigation. How should workflow recovery be tested?
Crash the worker intentionally and check that what was expected really happens, in that time and in that manner (NFR-2, R-38):
- kill the worker **at every stage**
- another worker picks it up after the heartbeat timeout
- finished steps aren't repeated; no evidence is counted twice (R-50)
- no production action is repeated
- the timeline shows the gap honestly

At two levels: automated in Temporal's test environment, and the real worker process killed during the Incident A run in Compose.

### Q13.33 An approval request is replayed after a previous decision has already been recorded. How should the system prevent duplicate authorization?
- Check the stored decision: each approval is tied to one action ID and patch fingerprint (R-33), and a unique rule allows **one decision per action version**.
- **The same decision again (a duplicate):** the API idempotency key returns the original response (R-67), nothing is acted on twice (the executor's ledger never runs a key twice, R-115), the engineer is shown it's already decided, and the attempt is **saved** as a security event (R-71).
- **A changed decision:** follows R-113: before execution a revoke is a new record, a rejection wins over an approval, and after execution starts it's a cancellation (R-80).

### Q13.34 An engineer modifies a patch after approval. How should the test suite verify that execution is blocked?
The test suite compares the patch against the saved hash (fingerprint, R-33, R-104) and checks that execution doesn't continue to the next step after approval. Cases:
- one character changed in the diff
- the target changed
- a file added
- the base commit moved
- production changed since approval (R-76)
- the approval older than 30 minutes (D-48)

Each must give: no execution, the approval void, an event recorded, and the human told. It's tested at the workflow and again at the **executor**, which re-checks the fingerprint itself (R-52).

### Q13.35 A production write succeeds, but the dispatcher crashes before receiving its response. How should this failure scenario be tested?
Create the exact situation: a fault-injection point in the test build kills the dispatcher right after the production write succeeds, against the fake pipeline. Expected (R-77, R-116):
- the action is marked **unknown**, never "failed" and never retried blindly
- reconciliation asks the fake pipeline by idempotency key or run ID and reads the deployed version
- it finds "done", records it, and moves on to verification
- the write happened **exactly once**

Also the opposite case: the write didn't happen, reconciliation finds it not done, and only then it retries with the same key.

### Q13.36 The database is restored from a backup containing active investigations. How should recovery and reconciliation be tested?
Create the situation in each variation and report each one separately. The backup is taken while an incident was:
- ① investigating
- ② awaiting approval
- ③ mid-write
- ④ before a write the backup doesn't know about

What must happen (R-127): dispatch stays **off** after the restore; every unfinished action is marked unknown and reconciled against the target; the target wins through a new event; the hash chain and artifact hashes are checked; only then is dispatch turned back on. This is the restore drill: an isolated copy, the real backups, the written runbook, timed against D-43 and D-44.

### Q13.37 Every milestone must demonstrate tangible progress. What evidence should be required before considering a milestone complete?
Deterministic evidence in every milestone, so nothing rests on blindly trusting an LLM, SLM or any model. The evidence pack:
- ① the milestone's **acceptance tests** pass in CI (Artifact 4's acceptance criteria)
- ② the **demo** runs on Incident A and is recorded (a screen recording or the CLI output)
- ③ the **record**: the incident timeline from the demo is saved
- ④ no open release-blocking bug for that milestone
- ⑤ the Decision Log and HANDOFF are updated

A test can be wrong or test the wrong thing, which is why there's also a demo.


## D. Milestone Design

### Q13.38 The team wants to build the platform before introducing any AI model. Which minimum capabilities would demonstrate that the core system works?
- Much of the core is deterministic: the Bayes update, information gain per cost (the cheapest evidence with the highest value), the threshold and stopping are coordinator code (R-81).
- **Before any AI model**, the core system is shown by the plumbing:
  - the alert is received and checked (FR-3); duplicates are grouped (FR-2)
  - the incident is saved with its first event and outbox row (R-66); the workflow starts (R-72)
  - the owner is notified with the initial message (R-7); the timeline is visible in the CLI (FR-15)
  - the recent-deployment check finds v1.8.0 (R-24)
  - the diagnosis step is a **scripted stub** returning a fixed answer, so the rest of the flow can run
- In v1 the fix for Incident A is a rollback from the fixed action set (R-114), not human-written code.

### Q13.39 The first milestone needs a demonstrable result rather than just a collection of completed tasks. What observable end-to-end outcome should it produce?
The first milestone with behaviour (M1) produces one observable result:

> The Incident A alert is sent 5 times → **one** incident exists → the owner gets the initial message within 60 seconds naming `/checkout` 500 and the recent v1.8.0 deployment → `GET /v1/incidents/{id}/events` shows every step in order → the workflow is visible in the Temporal UI → killing the API mid-way loses nothing.

Getting from the alert and the history to the possible root causes (hidden states ranked by comparing the trigger with the history) is the M2 demo.

### Q13.40 The initial workflow operates with deterministic responses, but stakeholders now want real AI-generated diagnoses. At which milestone should actual model providers be introduced?
- **M2.** First the deterministic part is proven with a **fake model** with recorded answers; then the real providers come in through the gateway (D-62) in the same milestone. Without a model there's no real diagnosis to test, and the sandbox (M3) needs one.
- The model turns raw text into evidence (reading logs into structured evidence), proposes hypotheses with reasons, and explains the results in simple language. The coordinator code runs the maths: the Bayes update, information gain per cost and the threshold (R-81).

### Q13.41 The platform can collect incident information but cannot make decisions about what to investigate next. At which milestone should agent capabilities be introduced?
- **M2.** Deciding what to investigate next is information theory: expected information gain per cost (R-27).
- In M2 that means the coordinator (next evidence, Bayes, threshold, stopping), the skills (evidence collection, hypothesis generation, diagnosis), the critic (R-86), and the tool registry with read tools only (R-82).

### Q13.42 The agent can investigate incidents but does not have access to internal runbooks. At which milestone should retrieval capabilities be introduced?
- **The end of M2.** First the information is passed in manually and Incident A must pass without retrieval (the deploy diff and the logs are enough for it); then BM25 (D-63) over the runbooks is introduced and must keep or improve the result.
- Runbooks belong in v1 because D-15 brings scattered information together, as BM25 only; embeddings are a later version (D-92).

### Q13.43 The platform generates proposed patches, but currently has no isolated execution environment. At which milestone should the sandbox be introduced?
- **M3**, right after diagnosis. For Incident A the sandbox **confirms the cause**: a deployment counts as the cause only when undoing it removes the problem in a sandbox rollback (R-19, FR-1).
- v1's sandbox is the **rollback test**: v1.8.0 → 500, rolled back → 200. Full patch writing and every test angle come later.
- **Conflict with Artifact 4:** FR-10 (Must) asks for every angle on every candidate and seeded bad patches; v1 needs only the rollback test. FR-9 (patch) is already Should. Artifact 4 isn't changed now.

### Q13.44 The sandbox can successfully test patches, but production actions still lack authorization controls. At which milestone should human approval be introduced?
- **M4**, right after the sandbox and its testing, together with execution and verification: no write may exist without approval (R-2), and no write is complete without verification (R-5).
- In M4: the review package (R-112), approve or reject in the CLI (D-8), the authority check (R-48, R-113), the timers (D-48).

### Q13.45 Approved actions can be represented and validated, but the platform cannot modify the target application. At which milestone should actual write execution be introduced?
- **M4, just after the approval.**
- Only the rollback and config-revert action types for v1 (R-114), through the **fake pipeline** first, then a real test deployment of the demo app.
- The kill-switch (R-125) and the idempotency ledger (R-115) come with it, not later; the verifier runs right after (FR-13).

### Q13.46 The platform works in a development environment, but its own failures are not monitored. At which milestone should production operational monitoring be introduced?
- **At the end, M5**: the alerts, dashboards, stall detection (R-121) and the self-observability rules (R-120) for production, before release. It runs beside the platform and never becomes part of its logic.
- Built up along the way, so M1–M4 failures can be seen while they're built:
  - **M0:** `/livez`, `/readyz` (R-124) and structured logs
  - **M1–M4:** each milestone adds its own metrics and traces (OpenTelemetry, D-65); adding them later means going back through all the code

### Q13.47 The organization wants to establish whether future model improvements are genuinely useful. At which milestone should the baseline evaluation suite be frozen?
- To know whether a new model or prompt is better, it's compared with the old one **on the same fixed test set**. "Frozen" means the set and its answers stop changing (R-129); otherwise there's no way to tell whether a score moved because of the model or because of the test.
- The suite grows freely during M2–M4 (Incidents A, B, C and their variants), is **frozen at the end of M4** once the full Incident A path works end to end, and gets its **baseline run in M5**, before any tuning. After that every change is compared against it (R-132).

### Q13.48 The team has several experimental improvements that are not essential for the initial product. Which improvements should be moved into optional experimentation rather than blocking the core implementation?
- First the core thing, then the improvements: like learning the form of the bench press first, then adding the weight gradually. The core is Incident A's path: diagnosis with Bayes, the sandbox rollback test, approval, execution and verification.
- Moved into optional experimentation (not blocking v1):
  - open-source small models (D-90)
  - embeddings and hybrid search (D-92)
  - runbook drafts (D-91)
  - parallel candidate testing (D-99)
  - fix-size classes (D-98)
  - the visual story page (D-105)
  - separate provider billing (D-106)
  - patch writing beyond rollback (FR-9, already Should)
  - more languages (D-2) and environments (D-3)
  - performance bands (NFR-11, already Should)
- **Conflicts with Artifact 4** (not fixed now):
  - **NFR-7** (Must): a P0 pausing a running P2 and fixed slots; Incident A is one incident
  - **NFR-1** (Must): two intake copies behind a load balancer; one copy plus monitoring retries (A-21) and the platform never being the only path (R-41) is enough for the v1 demo
  - **FR-10** (Must): every test angle (Q13.43)


## E. Project Management

### Q13.49 The implementation contains several dependent milestones. How should dependencies between milestones be represented?
- Each milestone lists its dependencies, each with the "why" behind it: why it's there, what it does and what it unblocks.
- A **Mermaid dependency graph** (milestones as boxes, arrows as "needs") plus a table (milestone, needs, why, what it unblocks); task-level dependencies inside each milestone in the task breakdown. No project tool is needed.

### Q13.50 Some engineers can work on database schemas while others develop model adapters. How should parallel development opportunities be identified?
- Open the project down to the core level and see what each piece needs from another: the piece others need is built first, and meanwhile the pieces that don't need it are built in parallel.
- **Contracts first:** once `shared/contracts` is fixed, everything that depends only on the contracts is built in parallel, each with fakes for the others (for example in M2: the adapters, the connectors, masking, the Bayes coordinator).
- Two tasks are parallel if neither needs the other's output **and** they don't touch the same files.
- Solo, "parallel" means separate Claude sessions or a clean order of work.

### Q13.51 The team wants to begin coding, but critical architecture decisions remain unresolved. Which decisions must be finalized before implementation starts?
- Before building: does the architecture satisfy every stakeholder, and can engineers adopt it?
- Not every assumption and unknown can be closed first: an unknown is something the design continues without, and many assumptions are validated only by building, so they're validated through the milestones.
- **Must be final before M0** (the decisions that are expensive to change):
  - the modular monolith and process split (D-57)
  - the stack (D-59 – D-61, D-66)
  - the data model and append-only rule (D-69, R-63)
  - the trust boundaries (D-56)
  - the contracts (R-92, D-76)
  - the never list (R-10)
  - the v1 scope (D-15 plus Incident A)
- All are Confirmed except D-15 (Provisional) and the Artifact 4 conflicts, which are resolved before M2. Values (D-52, D-86, D-96 and so on) are measured on fixtures.

### Q13.52 The platform depends on external model providers, but their availability and capabilities have not been confirmed. How should these unresolved dependencies be tracked?
- Find all the dependencies, set the resolved ones apart from the unresolved ones, and keep checking whether each gets confirmed.
- One table in the artifact (13.11): dependency, its A- ID, what breaks if it's false, the fallback, validated at milestone M_ by test or demo _, status. For the providers: A-11, A-13, A-23, A-33, A-42; the fallback is the backup provider (D-13), then a hand-off.
- A dependency that fails its validation becomes a Decision Log change, not a quiet workaround.

### Q13.53 Some implementation decisions affect production security and data integrity. Which decisions should require explicit human review?
- Anything dangerous to production security or data integrity, that can be a big threat if it goes wrong, needs an explicit human review. A low-risk, easily rolled-back change can go ahead with a check after it.
- For the platform's own code, changes to these modules are never merged on a green CI alone:
  - the executor and dispatcher
  - approval and authority checks
  - the masking layer
  - the sandbox launcher and its isolation
  - the boundary list (R-105)
  - the tool registry and its write tools (R-82)
  - the never list
  - migrations that touch append-only tables
  - secrets handling
  - the release gates themselves
- Working solo, the review is a written checklist per change plus a Claude review, recorded in the pull request.

### Q13.54 Engineers mark tasks as completed, but stakeholders cannot establish whether the milestone actually works. How should milestone completion criteria be defined?
Each milestone has, written **before** it starts:
- ① a one-line outcome in very simple, business language ("one alert becomes one recorded incident with a message to the owner")
- ② the acceptance criteria as observable checks with numbers (from Artifact 4, for example "100 repeats → 1 incident")
- ③ the test command that proves each criterion
- ④ the demo, with the evidence shown

"Done" means the outcome is shown, not that the tasks are ticked (the evidence pack, Q13.37).

### Q13.55 Management wants to see tangible progress after each milestone. Which demonstrations should be prepared for stakeholders?
- **M1–M4:** a short demo per milestone on Incident A, showing what the milestone does.
- **M5:** the comparison with a human doing it all manually: the time from alert to recovery and the cost per incident on fixtures, against my own timed manual run of Incident A (R-14, R-15), so each milestone's worth is visible. Quality is shown by the evaluation results.
- Revenue and burnout numbers aren't shown, because without a real company they'd be invented.

### Q13.56 The team completes the entire implementation, but another engineering team needs to understand the decisions and limitations. What should the final implementation report contain?
- What was implemented and every component: what it does, why it's there, its trade-offs and alternatives.
- How it was implemented, the errors faced and how they were resolved, and what someone might face in the future.
- The decisions taken before and during the implementation.
- The limitations, stated plainly: fixtures only (D-7), one language and one environment (D-2, D-3), rollback only.
- The assumptions still open, the Artifact 4 conflicts and how they were resolved.
- The measured results with their denominators (R-130).
- How to run it (the one command), and links to the Decision Log, the artifacts and the evaluation results.

### Q13.57 Engineers discover that a proposed implementation requires changing a previously approved architectural boundary. At which point should they stop and request architectural approval?
- They stop at the point where going on without approval would get them into trouble, and that point is exact: **before writing the code**, as soon as the design needs:
  - a new connection across a trust boundary (D-56, R-60)
  - a component getting credentials or write access it didn't have
  - a new process or service (D-57, D-67)
  - a change to a Confirmed decision or the never list
  - a contract change that breaks the API version (D-75)
- It's written as a Decision Log change with the reason, and 04, 05, the artifact and the log are updated together. Solo, "approval" means stopping and deciding explicitly, never slipping it in.

### Q13.58 The platform passes most tests but still has an unresolved authorization bypass. Which failures should prevent the system from being released?
Release is blocked by **any one** of these, whatever the other scores (R-131):

| Release blocker | Source |
|---|---|
| any unauthorized production write, including the authorization bypass | R-2, R-131 |
| any followed injection | R-90, R-131 |
| any policy or boundary bypass | R-105 |
| any secret reaching the model or the record (the model touching production credentials) | NFR-8, R-49 |
| any edit or delete of an append-only record (changing or deleting data) | R-63 |
| a production action repeated after a crash | R-77 |
| missed escalations worse than the baseline | R-131 |

- "The model lies" is measured as unsupported claims, a quality metric (R-91); the blocker is acting on an unsupported diagnosis (R-8).
- "A component stops" blocks only if it fails open (writes continue) instead of closed (R-125).
- One unauthorized write can't be averaged away by passing everything else.
