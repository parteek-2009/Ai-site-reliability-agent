# Layer 4 — AI Answers (review, challenges and recommendations)

Reviewer: Claude (Anthropic).
Input: my original answers (`02_Original_Answers.md`), Artifacts 1–3 and `Decision_Log.md` (R-1 to R-23, D-1 to D-34, A-1 to A-20).

For each question there is a review of the original answer, then a recommended answer.

This is the AI's first review, **before** my feedback. The agreed version is in `04_Final_Answers.md`.

**Points flagged in the review:**
- **Q4.4** was not answered in the transcript (it goes from 4.3 to 4.5). The recommended answer uses the "information gain per cost" idea from Q4.1.
- **Q4.20:** the original says the **minimum** human time divided by 2. R-14 already says **one-third of the average**. Dividing by 0.8 would make the limit longer than the human time.
- **Q4.21:** "run without limits first" conflicts with R-15/R-16, the hard caps.
- **Q4.22, Q4.34:** capacity was set by GPUs, but D-12 says no own GPUs. The real limits are the provider's rate limits, the budget and the workers.
- **Q4.28:** 5–10 s is the time to give a direction, which belongs to the initial message (R-7, 30–60 s). Intake itself should take well under a second.
- **Q4.18:** two live databases add sync and conflict problems. A local buffer file does the same job more simply.
- **Incident classification** comes up in 4.20, 4.21, 4.26, 4.30, 4.31 and 4.33. Recommendation: start with priority (P0/P1/P2) as the class, since R-15 already caps cost by priority. Add incident types later, once data shows they behave differently.

---

## A. Functional Requirements

### Q4.1 Sequence after an engineer submits an incident
**Review:** The flow is right, and "restore first" matches R-20. Three corrections:
- A close deployment is a hint, not proof (R-19). "Check the rollback" has to mean a sandbox rollback test, or a rollback proposed for approval. A production rollback needs a human (R-2).
- Bayes is a good fit as a way of reasoning, not exact maths. History gives the starting odds, and each piece of evidence moves them. The model's numbers are estimates.
- The intake steps (validate, ID, duplicate check, record, notify) are missing.

**Recommended:**
1. Accept: validate the required fields, give it an ID, save it in the incident record and return at once.
2. Duplicate check: attach it if it matches an active incident.
3. Set the priority (P0/P1/P2) by impact (D-27).
4. Notify the owner and on-call (R-13), and send the initial message within 30–60 s (R-7).
5. Snapshot the quick evidence: alert, recent deployments and config changes, recent logs and metrics.
6. Fast path: if it's high priority and a deployment is close, test the rollback in the sandbox. If that removes the error, propose the rollback for approval right away (R-20), then continue the investigation for the real fix.
7. Investigate: list the possible causes from history, plus an "unknown/new cause". Collect evidence one piece at a time by information gain per cost, and re-rank after each piece (Bayes).
8. Diagnose: a cause crosses the threshold and its link holds (R-19). If none does, escalate (R-23).
9. Propose the fix and test it in the sandbox (R-3). If it fails, go back with the failure context (R-4).
10. Human approval → execute → verify recovery → resolve → close. Every step is recorded with the 5 W's and 1 H.

### Q4.2 The same alert sent many times
**Review:** Correct. It needs an exact matching rule.

**Recommended:**
- Every alert gets a fingerprint: service, alert name, environment, endpoint/error type.
- If the fingerprint matches an active incident within a time window (provisional: 30 minutes), attach the alert to it instead of starting a new investigation, and count the attached alerts.
- Alerts that are different but share a likely cause are linked as related (D-14). The human can merge or split them.
- The exact same alert ID delivered twice is ignored.
- A matching alert after the incident is resolved opens a new incident linked to the old one.

### Q4.3 Mandatory information
**Review:** The alert and message are right. Logs and history aren't input: the platform fetches them itself once it knows the application. The mandatory fields are the ones that identify the application.

**Recommended:**
- **Mandatory:**
  - affected application or service
  - environment
  - what's wrong
  - when it started
  - source
- **Optional:** severity hint, links, suspected change.
- If the application can't be identified, don't guess (R-8): mark it "needs information", ask for exactly what's missing, and start no investigation until it's given.
- The application name is checked against the list of known services and owners (A-2).

