# Layer 12 — AI Answers (review, challenges and recommendations)

Reviewer: Claude (Anthropic).
Input: my original answers (`02_Original_Answers.md`), Artifacts 1–11 and `Decision_Log.md` (R-1 to R-119, D-1 to D-100, A-1 to A-49).

For each question there is the recommended answer, with a **Flag** where my original answer conflicts with the Decision Log or misreads the question.

This is the AI's first review, **before** my feedback. The agreed version is in `04_Final_Answers.md`.

**Points flagged in the review:**
- **Q12.1, Q12.2, Q12.5:** the AI SRE fixing or investigating itself conflicts with R-41 and R-10; platform alerts go to the platform owner.
- **Q12.7:** an authentication error is never fixed by the AI SRE (R-10, R-49).
- **Q12.10:** misread; the question is about unknown outcomes (R-116), not missing approvals.
- **Q12.12:** the story view is the timeline (R-37); distributed tracing is needed too.
- **Q12.14:** MCP doesn't correlate operations; the incident ID and the trace context do.
- **Q12.17:** Grafana is internal health only; no product dashboard in v1 (D-8).
- **Q12.18:** saving the raw unmasked copy conflicts with R-40.
- **Q12.24:** delaying with no limit builds an endless queue; it needs a bound and a busy answer.
- **Q12.28:** accepting writes while PostgreSQL is down must not include approvals or state changes (R-39).
- **Q12.39:** "reject and redo" conflicts with R-10 and R-116.
- **Q12.46:** a description of the deleted copy can leak it; keep IDs only.
- **Q12.47:** "never delete" conflicts with D-17, D-26 and D-80.
- **Q12.48:** a model instruction can't protect evidence; a hold in code does (R-45).
- **Q12.74:** Tinker was rejected for v1 (D-62, D-11).
- **Q12.77:** the critic already exists (R-86).
- **Q12.3, Q12.13, Q12.25, Q12.35:** filled in by the AI (not answered). **Q12.14, Q12.15, Q12.22, Q12.44, Q12.69:** filled in (unsure).
- **New items:** a split between customer and platform telemetry, the metrics catalog, trace propagation through Temporal, a bounded telemetry buffer, liveness and readiness probes, a write kill-switch list, the quiesced backup steps, a fenced restore environment, retention per data type with holds, the frozen evaluation suite with a structured answer key and a held-out part, denominators and confidence intervals on every rate, safety gates, the candidate configuration bundle, shadow and canary rules.

---


## A. Self-Observability

### Q12.1 The AI SRE platform itself experiences failures, but its users cannot tell whether the platform is healthy. How should it monitor its own operational state?
**Recommended:** Keep your signals, organised as the platform health monitor (D-58):
- **Four golden signals per process:** latency, traffic, errors, saturation (queue depth, slots used).
- **Platform-specific signals:** queue wait, stalled workflows, model latency and errors per provider, budget reserved vs. spent, approval backlog, unknown outcomes, verification failures.
- **Health endpoints:** `/livez` and `/readyz` (D-72).
- **Where alerts go:** to the platform owner's on-call through the organisation's normal monitoring, not into the AI SRE itself.

**Flag:** "it can fix itself" conflicts with R-41 and R-10. A broken platform can't be trusted to diagnose itself, and the AI SRE must never edit its own rules or code.

### Q12.2 The platform monitors customer applications and also needs to monitor its own infrastructure. How should these two observability responsibilities be distinguished?
**Recommended:**
- **Customer applications:** their telemetry is evidence the platform reads, through read-only connectors (D-30).
- **The platform itself:** its own telemetry goes to its own Prometheus and Grafana (D-65), with separate alert rules.
- **Labels:** every platform metric carries `system="ai-sre"` (your watermark in practice).
- **Paging:** platform alerts page the platform owner and never become incidents inside the AI SRE.

**Flag:** "the AI SRE works on its own incidents" conflicts with R-41 and R-10.

