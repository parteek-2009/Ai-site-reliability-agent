# Layer 4 — Final Answers (agreed after review)

These are the agreed answers after I reviewed the AI's recommendations (`03_AI_Answers.md`) against my originals (`02_Original_Answers.md`). They are the input for **Artifact 4 — Requirements Specification**.

No owner names are recorded. Every value marked provisional has not been measured yet.

### Review decisions
| Q | Decision |
|---|---|
| 4.1 | My answer and the AI's merged; step 6 replaced with my priority × deployment timeline sequence |
| 4.2 | My answer and the AI's merged; no time window, a matching alert is always attached to the active incident |
| 4.3 | My answer and the AI's merged; logs and history dropped from the mandatory fields |
| 4.4 | AI answer approved (not answered), built on my information gain per cost idea |
| 4.5 | My answer and the AI's merged; the status line removed |
| 4.6 | My answer and the AI's merged |
| 4.7 | My answer plus "weigh, don't count" and "check whether one explains the other" |
| 4.8 | My answer and the AI's merged |
| 4.9 | My answer and the AI's merged; the best candidate goes to review only if it passes |
| 4.10–4.17 | My answer and the AI's merged |
| 4.18 | My correct points and the AI's merged; two live databases replaced by a local buffer file |
| 4.19 | My answer and the AI's merged |
| 4.20 | AI answer approved; my "minimum human time divided by half" idea dropped |
| 4.21 | My correct points and the AI's merged; "run without limits first" dropped |
| 4.22 | My correct points and the AI's merged; the GPU-based limit dropped; P0 pausing P2 added |
| 4.23–4.25 | My answer and the AI's merged |
| 4.26 | My method rewritten as p50/p95 bands over the whole incident journey |
| 4.27 | My answer and the AI's merged |
| 4.28 | My correct points and the AI's merged; 5–10 s dropped for intake, the direction stays in the initial message |
| 4.29–4.33 | My answer and the AI's merged |
| 4.34 | My correct points and the AI's merged; 50 (GPU-based) replaced by 10 |

---

## A. Functional Requirements

### Q4.1 An engineer submits an incident to the platform. What sequence of operations should happen after submission?
An engineer submitted it, so it's a real incident and skips the noise check.

1. **Accept:** validate the mandatory fields (Q4.3), give it an incident ID and save it in the incident record. Return at once.
2. **Duplicate check:** if it matches an active incident, attach it there (Q4.2).
3. **Set the priority** (P0/P1/P2) by impact (D-27).
4. **Notify the owner and on-call** (R-13). Send the initial message within 30–60 s (R-7).
5. **Snapshot the quick evidence:** alert, logs, metrics, recent deployments and config changes. It's read-only and needed either way.
6. **Recent deployment check (priority × deployment timeline).** "Close" means within about the last hour (provisional).
   - **Priority is high and the deployment timeline is close:**
     - First, test the rollback in the sandbox.
     - If the deployment turns out to be the cause, ask the human for approval to roll back quickly (R-2). The approval should be fast: one-click approve, and escalate if nobody answers within 5 minutes (Q4.32). After the rollback, continue the investigation to find what was wrong in that deployment and fix it properly.
     - If the deployment doesn't turn out to be the cause, the full investigation starts immediately and the human is notified as well.
     - **Not wasting resources:** while the sandbox rollback test runs, only the cheap snapshot is collected. The expensive part (model reasoning, ranking the causes, more evidence rounds) waits for the sandbox result:
       - if the deployment is the cause, the platform only looks inside that deployment
       - if it's not, the full investigation starts with the snapshot already in hand
   - **Priority is low and the deployment timeline is close:**
     - First, simply test the rollback in the sandbox.
     - If the deployment turns out to be the issue, ask the human: roll it back first, or jump straight into finding what was wrong in the deployment, fix it, then deploy the new version?
     - If it isn't the cause, do the normal investigation.
   - **Priority is high and the deployment timeline is far:**
     - Quick mitigation to stop the damage (restart, add capacity, failover, turn a flag off), proposed for human approval.
     - In parallel, the investigation and all the other steps.
     - The far deployment isn't ruled out. Some changes show up late (a slow memory leak, a flag turned on later, a nightly job, a cache expiring). It stays on the list of possible causes, just not at the top.
     - Config changes made outside deployments, and other services' deployments, are checked too.
   - **Priority is low and the deployment timeline is far:** go straight to the investigation: snapshot, causes from history, then evidence by information gain per cost.
   - **The general rule:**
     - how close the deployment is sets where it starts in the ranking
     - priority sets how fast to restore
     - the sandbox test decides whether the deployment is really the cause (R-19)
     - every production change, rollback included, waits for human approval (R-2, R-9)