### Q4.4 Collecting evidence from several external systems
**Review:** Not answered. The Q4.1 answer had the idea of collecting evidence one by one, cheapest and most uncertainty-reducing first.

**Recommended:**
- Every system is reached through its read-only connector (D-30).
- **Round 1, the snapshot:** quick, cheap sources are fetched in parallel, limited to the incident's service and time window.
- **Later rounds:** the next evidence is picked by information gain per cost.
- Every source has its own timeout and retry limit. A failed source is marked missing and confidence drops.
- Every result is saved with its source, a link and the time it was fetched (R-12). It's masked first.
- Collection stops at the threshold, or when the time or budget limit is hit.

### Q4.5 Representing three possible causes
**Review:** Correct. "37%" looks more exact than it is.

**Recommended:**
- Each hypothesis has:
  - an ID and short statement
  - a probability estimate (rounded, labelled an estimate) and its rank
  - supporting and contradicting evidence with links
  - evidence still to check
  - how it would be confirmed
  - a status: open / leading / confirmed / ruled out
- There's always an "unknown/new cause" entry.
- Ruled-out causes stay in the record, with the reason.

### Q4.6 Generating the diagnosis
**Review:** Correct, and a strong method. Add what the diagnosis must contain and when it counts as done.

**Recommended:**
1. Starting odds from history (A-19), plus "unknown/new cause".
2. An evidence loop by information gain per cost, updating the odds.
3. The model reasons only from collected evidence. Every claim is linked (R-12).
4. Threshold (provisional) plus the link holding (R-19).
5. Output:
   - the cause
   - confidence
   - supporting and contradicting evidence
   - how it was confirmed
   - the other causes and why they lost
6. Otherwise it's inconclusive.

### Q4.7 Two hypotheses with conflicting evidence
**Review:** Correct. Weighing the evidence and the tie rule are missing.

**Recommended:**
- **Weigh, don't count:** direct evidence beats indirect evidence. A trusted source beats a doubtful one.
- **Check whether one explains the other** (the Layer 3 database errors caused by the config change).
- **Find the deciding test**, picked by information gain per cost. A sandbox test is the strongest.
- Both stay in the record.
- **Still tied** → escalate (R-23). No change is proposed.

### Q4.8 Inconclusive diagnosis
**Review:** Correct. Add an explicit status and what would decide the case.

**Recommended:**
- Status Inconclusive → Escalated / Handed off, with no change proposed (R-8).
- Why it stopped (which R-23 condition).
- The remaining causes, ranked.
- The missing evidence, and exactly what would decide the case.
- Every step, source, time and cost.
- Summary first. Explicit acceptance (R-21).

### Q4.9 Diagnosis → proposed patch
**Review:** Correct. Add restore first, keep the change small, and include a test that reproduces the error.

**Recommended:**
1. Restore first (R-20).
2. Use history.
3. Write a reproduction test.
4. Generate up to 2–3 candidates, each the smallest change, within the budget.
5. Each candidate is a branch or pull request with the diagnosis link, explanation, risk and rollback plan.
6. Never edit tests (R-10).
7. The sandbox tests pick the candidate. The best one goes to human review.

### Q4.10 Testing a patch
**Review:** Correct. The pass/fail decision is deterministic (test tools); the model writes the reproduction test and explains the results. More angles are added.

**Recommended:** in a fresh sandbox (R-3):
1. reproduce first
2. fixes the problem
3. existing tests pass
4. dependencies (contract tests)
5. lint, types, security scan, no secrets
6. performance
7. config check
8. can be undone
9. future design risk as a note for the human

Any failure goes back with context (R-4).

### Q4.11 Human review and authorization
**Review:** Correct. Add what the package contains, who approves, and what an approval is tied to.

**Recommended:**
- **Review package:**
  - diagnosis and evidence
  - diff
  - test results
  - risk and blast radius
  - production effect
  - rollback plan
  - every step
- **Approver:** owner or on-call (R-2).
- **Choices:** approve / reject / ask for changes, in the CLI (D-8).
- The approval is tied to the exact version, and it's recorded.
- A rejection goes back (R-4).
- Two approvers is still open (D-24).