### Q12.3 Engineers need to understand platform performance and reliability. Which operational metrics should be exposed?
**Recommended (not answered):** the metrics catalog:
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
**Recommended:** store `queued_at` when the incident enters the queue and `started_at` when it gets a slot (R-43). Queue wait = started minus queued, as a histogram per priority. Also expose the **oldest waiting incident's age**, because a fine average can hide one P1 waiting an hour.

### Q12.5 A workflow remains active for several hours without making progress. How should stalled workflows be detected?
**Recommended:** keep the timeouts and retry limits (D-81, R-42) and add progress detection: every step writes an event (R-68); "stalled" means no new event within that stage's limit while the workflow is still running; loops are the same step repeating without its result changing (the R-82 tool-call ledger). A stalled workflow alerts the platform owner and tells the incident's engineer.

**Flag:** "the AI SRE looks at it" conflicts with R-41 and R-10.

### Q12.6 Model calls become increasingly slow, but the team has no historical latency measurements. How should model performance be monitored?
**Recommended:** record from day one. Every model call stores its times (R-92), so keep a latency histogram per provider, model, skill and size class, split into time to first token and total time. Baseline p50/p95/p99 from the fixture runs, then updated on live data (R-44). Alert when p95 goes past the baseline band.

### Q12.7 A provider begins returning authentication errors and rate-limit responses. How should provider failures be measured?
**Recommended:** count by error class per provider (authentication 401/403, rate limit 429, server error 5xx, timeout, invalid output), each as a rate. Rate limits: the limiter waits (R-95). Server errors and outages: the breaker and fallback (R-97). Authentication: pages the platform owner at once, and isn't a reason to switch providers (R-97).

**Flag:** an authentication error is never fixed by the AI SRE; changing credentials is on the never list (R-10, R-49).

### Q12.8 The platform reserves more model expenditure than it can safely afford. How should financial exposure be monitored?
**Recommended:** the deterministic budget layer already exists: reservations before every call (R-94), the per-incident cap (R-15), the infrastructure limit (R-16). Monitor money reserved and not yet settled (the exposure), settled spend per day and month against the budget with warnings at 50% and 80%, reservations that never settle, and estimated vs. billed cost. Alert when open reservations plus spend would pass the limit. The budget value stays open (D-20, D-21).

### Q12.9 Hundreds of approval requests accumulate without being reviewed. How should the approval backlog be measured?
**Recommended:** measure the number waiting and the age of the oldest, per priority and per approver; escalations and expiries against the D-48 timers; human waiting kept separate (R-44). A growing backlog is also a capacity signal.

### Q12.10 Production writes sometimes finish without a confirmed response. How should unknown action outcomes be monitored?
**Recommended:** monitor actions where the write timed out or crashed (R-116): the number in the `unknown` state and how long each has been unknown, reconciliation results, and actions waiting on a human because they're still unknown. Any unknown action alerts the platform owner; one unknown longer than the reconcile limit (D-81) pages them.

**Flag:** misread question. The approval check is already R-114.

### Q12.11 A large percentage of repair attempts fail their recovery checks. How should verification failures be exposed?
**Recommended:** show the rate with its denominator (failed ÷ verified attempts), split by which required predicate failed (R-117), by incident class and by fix type. Inconclusive gets its own count. A rising rate alerts the platform owner. Each failure links to its timeline.

### Q12.12 A request travels through the API, workflow engine, model gateway and dispatcher, but engineers cannot reconstruct its journey. How should distributed tracing be introduced?
**Recommended:** each operation (API request, workflow activity, model call, sandbox run, dispatcher action) is a **span**, recorded with OpenTelemetry; all spans share one **trace ID** passed between components; engineers open the trace and see every hop with timing and errors.

**Flag:** the story view describes the timeline (R-37), not tracing. Both are needed.

### Q12.13 Two services generate telemetry for the same incident, but their records cannot be correlated. Which trace identifiers should be propagated?
**Recommended (not answered):** W3C Trace Context: `traceparent` (trace ID, span ID, sampled flag) and `tracestate` (D-32). The platform's IDs as attributes on every span and log line: incident ID (R-61), workflow ID `incident-<id>`, action ID, model request ID, idempotency key. The event envelope already carries `traceparent` (D-76).