7. **Investigate:**
   - List the possible causes (hidden states) from history, plus an "unknown/new cause".
   - Collect evidence one piece at a time, picked by information gain per cost.
   - Re-rank the causes after each piece using Bayes' theorem. History gives the starting odds and each piece of evidence moves them. The numbers are estimates.
8. **Diagnose:** a cause crosses the threshold and its link holds (R-19). If none does, escalate (R-23).
9. **Propose the fix** so it doesn't create other problems, and test it in the sandbox (R-3). If it fails, go back to the diagnosis with the failure context (R-4). If the cause turns out wrong, move to the next cause or get more evidence to reduce the uncertainty.
10. **Human approval** with every step and the history, then **execute → verify recovery → resolve → close.** Every step is recorded with the 5 W's and 1 H.

### Q4.2 Monitoring systems send the same alert multiple times. How should the platform prevent duplicate investigations?
Group the same alerts, and compare every new alert with the alerts of the investigations already running.
- Every alert gets a **fingerprint**: service, alert name, environment, endpoint/error type. Every incident has an ID to compare against.
- **Same alert ID** → ignore it (it was delivered twice).
- **Same fingerprint and an active incident** → always attach the alert to that incident, with **no time limit**, and keep a count of the attached alerts. The same alert keeps repeating until the problem is fixed, so a time window would start a duplicate investigation for an incident that's still unfixed.
- **Same fingerprint after the incident is resolved** → open a new incident linked to the old one, since it might mean the fix didn't hold.
- Alerts that are **different but share a likely cause** (same service, same deployment, same time) are linked as **related** (D-14). The human can merge or split them.

### Q4.3 An investigation is created without sufficient context to identify the affected application. Which information should be mandatory?
The mandatory information is what gives at least a direction and identifies the application. Logs and history aren't input; the platform fetches them itself once it knows the application.
- **Mandatory:**
  - affected application or service (name, or something that maps to it: endpoint, host)
  - environment
  - the exact alert or symptom message
  - when it started
  - source (which monitor or which engineer)
- **Optional:** severity hint, links, suspected change.
- The application name is checked against the list of known services and their owners (A-2).
- If the application can't be identified, **don't guess** (R-8). Mark the incident "needs information", ask the submitter for exactly what's missing, and start no investigation until it's given.

### Q4.4 An investigation needs information from several external systems. How should the evidence collection process work?
- Every system is reached through its **read-only connector** (D-30), which returns the common format.
- **Round 1, the snapshot:** quick, cheap sources are fetched **in parallel**, limited to the incident's service and time window: alert, deployments, config changes, recent logs, key metrics.
- **Later rounds:** evidence is collected one by one. The next piece is picked by **information gain per cost**: the source most likely to separate the remaining causes, for the least time and money.
- Every source has its own **timeout and retry limit** (Q4.27). A failed source doesn't stop the others; it's marked **missing** and confidence drops.
- Every result is saved with **where it came from, a link, and when it was fetched** (R-12). Sensitive data is masked first (Q4.23).
- Collection stops when a cause crosses the threshold, or the time or budget limit is hit (R-14, R-16).

### Q4.5 The agent identifies three possible causes for an incident. How should these competing hypotheses be represented?
Rank them from top to bottom by probability. Each hypothesis is one entry with:
- **ID and short statement** ("the v1.8.0 config change broke the payment URL")
- **Probability estimate and rank**, rounded and labelled an estimate, with the reason it has that probability
- **Supporting evidence** and **contradicting evidence**, each with links
- **Evidence still to check**, and what it would show
- **How it would be confirmed** (for example a sandbox rollback)

There's always an **"unknown/new cause"** entry, so the list never pretends to be complete. Ruled-out causes stay in the record, with the reason.

