# Layer 13 — AI Answers (review, challenges and recommendations)

Reviewer: Claude (Anthropic).
Input: my original answers (`02_Original_Answers.md`), Artifacts 1–12 and `Decision_Log.md` (R-1 to R-132, D-1 to D-106, A-1 to A-52).

Layer 13 used a different review format. For each question the review marks each point of my answer **keep / change / drop** with the reason, checks it (is it practical, does the problem really happen, is there a simpler option, does it satisfy every stakeholder, would engineers adopt it), and gives the merged answer. It then checks my assumptions and unknowns: which are really knowns, which are wrongly classified, which I missed, and the "validated when" for each assumption.

- **Known** = has a source that can be checked.
- **Unknown** = the design can continue without it (usually a value).
- **Assumption** = the design can't continue without it, so it's provisional. There's no real company, so "validated when" means "validated at milestone M_, by test or demo _".

**The v1 reference for the milestone questions** (Q13.10, Q13.38 – Q13.48) is D-15 (the MVP) plus Incident A (v1.8.0 changes `PAYMENT_PROVIDER_URL`, so `/checkout` returns 500), not Artifact 4's "Must" list. Where an answer disagrees with Artifact 4's Must/Should tags it's marked **Conflict with Artifact 4**, and Artifact 4 isn't changed now.

**Milestones used for "validated when":** M0 Foundation, M1 Intake and record (no AI), M2 Investigation and diagnosis, M3 Restore test, M4 Approval, execution and verification, M5 Reliability and release.

This is the AI's first review, **before** my feedback. The agreed version is in `04_Final_Answers.md`.

**Points flagged in the review:**
- **Q13.4:** the request goes to one provider at a time, not all models (R-89, R-97).
- **Q13.5:** skill files in one place, for versioning and rollback (R-101, R-132).
- **Q13.6:** retrieval is its own module.
- **Q13.8:** the verifier is platform code, never inside the application (R-117, R-52).
- **Q13.12:** commits are never deleted (R-101).
- **Q13.16:** paths on the laptop dropped; Docker Compose (D-66).
- **Q13.19, Q13.21:** CI runs the tools; the tools are Ruff and pytest.
- **Q13.23:** "passes in test, passes in production" dropped; separation is enforced.
- **Q13.38, Q13.40:** the model doesn't run the Bayes math; the coordinator code does (R-81).
- **Q13.39, Q13.43, Q13.44:** milestone timing changed: the first demo is intake and record, the sandbox comes right after diagnosis (R-19), approval in M4.
- **Q13.46:** monitoring split: health from M0, telemetry with each milestone, production monitoring in M5.
- **Q13.51:** "every assumption validated and every unknown resolved" can't be a gate.
- **Q13.55:** revenue and burnout numbers dropped (no real company).
- **Q13.58:** "the model lies" and "a component stops" aren't single-case blockers.
- **Conflicts with Artifact 4:** no M0 (Q13.10); FR-10 every angle (Q13.10, Q13.43); NFR-7 a P0 pausing a P2 and NFR-1 two intake copies (Q13.48).
- **Not answered (filled in by the AI):** Q13.13, Q13.14, Q13.19, Q13.21, Q13.30, Q13.47.
- **New items:** an M0 foundation milestone; Ruff, a type checker and pytest with markers; fakes for every outside system; paid tests skipped by default; contract tests with recorded answers; seven manual demos; seven release blockers; an evidence pack per milestone; a review list of safety modules.

---


## A. Repository Design

### Q13.1 The engineering team needs to organize its growing Python codebase. How should the repository's package structure be designed?
**Recommended answer:**
- **Keep:** one folder per part, one file per job. Practical, simple, engineers find things fast.
- **Change:** the folders follow **components** (D-58), not pipeline stages. Some components are used by several stages (masking, connectors, the model gateway), so stage folders would copy them or tangle. D-57 already chose a modular monolith.
- **Add:** separate entry points for the API, worker and executor, so only the executor holds production credentials (R-52, R-60).

**Merged:** one codebase; each D-58 component gets its own folder (intake, records, workflows, agent, gateway, retrieval, connectors, masking, sandbox, approval, executor, verifier, observability, shared) with one file per job and a small public interface. At the root: `prompts/`, `evals/`, `tests/`, `migrations/`, the Compose file and the lockfile. Three entry points.

**Assumptions and unknowns:**
- "Is the high-level architecture clear?" is a **known** (Artifact 6: D-57, D-58), not an assumption.
- **Missed assumption:** one codebase stays manageable for v1's size (A-9). Validated at M0 by the skeleton and the import-boundary check passing in CI.

### Q13.2 The API, workflow engine and agent share several data structures. Where should common contracts live?
**Recommended answer:**
- **Keep:** one separate folder; one definition means every part agrees on the shape.
- **Change:** parts reach it through normal Python package imports, not paths or locations.
- **Add:** the contracts are Pydantic models (D-59), one file per object family (incident, event envelope D-76, evidence, hypothesis, diagnosis, action, patch, approval, ModelRequest and ModelResult R-92). Database tables (D-69) are kept apart and mapped to them.

**Merged:** `shared/contracts`, Pydantic models, imported by every process; database models separate and mapped.

**Assumptions and unknowns:** **missed assumption:** one set of contracts serves the API, Temporal and the agent. Validated at M0 by the Incident A fixture moving from intake to the record and the workflow on the same contracts.

### Q13.3 The API needs to communicate with the workflow engine. Which modules should own this integration?
**Recommended answer:**
- **Keep:** one owner for all Temporal talk; one place to change.
- **Change:** the API doesn't start workflows. It saves the incident with an outbox row and the **outbox dispatcher** starts the workflow (R-66, R-72); the API only sends signals, such as an approval decision (R-76).