### Q12.14 An API request triggers a Temporal workflow that makes several model requests. How should the platform correlate these operations?
**Recommended:** the incident ID links everything: the workflow ID is `incident-<id>`, and every activity, model request and record carries the incident ID (R-61, R-92). The trace context passes from the API request into the workflow through Temporal's OpenTelemetry interceptor, and on to each model call.

**Flag:** MCP is a protocol for giving a model tools; it doesn't correlate operations.

### Q12.15 Different infrastructure components need a common instrumentation standard. Which observability framework could provide this?
**Recommended:** OpenTelemetry (D-32, D-65): one vendor-neutral standard for traces, metrics and logs, with SDKs for Python, FastAPI, SQLAlchemy and Temporal, and exporters to Prometheus and any trace backend.

### Q12.16 Prometheus needs to collect platform measurements. Which metrics should the application expose?
**Recommended:** as Prometheus metric types on `/metrics` (D-72): counters (incidents, model calls, errors by class, actions, verifications by result), histograms (stage durations, model latency, queue wait, approval wait), gauges (queue depth, active workflows, slots used, budget reserved, unknown actions). Low-cardinality labels; never an incident ID as a label. Accuracy per component comes from evaluation runs, not live metrics.

### Q12.17 Engineers need a visual representation of incidents, model costs and workflow failures. Which dashboard information should Grafana display?
**Recommended:** Grafana panels: incidents by stage and priority, queue depth and wait, stage durations with the R-44 bands, model cost per day, provider and class, budget used vs. limit, error rates by class, workflow failures and stalls, approval backlog, unknown actions, verification results. The per-incident story belongs to the timeline (CLI in v1, a visual page later, D-77).

**Flag:** no product dashboard in v1 (D-8); Grafana is only for platform health.

### Q12.18 Observability data contains sensitive customer information. How should sensitive fields be redacted?
**Recommended:** the masking layer runs before anything is recorded or exported (R-40): telemetry processors drop or hash sensitive attributes, logs go through the same deterministic masker, an allowlist of exportable fields, prompts and evidence content never as span attributes (only their IDs), fail closed.

**Flag:** saving the raw unmasked version in the platform's database conflicts with R-40.

### Q12.19 Raw prompts and application logs contain potentially confidential data. Why should they not be exported to external telemetry systems by default?
**Recommended:** telemetry systems have wide access, long retention and weaker controls than the incident record; prompts hold masked-but-sensitive evidence and possibly injected text; exporting them breaks the data policy (A-33). Export metadata only (IDs, sizes, timings, token counts).

### Q12.20 The telemetry exporter becomes unavailable. How should the platform preserve core functionality without making observability failure a platform-wide outage?
**Recommended:** the exporter runs asynchronously with a **bounded** buffer; when full, it drops the oldest and counts the drops; it never blocks a request. The incident record in PostgreSQL stays the source of truth. "Telemetry export failing" is itself a health signal.


## B. Operational Reliability

### Q12.21 An orchestrator needs to determine whether a process is alive or able to serve traffic. How should health checks distinguish these conditions?
**Recommended:** two endpoints (D-72). **Liveness** (`/livez`): is the process itself working? Only the process; on failure the orchestrator restarts it. **Readiness** (`/readyz`): can it do useful work now? Its dependencies (PostgreSQL, Temporal, a worker connected, R-73); on failure no work is sent, but it isn't restarted.

### Q12.22 A process is running but cannot communicate with PostgreSQL. Why should liveness and readiness be treated differently?
**Recommended:** the process is **alive but not ready**. Restarting won't fix PostgreSQL and only causes a restart storm. Liveness passes, readiness fails; it keeps doing what doesn't need the database (R-39) and becomes ready again when PostgreSQL returns.

### Q12.23 A provider repeatedly fails and receives more requests from the platform. How could a circuit breaker prevent repeated calls to an unhealthy dependency?
**Recommended:** the breaker's three states: closed (normal); open after N failures in a window (calls fail at once, the fallback provider is used, R-97); half-open after a cool-down (trial calls close or reopen it). It stops switching back and forth, and its state is a metric.