### Q4.6 The system has collected evidence and needs to determine the most likely root cause. How should diagnoses be generated?
A diagnosis is the conclusion about what caused the incident.
1. **Starting odds:** start from the alert and the free, instant information. Check history for the causes (hidden states) that came with this alert on this service before (A-19). Add an "unknown/new cause", because there can be a new one.
2. **Evidence loop:** pick the next evidence by information gain per cost. Use history to see how likely that evidence is under each cause, and update the odds.
3. **Check against the evidence:** the model reasons only from collected evidence. Every claim is linked to its evidence (R-12), with nothing from memory.
4. **Threshold:** a cause becomes the diagnosis when its estimate crosses the threshold (provisional value, set from testing) **and** the link holds. For a deployment, that means the change links to the error and undoing it removes the problem (R-19).
5. **Output:**
   - the cause
   - confidence
   - supporting and contradicting evidence
   - how it was confirmed
   - the other causes and why they lost
6. If nothing crosses the threshold within the limits, it's **inconclusive** (Q4.8).

### Q4.7 Two hypotheses have conflicting supporting evidence. How should the system evaluate and compare them?
- First, check history for the evidence already in hand, without spending a lot of time on it, and compare the probabilities.
- **Weigh, don't count:** direct evidence (for example a stack trace pointing at the changed line) beats indirect evidence (like timing). Evidence from a trusted source beats evidence from a doubtful one.
- **Check whether one explains the other:** before treating the two hypotheses as competing, check if one cause is actually producing the other's evidence. For example, the "unrelated" database errors may be caused by the config change (like in Layer 3).
- If the threshold isn't crossed, spend a little more and collect more evidence, since information isn't free. See which hypothesis the new evidence supports and by how much.
- **A 50-50 tie** within the limits → stop and escalate with both (R-23: "causes are tied"). No change is proposed.

### Q4.8 The AI cannot confidently identify a root cause. How should the system represent an inconclusive diagnosis?
- The status is clearly **Inconclusive**, and the incident moves to **Escalated / Handed off**. No change is proposed (R-8).
- **Why it stopped:** which R-23 condition (no supported cause, tied, missing information, limit hit).
- **Remaining causes,** ranked with their estimates and evidence, and what history says about them.
- **Evidence:** which evidence was collected, whether all of it was used, which is missing, and exactly what would decide the case ("the payment service's logs from 14:00–14:10").
- **What it did:** every step in the two-part record with the 5 W's and 1 H, its observations, and the time and cost used.
- Organised and easy to read: short summary first, details below. The hand-off needs explicit acceptance (R-21).

### Q4.9 A diagnosis indicates that a code change is required. How should the system convert the diagnosis into a proposed patch?
1. **Restore first:** if a rollback or config revert removes the problem, propose that first (R-20). The patch is the proper fix that comes after.
2. **Use history:** check how similar cases with similar patches were fixed before.
3. **Write a reproduction test** that fails on the current code because of the diagnosed cause.
4. **Make 2–3 different fixes** (candidates) within the budget. Each is the **smallest change** that fixes the error without causing other problems.
5. **Each candidate** is a branch or pull request in the repository, never pushed to production. It includes:
   - link to the diagnosis
   - what it changes and why
   - risk
   - rollback plan
6. It never edits existing tests or rules to make itself pass (R-10).
7. The sandbox tests (Q4.10) pick the candidate. If it passes, the best one goes to human review.

### Q4.10 A patch has been generated, but its correctness is unknown. How should the platform test it?
The pass/fail decision is deterministic (test tools). The model only writes the reproduction test and explains the results. Everything runs in a **fresh sandbox** (R-3), from different angles:
1. **Reproduce first:** the reproduction test fails on the old code. If it doesn't fail, the diagnosis is doubtful.
2. **Solves the problem:** the reproduction test passes, the incident's failing requests now succeed when replayed, and the error stops.
3. **Doesn't break anything:** all existing tests pass.
4. **Dependencies:** the things that depend on it, and the things it calls, still work (contract tests).
5. **Quality and security:** lint, type checks, security scan, no new vulnerabilities, and no secrets in the change.
6. **Performance:** latency and resource use stay within the normal range.
7. **Config check:** config values are valid (for example, the URL has `https://`).
8. **Can be undone:** applying and then rolling back the change leaves the service healthy.
9. **Future problems:** code design issues, a future bottleneck, or how hard it will be to change later. Written up as a review note for the human, since tools can't fully judge it.