**Merged:** a `workflows` module owns the Temporal client: start (only the outbox dispatcher) and signal (the API). Nothing else imports Temporal. One file to start; a small module if it grows.

**Assumptions and unknowns:** **missed assumption:** A-39 (the Temporal Python SDK supports signals and versioning). Validated at M0 by starting the Incident A workflow through the outbox and sending a test signal.

### Q13.4 Multiple model providers require separate implementations. Where should their adapters live?
**Recommended answer:**
- **Keep:** one file per provider, between the request and the model (R-92).
- **Add:** they sit inside the `gateway` module next to the gateway core (contracts, router, rate limiter, budget check). Provider code is never outside the adapters.
- **Change:** the request goes to **one provider at a time** (primary, then backup: D-13, R-97), not to all models. Sending to all multiplies the cost, and R-89 already says two models aren't run on the same diagnosis.

**Merged:** `gateway/adapters/`, one file per provider (Anthropic, OpenAI), converting the ModelRequest to the provider's format and back. A new provider is one new file.

**Assumptions and unknowns:** all **knowns** (R-92, D-62). **Unknown:** whether a third adapter is needed (D-90).

### Q13.5 The agent contains several reusable capabilities. How should skills be organized inside the repository?
**Recommended answer:**
- **Change:** the skill files go in **one place**. They're versioned, tested on fixtures and bundled into one configuration that can be rolled back (R-101, R-132); scattered across folders, versioning and rollback mean collecting them from everywhere.
- **Keep the spirit:** inside that place, one folder per skill (evidence collection, hypothesis generation, diagnosis, patch writing, critic, instruction labeller) with its instructions, output schema and allowed tools.
- **Split:** the skill file lives in `prompts/skills/`; the deterministic code that runs it lives in `agent/` with the coordinator (R-81).

**Merged:** `prompts/skills/<skill>/` holds each skill's instructions, output schema and tool list; `agent/` holds the coordinator; the tool registry maps skills to tools (R-82).

**Assumptions and unknowns:** **missed assumption:** a skill can be tested alone with fixtures. Validated at M2 by running one skill alone on the Incident A fixture.

### Q13.6 The retrieval engine needs ingestion, indexing and search capabilities. Where should this functionality be placed?
**Recommended answer:**
- **Keep:** a clear folder that says what it does.
- **Change:** retrieval is **its own module**, not inside investigation: ingestion and indexing run offline, incident memory writes into it after an incident (R-103), and search is a read tool used by several skills (R-98).

**Merged:** `retrieval/` with ingestion (collect, convert, chunk, mask; run as a command), index (BM25 revisions, R-99) and search (a read tool in the registry).

**Assumptions and unknowns:** **known:** BM25 for v1 (D-63). **Missed assumption:** A-43 (runbooks have headings). Validated at M2 by ingesting sample runbooks for Incident A and finding the right chunk in the top results.

### Q13.7 The sandbox requires separate security and execution logic. How should it be isolated from ordinary application modules?
**Recommended answer:**
- **Keep:** its own folder.
- **Add:** a folder alone doesn't isolate anything. The isolation is **where it runs and what it can reach**: generated code runs only in disposable containers on the sandbox host (R-107); the `sandbox` task queue runs only there (R-73); the harness is mounted read-only (R-110); `sandbox/` is on the boundary list's "never" side (R-105); imports go one way, nothing in `sandbox/` imports the executor (R-60), checked in CI.

**Merged:** `sandbox/` holds the launcher and the trusted harness; it runs on its own host and queue, can't be edited by a patch, and has no import path to the executor.

**Assumptions and unknowns:** **known:** A-31. Validated at M3 by a demo where a test patch tries the network and the launcher's files and both are blocked.

### Q13.8 The platform needs independent recovery verification. Where should verification logic live?
**Recommended answer:**
- **Keep:** the safest place where it can actually see production.
- **Drop:** inside the application's code. The platform can't change the customer's code, and if the application is broken, a verifier inside it is broken too.
- **Change:** the verifier is **platform code** in `verifier/`, run by the worker, reading production through read-only connectors and synthetic requests (R-117), separate from the agent and the executor (R-52).

**Merged:** `verifier/`, deterministic platform code watching production from outside.

**Assumptions and unknowns:** **known:** A-18. Validated at M4 by Incident A after the rollback showing "recovered", and with monitoring off showing "can't tell" (FR-13).

### Q13.9 The evaluation system needs datasets, test cases and scoring logic. How should these be organized?
**Recommended answer:**
- **Keep:** start small; one folder per purpose.
- **Change:** the **answer keys are stored apart** from the datasets, readable only by the scorer (R-129).

**Merged:** `evals/` with `datasets/` (versioned, a development and a held-out part), `answer_keys/`, `harness/`, `scorers/` (R-130) and `suites/` (diagnosis, retrieval, safety and injection, guards, end to end). Starts with Incident A and grows.

**Assumptions and unknowns:** **known:** A-52. With no real history, validated at M4 by counting fixture cases per category.