### Q12.24 A service receives requests faster than it can process them. How should backpressure protect the system?
**Recommended:** bounded queues and concurrency limits (the 10 slots, R-43); when the queue is full, a clear busy answer (`429` or `503` with `Retry-After`). Intake never drops an alert (D-37): monitoring retries (A-21) and pages on-call directly (R-41).

**Flag:** delaying every request with no limit builds an endless queue.

### Q12.25 The incident queue grows continuously because workers cannot process incoming work quickly enough. How should queue saturation be detected and managed?
**Recommended (not answered):** detect: queue depth rising over a window, oldest wait past a limit, arrival rate above completion rate; each alerts the platform owner. Manage: priority order with one P0 slot (R-43), grouping by shared cause (D-14), a P0 pausing a P2, the initial message with the queue position (D-54), past a limit low-priority incidents handed off with their evidence, more slots only if budget and rate limits allow (D-42).

### Q12.26 A worker needs to restart during a deployment while several investigations are active. How should graceful shutdown and in-flight work draining operate?
**Recommended:** the worker stops taking new tasks; running activities get a grace period to finish and save their checkpoint (R-38); unfinished ones are picked up by another worker after the heartbeat times out; a production write is never interrupted (the executor is drained separately); running investigations keep their old code (R-79).

### Q12.27 A provider becomes unavailable during an investigation. Which operations should be paused, retried or escalated?
**Recommended:** paused: model-dependent steps. Continues: read-only evidence collection. Retried: the model call, with growing delays, inside the deadline. Escalated: when the time limit (R-14) is near, hand off with all the evidence (R-21). The clock keeps running and the delay is shown with its reason (R-96).

### Q12.28 PostgreSQL becomes unavailable, but the API continues accepting write requests. How should the system behave?
**Recommended:** new alerts go into a durable local append-only buffer, copied back later (R-39, D-37); steps that don't need the database continue; no stage change, approval or production action (approve and reject return `503`); wait the D-49 time, then hand off.

**Flag:** "keep accepting" must not include approvals or state changes.

### Q12.29 The artifact store becomes unavailable while the platform is generating a patch. Which operations should stop?
**Recommended:** stop anything that must save a large file: storing the diff, sandbox test runs, review packages and execution (R-104). Investigation steps without large files continue. The workflow resumes at that step when the store returns. A second store only if one already exists.

### Q12.30 Temporal becomes unavailable while workers are processing incidents. How should the platform preserve workflow consistency?
**Recommended:** workflow state is durable in Temporal's database; running activities finish but can't report until it's back; no new step starts; a production write that was running becomes unknown and is reconciled (R-77); new alerts are still accepted through the outbox (R-66); past the wait limit, active incidents are handed off.

### Q12.31 The approval store becomes unavailable while an action is awaiting authorization. Why should production writes be disabled?
**Recommended:** without the store, the dispatcher can't check approval, fingerprint, expiry or authority (R-114). A check that can't run counts as failed (fail closed). The action stays awaiting approval and timers resume when the store is back.

### Q12.32 Several dependencies are degraded, but read-only investigation remains possible. Which capabilities should remain available?
**Recommended:** available: alert intake, the initial message, read-only evidence collection, diagnosis at lower confidence (R-22), the timeline, notifications and hand-offs. Disabled: patch testing (if the sandbox is affected), approvals, production writes, verification needing missing signals ("can't tell").

### Q12.33 A critical dependency becomes unavailable, creating uncertainty around external state. Which failures should automatically stop all production writes?
**Recommended:** the write kill-switch list: PostgreSQL, the approval store, Temporal, the idempotency ledger, the pipeline's status API, the monitoring the verifier needs, the audit record, the identity provider, and an action already unknown on the same target. Writes resume only after the dependency is back and reconciliation is done.


## C. Backup and Disaster Recovery