Any failure goes back to the diagnosis with the failure context (R-4).

### Q4.11 A patch passes automated tests but could affect production. How should a human review and authorize it?
The human sees everything the AI did. With experience, they can spot a wrong step, or something that will cause problems later.
- **Review package:**
  - the diagnosis with evidence
  - the exact change (diff)
  - all test results
  - risk and blast radius
  - what will happen in production
  - rollback plan
  - every step and its reasoning, with the 5 W's and 1 H
- **Approver:** the service owner, or on-call acting for them (R-2). Never the system itself.
- **Choices:** approve / reject with reason / ask for changes, in the CLI (D-8).
- The approval is **tied to the exact version** of the change. If anything changes after that, the approval is void.
- It's recorded: who, when and what was approved.
- A rejection goes back with its reason (R-4).
- Whether high-risk changes need two approvers is still open (D-24).

### Q4.12 A patch has been approved. How should the platform execute the authorized operation?
1. **Check before running:** it's the exact approved version, the approval is still valid (Q4.32), and production hasn't changed since testing.
2. Apply the change through the **organisation's normal deployment pipeline**, never by direct access.
3. Roll out **gradually** where possible (a few copies first), checking health at each step.
4. The **rollback is ready** before starting (R-6).
5. **Monitor for a period** for new problems or the alert not being fixed, because the sandbox and production differ (Q4.13). The sandbox is designed to be as close to production as possible.
6. **If health checks fail:** stop the rollout and ask for rollback approval at once (R-9).
7. Record every step.

### Q4.13 A repair has been applied, but the service may still be unhealthy. How should the platform verify recovery?
- Checked **independently** on the live service. The AI saying "fixed" counts for nothing (R-5).
- **Same signals as the alert:** error rate on the affected endpoint back within its normal range, latency normal, traffic normal.
- **Synthetic requests** on the affected path (for example a test checkout) succeed.
- **From different angles:** is it causing a different problem, and are new alerts on this or related services linked to the change?
- Held for a **verification window** (provisional: 15 minutes, longer for low-traffic services).
- **Result:**
  - recovered → Resolved
  - not recovered → human (R-9)
  - can't tell (monitoring missing) → human
- Monitoring continues for a period before **Closed**.

### Q4.14 An engineer wants to stop an ongoing investigation. How should cancellation work?
Reasons to stop: the human already found what was wrong and can fix it faster, or the AI is doing something wrong.
- **Who:** an engineer on the incident (owner, on-call). A reason is required.
- **At once:** no new steps start. Running read-only steps are stopped, which is safe since they change nothing.
- **Pending approvals become void.** Sandboxes are deleted.
- **If a production change is mid-way:** it's never silently left half-done. Ask the human: finish, or roll back.
- **Saved:** everything is already saved side by side. On cancel, it also saves where it stopped, the current ranking, the context and why it was cancelled.
- The incident moves to **Handed off**. The human gets everything they ask for and explicitly accepts it (R-21).
- **Resume:** the context is fed back so it can continue from the point where it stopped.

### Q4.15 An engineer needs to understand every action taken during an incident. How should the platform expose its timeline?
- Every major or minor decision and every step is saved to the timeline as it happens.
- Built from the **incident record** (R-11, D-29). It's never edited, only added to.
- In **time order**, each entry has the 5 W's and 1 H, links to evidence, stage changes, model calls, approvals, and who or what acted.
- Exposed through the **CLI and API** (D-8) as a readable report: short summary first, then the full list.
- Can be filtered (by stage, by source) and exported.

## B. Non-Functional Requirements

### Q4.16 The incident intake service becomes unavailable occasionally. What reliability target should it meet?
- **Target:** 99.9% availability per month (about 43 minutes down), provisional.
- **No accepted alert is ever lost.** Monitoring tools retry delivery, so if it's down for only a couple of seconds, the platform simply waits.
- **No single intake service:** two copies run behind a load balancer, so one is always a backup. Health checks catch the down one. This stays a simple deployment (D-9).
- If intake is down, a **separate health check notifies the human** (the platform owner).
- **Measured** as the share of minutes the intake health check passes, plus the alert-loss count, which must be 0.