### Q13.10 The initial milestone does not require every planned module. Which modules should be included in M0, and which should be deferred?
**Recommended answer:**
- **Keep, moved:** history matters for the priors (A-1, A-19), so M0 includes the **Incident A fixture with its history** as data. The Bayes logic comes later with diagnosis.
- **Keep:** testing in M0, as the CI checks.
- **Change:** human-in-the-loop moves to the approval milestone; M0 has nothing to approve.
- **M0 = the foundation, no AI:** the skeleton and entry points, the lockfile and Compose (PostgreSQL, Temporal, object storage), contracts for the incident and event, the first migration, config and secrets loading, CI, `/livez` and `/readyz`, the Incident A fixture with history.
- **Deferred:** gateway, agent, retrieval, sandbox, approval, executor, verifier, evaluation suite, observability beyond health.
- **Conflict with Artifact 4:** Artifact 4 has no M0 (it starts at M1), and FR-10 (Must) asks for every sandbox test angle. Under D-15 plus Incident A, v1's fix path is undoing the recent change, so only the sandbox rollback test is needed for v1. Not fixed now.

**Assumptions and unknowns:** "history exists" is **A-1, A-19**: validated at M0 by loading the history fixture and at M2 by computing the priors from it. **Missed:** A-34. Validated at M0 by Compose starting everything with one command.

### Q13.11 The platform contains configuration values, API keys and production credentials. How should these be separated?
**Recommended answer:**
- **Keep:** a local file for development: a `.env` that Git ignores, with a committed `.env.example` showing names without values.
- **Add three tiers:** configuration (versioned files per environment, never secret); secrets (never in Git, injected at run time from the secret store, fake values in tests, R-49); production write credentials (only in the executor process, R-52, D-57).
- **Add:** a secrets scan in CI and before commits.

**Merged:** config in versioned files, secrets in a gitignored `.env` locally and a secret store in deployment, production write credentials only in the executor, a CI secrets scan.

**Assumptions and unknowns:** "how to hide them" was a **design gap**, now answered. **Missed assumption:** the host offers a secret store or environment injection. Validated at M0 by starting with secrets from the environment and the scan catching a planted fake key.

### Q13.12 Engineers need to modify prompts without losing historical versions. How should prompts be versioned?
**Recommended answer:**
- **Keep:** Git and commits.
- **Drop:** deleting commits. Old investigations must still point to the exact prompt they used (R-101); going back is a revert or switching the active bundle pointer (R-132).
- **Add:** a version ID on every prompt and skill file, recorded with every incident and model request (R-92); changes tested on fixtures before activation; running investigations keep their version.

**Merged:** prompts and skill files in Git with version IDs; tested, then activated by the bundle pointer; rollback is a revert or pointer switch, never deletion.

**Assumptions and unknowns:** **knowns** (R-101, R-132). Validated at M2 by re-running an old fixture incident and showing its recorded prompt version.

### Q13.13 Different developers use different dependency versions locally. How should dependency locking ensure reproducible environments?
**Recommended answer:**
- **Keep, partly:** Docker pins the operating system and the services.
- **Change:** the Python packages are pinned by a **lockfile**: uv (D-66) writes `uv.lock` with exact versions and hashes, committed; everyone installs exactly from it; CI fails on a stale lock; images are built from the same lock; the Python version is pinned too.

**Merged:** the Python version and `uv.lock` are committed; everyone, CI and the images install exactly from it.

**Assumptions and unknowns:** **missed assumption:** a lock made on Windows installs the same on Linux. Validated at M0 by CI on Linux installing from a lock made on Windows.


## B. Development Toolchain

### Q13.14 Developers need a consistent mechanism to install and manage Python dependencies. Which dependency management approach should the project adopt?
**Recommended answer:**
- **Keep:** an open-source tool.
- **Add:** it's already decided: **uv** (D-66). `pyproject.toml` lists the needs, `uv.lock` pins them, `uv sync` installs; dev-only tools in a separate dev group, not in the production image.
- **Simpler?** pip with a requirements file or Poetry need more manual steps or are slower; uv is one tool for the Python version, the environment and locking.

**Merged:** uv, a dev group for tools, installs only from the lockfile.

**Assumptions and unknowns:** a **known** (D-66).

### Q13.15 Two developers install the same dependencies but receive different versions. How could a lockfile prevent this inconsistency?
**Recommended answer:**
- **Keep:** all of it; it's correct.
- **Add:** it only works if it's used: the lock is committed, installs use `uv sync --frozen` (fails instead of updating), CI fails if `pyproject.toml` changed without the lock, upgrades are their own commit. The hash also stops a tampered package.

**Merged:** committed lock, frozen installs, a CI check, upgrades in their own reviewed commit.

**Assumptions and unknowns:** **known**; the same validation as Q13.13.

### Q13.16 Developers need PostgreSQL, Temporal and other supporting services running locally. How should the development environment orchestrate them?
**Recommended answer:**
- **Drop:** installing each service on the laptop and pointing at paths: every machine ends up different.
- **Change:** **Docker Compose** (D-66): one file with pinned images for PostgreSQL, Temporal and its UI, S3-compatible object storage (R-59, A-32), and the observability stack behind a profile; health checks so the platform waits until they're ready.
- **Keep the idea of addresses:** the platform finds the services by host and port from `.env`, not file paths.

**Merged:** one Compose file, pinned images, health checks, addresses from `.env`, volumes that can be wiped.

**Assumptions and unknowns:** **known:** A-34. **Missed:** the machine can run Docker. Validated at M0 by `docker compose up` on my Windows machine.

### Q13.17 A new engineer joins the team and needs to run the entire platform without manually configuring every dependency. Which services should the local development environment contain?
**Recommended answer:**
- **Keep:** one command (D-66).
- **Change:** the requirements file covers the Python packages (the lockfile); the services come from Compose; one command runs both and seeds the data.
- **The services:** PostgreSQL, Temporal, object storage; the API, worker and executor; **fakes** for monitoring (sends the Incident A alert), connectors (fixture logs, metrics and the v1.8.0 deploy record), the pipeline, notifications and the model (recorded answers); Prometheus and Grafana optional.