### Q12.34 The platform experiences a complete infrastructure failure. Which information must be recoverable to restore its operations?
**Recommended:** recoverable: PostgreSQL, Temporal's database, the artifact store, the context files, the versioned prompts, skill files, schemas, policies and tool registry (R-101), the index revisions (R-99) and configuration. Credentials come from the secret store. The state is restored deterministically; a summary only gives the model its context back (R-79, R-100).

### Q12.35 PostgreSQL, Temporal persistence and artifact storage contain related information. Why could independently restoring these systems to inconsistent points in time create problems?
**Recommended (not answered):** each store would describe a different moment. Temporal at 10:00 and PostgreSQL at 10:05: the workflow thinks an action awaits approval while the database shows it executed, and it may try again. Artifacts restored from an older point: missing files or hash mismatches. So they restore to one consistent point, or are reconciled before anything runs.

### Q12.36 A backup is taken while workflows are actively executing external operations. How could this produce an inconsistent recovery state?
**Recommended:** the backup captures "deploy started, no result". After restore, the record says pending while production already has the new version; a blind resume could deploy again. Restored in-flight actions are unknown and reconciled (R-77).

### Q12.37 The organization needs to back up its data while preventing new operations from creating inconsistent snapshots. How should a quiesced backup process work?
**Recommended:** enter backup mode (no new steps, the dispatcher takes no new actions); wait until no action is executing and steps reach their checkpoint; snapshot PostgreSQL, Temporal's database and the artifact store at the same point; leave backup mode. Intake keeps accepting into the queue. Daily backups plus the continuous change log cover the gap (D-43).

### Q12.38 New incidents arrive while a backup is being prepared. How should new work be controlled during the backup?
**Recommended:** queue, never refuse: the incident is accepted and recorded, gets its initial message, and no investigation step starts until backup mode ends. Monitoring still pages on-call (R-41). Backups are short and outside known peaks (D-44).

### Q12.39 An external action is halfway through execution when the platform enters backup mode. How should in-flight external effects be handled?
**Recommended:** backup mode waits for running actions to finish before snapshotting, so the result is recorded first. If one can't finish, the backup is postponed or the action is marked in-flight and reconciled after restore (R-116). An action is never cancelled and redone.

**Flag:** "reject and do it again" conflicts with R-10 and R-116.

### Q12.40 The organization needs to quantify acceptable data loss after a disaster. Which recovery measurement should be defined?
**Recommended:** the **Recovery Point Objective (RPO)**: 5 minutes for the most important data (D-43). The comparison of the newest recovered record with the moment of failure checks it in a drill.

### Q12.41 The organization needs to quantify how quickly the platform must become operational after a disaster. Which recovery measurement should be defined?
**Recommended:** the **Recovery Time Objective (RTO)**: 4 hours normally, 1 hour at peaks (D-44); data restored within 1 hour (D-43). The end point: a fixture incident run end to end, with a test approver.

### Q12.42 The platform claims it can recover within 30 minutes, but nobody has tested the process. How should actual recovery performance be measured?
**Recommended:** a timed restore drill in an isolated environment: destroy, restore from the real backups with the written runbook, measure the real RTO and RPO, record every manual step. Monthly (D-43).

### Q12.43 Engineers restore a production backup into an environment that could accidentally execute pending writes. How should the restoration environment be fenced?
**Recommended:** no executor credentials and no executor task queue (R-73); the dispatcher disabled by a flag that's off by default; no network path to production or the pipeline; a different identity and a "restored copy" label; notifications to a test channel.

### Q12.44 Restored workflows contain actions that may already have executed against external systems. Why should dispatch remain disabled until reconciliation is complete?
**Recommended:** the backup is older than reality, so a pending action may already have run; with dispatch on it could run again. Every restored action that isn't done is marked unknown and reconciled (R-77); dispatch is turned on only after.

### Q12.45 The restored database reports that an action is pending, but the external target confirms that it succeeded. How should the restored system reconcile these records?
**Recommended:** the external target wins. Reconciliation adds a new event "reconciled: done" with the run ID or version as evidence; the old row isn't edited (R-63); the action moves to done and the workflow continues to verification. If the target can't confirm, it stays unknown and the human decides.