### Q4.17 A worker crashes halfway through an investigation. How should the system recover without losing progress?
- At every step, the step, the decision and its 5 W's and 1 H are **saved continuously** to the database as a checkpoint. A **context file** grows alongside it as new information arrives. It's the summary the next worker's model reads.
- **Heartbeat:** a worker reports "alive" regularly. If it goes quiet (provisional: 60 s), the investigation goes back to the queue.
- A **new worker picks it up** from the last checkpoint with all the context, and re-runs only the step that was in progress. No progress is lost.
- **Read-only steps** are safe to repeat. A **production action** is never repeated blindly: check its actual state first (R-10).
- **Validated** with a deliberate crash test that loses no saved steps.

### Q4.18 PostgreSQL becomes unavailable while several incidents are active. What should happen to the ongoing investigations?
- PostgreSQL stays the **single source of truth**.
- **Steps that don't need PostgreSQL**, and don't depend on steps that need it, **continue**.
- New steps and results are saved to a **local append-only buffer file** in the meantime.
- **When PostgreSQL is back,** a checking step copies everything from the buffer that's missing in PostgreSQL, in order.
- **No stage change, no approval and no production action** while it's down, because every one of these must be recorded first (R-11).
- **Humans are notified** through the message channel, which doesn't need the database.
- **Waiting:**
  - If it's short, wait (provisional: 2 minutes for P0, 5 minutes otherwise, within the time limit).
  - If it's longer, and the platform reaches the point where it's only waiting, **hand off** everything to the human, with the evidence from the buffer, since a human catching up will be faster (same as R-22).