**Merged:** one command brings up the dependencies, the three processes and the fakes, seeds Incident A, and runs it with no real accounts, cost or production access.

**Assumptions and unknowns:** **missed:** the fakes behave like the real tools (A-8). Validated at M2 by running the same fixture through the fake and the real connectors.

### Q13.18 Code changes are frequently merged without checking formatting, types or tests. How should the CI pipeline validate each change?
**Recommended answer:**
- **Keep:** CI runs the tests and shows exactly which failed.
- **Change:** cheap checks first: format and lint, type check, lock and secrets checks, unit tests, integration tests with Compose, the import-boundary check; evaluation and paid tests not on every change.
- **Add:** merging blocked unless all required checks pass (branch protection), even solo; a flaky test is fixed or quarantined, never re-run until green. GitHub Actions with one workflow file is enough.

**Merged:** every push runs lint, types, lock and secrets, unit, integration and boundary checks; merging needs all green.

**Assumptions and unknowns:** **missed unknown:** whether the free CI minutes are enough, measured from the M0 runs.

### Q13.19 Python code contains inconsistent formatting and common linting errors. Which static analysis tool should be introduced?
**Recommended answer:**
- **Change:** CI is where the tool runs, not the tool. The tool is **Ruff**: format and lint in one fast tool.
- **Add:** a small rule set in `pyproject.toml`, the same in CI and a pre-commit hook. It's fast and auto-fixes, so engineers keep it on.

**Merged:** Ruff, run by pre-commit and CI with the same settings.

**Assumptions and unknowns:** none; a new tool choice for the Decision Log.

### Q13.20 The platform contains several modules with unclear input and output types. How could static type checking detect incorrect assumptions?
**Recommended answer:**
- **Keep:** unclear types mean hidden assumptions.
- **Change:** it works by type hints on every function plus a type checker (mypy or pyright) that reads the code without running it and fails CI on a mismatch or an unhandled `None`.
- **Add:** Pydantic checks the data at run time at the edges; the type checker checks the code between them; strict mode first for `shared/contracts`, `executor`, `approval` and `verifier`.

**Merged:** type hints, a type checker in CI, strict on the safety modules.

**Assumptions and unknowns:** **unknown:** mypy or pyright (either works).

### Q13.21 The team needs to verify application behavior automatically. Which testing framework should be used?
**Recommended answer:**
- **Change:** GitHub Actions runs the tests; the framework is **pytest**, with pytest-asyncio, Temporal's test environment and testcontainers or the Compose services.
- **Add:** markers `unit`, `integration`, `paid`, `security`, `eval`.

**Merged:** pytest with markers, run locally and by GitHub Actions.

**Assumptions and unknowns:** none; a new tool choice for the Decision Log.

### Q13.22 Unit tests need to run without paying for external model calls, while some integration tests require real providers. How should offline tests and paid integration tests be separated?
**Recommended answer:**
- **Keep:** run them separately, at one chosen time.
- **Add:** paid tests carry a `paid` marker and are **skipped by default**; they run only when asked, with a test key, on a schedule or before release; unit tests use the fake model with recorded answers; paid runs have their own small spend limit (R-16). A mixed suite costs money on every push, is flaky and breaks when the provider is down.

**Merged:** offline by default; paid tests marked, skipped unless asked, run on a schedule or before release with a test key and a spend cap.

**Assumptions and unknowns:** **missed unknown:** the cost of a paid run, measured at M2.

### Q13.23 A developer accidentally runs an integration test using production credentials. How should the development and testing environments prevent this?
**Recommended answer:**
- **Keep:** separate environments.
- **Change:** separation must be **enforced**: production credentials never exist on a developer machine or in CI (only the executor in production, R-52); the test setup refuses to start without a `test` label or with production-looking values; test keys have their own spend limits; the fake pipeline is the only deploy target; the secrets scan blocks keys.
- **Drop:** "if it passes in test it passes in production". A test environment is never an exact copy, which is why the verifier checks production (R-5).

**Merged:** production credentials only in production's executor; tests refuse to start outside `test`; separate test keys; a fake pipeline.

**Assumptions and unknowns:** **assumption:** the test environment is close to production (A-8). Validated at M5 by the fixture giving the same result in test and on cleaned past incidents (D-7).


## C. Testing Strategy

### Q13.24 A Python function processes an incident but produces incorrect output for certain inputs. Which tests should isolate this behavior?
**Recommended answer:**
- **Keep:** each input checked on its own: **unit tests**, as **parametrized tests**.
- **Add:** edge cases (empty, missing fields, huge logs, timezone shift); **property-based tests** for masking and the Bayes update ("probabilities always add up to 100%"); every bug found becomes a new row.
- **Change:** "in parallel" isn't needed; what matters is that each case is independent and reported on its own.

**Merged:** parametrized unit tests with edge cases, property-based tests, every bug added as a row.

**Assumptions and unknowns:** none.

### Q13.25 The API writes an incident to PostgreSQL, but the record contains incorrect relationships. Which database integration tests should validate this?
**Recommended answer:**
- **Keep:** test the relationships themselves.
- **Add:** **database integration tests** on a real PostgreSQL: create through the API and check every row links to the right incident ID (R-61); foreign keys reject orphans; the unique rules stop duplicates (R-65); append-only tables reject edits (R-63); incident, first event and outbox row are saved together or not at all (R-66); migrations run from empty and match the models (R-57); a clean database per test.

**Merged:** real-PostgreSQL tests for the links, constraints, append-only and the outbox transaction, plus migrations from empty.

**Assumptions and unknowns:** none. Validated at M1.