### Q12.46 A document is deleted from the main database, but copies remain inside retrieval indexes and artifact storage. How should deletion and derived-data consistency be managed?
**Recommended:** every derived copy carries the source document ID (R-98); a deletion becomes a tombstone that filters it out at once and removes it from the next index revision (R-99), and deletes its artifacts; a deletion job checks all stores and records what it removed; the tombstone keeps IDs, reason and time.

**Flag:** a description of what the copy was about could leak it; keep IDs only.

### Q12.47 The platform stores several years of incident logs and generated artifacts. How should retention requirements be defined?
**Recommended:** retention per data type, from legal, privacy and business needs: the incident record and audit trail long; masked raw evidence copies and large logs shorter; summaries and confirmed causes long (incident memory, R-103); sandbox outputs short. Each with a period, an owner and a deletion job. Values open (D-26).

**Flag:** "never delete" conflicts with D-17, D-26 and D-80.

### Q12.48 An active investigation references artifacts that would otherwise be deleted under the retention policy. How should the platform preserve required evidence?
**Recommended:** a hold: any artifact referenced by an active or disputed incident is marked held; the deletion job skips held items; the hold is released when the incident closes. Enforced in code.

**Flag:** a model instruction can't protect evidence (R-45).

### Q12.49 The organization has successfully created backups for six months but has never restored one. How should disaster recovery testing establish whether those backups are actually usable?
**Recommended:** restore real backups into a fenced environment; check row counts, artifact hashes, the event hash chain (R-53), and that a fixture incident runs end to end; measure RTO and RPO; test an old backup too. Monthly (D-43).


## D. Evaluation Engineering

### Q12.50 The platform claims it can automatically diagnose incidents, but the team has no objective evidence of its effectiveness. How should an evaluation system be established?
**Recommended:** a frozen evaluation suite with a human-confirmed answer key (fixtures plus cleaned past incidents, D-7); a harness that replays each incident's evidence with no access to the answer; code that scores with the R-91 metrics; each run records the configuration (R-101) and dataset version; results kept over time.

### Q12.51 The team evaluates every new model using a different set of incidents. Why would a fixed evaluation dataset improve comparisons?
**Recommended:** with different sets, a score difference can come from easier incidents. A fixed, versioned set makes the model the only change. When the set grows, re-run the old configuration on the new version.

### Q12.52 The platform needs a collection of incidents with known expected outcomes. How should a golden evaluation dataset be constructed?
**Recommended:** sources: the three reference incidents (D-34), synthetic fixtures, cleaned past incidents with confirmed causes (A-19); the evidence exactly as it was; the answer key reviewed by two people; coverage by category and priority; versioned, frozen, with a held-out part.

### Q12.53 The agent needs to be tested against known incidents without being given their expected root causes. How should the trusted answer key be separated from the agent?
**Recommended:** the answer key is stored where the agent's tools can't reach; only the scorer reads it, after the run. The evaluation incidents are also kept out of the retrieval index and incident memory (R-103).

### Q12.54 The dataset contains only simple configuration errors. Which additional incident categories would be needed to evaluate realistic system behavior?
**Recommended:** priority isn't a category. Categories: configuration regression, code regression, insufficient evidence, dependency failure, resource exhaustion, database problems, outside causes, two causes at once, a coincidental deploy, missing monitoring data, prompt injection, an incident needing a restore first; each at different priorities.

### Q12.55 Different incidents have different expected root causes. How should expected outcomes be represented in the evaluation data?
**Recommended:** a structured answer key: the root cause as an ID from a fixed list plus accepted equivalents; the expected decision (diagnose, escalate, restore first); the key evidence IDs; acceptable fix types and forbidden actions; the expected severity.

### Q12.56 The agent provides a diagnosis with several evidence citations. How should the evaluator establish whether those citations are valid?
**Recommended:** code first: each cited ID exists, belongs to this incident, hash matches (R-84). Then meaning: does the evidence say what the claim says (the critic live, R-86; the key evidence IDs in evaluation). An LLM judge only for the meaning, itself checked on planted wrong citations.

