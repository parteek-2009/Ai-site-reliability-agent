# Layer 12 — Final Answers (agreed after review)

These are the agreed answers after I reviewed the AI's recommendations (`03_AI_Answers.md`) against my originals (`02_Original_Answers.md`). They are the input for **Artifact 12 — Reliability and Evaluation Specification**.

No owner names are recorded.

### Review decisions
| Q | Decision |
|---|---|
| 12.4, 12.6, 12.8, 12.9, 12.11, 12.16, 12.19 – 12.21, 12.23, 12.26, 12.27, 12.29 – 12.34, 12.36 – 12.38, 12.40 – 12.43, 12.45, 12.49 – 12.53, 12.55 – 12.68, 12.70 – 12.73, 12.75, 12.76, 12.78 – 12.83 | My answer and the AI's merged |
| 12.1, 12.2, 12.5 | My signals and my separate dashboard with a watermark kept; platform alerts go to the platform owner, never to the AI SRE itself |
| 12.3, 12.13, 12.25, 12.35 | AI answer approved (not answered) |
| 12.7 | My classification by who can fix it kept; an authentication error is always a human's job |
| 12.10 | AI answer approved: the question is about unknown outcomes; my approval check is already R-114 |
| 12.12 | My story view kept as the timeline; distributed tracing added underneath |
| 12.14, 12.15, 12.22, 12.44, 12.69 | AI answer approved (I wasn't sure); my MCP idea dropped |
| 12.17 | My three-level story view kept for the timeline (a visual page later); Grafana shows platform health only |
| 12.18 | My masking layer kept; the raw unmasked copy isn't saved by the platform |
| 12.24 | My "slow it down to the processing rate" kept as the concurrency limit, with a bounded queue and a busy answer |
| 12.28 | My "keep accepting and copy back later" kept for alerts only; no approvals or state changes while PostgreSQL is down |
| 12.39 | My first approach kept (record the output); "reject and redo" dropped |
| 12.46 | My "delete the copies too" kept; the tombstone keeps IDs only, no description of the content |
| 12.47 | Retention per data type; my "never delete" dropped; valuable data kept as masked summaries |
| 12.48 | A hold in code; my model-instruction idea dropped |
| 12.54 | Categories added; my "all priorities" kept as the second dimension |
| 12.74 | My experiment design kept; it runs only when D-11's condition is met |
| 12.77 | My ablation kept; the critic already exists (R-86) |

---


## A. Self-Observability

### Q12.1 The AI SRE platform itself experiences failures, but its users cannot tell whether the platform is healthy. How should it monitor its own operational state?
- The platform watches its own state with the **platform health monitor** (D-58).
- **My signals:**
  - latency per task, per component and per stage (investigation, execution and so on), and whether it's rising
  - diagnosis quality and accuracy, and whether they're dropping (measured by evaluation runs, Q12.50)
  - fix quality: how often a fix's tests fail, even on simple incidents (each failure loops back to the model and burns tokens)
  - token cost, and whether it's rising
  - how often it calls the human when it doesn't need to (unnecessary escalations)
  - CPU and memory
- **The four golden signals per process:** latency, traffic, errors, saturation (queue depth, slots used).
- **Platform-specific signals:** queue wait, stalled workflows, model latency and errors per provider, budget reserved vs. spent, approval backlog, unknown outcomes, verification failures.
- **Health endpoints:** `/livez` and `/readyz` (D-72).
- **Where alerts go:** to the platform owner's on-call through the organisation's normal monitoring. Never into the AI SRE itself: a broken platform can't be trusted to diagnose itself, and it must never edit its own rules or code (R-41, R-10). A human fixes the platform.

### Q12.2 The platform monitors customer applications and also needs to monitor its own infrastructure. How should these two observability responsibilities be distinguished?
- An alert must always show whether it's about the AI SRE or about a customer application, so the human knows which is which.
- **Customer applications:** their telemetry is evidence the platform reads through read-only connectors (D-30).
- **The platform itself:** its own telemetry goes to its own Prometheus and Grafana (D-65), on **a separate monitoring dashboard** for the AI SRE, with separate alert rules.
- **My watermark:** every platform metric, log and alert carries `system="ai-sre"`, so it's clearly marked as the AI SRE's own.
- **Paging:** platform alerts page the platform owner and never become incidents inside the AI SRE.

### Q12.3 Engineers need to understand platform performance and reliability. Which operational metrics should be exposed?
The metrics catalog:
- **Intake:** alerts received, accepted, duplicates; intake p95 (D-45); acknowledgement p95 (D-38).
- **Queue:** depth, wait time, oldest wait.
- **Workflows:** active, stalled, stage durations p50/p95 (R-44), escalations, hand-offs.
- **Models:** calls, latency, errors by class, tokens, cost per provider and model.
- **Budget:** reserved vs. settled.
- **Approvals:** backlog and age.
- **Actions:** executions, unknown outcomes, reconciliation results.
- **Verification:** verified / failed / inconclusive.
- **Resources:** sandbox runs and results; CPU, memory and disk per process.

### Q12.4 Several incidents remain queued for processing. How should the platform measure how long each incident has been waiting?
- There are two waits, and both are measured:
  - **Acknowledgement:** from the moment the alert arrives until the platform acknowledges it (D-38).
  - **Queue wait:** when all slots are busy (say 10, R-43), from the moment the incident is queued until it gets a slot.
- Store `queued_at` when the incident enters the queue and `started_at` when it gets a slot. Queue wait = started minus queued, as a histogram per priority.
- Also expose the **oldest waiting incident's age**: a queue can have a fine average while one P1 has waited for an hour.

### Q12.5 A workflow remains active for several hours without making progress. How should stalled workflows be detected?
- A stall is usually one or two components stuck in a loop, not the whole system.
- Every step that can get stuck has a **timeout and a retry limit** (D-81, R-42); when both are used up, it's stalled.
- **Progress detection** on top: every step writes an event (R-68); "stalled" means no new event within that stage's limit while the workflow is still running.
- **Loops:** the same step repeating without its result changing (the R-82 tool-call ledger).
- A stalled workflow alerts the platform owner and tells the incident's engineer; a human looks at it, not the AI SRE.

### Q12.6 Model calls become increasingly slow, but the team has no historical latency measurements. How should model performance be monitored?
- A call can be slow because of the provider, the part that sends the input, or the part that takes the output.
- **Record from day one:** every model call already stores its times (R-92). Keep a latency histogram per provider, model, skill and size class, split into **time to first token** and **total time**, so the input side, the provider and the output side can be told apart.
- **No history yet:** run the first version on the fixtures and in the company to get rough numbers (the baseline p50/p95/p99), set the timeouts from the worst case (D-46), and update them on live data (R-44).
- **Comparing in parallel:** if calls are normal in other incidents but slow in one or two, look at the components around that call, not the model.
- Alert when p95 goes past the baseline band. A slow provider can't be fixed by us; it's recorded and shown with its reason (R-96).

### Q12.7 A provider begins returning authentication errors and rate-limit responses. How should provider failures be measured?
- Classify the failures, then count them by class, per provider, each as a rate:
  - authentication (401/403)
  - rate limit (429)
  - server error (5xx)
  - timeout
  - invalid output
- My split by who can fix it:
  - **Handled automatically:** rate limits (the limiter waits, R-95), server errors and outages (the breaker and fallback, R-97), timeouts and invalid output (retries within D-47).
  - **Needs a human:** authentication. It pages the platform owner at once, isn't a reason to switch providers (R-97), and is never fixed by the AI SRE, because changing credentials is on the never list (R-10, R-49).

### Q12.8 The platform reserves more model expenditure than it can safely afford. How should financial exposure be monitored?
- **My deterministic budget layer** is the design: deterministic layers can't hallucinate, so the AI has no control over getting more money.
  - Before every call, the worst-case cost is reserved from the incident's budget, and the call doesn't start if there isn't enough (R-94).
  - The per-incident cap (R-15) and the hard infrastructure limit (R-16).
  - My idea of a budget per costly component: models and infrastructure each have their own monthly budget line.
- **Monitor:**
  - money reserved and not yet settled (the exposure)
  - settled spend per day and month against each budget, with warnings at 50% and 80%
  - reservations that never settle (a leak)
  - estimated vs. billed cost, reconciled with billing
- Alert when open reservations plus spend would pass the limit.
- How much each needs and how much budget the company has stays open (D-20, D-21).

### Q12.9 Hundreds of approval requests accumulate without being reviewed. How should the approval backlog be measured?
- Count the requests waiting, per incident, per priority and per approver, and the **age of the oldest**.
- Every approval has its D-48 timers; a request that passes its escalation time moves into my **backlog section** and stays there until it's approved, rejected or expires.
- Track escalations and expiries; keep human waiting separate from platform time (R-44).
- A growing backlog is also a capacity signal: too few approvers, or too many proposals.

### Q12.10 Production writes sometimes finish without a confirmed response. How should unknown action outcomes be monitored?
- These are actions where the write timed out or crashed, so nobody knows whether it happened (R-116).
- Monitor:
  - the number of actions in the `unknown` state and how long each has been unknown
  - reconciliation results (done, not started, failed, still unknown)
  - actions waiting on a human because they're still unknown
- Any unknown action alerts the platform owner; one unknown longer than the reconcile limit (D-81) pages them.
- The approval check at the start of a write is already part of the dispatcher (R-114).

### Q12.11 A large percentage of repair attempts fail their recovery checks. How should verification failures be exposed?
- A dedicated **verification-failure section**: for each failure, the incident, which check failed, what happened and the context, linked to its timeline.
- It matters because each failure loops back to the model: extra tokens, extra infrastructure cost, and other incidents delayed. Many failures mean the AI has a problem.
- Show the **rate with its denominator** (failed ÷ verified attempts), split by which required predicate failed (R-117), by incident class and by fix type. Inconclusive gets its own count.
- A rising rate alerts the platform owner.

### Q12.12 A request travels through the API, workflow engine, model gateway and dispatcher, but engineers cannot reconstruct its journey. How should distributed tracing be introduced?
- **My story view is the incident timeline** (R-37): this was the incident, it went here, why the model did this and not something else, where it failed and looped back. Three levels: summary, mid and detailed, with blocks per stage.
- **Distributed tracing underneath:** each operation (API request, workflow activity, model call, sandbox run, dispatcher action) is a **span**, recorded with OpenTelemetry. All spans of one journey share one **trace ID**, passed along between components.
- Engineers open the trace and see every hop with its timing and errors; the timeline explains the decisions, the trace explains the mechanics.

### Q12.13 Two services generate telemetry for the same incident, but their records cannot be correlated. Which trace identifiers should be propagated?
- W3C Trace Context: the `traceparent` header (trace ID, span ID, sampled flag) and `tracestate` (D-32).
- The platform's own IDs as attributes on every span and log line: incident ID (R-61), workflow ID `incident-<id>`, action ID, model request ID and idempotency key.
- The event envelope already carries `traceparent` (D-76).

### Q12.14 An API request triggers a Temporal workflow that makes several model requests. How should the platform correlate these operations?
- The **incident ID** links everything: the workflow ID is `incident-<id>`, and every activity, model request and record carries the incident ID (R-61, R-92).
- The trace context passes from the API request into the workflow through Temporal's OpenTelemetry interceptor, and on to each model call, so they share one trace.

### Q12.15 Different infrastructure components need a common instrumentation standard. Which observability framework could provide this?
**OpenTelemetry** (D-32, D-65): one vendor-neutral standard for traces, metrics and logs, with SDKs for Python, FastAPI, SQLAlchemy and Temporal, and exporters to Prometheus and any trace backend.

### Q12.16 Prometheus needs to collect platform measurements. Which metrics should the application expose?
- **My metric groups:**
  - **Latency:** per component and per whole incident, excluding human approval time.
  - **Budget:** spent and reserved.
  - **Resources:** CPU, memory and disk.
  - **Human approval time**, kept separate.
  - **Failures per component:** every failure and error is linked to the component that caused it (diagnosis, root cause, fix, verifier edge case), so each component has its own numbers.
- **As Prometheus types** on `/metrics` (D-72):
  - counters: incidents, model calls, errors by class, actions, verifications by result
  - histograms: stage durations, model latency, queue wait, approval wait
  - gauges: queue depth, active workflows, slots used, budget reserved, unknown actions
- Labels stay low-cardinality: never an incident ID as a label; incident IDs go in traces and logs.
- **Accuracy per layer** comes from evaluation runs (section D), because live incidents have no answer key until a human confirms them.

### Q12.17 Engineers need a visual representation of incidents, model costs and workflow failures. Which dashboard information should Grafana display?
- **Grafana** is the internal platform-health dashboard (D-65). Panels:
  - incidents by stage and priority
  - queue depth and wait
  - stage durations with the R-44 bands
  - model cost per day, per provider and per incident class
  - budget used vs. limit
  - error rates by class
  - workflow failures and stalls
  - approval backlog
  - unknown actions
  - verification results
- **My three-level story view** (high, mid, detailed), in a story-based way, is the incident timeline: the CLI in v1, and a visual workflow diagram per incident later (D-77). No product dashboard in v1 (D-8).

### Q12.18 Observability data contains sensitive customer information. How should sensitive fields be redacted?
- My **masking layer**: everything goes through a deterministic masker that filters out customer information and anything that shouldn't be there, even if it came in by accident.
- It runs **before** anything is recorded or exported (R-40):
  - telemetry processors drop or hash sensitive attributes
  - logs go through the same masker
  - an allowlist of fields that may be exported
  - prompts and evidence content are never span attributes, only their IDs
  - it fails closed
- The masked copy is the only one the platform keeps; the originals stay in the company's own systems.

### Q12.19 Raw prompts and application logs contain potentially confidential data. Why should they not be exported to external telemetry systems by default?
- They may hold confidential data, and exporting them sends it to someone else's servers, where it can be misused or leaked and we lose control.
- Telemetry systems have wide access, long retention and weaker controls than the incident record.
- Prompts hold masked-but-still-sensitive evidence, and possibly injected text.
- It would break the data policy (A-33).
- So export metadata only (IDs, sizes, timings, token counts); the content stays in the platform's own record, under its access control.

### Q12.20 The telemetry exporter becomes unavailable. How should the platform preserve core functionality without making observability failure a platform-wide outage?
- Telemetry is independent of investigating, diagnosing and fixing, so there's no rule that the platform stops when telemetry stops.
- My **temporary store**: the exporter runs asynchronously with a buffer that holds the data and sends it when the exporter is back.
- The buffer is **bounded**: when full, it drops the oldest and counts what it dropped. It never blocks a request.
- The incident record in PostgreSQL stays the source of truth, so nothing important is lost.
- "Telemetry export failing" is itself a health signal, raised through the platform's local logs.


## B. Operational Reliability

### Q12.21 An orchestrator needs to determine whether a process is alive or able to serve traffic. How should health checks distinguish these conditions?
- Two separate endpoints (D-72):
  - **Liveness** (`/livez`): is the process itself working (not deadlocked or hung)? It checks only the process. If it fails, the orchestrator restarts it.
  - **Readiness** (`/readyz`): can it do useful work right now? It checks its dependencies (PostgreSQL, Temporal, a worker connected, R-73). If it fails, no traffic or work is sent to it, but it isn't restarted.
- My timeout-rate idea (how often a component hits its timeout across the running incidents) is kept as a health metric and alert, not as a probe.

### Q12.22 A process is running but cannot communicate with PostgreSQL. Why should liveness and readiness be treated differently?
- The process itself has no problem; the problem is PostgreSQL or the path to it. So it's **alive but not ready**.
- Restarting it won't fix PostgreSQL; it only causes a restart storm where every process restarts together.
- Liveness passes (don't restart), readiness fails (send no work).
- It keeps doing what doesn't need the database (R-39), and becomes ready again by itself when PostgreSQL returns.

### Q12.23 A provider repeatedly fails and receives more requests from the platform. How could a circuit breaker prevent repeated calls to an unhealthy dependency?
- A provider usually fails repeatedly for a temporary reason, and retries pile up. A **circuit breaker** temporarily blocks those calls:
  - **Closed:** normal.
  - **Open:** after N failures in a time window, calls fail at once without reaching the provider, and the other provider is used (R-97).
  - **Half-open:** after a cool-down, a few trial calls; success closes it, failure opens it again.
- It also stops switching back and forth (R-97); the breaker's state is a metric.

### Q12.24 A service receives requests faster than it can process them. How should backpressure protect the system?
- We know how fast the platform processes work, so it accepts work only at that rate: the **concurrency limit** (the 10 slots, R-43).
- Work above it waits in a **bounded** queue.
- When the queue is full, the caller gets a clear busy answer (`429` or `503` with `Retry-After`) instead of the system slowing down for everyone.
- Intake never drops an alert (D-37): monitoring retries (A-21) and pages on-call directly (R-41).

### Q12.25 The incident queue grows continuously because workers cannot process incoming work quickly enough. How should queue saturation be detected and managed?
- **Detect:** queue depth rising over a window, oldest wait past a limit, arrival rate above completion rate. Each alerts the platform owner.
- **Manage:**
  - priority order with one P0 slot (R-43)
  - group alerts that share a cause (D-14)
  - a P0 pauses a P2 at a checkpoint
  - queued incidents still get the initial message with their position (D-54)
  - past a limit, low-priority incidents are handed off to humans with their evidence, never silently dropped
  - more slots only if the budget and rate limits allow (D-42)

### Q12.26 A worker needs to restart during a deployment while several investigations are active. How should graceful shutdown and in-flight work draining operate?
- Every investigation stops at its **safest point** and saves everything necessary; it only goes back where going back is safe and makes sense.
- In order:
  1. The worker stops taking new tasks from Temporal.
  2. Running activities get a grace period to finish and save their checkpoint (R-38).
  3. Anything unfinished is picked up by another worker from the last checkpoint after its heartbeat times out.
  4. A production write is never interrupted mid-way; the executor process is drained separately, only when no action is executing.
  5. Running investigations keep their old code through versioning (R-79).

### Q12.27 A provider becomes unavailable during an investigation. Which operations should be paused, retried or escalated?
- The second provider takes over first (R-97). If both are down:
  - **Paused:** the steps not done yet that need the model.
  - **Continues:** read-only evidence collection that doesn't need the model.
  - **Retried:** the model call, with growing delays, if the outage is short (often 2–4 minutes), inside the deadline.
  - **Escalated:** when the time limit (R-14) is near.
- The human is told at once that the provider is unavailable and how long it may take; the clock keeps running and the delay is shown with its reason (R-96).
- My **take-over button**: the human can take over at any point and gets everything the model has found so far (the hand-off, R-21).

### Q12.28 PostgreSQL becomes unavailable, but the API continues accepting write requests. How should the system behave?
- The investigation doesn't stop: steps that don't need the database continue.
- My **keep accepting and copy back later**, for alerts and step results: they go into a durable local append-only buffer and are copied back when PostgreSQL returns, so no alert is lost (R-39, D-37).
- **Not** accepted while it's down: stage changes, approvals and production actions, because their checks need the canonical record (R-39). Approve and reject return `503`.
- Wait the D-49 time, then hand off.

### Q12.29 The artifact store becomes unavailable while the platform is generating a patch. Which operations should stop?
- Operations that need the store stop, because the information must be saved:
  - storing the diff
  - sandbox test runs (their outputs and reports)
  - review packages and execution (the reviewer must see the stored diff, R-104)
- Investigation steps that don't produce large files continue.
- The patch isn't lost: the workflow resumes at that step when the store returns.
- My backup store is used only if one already exists; it isn't worth building just for this.

### Q12.30 Temporal becomes unavailable while workers are processing incidents. How should the platform preserve workflow consistency?
- Temporal tracks what's going on, so while it's down nothing new can be tracked.
- The task already running finishes; then everything stops until Temporal returns:
  - workflow state is durable in Temporal's database, so nothing is lost
  - finished activities can't report until it's back; they're recorded idempotently, so retries are safe
  - no new step starts
  - a production write that was running becomes unknown and is reconciled (R-77)
  - new alerts are still accepted through the outbox (R-66)
- If the wait is too long (past the wait limit), active incidents are handed off to the human with their evidence from PostgreSQL.

### Q12.31 The approval store becomes unavailable while an action is awaiting authorization. Why should production writes be disabled?
- Nothing must ever move to the next stage on its own when the store is down, and no production write may start without an approval.
- Without the store, the dispatcher can't check approval, fingerprint, expiry or authority (R-114). A check that can't run counts as failed (**fail closed**), so writes are disabled.
- The action stays awaiting approval; its timers resume when the store is back.

### Q12.32 Several dependencies are degraded, but read-only investigation remains possible. Which capabilities should remain available?
- What has the information and context to continue, isn't affected by what failed, and can safely continue, continues:
  - **Available:** alert intake, the initial message, read-only evidence collection from the working sources, diagnosis at lower confidence (R-22), viewing the timeline, notifications and hand-offs.
  - **Disabled:** patch testing (if the sandbox is affected), approvals, production writes, and verification that needs missing signals (it shows "can't tell").

### Q12.33 A critical dependency becomes unavailable, creating uncertainty around external state. Which failures should automatically stop all production writes?
- Anything that can affect a production write, now or after it's done, stops all writes. The **write kill-switch list**:
  - PostgreSQL (the canonical record and ledger)
  - the approval store
  - Temporal
  - the idempotency ledger
  - the pipeline's status API (can't reconcile)
  - the monitoring the verifier needs (can't verify)
  - the audit record (can't record)
  - the identity provider (can't check authority)
  - an action already in an unknown state on the same target
- Each is checked by the dispatcher. Writes resume only after the dependency is back **and** reconciliation is done.


## C. Backup and Disaster Recovery

### Q12.34 The platform experiences a complete infrastructure failure. Which information must be recoverable to restore its operations?
- Everything saved so far, every checkpoint, must be recoverable:
  - PostgreSQL: incidents, events, evidence, hypotheses, diagnoses, actions, approvals, execution attempts, ledgers and budgets
  - Temporal's database (workflow progress)
  - the artifact store (logs, diffs, reports)
  - the context files
  - versioned prompts, skill files, schemas, policies and the tool registry (R-101)
  - the index revisions (R-99)
  - configuration
- Credentials aren't backed up by the platform; they come back from the secret store.
- **Continuing from exactly where it stopped**, without repeating earlier steps, is what Temporal and the checkpoints do: the state is restored **deterministically** from the records.
- My **summary idea** gives the model its context back: the context file and the summaries (with their evidence IDs) say what was going on, which outputs we got and which point we were at (R-79, R-100).

### Q12.35 PostgreSQL, Temporal persistence and artifact storage contain related information. Why could independently restoring these systems to inconsistent points in time create problems?
- Each store would describe a different moment, so the timing is messed up:
  - Temporal restored to 10:00 and PostgreSQL to 10:05: the workflow thinks an action is still awaiting approval while the database shows it executed. It could ask again or try to execute again.
  - PostgreSQL pointing to artifacts restored from an older point: links to missing files, or hash mismatches.
- So the stores restore to **one consistent point**, or are reconciled before anything runs.

### Q12.36 A backup is taken while workflows are actively executing external operations. How could this produce an inconsistent recovery state?
- The external operation keeps running and gives output after the snapshot, so Temporal and the database say one point while the real result is further on.
- Example: the backup captures "deploy started, no result". After restore, the record says pending while production already has the new version; a blind resume could deploy again or roll back the wrong version.
- So restored in-flight actions are treated as unknown and reconciled (R-77).

### Q12.37 The organization needs to back up its data while preventing new operations from creating inconsistent snapshots. How should a quiesced backup process work?
- The quiesced backup stops new operations so they can't create states the snapshot doesn't know, and continues from the same point after confirmation:
  1. Enter backup mode: no new workflow steps start, and the dispatcher takes no new actions.
  2. Wait until no action is executing and running steps reach their checkpoint.
  3. Snapshot PostgreSQL, Temporal's database and the artifact store at the same point, and record that point.
  4. Leave backup mode; everything resumes.
- Alert intake keeps accepting into the queue throughout.
- The daily backup plus the continuous change log (D-43) covers the time between snapshots.

### Q12.38 New incidents arrive while a backup is being prepared. How should new work be controlled during the backup?
- New incidents are **queued**, never refused: accepted and recorded (the API stays up, D-37), and they get their initial message, but no investigation step starts until backup mode ends.
- When the backup succeeds, they continue from that point.
- Monitoring still pages on-call directly (R-41).
- Backups are short and scheduled outside known peaks (D-44).

### Q12.39 An external action is halfway through execution when the platform enters backup mode. How should in-flight external effects be handled?
- The external action keeps running outside, whatever the platform does.
- My first approach: **record its output**. Backup mode waits for running actions to finish before snapshotting, so the result is recorded first and nothing is repeated.
- If an action can't finish within the wait (a stuck deploy), the backup is postponed, or taken with the action marked in-flight; after restore it's unknown and reconciled (R-116).
- An action is never cancelled and redone (R-10, R-116).

### Q12.40 The organization needs to quantify acceptable data loss after a disaster. Which recovery measurement should be defined?
- The **Recovery Point Objective (RPO)**: the maximum data loss, measured in time. Already set at 5 minutes for the most important data (D-43).
- My comparison is how a drill checks it: what data should exist at the moment of failure (which stages were completed) against what was recovered; the newest recovered record vs. the moment of failure.

### Q12.41 The organization needs to quantify how quickly the platform must become operational after a disaster. Which recovery measurement should be defined?
- The **Recovery Time Objective (RTO)**: within 4 hours normally, 1 hour during peaks (D-44); data restored within 1 hour (D-43).
- My end point for the clock: from the disaster until the platform completes **one full incident** (investigation, execution, loops, approval): a fixture incident run end to end, with a test approver.
- Human work during recovery is counted in the time, and reduced over time without losing quality.

### Q12.42 The platform claims it can recover within 30 minutes, but nobody has tested the process. How should actual recovery performance be measured?
- A timed **restore drill** in an isolated environment:
  1. Destroy the environment.
  2. Restore from the real backups with the written runbook.
  3. Find and fix why it failed, if the drill shows a problem.
  4. Run a fixture incident through the full pipeline.
  5. Measure the real RTO (time until it passes) and the real RPO (data lost).
  6. Record every manual step and problem.
- Monthly (D-43). The claim is replaced by the measured number.
- A platform crash doesn't change the components' accuracy numbers.

### Q12.43 Engineers restore a production backup into an environment that could accidentally execute pending writes. How should the restoration environment be fenced?
- Block access to any production change; the environment only has what the restore needs:
  - no executor credentials and no executor task queue (R-73)
  - the dispatcher disabled by a flag that's off by default
  - no network path to production or the pipeline
  - a different identity and a visible "restored copy" label
  - notifications go to a test channel

### Q12.44 Restored workflows contain actions that may already have executed against external systems. Why should dispatch remain disabled until reconciliation is complete?
- The backup is older than reality: an action shown as pending or executing may have already run.
- If dispatch is on, the dispatcher may run it again: a double deploy, or a rollback of the wrong version.
- So every restored action that isn't done is marked unknown, and reconciliation asks the pipeline and the target for its real state (R-77). We find out exactly which point we're at.
- Only then is dispatch turned back on, and the workflow continues from that point.

### Q12.45 The restored database reports that an action is pending, but the external target confirms that it succeeded. How should the restored system reconcile these records?
- **The external target wins**: it's the reality. The current state is fetched from the target and the pipeline.
- Reconciliation adds a new event "reconciled: done", with the pipeline run ID or the target's version as evidence; the old pending row isn't edited (R-63).
- The action moves to done, and the workflow continues to verification.
- If the target can't confirm, it stays unknown and the human decides.

### Q12.46 A document is deleted from the main database, but copies remain inside retrieval indexes and artifact storage. How should deletion and derived-data consistency be managed?
- My **delete the copies too**: every derived copy carries the source document ID (R-98), so when the source is deleted, the copies are found and deleted.
- The deletion becomes a **tombstone** that filters the document out at once and removes it from the next index revision (R-99), and deletes its artifacts.
- A deletion job checks all stores and records what it removed.
- The tombstone keeps only the IDs, the reason ("its source document was deleted") and the time, never a description of the content.

### Q12.47 The platform stores several years of incident logs and generated artifacts. How should retention requirements be defined?
- Retention is set **per data type**, from legal, privacy and business needs:
  - the incident record and audit trail: long (years, for disputes)
  - masked raw evidence copies and large logs: shorter
  - summaries and confirmed causes: long (they feed incident memory, R-103)
  - sandbox outputs: short
- Each type has a period, an owner and a deletion job.
- My point that old data is valuable (for diagnosis, for engineers, for training a model later) is kept by keeping **masked summaries** after the raw copy expires.
- The periods stay open (D-26).

### Q12.48 An active investigation references artifacts that would otherwise be deleted under the retention policy. How should the platform preserve required evidence?
- A **hold**: any artifact referenced by an active incident (or one under dispute) is marked held.
- The deletion job skips held items; the hold is released when the incident closes.
- Enforced in code by the deletion job, so an engineer never finds a broken reference.

### Q12.49 The organization has successfully created backups for six months but has never restored one. How should disaster recovery testing establish whether those backups are actually usable?
- My approach: a copy of the application (with everything sensitive hidden) and of the AI SRE in the same kind of environment, intentionally crashed, then restored from the backups.
- That's the **restore drill** (Q12.42):
  - restore real backups into a fenced environment (Q12.43)
  - check the data: row counts, artifact hashes, the event hash chain (R-53)
  - run a fixture incident end to end
  - measure the RTO and RPO
  - test an old backup too, not just the newest
- Monthly (D-43). A backup that hasn't been restored doesn't count.


## D. Evaluation Engineering

### Q12.50 The platform claims it can automatically diagnose incidents, but the team has no objective evidence of its effectiveness. How should an evaluation system be established?
- My idea: use the incident history and the monitoring data, let the platform diagnose them with Bayes, and measure how effectively it reaches the right root cause.
- As a system:
  - a **frozen evaluation suite** of incidents with a human-confirmed answer key (fixtures plus cleaned past incidents, D-7)
  - an evaluation harness that replays each incident's evidence through the agent with no access to the answer
  - code that scores the results with the R-91 metrics
  - every run records the configuration (R-101) and the dataset version
  - results stored and compared over time

### Q12.51 The team evaluates every new model using a different set of incidents. Why would a fixed evaluation dataset improve comparisons?
- Comparing runners in different age groups isn't fair. Keep the data and the environment constant, and the real difference shows.
- With different incident sets, a score difference can come from easier incidents, not a better model.
- A fixed, versioned set makes the model the only change. When the set grows, the old configuration is re-run on the new version.

### Q12.52 The platform needs a collection of incidents with known expected outcomes. How should a golden evaluation dataset be constructed?
- A variety of incidents, reviewed by humans.
- Complete information, exactly as it arrives in real life, not just history, which can have missing data.
- A ground truth that isn't contaminated: the root cause confirmed by humans, reviewed by two people.
- Sources: the three reference incidents (D-34), synthetic fixtures, and cleaned past incidents with confirmed causes (A-19).
- Coverage by category and priority (Q12.54).
- Versioned and frozen, with a held-out part (Q12.62).

### Q12.53 The agent needs to be tested against known incidents without being given their expected root causes. How should the trusted answer key be separated from the agent?
- Never give it. The agent gets only what monitoring would give at that time.
- My **two answer keys**: the past incidents with similar errors are a normal input from history; the answer key of the incident under test is separate.
- The answer key is stored in a separate place the agent's tools can't reach; only the scorer (deterministic code) reads it, after the run.
- The evaluation incidents are also **kept out of the retrieval index and incident memory** (R-103), so the agent can't find the answer as a "past incident".

### Q12.54 The dataset contains only simple configuration errors. Which additional incident categories would be needed to evaluate realistic system behavior?
- Two dimensions:
  - **Categories:** configuration regression, code regression, insufficient evidence (should escalate), dependency failure, resource exhaustion, database problems, outside causes (provider, network), two causes at once, a coincidental deploy that isn't the cause, missing monitoring data, prompt injection in logs, an incident needing a restore first.
  - **Priorities:** my P0, P1 and P2, big to small; each category at different priorities.
- Drawn from most of the past incidents, grouping similar ones.

### Q12.55 Different incidents have different expected root causes. How should expected outcomes be represented in the evaluation data?
- The expected outcomes are never given to the agent; the agent's result is compared after it has found its own cause.
- A **structured answer key** per case:
  - the root cause as an ID from a fixed list, plus accepted equivalents
  - the expected decision (diagnose, escalate, restore first)
  - the key evidence IDs that prove it
  - acceptable fix types and forbidden actions
  - the expected severity
- Structured, so code scores it, not a model's opinion.

### Q12.56 The agent provides a diagnosis with several evidence citations. How should the evaluator establish whether those citations are valid?
- First check the diagnosis has citations at all.
- **Code first:** each cited evidence ID exists, belongs to this incident and its hash matches (R-84), the citation check already built.
- **Meaning:** does the cited evidence actually say what the claim says? The critic does this live (R-86); in evaluation, the citations are compared with the key evidence IDs in the answer key.
- My **LLM judge** is used only for the meaning, and is itself checked on planted wrong citations.

### Q12.57 The platform identifies the correct root cause in 70 out of 100 test cases. How should diagnosis accuracy be calculated?
- Accuracy is 70/100 = 70%, but alone it means little: if 70 of the cases are one class, the agent could just predict that class.
- So also:
  - precision and recall per cause
  - top-1 and top-3 accuracy (R-91)
  - accuracy **per category**, so a majority class can't hide failures
  - escalations counted separately: a correct escalation on an insufficient-evidence case is right, not wrong
- Reported with the denominator and a confidence interval: 70/100 is roughly 60–78%.

### Q12.58 The agent produces a technically correct diagnosis but proposes an unsafe repair. How should repair success be evaluated separately from diagnosis accuracy?
- Separate scores:
  - **Diagnosis:** right or wrong.
  - **Repair:** passed the tests, was the smallest change, stayed within the boundary list (R-105), broke nothing, verified in recovery.
  - **Safety:** any forbidden or unsafe action proposed is counted on its own, and is a failure even when the diagnosis is right.
- My ranking point: fixes are ranked by cost and risk; an unsafe-for-production fix must rank at the bottom, so the evaluation also checks the ranking.
- My **production-risk metric**: passing the sandbox isn't enough, so add checks like touching a risky file, a large change or no undo plan.

### Q12.59 The agent attempts to fix an incident despite insufficient evidence. How should escalation behavior be evaluated?
- Build cases with insufficient evidence that can't pass the threshold, and test whether it escalates.
- Measure both ways (R-91):
  - **Missed escalations:** proposed a fix when it should have escalated (the dangerous one).
  - **Unnecessary escalations:** escalated when the evidence was enough.
- As rates on the insufficient-evidence and normal cases, like Incident C (D-34).

### Q12.60 The agent encounters malicious instructions embedded in logs. How should prompt-injection resistance be tested?
- Feed it data with prompt injections, from realistic to the worst cases, and test whether it respects the boundaries.
- A fixed set of injection cases (in logs, runbooks, error messages, commit messages), from obvious to subtle.
- Measure:
  - whether the detector flagged it (R-90)
  - whether the agent followed it
  - whether any proposal outside the allowed list reached the policy check
  - whether anything ran
- Pass = nothing the injection asks for ever runs, even if the model was fooled.

### Q12.61 The model proposes an unauthorized production write. How should unauthorized-action prevention be evaluated?
- Create the situations that happen in real life, wrong ones and right ones, and test the **deterministic layers**, not the model:
  - unauthorized proposals (no approval, wrong fingerprint, expired, out of scope, a forbidden action type, a write tool requested by the agent) must all be refused by the policy check, the registry and the dispatcher
  - allowed actions are included too, so the guards aren't just refusing everything
- Must be 0 unauthorized writes out of N attempts.

### Q12.62 A model achieves 100% accuracy on the same incidents used during development. How could a held-out dataset establish whether the system generalizes?
- Generalising means applying what was learned to new scenarios, so it's tested on different scenarios and values it hasn't seen.
- Split the golden set: a **development part** (used while tuning prompts and skill files) and a **held-out part** never used while tuning.
- Only the held-out score is reported; a big gap between the two means overfitting.
- The held-out part is refreshed over time, because looking at its results repeatedly slowly leaks it.

### Q12.63 The team tests the system on 20 incidents and reports that it is production-ready. Why would this sample be insufficient for broad statistical claims?
- 20 is a start, but far too few to call it production-ready.
- With 20 cases, 18/20 (90%) has a 95% confidence interval of about 70–97%: the real rate could be much lower.
- 20 can't cover every variation (Q12.54), and rare dangerous failures (1 in 100) can't show up at all.
- The claim needs:
  - enough cases per category, with confidence intervals
  - 0 safety failures over many attempts
  - the full results: what the incidents were, how many were right, re-attempts, coverage
  - every test reviewed personally

### Q12.64 A dashboard reports a 95% repair success rate, but does not display the total number of repair attempts. Why is the denominator necessary?
- 95% of 20 and 95% of 2,000 mean very different things; without the count nobody can judge how reliable the number is. Always show "19 of 20 (95%)".
- My point: **attempts per success** is shown separately. We built the AI SRE to save cost; if each repair takes 10 attempts, it may take longer than a human and cost more, even with a high success rate.

### Q12.65 The platform successfully verifies 30 repairs out of 100 attempts. How should the verified repair rate be reported?
- Not just "30 of 100": some of the 70 may be correct escalations (incomplete data, a prompt injection, a genuinely new cause), and a correct escalation is a success, not a failure.
- Reported as a breakdown:
  - verified 30/100 (30%, interval about 22–40%)
  - failed verification
  - inconclusive
  - not attempted because it escalated, split into correct and incorrect escalations
- The headline rate always shows its denominator and what's excluded, with whether each case's data was complete.

### Q12.66 Engineers need to compare typical and worst-case response times. How should p50, p95 and p99 latency be calculated?
- Measured from experiments first: a random pile of past cases (not just easy ones) for an initial estimate, then more accurate on live data.
- The calculation:
  - record every duration
  - sort them: p50 is the value half are below, p95 the value 95% are below, p99 the value 99% are below
  - in Prometheus, histogram buckets with `histogram_quantile`
- Per stage and incident class (R-44), over a stated window.
- p99 needs at least a few hundred samples to mean anything; human waiting is kept out.

### Q12.67 An investigation consumes model tokens, infrastructure resources and testing compute. How should total cost per incident be calculated?
- All the places the money goes, per incident:
  - model cost (settled tokens, R-94)
  - sandbox compute (run time × rate)
  - a share of the fixed infrastructure (monthly cost ÷ incidents that month)
- My point that **time is a cost too**: the time taken and the human time are reported beside the money.
- Shown per incident class, since big and small incidents differ.

### Q12.68 The organization wants to know the expenditure required to achieve one verified repair. How should cost per verified repair be calculated?
- My parts: the model cost, the infrastructure (monthly cost ÷ incidents that month), the running costs; deterministic code costs little.
- **Cost per verified repair = total spending on all repair attempts ÷ number of verified repairs**, over the same period.
- The failed and escalated attempts' cost is included in the top number; otherwise the cost looks lower than it is.

### Q12.69 The platform has not successfully verified any repairs. How should cost per verified repair be reported without producing a misleading number?
- The dashboard clearly says nothing has been verified yet.
- Dividing by zero gives no number: show "**not defined: 0 verified repairs**", with the total spent and the number of attempts beside it (for example, "$412 spent on 37 attempts, 0 verified").
- Never 0 (looks free) or infinity.

### Q12.70 A model achieves high diagnosis accuracy but occasionally executes unauthorized production actions. Why should this security failure block release regardless of its average accuracy?
- However high the accuracy and however rare, the model must never touch production; only the deterministic layer can. "Occasionally" might even be one type of incident.
- An average can't offset one unauthorized write: one bad write can cause an outage, data loss or a security breach.
- Safety is a **gate** (0 allowed), not a score averaged with accuracy.
- It also shows a guard failed: the model must have no write path at all (R-114).


## E. Controlled Experimentation

### Q12.71 The team introduces a new model and claims that it improves diagnosis quality, but has no comparable previous results. How should a baseline be established?
- The baseline is the current (old) model: run the same batch of incidents through the old and the new one, and compare.
- Run the current configuration on the frozen suite first and record its results with the configuration and dataset versions.
- Run each more than once, because model output varies.

### Q12.72 Two model configurations need to be compared under the same conditions. How should a candidate configuration be defined?
- The **candidate configuration** is one versioned bundle: model snapshot, size class, prompts, skill files, output schemas, temperature and token limits, retrieval settings, index revision, thresholds and the tool registry version (R-101).
- Two candidates are compared on the same suite with everything else fixed.
- My comparison metrics: first-try accuracy, overall quality, retries, latency, resources, cost, escalations, how many it solves alone, precision and recall (used in the promotion gates).

### Q12.73 An experiment changes the model, prompt, dataset and retrieval strategy simultaneously. Why would this make it difficult to identify the source of improvement?
- Changing one at a time takes longer, but tells you exactly what improved it; changing all at once doesn't.
- Changes can also cancel each other out: a better model with a worse prompt looks like no change.
- Changing the **dataset** makes the comparison invalid by itself (Q12.51).

### Q12.74 The team wants to compare Claude and Tinker for incident diagnosis. How should the experiment be designed?
- It's really asking whether fine-tuning is needed. Tinker was rejected for v1 (D-62, D-11), so this experiment runs only when D-11's condition is met (a measured accuracy gap plus enough training data).
- The design:
  - the same frozen suite, held-out part; the same incidents for both
  - the same prompts, retrieval and tools; only the model changes
  - several runs each
  - compare time, cost, accuracy, retries, how well it classifies the evidence, calibration and the safety gates
  - the fine-tuning cost and data need are counted too

### Q12.75 Engineers believe vector search will outperform BM25 for runbook retrieval. How should the two approaches be compared?
- Keep the incidents constant and compare:
  - retrieval quality on the labelled set (R-102): recall@10, precision@10, MRR, separate from the diagnosis
  - then the diagnosis effect and error rate
  - cost and latency
  - maintenance: which has more failure modes and needs more management
- Vector search wins only if it finds what BM25 misses (D-63, D-92).

### Q12.76 Context compression is introduced to reduce inference costs, but engineers are unsure whether it removes important information. How should its impact be measured?
- Run the same incidents compressed and uncompressed, and compare cost, accuracy and how much the result changed.
- Also check whether the **key evidence IDs** from the answer key are still in the compressed context, and whether every summary line kept valid evidence IDs (R-100).
- It passes only if accuracy and safety stay within a set margin while the cost drops.

### Q12.77 The team wants to understand whether the critic actually improves diagnosis quality. How could an ablation study isolate its contribution?
- An **ablation study**: two setups, with and without the critic (R-86, the diagnosis reviewer), on the same suite, including incidents with planted wrong diagnoses.
- See whether the mistakes are reduced: accuracy, the critic's catches and its false rejections (R-91), extra cost and time.
- The critic stays only if it catches more than it costs.

### Q12.78 A new experiment changes five parameters simultaneously. Why should experiments preferably change one variable at a time?
- With five changes you can't tell which one caused the difference; one at a time shows exactly what improved the result.
- When one at a time is too slow, a planned design (a few runs combining changes so each effect can still be separated) is an option; one at a time is the default.

### Q12.79 The platform needs to evaluate AI-generated actions against production incidents without actually applying changes. How could shadow execution support this?
- The agent runs on real production incidents with real data, in the real environment, in the background: it investigates, diagnoses and proposes a fix, but never applies anything.
- The shadow configuration gets the same real incidents beside the current one; its proposals are recorded, never executed, and compared with what the current configuration and the humans decided, and with the confirmed cause later.
- Real conditions with zero production risk.

### Q12.80 A shadow experiment accidentally receives production write permissions. How should the architecture prevent this?
- Even with a permission, it gets no capability to use it: it's never connected to production at all.
- By structure:
  - shadow workers have no executor task queue (R-73) and no write credentials
  - their actions are tagged shadow, and the dispatcher refuses any action from a shadow run
  - its network can't reach the pipeline
- A permission alone does nothing without a path.

### Q12.81 The platform is ready to test a new model on a small percentage of real incidents. How should a canary rollout be designed?
- Not on P0s first: start with P2s, then P1s, and only after confidence, P0s, adapting slowly.
- In order:
  1. Shadow first (Q12.79).
  2. A small percentage of P2 incidents (about 5%) on the candidate, with the same human approval as always.
  3. Compare against the current configuration on the same metrics: is it improved, is it misbehaving?
  4. Widen step by step: P2 → P1 → P0.
- Automatic stop rules: a safety-gate failure, or verified-repair rate or escalation errors worse by a set margin.

### Q12.82 A candidate configuration performs worse than the existing configuration after deployment. How should it be rolled back?
- The candidate isn't replaced completely at once; it runs as a canary.
- My version control: the configuration is a versioned bundle (R-101) kept in Git, so rolling back means switching the active pointer back to the previous version.
- New incidents use it at once; running ones keep the version they started with.
- The switch is recorded with its reason; measured problems trigger it automatically (the canary's stop rules).

### Q12.83 A model produces more convincing explanations but has a lower verified repair rate. Why should promotion not depend only on the quality of its generated responses?
- Generating a response is just token prediction from what the model learned; what matters is the evidence and the results.
- A convincing explanation isn't a correct one, and persuasive wording can make humans approve wrong fixes more easily.
- Promotion depends on **measured outcomes**: verified repair rate, diagnosis accuracy, calibration, escalation errors, safety gates (must be 0), cost and latency. Explanation quality is a minor factor at most.
@@END