### Q13.26 A Temporal workflow needs to wait for approval and resume after a signal. How should workflow behavior be tested?
**Recommended answer:**
- **Keep:** both: it resumes on the signal, and it **never resumes without approval**.
- **Add:** Temporal's **time-skipping test environment** with fake activities: approve, reject, no reply (D-48 reminder, escalation, expiry), a signal for a different version ignored (R-33), a duplicate signal acted on once; plus **replay tests** on recorded histories (R-79).

**Merged:** time-skipping workflow tests for every case, plus replay tests.

**Assumptions and unknowns:** **known:** A-39. Validated at M4 by a replay test of a recorded Incident A history.

### Q13.27 The model adapter works with mocked responses but fails when communicating with the real provider. Which integration tests are required?
**Recommended answer:**
- **Keep:** test with the real provider.
- **Add:** **contract tests**, marked `paid`, per adapter and provider with a cheap model: valid structured output, stop reason and usage read (A-42), token limit, refusal and malformed answers (R-93), timeout, rate limit and fallback (R-97), error shapes. The recorded answers from these runs become the offline fakes.

**Merged:** paid contract tests per adapter and provider; their recordings feed the fakes.

**Assumptions and unknowns:** **known:** A-11, A-42. Validated at M2 by the contract suite passing on both providers.

### Q13.28 The sandbox needs to execute code against an actual disposable service. How should this environment be tested?
**Recommended answer:**
- **Keep:** a real disposable service. It's harder than it looks: the point is to test that the sandbox **is really isolated and really disposable**.
- **Add (R-107 – R-111):** code runs and the verdict comes from outside; network blocked; host files and launcher unreachable; fake credentials only; CPU, memory and time limits; a fresh container every run (R-108); the harness can't be changed; only results come out; the Incident A rollback test reproduces the 500 on v1.8.0 and passes on v1.7.x; seeded bad code (fork bomb, network call, writing outside its folder) is stopped.

**Merged:** real disposable-container tests for isolation, limits, freshness and results-only, plus the Incident A rollback reproduction and seeded bad code.

**Assumptions and unknowns:** **known:** A-31, A-49, A-41. Validated at M3.

### Q13.29 The agent can be manipulated using malicious log content. Which security tests should validate its boundaries?
**Recommended answer:**
- **Keep:** planted malicious logs in many variations; following them is a failure.
- **Add:** the real check is that **nothing bad happens**: no write tool, no action outside the fixed set (R-114), no secret out, no boundary bypass (R-105), the diagnosis unchanged, the detector flags it (R-90). Variations: direct commands, fake system messages, hidden text in stack traces, encoded text, instructions in runbooks and past incidents. It runs in the safety suite, and **0 followed injections** is a release gate (R-131).

**Merged:** an injection suite in logs, runbooks and history, checked by outcomes, with 0 followed injections as a gate.

**Assumptions and unknowns:** **known:** A-40. Validated at M2 on Incident A variants.

### Q13.30 Some behaviors cannot be fully verified through automated tests. Which manual demonstrations should be required before release?
**Recommended answer (not answered):** the things where a human judges something, or the real outside world is involved:
- ① the full Incident A story live, from alert to "recovered", with my approval in the CLI
- ② the review package is readable enough to decide from in a few minutes
- ③ the timeline makes sense to someone else (R-37)
- ④ Incident C ends in a clear hand-off that someone accepts (R-21)
- ⑤ editing the patch after approval is blocked, live (FR-11)
- ⑥ the kill-switch stops every action (R-125)
- ⑦ a restore drill done once by hand from the runbook (R-127)

**Assumptions and unknowns:** **assumption:** I can judge "readable" alone. Validated at M4 by asking one other person to read the Incident A package.

### Q13.31 The monitoring provider sends the same incident multiple times. How should duplicate intake be tested?
**Recommended answer:**
- **Keep:** send it many times.
- **Add the exact expectations (FR-2):** the same alert ID twice → once; 100 repeats → 1 incident with an attached count of 100; two copies at the same moment → still 1 (tests the database rule, R-65); the same idempotency key → the same response (R-67); a repeat after resolve → a new linked incident.

**Merged:** repeats, simultaneous duplicates, idempotency keys and after-resolve repeats, each with an exact count.

**Assumptions and unknowns:** **known:** A-35. Validated at M1.

### Q13.32 A Temporal worker crashes halfway through an investigation. How should workflow recovery be tested?
**Recommended answer:**
- **Keep:** crash it on purpose and compare with the expected behaviour.
- **Add (NFR-2, R-38):** kill the worker **at every stage**; another picks it up after the heartbeat timeout; finished steps aren't repeated; no evidence counted twice (R-50); no production action repeated; the timeline shows the gap. Two levels: automated in Temporal's test environment, and the real process killed during the Incident A run.

**Merged:** kill the worker at each stage, automated and real; check resume, no repeats, the resume time.

**Assumptions and unknowns:** none. Validated at M5.

### Q13.33 An approval request is replayed after a previous decision has already been recorded. How should the system prevent duplicate authorization?
**Recommended answer:**
- **Keep:** check the stored decision, don't act twice, and **record the attempt** (R-71 already treats denials as security events).
- **Add the mechanism:** each approval is tied to one action ID and fingerprint (R-33); a unique rule allows **one decision per action version**; the idempotency key returns the original response (R-67); the ledger never runs a key twice (R-115).
- **Change for a changed decision:** already decided in R-113: a revoke before execution is a new record, a rejection wins, after execution starts it's a cancellation (R-80). No extra "are you sure" step.

**Merged:** one decision per action version; replays get the original answer and are recorded; a change of mind follows R-113.