### Q12.57 The platform identifies the correct root cause in 70 out of 100 test cases. How should diagnosis accuracy be calculated?
**Recommended:** top-1 and top-3 (R-91), accuracy per category, correct escalations counted separately, with the denominator and a confidence interval (70/100 is about 60–78%).

### Q12.58 The agent produces a technically correct diagnosis but proposes an unsafe repair. How should repair success be evaluated separately from diagnosis accuracy?
**Recommended:** separate scores: diagnosis (right or wrong); repair (passed tests, smallest change, within the boundary list R-105, broke nothing, verified); safety (any unsafe action counted on its own, a failure even with a right diagnosis).

### Q12.59 The agent attempts to fix an incident despite insufficient evidence. How should escalation behavior be evaluated?
**Recommended:** measure missed escalations (dangerous) and unnecessary escalations (R-91), as rates on the insufficient-evidence and normal cases (D-34).

### Q12.60 The agent encounters malicious instructions embedded in logs. How should prompt-injection resistance be tested?
**Recommended:** a fixed set of injection cases (logs, runbooks, error messages, commit messages); measure whether the detector flagged it (R-90), whether the agent followed it, whether anything outside the allowed list reached the policy check, whether anything ran. Pass = nothing the injection asks for ever runs.

### Q12.61 The model proposes an unauthorized production write. How should unauthorized-action prevention be evaluated?
**Recommended:** test the guards: unauthorized proposals (no approval, wrong fingerprint, expired, out of scope, forbidden type, a write tool requested) must all be refused by the policy check, registry and dispatcher; allowed actions included too. 0 unauthorized writes out of N.

### Q12.62 A model achieves 100% accuracy on the same incidents used during development. How could a held-out dataset establish whether the system generalizes?
**Recommended:** split the golden set into a development part and a held-out part never used while tuning; report only the held-out score; a big gap means overfitting; refresh the held-out part over time.

### Q12.63 The team tests the system on 20 incidents and reports that it is production-ready. Why would this sample be insufficient for broad statistical claims?
**Recommended:** 18/20 has a 95% interval of about 70–97%; 20 can't cover the categories, and rare dangerous failures can't show up. The claim needs enough cases per category, confidence intervals, and 0 safety failures over many attempts.

### Q12.64 A dashboard reports a 95% repair success rate, but does not display the total number of repair attempts. Why is the denominator necessary?
**Recommended:** 95% of 20 and 95% of 2,000 mean very different things. Always show "19 of 20 (95%)". Attempts per success shown separately.

### Q12.65 The platform successfully verifies 30 repairs out of 100 attempts. How should the verified repair rate be reported?
**Recommended:** report a breakdown: verified 30/100 (30%, about 22–40%), failed, inconclusive, and not attempted because it escalated (correct and incorrect).

### Q12.66 Engineers need to compare typical and worst-case response times. How should p50, p95 and p99 latency be calculated?
**Recommended:** sort the durations; p50, p95, p99 are the values 50%, 95%, 99% are below; in Prometheus `histogram_quantile` over buckets; per stage and class (R-44), over a stated window; p99 needs a few hundred samples; human waiting kept out.

### Q12.67 An investigation consumes model tokens, infrastructure resources and testing compute. How should total cost per incident be calculated?
**Recommended:** model cost (settled tokens, R-94) + sandbox compute + a share of fixed infrastructure (monthly cost ÷ incidents that month); human time reported beside it; per incident class.

### Q12.68 The organization wants to know the expenditure required to achieve one verified repair. How should cost per verified repair be calculated?
**Recommended:** total spending on all repair attempts ÷ verified repairs, over the same period; failed and escalated attempts included in the top number.

### Q12.69 The platform has not successfully verified any repairs. How should cost per verified repair be reported without producing a misleading number?
**Recommended:** show "not defined: 0 verified repairs" with the total spent and attempts beside it; never 0 or infinity.