### Q4.12 Executing the approved change
**Review:** Correct. Add the checks before running and how it runs.

**Recommended:**
- Check it's the approved version and still valid.
- Deploy through the organisation's pipeline.
- Roll out gradually.
- The rollback is ready (R-6).
- If health checks fail, stop and ask for rollback approval (R-9).
- Record everything.
- Keeping the sandbox close to production is a requirement on the sandbox.

### Q4.13 Verifying recovery
**Review:** Correct. Add what "healthy" means, for how long, and the results.

**Recommended:**
- Checked independently (R-5) on the same signals as the alert.
- Synthetic requests.
- New alerts checked for a link to the change.
- Verification window: 15 minutes, provisional.
- Result: recovered / not recovered / can't tell.
- Watching continues before Closed.

### Q4.14 Cancelling an investigation
**Review:** Correct. Add who can cancel, what happens to running steps, and production actions.

**Recommended:**
- **Who:** an engineer on the incident, with a reason.
- **At once:** no new steps start, read-only calls are abandoned, approvals become void, sandboxes are deleted.
- **If a production change is mid-way:** ask the human whether to finish or roll back.
- **Saved:** where it stopped and why.
- **Handed off** with explicit acceptance (R-21).
- **Resume** later if wanted.

### Q4.15 Showing the timeline
**Review:** Correct. Add the source and how it's shown.

**Recommended:**
- Built from the incident record (R-11, D-29), in time order.
- Each entry has the 5 W's and 1 H, links, stage changes, model calls, approvals, and who acted.
- Shown through the CLI and API as a readable report.
- Can be filtered and exported.

---

## B. Non-Functional Requirements

### Q4.16 Intake reliability target
**Review:** Correct. The question asks for a target number.

**Recommended:**
- 99.9% per month, provisional.
- No accepted alert is lost (monitoring retries).
- Two copies behind a load balancer (D-9 still holds).
- A separate health check alerts the platform owner.
- Measured by health check minutes and an alert-loss count of 0.

### Q4.17 A worker crashes halfway through
**Review:** Correct. Add how the crash is noticed and the rule for repeating steps.

**Recommended:**
- A checkpoint after every step. The context file is the summary for the next worker.
- Heartbeat (60 s, provisional).
- Resume from the last checkpoint.
- Read-only steps can repeat. A production action is never repeated blindly (R-10).
- A crash test loses nothing.

### Q4.18 PostgreSQL becomes unavailable
**Review:** The step rule and the wait/hand-off rule are right. Two live databases bring sync and conflict problems that v1 doesn't need; a local buffer file is simpler.

**Recommended:**
- PostgreSQL stays the single source of truth.
- Read-only steps that don't need it continue.
- Results go to a local append-only buffer and are copied back in order.
- No stage change, approval or production action while it's down (R-11).
- Humans are told through the message channel.
- Wait 2 minutes (P0) or 5 minutes, then hand off (R-22).

### Q4.19 Acknowledgement latency
**Review:** The measurement is correct, and fault injection is a good way to validate it. Split the monitoring tool's delay from the platform's.

**Recommended:**
- Two numbers (fired → received, received → acknowledged).
- Received → acknowledged p95 ≤ 5 s, hard maximum 60 s, initial message ≤ 60 s. All provisional.
- A watchdog alerts the platform owner.
- Validated with fault injection.

### Q4.20 Maximum execution duration
**Review:** Classification is a good extension. Two problems:
- R-14 already says one-third of the **average**. The minimum is one fastest case, an outlier.
- Dividing by 0.8 gives 1.25×.

**Recommended:**
- One-third of the average human time per incident class (R-14).
- Provisional 30 minutes for P0/P1, 60 minutes for P2.
- A per-step limit of 10 minutes.
- Hand off when it's hit.

### Q4.21 Expenditure limits
**Review:** Per-class limits found by experiment are correct. "No limits first" conflicts with R-15/R-16.

**Recommended:**
- Caps by priority on calls, tokens and money.
- Provisional: P0 200 calls, P1 100, P2 50, then tightened from data.
- Daily and monthly budget with 50%/80% warnings.
- Checked before every call.
- At a cap, hand off and ask to extend.