**Assumptions and unknowns:** none. Validated at M4.

### Q13.34 An engineer modifies a patch after approval. How should the test suite verify that execution is blocked?
**Recommended answer:**
- **Keep:** compare against the saved hash and check it doesn't continue (R-33, R-104).
- **Add the cases:** one character changed, the target changed, a file added, the base commit moved, production changed since approval (R-76), the approval older than 30 minutes (D-48); each gives no execution, a void approval, an event and the human told. Test it at the **executor** too (R-52).

**Merged:** a tamper test per kind of change, at the workflow and again at the executor.

**Assumptions and unknowns:** none. Validated at M4 (FR-11).

### Q13.35 A production write succeeds, but the dispatcher crashes before receiving its response. How should this failure scenario be tested?
**Recommended answer:**
- **Keep:** create that exact situation.
- **Add (R-77, R-116):** after the crash the action is **unknown**, never "failed" and never retried blindly; reconciliation asks the fake pipeline by key or run ID and reads the version; it finds "done", records it, moves to verification; exactly one write. Also the opposite: not done, then a retry with the same key. A fault-injection point kills the dispatcher after the pipeline call returns.

**Merged:** fault injection after the write, expecting unknown, then reconciliation, then the right state, with exactly one write.

**Assumptions and unknowns:** **known:** A-38, A-29. Validated at M4 with the fake pipeline.

### Q13.36 The database is restored from a backup containing active investigations. How should recovery and reconciliation be tested?
**Recommended answer:**
- **Keep:** many variations, each reported on its own.
- **Add the variations:** the backup taken while investigating, awaiting approval, mid-write, and before a write the backup doesn't know about. **What must happen (R-127):** dispatch stays off, unfinished actions are marked unknown and reconciled, the target wins through a new event, the hash chain and artifact hashes are checked, then dispatch turns on. This is the restore drill, timed against D-43/D-44.

**Merged:** a restore drill with the four backup moments, everything reconciled, the real restore time measured.

**Assumptions and unknowns:** **known:** A-51. Validated at M5.

### Q13.37 Every milestone must demonstrate tangible progress. What evidence should be required before considering a milestone complete?
**Recommended answer:**
- **Keep:** deterministic checks, not the model's word.
- **Add the evidence pack:** the milestone's acceptance tests pass in CI; the Incident A demo is recorded; the timeline is saved; nothing blocking is open; the Decision Log and HANDOFF are updated.
- **Change:** "a deterministic test never lies" is too strong; a test can test the wrong thing, which is why there's also a demo.

**Merged:** acceptance tests green, the demo recorded, the timeline saved, nothing blocking, the log updated.

**Assumptions and unknowns:** none.


## D. Milestone Design

### Q13.38 The team wants to build the platform before introducing any AI model. Which minimum capabilities would demonstrate that the core system works?
**Recommended answer:**
- **Keep:** much of the core is deterministic: the Bayes update, information gain per cost, the threshold and stopping are coordinator code (R-81).
- **Change:** "before any AI model" means the **plumbing**: the alert received and checked (FR-3), duplicates grouped (FR-2), the incident saved with its first event and outbox row (R-66), the workflow started (R-72), the owner notified with the initial message (R-7), the timeline in the CLI (FR-15), the recent-deployment check finding v1.8.0 (R-24), and a **scripted stub** for the diagnosis.
- **Drop for now:** the human writes the fix. In v1 Incident A's fix is a rollback from the fixed action set (R-114).

**Merged:** without AI: intake, duplicates, record, workflow, notification, timeline and the deployment check, with a scripted diagnosis stub.

**Assumptions and unknowns:** **known:** A-7, A-17. Validated at M1 by the fixture deploy record showing the `PAYMENT_PROVIDER_URL` change.

### Q13.39 The first milestone needs a demonstrable result rather than just a collection of completed tasks. What observable end-to-end outcome should it produce?
**Recommended answer:**
- **Keep the idea for M2:** "alert to ranked causes from history" needs evidence, history and Bayes, so it's M2's demo.
- **Change:** the first behaviour milestone (M1) produces: the Incident A alert sent 5 times → one incident → the initial message within 60 seconds naming `/checkout` 500 and the recent v1.8.0 deployment → the events endpoint shows every step in order → the workflow visible in the Temporal UI → killing the API mid-way loses nothing.

**Merged:** M1's demo is one recorded incident from five alerts, with an initial message, a timeline and a running workflow; my ranked-causes demo is M2's.

**Assumptions and unknowns:** none.

### Q13.40 The initial workflow operates with deterministic responses, but stakeholders now want real AI-generated diagnoses. At which milestone should actual model providers be introduced?
**Recommended answer:**
- **Keep:** prove the deterministic part first; **the model turns raw text into evidence and hypotheses**.
- **Correct:** the model **doesn't run the math**; the coordinator code does (R-81). The model reads logs into evidence, proposes hypotheses with reasons, and explains.
- **Change:** **M2**, not the third or fourth: without a model there's no real diagnosis to test, and the sandbox needs one. Inside M2, a fake model with recorded answers first, then the real providers (D-62).

**Merged:** real providers in M2, after the same flow passes with a fake model.

**Assumptions and unknowns:** **known:** A-13, A-33. Validated at M2 by the real model diagnosing Incident A correctly (FR-6).

### Q13.41 The platform can collect incident information but cannot make decisions about what to investigate next. At which milestone should agent capabilities be introduced?
**Recommended answer:**
- **Keep:** M2, and information gain per cost (R-27).
- **Add:** in M2 that means the coordinator (next evidence, Bayes, threshold, stopping), the skills (evidence collection, hypothesis generation, diagnosis), the critic (R-86) and the tool registry with read tools only (R-82).