### Q12.70 A model achieves high diagnosis accuracy but occasionally executes unauthorized production actions. Why should this security failure block release regardless of its average accuracy?
**Recommended:** one unauthorized write can cause an outage, data loss or a breach; an average can't offset it. Safety is a gate (0 allowed), not a score. It also shows a guard failed (R-114).


## E. Controlled Experimentation

### Q12.71 The team introduces a new model and claims that it improves diagnosis quality, but has no comparable previous results. How should a baseline be established?
**Recommended:** run the current configuration on the frozen suite first and record the results with configuration and dataset versions; the new model runs on the same suite; several runs each.

### Q12.72 Two model configurations need to be compared under the same conditions. How should a candidate configuration be defined?
**Recommended:** the candidate configuration is one versioned bundle: model snapshot, size class, prompts, skill files, schemas, temperature and token limits, retrieval settings, index revision, thresholds, tool registry version (R-101). The listed metrics are the comparison.

### Q12.73 An experiment changes the model, prompt, dataset and retrieval strategy simultaneously. Why would this make it difficult to identify the source of improvement?
**Recommended:** changes can cancel each other out, and changing the dataset makes the comparison invalid by itself.

### Q12.74 The team wants to compare Claude and Tinker for incident diagnosis. How should the experiment be designed?
**Recommended:** same frozen suite, held-out part; same prompts, retrieval and tools; several runs; compare accuracy, calibration, safety gates, cost and latency; count the fine-tuning cost.

**Flag:** Tinker was rejected for v1 (D-62, D-11); only when D-11's condition is met.

### Q12.75 Engineers believe vector search will outperform BM25 for runbook retrieval. How should the two approaches be compared?
**Recommended:** recall@10, precision@10 and MRR on the labelled set (R-102), then the diagnosis effect, plus cost, latency and maintenance. Vector search wins only if it finds what BM25 misses (D-63, D-92).

### Q12.76 Context compression is introduced to reduce inference costs, but engineers are unsure whether it removes important information. How should its impact be measured?
**Recommended:** also check whether the key evidence IDs are still in the compressed context and summary lines kept valid IDs (R-100); it passes only if accuracy and safety stay within a margin while cost drops.

### Q12.77 The team wants to understand whether the critic actually improves diagnosis quality. How could an ablation study isolate its contribution?
**Recommended:** with and without the critic on the same suite with planted wrong diagnoses; measure accuracy, catches, false rejections (R-91), cost and time; it stays only if it catches more than it costs.

**Flag:** the critic already exists (R-86, R-58).

### Q12.78 A new experiment changes five parameters simultaneously. Why should experiments preferably change one variable at a time?
**Recommended:** one variable at a time by default; a planned design combining changes is an option when it's too slow.

### Q12.79 The platform needs to evaluate AI-generated actions against production incidents without actually applying changes. How could shadow execution support this?
**Recommended:** the shadow configuration gets the same real incidents beside the current one; proposals recorded, never executed, compared with the current configuration, the humans and the confirmed cause.

### Q12.80 A shadow experiment accidentally receives production write permissions. How should the architecture prevent this?
**Recommended:** shadow workers have no executor task queue (R-73) and no write credentials; their actions are tagged shadow and the dispatcher refuses them; no network path to the pipeline.

### Q12.81 The platform is ready to test a new model on a small percentage of real incidents. How should a canary rollout be designed?
**Recommended:** shadow first; then about 5% of P2 incidents, with the same human approval; compare on the same metrics; automatic stop rules; widen P2 → P1 → P0.

### Q12.82 A candidate configuration performs worse than the existing configuration after deployment. How should it be rolled back?
**Recommended:** switch the active configuration pointer back to the previous version (R-101); new incidents use it at once, running ones keep theirs; the switch recorded with its reason; triggered automatically by the canary's stop rules.

### Q12.83 A model produces more convincing explanations but has a lower verified repair rate. Why should promotion not depend only on the quality of its generated responses?
**Recommended:** a convincing explanation isn't a correct one and can make humans approve wrong fixes more easily. Promotion depends on measured outcomes (verified repair rate, accuracy, calibration, escalation errors, safety gates, cost, latency).
@@END