### Q4.19 Monitoring detects an incident, but the platform takes several minutes to acknowledge it. How should acknowledgement latency be measured and bounded?
- **Measured** from the time monitoring detects the incident to the time the platform acknowledges it (recorded with an ID). It's split into two numbers, from timestamps on every incident:
  - alert fired → alert received (the monitoring tool's delay)
  - alert received → acknowledged (the platform's delay, which is the bound)
- **Bound:**
  - received → acknowledged: p95 ≤ 5 s
  - hard maximum: 60 s
  - initial message to the engineer: ≤ 60 s (R-7)

  All provisional.
- **Watchdog:** if any alert isn't acknowledged within 60 s, the human (the platform owner) is called out. On-call still gets the page directly from monitoring.
- **Validated by fault injection:** deliberately cause the things that can normally happen without human intervention and raise latency (a slow database, a worker crash, a burst of alerts). Measure the worst case and set the bound with some margin.

### Q4.20 An investigation continues consuming resources indefinitely. What maximum execution duration should be enforced?
- **Limit = one-third of the organisation's average human investigation time, per incident class** (R-14).
- **Until the averages are measured:** a provisional hard limit of 30 minutes for P0/P1 and 60 minutes for P2.
- Also a **limit per step** (no single step over 10 minutes, provisional), so one stuck step can't use the whole time.
- **When it's hit:** stop and hand off with all the evidence (R-14).

### Q4.21 An incident triggers hundreds of model calls and unexpectedly increases the cloud bill. What expenditure limits should be enforced?
- **Classify the incidents,** with a maximum per class: bigger incidents get bigger limits, smaller incidents get limited ones. The class starts as priority (R-15).
- **Three limits per incident:** model calls, tokens (Q4.33) and money.
- **Provisional starting caps:** P0 200 calls, P1 100, P2 50. Generous on purpose.
- **Set by experiment:** find the maximum and minimum of every case from data, then set the hard limits to the measured worst case plus a margin.
- **Overall daily and monthly budget,** with warnings at 50% and 80% (R-16).
- **Checked before every call,** not after.
- **At a cap:** stop, hand off with the evidence, and ask to extend in the same message (R-16).

### Q4.22 Several incidents arrive simultaneously. How should the system manage concurrent investigations?
- **Group first:** alerts that share a cause become one investigation (D-14).
- There's a **fixed number** of investigations that can run in parallel (Q4.34). It's set by the provider's rate limits, the budget and the number of workers.
- **Beyond that,** incidents wait in a **queue ranked by priority**, and nothing is dropped:
  - high-priority ones go first; within the same priority, oldest first
  - **waiting time raises priority** slowly, so P2s aren't stuck forever
- **One slot is kept free for P0.**
- **Pausing:** if a P0 comes and no slot is free, it can **temporarily pause a running P2** at its checkpoint and start working on the P0. When the P0 is finished, the P2 continues from where it stopped.
- **Queued incidents still get the initial message** within 60 s (R-7), including that they're queued and their position.

### Q4.23 Application logs contain customer information and credentials. How should the platform protect sensitive information?
- A **separate deterministic layer**, not the agent, makes a copy of the logs and removes everything sensitive **before** anything reaches the investigation, the model provider or the incident record. The agent only sees the safe copy.
- **Detects:**
  - emails and phone numbers
  - card numbers
  - passwords, tokens, API keys, connection strings
  - customer IDs
- **Consistent placeholders:** the same value always gets the same placeholder, so evidence can still be matched ("customer_17 failed 5 times").
- **Credentials** are never shown, sent or stored.
- **Fail closed:** if masking fails, the data is blocked, never passed through.
- **Originals stay in the company's systems,** so the platform does no deletion. Sensitive-by-nature sources need approval (R-17). Copies follow retention (D-17).
- **Tested** with planted fake secrets: 0 may get through.

### Q4.24 The database is corrupted and the team needs to restore operations. What recovery guarantees should be established?
Classify the data and guarantee the most important first.
- **Most important** (the steps and reasoning in the incident records, and approvals):
  - at most **5 minutes of data lost**, using continuous backup
  - **restored within 1 hour**

  Both provisional.
- **Less important:** evidence copies can be **re-fetched** from their sources. Settings are kept in the code repository.
- **Backups:** a daily full backup plus a continuous change log, stored separately from the database.
- **Restore is tested regularly** (provisional: monthly). An untested backup isn't a guarantee.
- **After restoring,** in-progress investigations resume from their last checkpoint or are handed off.

### Q4.25 A complete platform failure occurs. How long can the organization tolerate the platform remaining unavailable?
It depends on the time: festivals for an e-commerce platform, and the busy hours of each day. In those times it must be back very quickly.
- **Hard rule:** the platform is **never the only path** for alerts. Monitoring keeps paging on-call directly (D-4), so a platform failure never hides an incident. The platform works with humans, not instead of them (R-18), so if it's down, engineers handle incidents the old way.
- **Restore within 4 hours normally, 1 hour during peak periods** (festivals, sales, busy hours of the day). Provisional.
- Before known peak periods, extra checks and no platform changes, so it doesn't fail at those times.

### Q4.26 Engineers cannot determine why investigations are slow. Which performance measurements should the platform expose?
1. **The method:**
   - In testing and experiments, measure many incidents and calculate p50 and p95 for each step and each incident class. These become the band lines:
     - **early:** well under p50
     - **ideal:** around p50 up to p95
     - **late:** above p95
   - Every live incident's step times are labelled early, ideal or late against these bands.
   - p50 and p95 are recalculated regularly on live data. If they keep growing, or many steps land in "late", the AI SRE has become slower and needs maintenance.
2. **Where it applies:** this one method covers the complete end-to-end journey of an incident, from the alert arriving to the incident being closed, and every timed part inside it.
3. **Two extra points:**
   - Time waiting for humans is kept separate, so human delay isn't blamed on the platform.
   - Counts (model calls, tokens, errors, retries) use a normal range from testing, and anything above it is flagged.

### Q4.27 An external dependency becomes degraded but is not completely unavailable. How should the platform respond?
- It doesn't try once and report a failure; it retries.
- **Each component has its own timeout and retry limit**, based on its nature, not one for everything.
- **Retries wait longer each time,** so the platform doesn't make a struggling system worse.
- **Breaker:** after repeated failures, stop calling it for a short time, then try again.
- **Use the backup where one exists** (the model provider, D-13).
- **Otherwise continue** with the other sources at lower confidence, marking that source's evidence partial or missing (like R-22).
- **Record** how many tries it took. **Notify the human** when it slows or blocks the investigation ("I fetched it, but I had to try this many times").
- Retries count against the time limit.

## C. Quantifying Requirements (all values provisional)

### Q4.28 An engineer submits an incident and expects an immediate response. What should the API intake p95 latency target be?
- **Intake p95 ≤ 500 ms,** provisional.
- **Rationale:** intake does no investigation, only a validation, one database write and one queue message, then returns the incident ID. A slow accept would make monitoring tools time out and resend, which means more duplicates.
- **The direction** (the first possible causes from the current evidence) comes in the **initial message**, within 60 s (R-7). That can be tightened later if measurements allow.

### Q4.29 The incident is accepted, but its processing event takes too long to become available to workers. What should the event publication p95 target be?
- **p95 ≤ 1 s** from "incident accepted" to "event available to workers," provisional, and ideally milliseconds.
- **Rationale:** a queue normally does this in milliseconds, so 1 s leaves room and is far inside the 60 s initial-message budget. It's tested in different conditions.
- **Saving the incident and publishing its event happen together,** so an accepted incident can never be missing its event.
- **Waiting in the queue because workers are full is measured separately** (Q4.22, Q4.26).

### Q4.30 A model provider occasionally takes several minutes to return a response. What maximum model-call duration should be allowed?
Model calls are classified, since different steps have different calls, big and small. Each class gets its own maximum:
- **Small calls** (classification, summaries, formatting): **30 s.**
- **Large reasoning calls** (ranking causes, diagnosis, writing the patch): **120 s.**
- **On timeout:** retry once, then **switch to the backup provider** (D-13). Each try counts as an attempt (Q4.31).
- **Rationale:** these keep any one call well inside the investigation's time limit. They're provisional and get replaced, after testing, by the measured p99 per class plus a margin.

### Q4.31 A model returns malformed output several times for the same incident. How many model attempts should the platform permit?
- **3 attempts per step,** provisional. Each attempt is different and uses the context of the earlier ones:
  1. The normal call.
  2. A retry with a different prompt, with the exact error fed back ("your output failed because the field X is missing").
  3. The **backup provider**.
- **"Malformed"** means the output fails a deterministic structure check for the output expected from that input.
- **After 3:** stop. The step fails and the incident is handed off with the evidence. Malformed output is **never acted on**.
- **Rationale:** most format slips are fixed on the second try when the error is fed back. A third failure means the problem is the input or the model, and more tries only spend money.
- Every attempt counts against the budget.

### Q4.32 An approval request remains unanswered for several days. How long should an approval remain valid?
It depends on severity. If a very severe incident gets no reply within minutes, it's escalated to a higher level. A less severe one can wait hours, up to a day, so the cost doesn't grow.

| Priority | Remind | Escalate | Request expires |
|---|---|---|---|
| P0 | 5 min | 10 min | 1 hour |
| P1 | 15 min | 30 min | 4 hours |
| P2 | 2 hours | 4 hours | 24 hours |

- **Once given,** an approval must be used within **30 minutes**, provisional.
- An approval becomes void **immediately** if the change, or production, changes after approval (a new deployment, for example).
- **Expired** → the evidence is checked again and approval is requested again.
- **Rationale:** an approval is given on a picture of the system, and the picture goes stale.
- The fast rollback approval in Q4.1 escalates after 5 minutes.

### Q4.33 An investigation generates excessive input and output tokens. How should cumulative token limits be established?
- **Per step:** an input and output token limit by type and investigation stage, since each stage does different things.
- **Per incident (cumulative):** the sum, capped by priority. Provisional: **P0 1,000,000, P1 500,000, P2 250,000 tokens.**
- **Set from data:** the maximum is the measured worst case per stage, extended a bit. It replaces the starting values.
- **Checked before each call** using an estimate, with warnings at 50% and 80% (R-16). At the limit, hand off.
- **Fewer tokens:** send masked, trimmed evidence (relevant log lines, not whole logs), and summarise earlier steps.

### Q4.34 The system receives more incidents than its workers can handle. What maximum concurrent investigation count should be enforced?
- **10 at once,** provisional.
- **Rationale:** it depends on how big the organisation is and how high its peaks are. v1 serves one small organisation (D-1, A-9), and grouping makes most bursts one investigation (A-10). 10 parallel investigations at the Q4.21 caps stay inside typical provider rate limits and the budget.
- **Replaced by** the measured peak of simultaneous incidents plus a margin (D-14).
- **Beyond 10:** a priority queue with P0 pausing P2, and nothing is dropped (Q4.22).