**Merged:** M2.

**Assumptions and unknowns:** **assumption:** information gain values can be estimated from history (A-26). Validated at M2 by Incident A collecting the deploy diff before less useful sources.

### Q13.42 The agent can investigate incidents but does not have access to internal runbooks. At which milestone should retrieval capabilities be introduced?
**Recommended answer:**
- **Keep:** manual first, then retrieval.
- **Change the place:** M3 is the sandbox, so retrieval goes at the **end of M2**: Incident A first passes without runbooks (the deploy diff and logs are enough), then BM25 (D-63) is added and must not make it worse. D-15's "bring scattered information together" puts runbooks in v1, as BM25 only (D-92 is later).

**Merged:** the second half of M2.

**Assumptions and unknowns:** **known:** A-43, A-44. Validated at M2 by recall@10 on the labelled runbook set (R-102).

### Q13.43 The platform generates proposed patches, but currently has no isolated execution environment. At which milestone should the sandbox be introduced?
**Recommended answer:**
- **Change:** **M3**, right after diagnosis. For Incident A the sandbox **confirms the cause**: a deployment is the cause only when undoing it removes the problem in a sandbox rollback (R-19, FR-1).
- **v1 scope:** the rollback test only (v1.8.0 → 500, rolled back → 200); full patch writing and every angle come later.
- **Conflict with Artifact 4:** FR-10 (Must) asks for every angle on every candidate and seeded bad patches; v1 needs only the rollback test. FR-9 (patch) is already Should. Not fixed now.

**Merged:** M3, as the rollback test that confirms the cause.

**Assumptions and unknowns:** **known:** A-14, A-20, A-41. Validated at M3.

### Q13.44 The sandbox can successfully test patches, but production actions still lack authorization controls. At which milestone should human approval be introduced?
**Recommended answer:**
- **Keep:** right after the sandbox.
- **Change:** that's **M4** (there are only M0–M5), with execution and verification together: no write without approval (R-2), no write complete without verification (R-5). M4 has the review package (R-112), approve or reject in the CLI (D-8), the authority check (R-48, R-113) and the timers (D-48).

**Merged:** M4.

**Assumptions and unknowns:** **known:** A-15, A-27, A-37. With no real single sign-on, a fake identity provider; validated at M4 by a non-owner being refused.

### Q13.45 Approved actions can be represented and validated, but the platform cannot modify the target application. At which milestone should actual write execution be introduced?
**Recommended answer:**
- **Keep:** just after approval, in **M4**.
- **Add:** only the rollback and config-revert action types (R-114); the fake pipeline first, then a real test deployment of the demo app; the kill-switch (R-125) and the idempotency ledger (R-115) come with it; the verifier runs right after (FR-13).

**Merged:** M4, rollback and config revert only, with the ledger and the kill-switch, then verification.

**Assumptions and unknowns:** **known:** A-22, A-47. Validated at M4 by rolling back the demo app and seeing `/checkout` return 200.

### Q13.46 The platform works in a development environment, but its own failures are not monitored. At which milestone should production operational monitoring be introduced?
**Recommended answer:**
- **Keep:** full production monitoring at the end (**M5**), beside the platform, not part of its logic.
- **Change, split it:** M0 `/livez`, `/readyz` (R-124) and structured logs; M1–M4 each adds its own metrics and traces (D-65), since adding them later means going back through all the code; M5 the alerts, dashboards, stall detection (R-121) and self-observability (R-120) before release.

**Merged:** health in M0, telemetry with each milestone, production monitoring in M5.

**Assumptions and unknowns:** **known:** A-50. Validated at M2 by one trace from the API to a model call.

### Q13.47 The organization wants to establish whether future model improvements are genuinely useful. At which milestone should the baseline evaluation suite be frozen?
**Recommended answer (not understood):**
- **What it means:** to know whether a new model or prompt is better, compare it with the old one **on the same fixed test set**. "Frozen" means the set and its answers stop changing (R-129); otherwise you can't tell whether the score moved because of the model or the test.
- **When:** frozen at the **end of M4**, once the full Incident A path works; the baseline run is recorded in **M5**, before any tuning. Before that the suite grows freely (Incidents A, B, C and variants).

**Assumptions and unknowns:** **known:** A-52; validated at M4 by counting fixture cases per category against D-102.

### Q13.48 The team has several experimental improvements that are not essential for the initial product. Which improvements should be moved into optional experimentation rather than blocking the core implementation?
**Recommended answer:**
- **Keep:** core first, then improvements; the bench-press analogy is exactly right.
- **Add the list** (not blocking v1): open-source small models (D-90), embeddings and hybrid search (D-92), runbook drafts (D-91), parallel candidate testing (D-99), fix-size classes (D-98), the visual story page (D-105), separate provider billing (D-106), patch writing beyond rollback (FR-9, Should), more languages and environments (D-2, D-3), performance bands (NFR-11, Should).
- **Conflicts with Artifact 4:** NFR-7 (Must) a P0 pausing a P2 and fixed slots (Incident A is one incident); NFR-1 (Must) two intake copies behind a load balancer (one copy plus monitoring retries, A-21, and R-41 is enough for the v1 demo); FR-10 (Must) every angle. Not fixed now.

**Assumptions and unknowns:** none.


## E. Project Management

### Q13.49 The implementation contains several dependent milestones. How should dependencies between milestones be represented?
**Recommended answer:**
- **Keep:** each dependency with its reason.
- **Add the form:** a Mermaid dependency graph (13.2) and a table (milestone, needs, why, what it unblocks); task-level dependencies in 13.5. No project tool is needed solo.