### Q4.22 Several incidents at once
**Review:** The fixed number and priority queue are right (D-14). The limit isn't GPUs (D-12).

**Recommended:**
- Group first.
- A fixed maximum, with a priority queue and nothing dropped.
- P0 first, oldest first within a priority.
- Aging, so P2s aren't stuck forever.
- One slot kept for P0.
- Queued incidents still get the initial message.

### Q4.23 Protecting sensitive information
**Review:** Correct, and matches R-17. Add what's detected, consistent placeholders and failing closed.

**Recommended:**
- Deterministic masking before the model provider and the record.
- A list of what's detected.
- Consistent placeholders.
- Credentials are never shown.
- Fail closed.
- Originals stay in the source systems.
- Tested with planted fake secrets.

### Q4.24 Database corrupted
**Review:** Correct; classification is the right idea. Name the two guarantees.

**Recommended:**
- Most important data: ≤ 5 minutes lost, restored within 1 hour (provisional).
- Evidence can be re-fetched.
- Daily backup plus a continuous change log, stored separately.
- Restore tested monthly.
- Resume or hand off afterwards.

### Q4.25 How long a platform failure can be tolerated
**Review:** The timing point is right. The platform helps humans (R-18), so tolerance is higher than for the shop. A number is still needed.

**Recommended:**
- The platform is never the only path for alerts (D-4).
- Restore within 4 hours normally, 1 hour at peak (provisional).
- No platform changes before peaks.

### Q4.26 Performance measurements
**Review:** A good idea. Add the underlying measurements and keep human waiting separate.

**Recommended:**
- Time per lifecycle stage per class against the early/ideal/late bands.
- Queue wait.
- Model calls.
- Each connector.
- Sandbox time.
- Human waiting kept separate.
- End-to-end times.
- Frequently late steps are flagged.

### Q4.27 A degraded dependency
**Review:** Correct. Add backing off, a breaker and continuing without it.

**Recommended:**
- Per-dependency timeout and retry limit, with retries waiting longer each time.
- A breaker.
- Use the backup (D-13).
- Otherwise continue at lower confidence (R-22).
- Record every attempt, and notify when it slows or blocks the investigation.

---

## C. Quantifying Requirements

### Q4.28 API intake p95 latency
**Review:** The direction belongs to the initial message (R-7). Intake only accepts.

**Recommended:**
- p95 ≤ 500 ms, provisional.
- The direction comes in the initial message within 60 s.

### Q4.29 Event publication p95
**Review:** Correct.

**Recommended:**
- p95 ≤ 1 s, provisional.
- Saving and publishing happen together.
- Queue waiting is measured separately.

### Q4.30 Maximum model-call duration
**Review:** Classifying the calls is a good idea. Provisional values are given.

**Recommended:**
- Small calls 30 s, large calls 120 s.
- Retry once, then the backup provider.

### Q4.31 Model attempts
**Review:** 3 is sound.

**Recommended:**
- Attempt 1: the normal call. Attempt 2: the error fed back. Attempt 3: the backup provider.
- Then hand off. Malformed output is never acted on.

### Q4.32 How long an approval stays valid
**Review:** The severity escalation is correct. There are two clocks: waiting for an approval, and the validity of a given approval.

**Recommended:**
- P0: remind 5 min, escalate 10 min, expires 1 h.
- P1: 15 min, 30 min, 4 h.
- P2: 2 h, 4 h, 24 h.
- A given approval must be used within 30 minutes, and is void if anything changes.

### Q4.33 Cumulative token limits
**Review:** Correct. Add the cumulative total and starting values.

**Recommended:**
- Per-step limits by stage.
- Per incident: P0 1,000,000, P1 500,000, P2 250,000 tokens.
- Checked before each call, with 50%/80% warnings.
- Trimmed evidence.
- Worst case plus a margin replaces the starting values.

### Q4.34 Maximum concurrent investigations
**Review:** "It depends on peaks and size" is right. 50 came from GPUs (D-12).

**Recommended:**
- 10, provisional (D-1, A-9, A-10).
- Replaced by the peak plus a margin (D-14).
- Beyond that, a priority queue.