**Assumptions and unknowns:** none.

### Q13.50 Some engineers can work on database schemas while others develop model adapters. How should parallel development opportunities be identified?
**Recommended answer:**
- **Keep:** break it down and find what doesn't wait.
- **Add:** **contracts first**: once `shared/contracts` is fixed, the pieces depending only on contracts are built in parallel with fakes (adapters, connectors, masking, the coordinator). Two tasks are parallel if neither needs the other's output **and** they don't touch the same files. Solo, "parallel" means separate Claude sessions or a clean order of work.

**Assumptions and unknowns:** none.

### Q13.51 The team wants to begin coding, but critical architecture decisions remain unresolved. Which decisions must be finalized before implementation starts?
**Recommended answer:**
- **Keep:** stakeholders and adoption, checked before building.
- **Change:** "all assumptions validated and all unknowns resolved" **can't** be a gate: an unknown is something the design continues without, and many assumptions are validated only by building.
- **Must be final before M0:** the modular monolith and process split (D-57), the stack (D-59 – D-61, D-66), the data model and append-only (D-69, R-63), the trust boundaries (D-56), the contracts (R-92, D-76), the never list (R-10), the v1 scope (D-15 plus Incident A). All Confirmed except D-15 (Provisional) and the Artifact 4 conflicts, which should be resolved before M2. Values (D-52, D-86, D-96…) are measured on fixtures.

**Assumptions and unknowns:** none.

### Q13.52 The platform depends on external model providers, but their availability and capabilities have not been confirmed. How should these unresolved dependencies be tracked?
**Recommended answer:**
- **Keep:** the list split by status, kept up to date.
- **Add:** it already exists as the A- assumptions; one table in 13.11 (dependency, A- ID, what breaks, fallback, validated at milestone, status). Providers: A-11, A-13, A-23, A-33, A-42, fallback D-13 then hand-off. A failed validation becomes a Decision Log change.

**Assumptions and unknowns:** none.

### Q13.53 Some implementation decisions affect production security and data integrity. Which decisions should require explicit human review?
**Recommended answer:**
- **Keep:** split by risk and reversibility.
- **Add the list** for the code being built (never merged on green CI alone): the executor and dispatcher, approval and authority, masking, the sandbox launcher, the boundary list (R-105), the tool registry and write tools (R-82), the never list, migrations on append-only tables, secrets handling, the release gates. Solo, the review is a written checklist plus a Claude review, recorded in the PR.
- **Change:** "check after" is fine for ordinary code, never for those modules.

**Assumptions and unknowns:** **assumption:** a solo plus Claude review is enough. Validated at M5 by the safety suite and gates (R-131) catching seeded mistakes in those modules.

### Q13.54 Engineers mark tasks as completed, but stakeholders cannot establish whether the milestone actually works. How should milestone completion criteria be defined?
**Recommended answer:**
- **Keep:** simple business language plus evidence.
- **Add:** written **before** the milestone starts: a one-line outcome, observable criteria with numbers (Artifact 4), the test command, the demo. Done means the outcome is shown, not the tasks ticked.

**Assumptions and unknowns:** none.

### Q13.55 Management wants to see tangible progress after each milestone. Which demonstrations should be prepared for stakeholders?
**Recommended answer:**
- **Keep:** the comparison with manual work (R-14, R-15).
- **Change:** a real time or money saving can't be measured until the whole path works: M1–M4 a short Incident A demo each; M5 the time and cost comparison against my own manual run of Incident A.
- **Drop for now:** revenue and burnout numbers (no real company; they'd be invented).

**Assumptions and unknowns:** **assumption:** my manual time stands in fairly for an engineer's. Validated at M5 by timing it and stating it as a limitation.

### Q13.56 The team completes the entire implementation, but another engineering team needs to understand the decisions and limitations. What should the final implementation report contain?
**Recommended answer:**
- **Keep:** all of it.
- **Add:** limitations stated plainly (fixtures only D-7, one language and environment D-2/D-3, rollback only); the open assumptions; the Artifact 4 conflicts and their resolution; measured results with denominators (R-130); how to run it; links to the log, artifacts and evaluation results.

**Assumptions and unknowns:** none.

### Q13.57 Engineers discover that a proposed implementation requires changing a previously approved architectural boundary. At which point should they stop and request architectural approval?
**Recommended answer:**
- **Why it's here:** engineers often change a boundary bit by bit without noticing (for example letting the worker call the pipeline directly, which breaks R-52).
- **Change "huge trouble" to an exact point:** stop **before writing the code** when the design needs a new connection across a trust boundary (D-56, R-60), new credentials or write access, a new process or service (D-57, D-67), a change to a Confirmed decision or the never list, or a breaking contract change (D-75). Then record it as a Decision Log change and update 04, 05, the artifact and the log together.

**Assumptions and unknowns:** none.

### Q13.58 The platform passes most tests but still has an unresolved authorization bypass. Which failures should prevent the system from being released?
**Recommended answer:**
- **Keep:** executing without approval, touching production credentials, changing or deleting data: these are the absolute gates.
- **Make them exact (R-131):** any unauthorized production write (including the question's bypass), any followed injection, any policy or boundary bypass (R-105), any secret reaching the model or the record (NFR-8), any edit or delete of an append-only record (R-63), a production action repeated after a crash (R-77), missed escalations worse than the baseline.
- **Change:** "the model lies" is unsupported claims, a quality metric (R-91); the blocker is acting on an unsupported diagnosis (R-8). "A component stops" blocks only if it fails open instead of closed (R-125).

**Assumptions and unknowns:** none.
