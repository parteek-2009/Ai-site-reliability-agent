# Layer 8 — AI Answers (review, challenges and recommendations)

Reviewer: Claude (Anthropic).
Input: my original answers (`02_Original_Answers.md`), Artifacts 1–7 and `Decision_Log.md` (R-1 to R-71, D-1 to D-80, A-1 to A-37).

For each question there is a review of the original answer, then a recommended answer.

This is the AI's first review, **before** my feedback. The agreed version is in `04_Final_Answers.md`.

**Points flagged in the review:**
- **Q8.9:** question misread: it asks for rules on the workflow code (it must be deterministic), not how a worker finds its progress.
- **Q8.26:** question misread: "first time" means it has just arrived; the initial state is Detected. Escalating every new type conflicts with R-28 and R-30.
- **Q8.21:** "approvals should not expire" conflicts with D-48 and R-33: an approval is given on a picture of the system that goes stale.
- **Q8.28:** a patch with a failing test going to review narrows R-31; a new decision is needed (required versus advisory tests).
- **Q8.32:** retrying a production operation after a crash conflicts with R-50 and R-38 (never repeated blindly).
- **Q8.33:** the dispatcher can't know, because it's the part that timed out; ask the external system.
- **Q8.36:** "stays in Investigating" conflicts with R-36 and D-73: cancel ends Handed off.
- **Q8.41:** wrong name: this is at-most-once.
- **Q8.46:** stopping collection conflicts with R-39: read-only collection continues into the local buffer.
- **Q8.2, Q8.8, Q8.15, Q8.19, Q8.20, Q8.43:** partial; filled in.
- **Q8.44:** keep the first idea; the second (components check each other) is fragile.
- **Q8.13, Q8.14, Q8.42, Q8.45:** filled in by the AI (not answered).

---

## A. Workflow Fundamentals

### Q8.1 Representing and coordinating the order
**Review:** Correct.

**Recommended:** the Temporal workflow is the representation: a written definition of the steps, the sequential and parallel parts, and the conditions for edge-case branches. The state diagram is its visual. The sequence number on each event (R-68) records the order the steps actually ran in.

### Q8.2 A function that continues independently of its process
**Review:** partial: parallel versus sequential steps, not surviving the process.

**Recommended:** progress lives outside the process. Each step's result is saved before the next step starts, so any other process can continue from there. The function becomes a series of saved steps, not one run held in memory.

### Q8.3 One HTTP request
**Review:** Correct, and a strong answer.

**Recommended:** add: HTTP requests time out in seconds while investigations take minutes (R-55); a client disconnect or an API restart loses the work; retrying the request starts the whole investigation again.

### Q8.4 Local variables after a crash
**Review:** Correct; matches R-38.

**Recommended:** same.

### Q8.5 What must survive a restart
**Review:** correct; make it specific.

**Recommended:** the incident and its current stage, all records and events, Temporal's workflow history (finished steps, timers, approvals being waited for), outbox rows, budget reservations and the context file. Nothing important may live only in memory.

### Q8.6 Execution guarantees
**Review:** correct; the summary is the context file (R-38).

**Recommended:** durable (each result saved before the next step), resumable (rebuilt from saved history), retried (per step policy), safe to repeat (idempotency keys, R-50). The summary is for the model's reasoning; Temporal rebuilds the workflow's progress.

### Q8.7 Preserving execution history
**Review:** Correct.

**Recommended:** same (R-37, D-77), built from the platform's own events, never from Temporal's history (R-69).

### Q8.8 Rebuilding progress
**Review:** partial: replay is missing.

**Recommended:** two things are rebuilt. Workflow progress, by **replay**: Temporal runs the workflow code again from the start; for each step already finished it hands back the saved result instead of running it; at the first step without a saved result it continues for real. The model's context, by the summary (context file).

### Q8.9 Restrictions on workflow code
**Review:** question misread.

**Recommended:** workflow code must be **deterministic**: on the same history it does exactly the same thing. No direct clock, no random values or new IDs (from Temporal or an activity), no network, database, model or file calls (activities do those), no threads or unordered things. Changes need versioning (Q8.23). The incident-ID check stays as the workflow's first step that checks the record exists (R-66).

### Q8.10 Separating responsibilities
**Review:** correct; split by role too.

**Recommended:** the workflow only coordinates (order, waiting, decisions); activities do all the outside work (databases, model calls, connectors, the executor), each with its own timeout and retry policy, where the backups live.

### Q8.11 A model call succeeded, then a crash
**Review:** Correct.

**Recommended:** a model call only reads, so repeating it is safe; it costs money, so it goes through a budget reservation (R-62) and the lost attempt is recorded as unknown. Results are saved before the step is marked complete. A production action is never repeated blindly.

## B. Temporal

### Q8.12 Replacing threads and flags
**Review:** Correct (D-61).

**Recommended:** same.

### Q8.13 Preserving progress across restarts
**Review:** not answered again.

**Recommended:** Temporal saves every finished step in its history (in PostgreSQL for now, D-61), with the platform's own records beside it; after a restart workers replay each workflow and continue.

### Q8.14 Who runs pending work
**Review:** not answered.

**Recommended:** a **worker**: a process that keeps asking Temporal for work (polling) and runs the next workflow or activity step. With no worker, the work waits safely in Temporal. A missing worker shows on `/readyz` and the metrics.

### Q8.15 Routing work to workers
**Review:** partial: the incident ID identifies the work but doesn't route it.

**Recommended:** **task queues**: named lines workers listen on. An investigation queue on the worker, an executor queue only on the executor (R-56), a sandbox queue only where the sandbox runs. The workflow ID `incident-<id>` identifies the work.

### Q8.16 Who calls an external API or database
**Review:** correct.

**Recommended:** that component is a Temporal **activity**; the workflow never makes the call itself.

### Q8.17 Retrying a provider that's down
**Review:** Correct (D-47, D-13, D-62).

**Recommended:** same, with growing waits (R-42); the retry lives only in the activity's retry policy.

### Q8.18 Time limits
**Review:** correct; the per-call limit is per model-call class.

**Recommended:** 30 s small / 120 s large per call (D-46); the incident-type limit is the investigation's overall budget (R-44). Each activity has a limit per attempt, a limit across all attempts and a heartbeat limit for long steps (60 s, D-49).

### Q8.19 Resuming on a human decision
**Review:** partial: describes what happens after approval.

**Recommended:** the workflow waits; the approve or reject API call (D-72) checks the login and role, saves the approval row and sends a **signal** to the waiting workflow, which wakes and continues.

### Q8.20 Waiting 24 hours without a process
**Review:** partial: values given, mechanism missing.

**Recommended:** a **durable timer**: the workflow asks to be woken at a time or when a signal comes, then stops running. No Python process is held; Temporal wakes it, even after restarts. Values in D-48.

### Q8.21 Approval expires
**Review:** conflicts with D-48 and R-33.

**Recommended:** keep the expiry. Keep "nothing deleted" and "escalate higher": an expired approval row is added (R-63), the evidence and production are re-checked, and approval is asked again one level higher.

### Q8.22 Cancellation while running
**Review:** Correct (R-36, D-73).

**Recommended:** the cancel request reaches the workflow, which runs its clean-up (void approvals, delete sandboxes, save everything) and ends Handed off.

### Q8.23 New workflow code
**Review:** Correct.

**Recommended:** worker versioning or version markers in the code; a replay test of the new code against saved old histories before each deploy.

### Q8.24 Temporal history versus the timeline
**Review:** Correct (R-69).

**Recommended:** same.

## C. State Machine Design

### Q8.25 States
**Review:** agreed for the incident (high level only); the action needs its own states.

**Recommended:** the incident's states are the 11 stages plus Escalated / Handed off (D-28). The action: proposed → testing → passed / failed → awaiting approval → approved / rejected / expired → executing → done / execution failed / unknown.

### Q8.26 Initial state
**Review:** question misread; conflicts with R-28 and R-30.

**Recommended:** **Detected**. A new incident type is still investigated with the "unknown / new cause" option; it escalates only if the diagnosis is inconclusive.

### Q8.27 Investigating to diagnosed
**Review:** correct; add the other conditions.

**Recommended:** crosses the threshold, its link holds (R-28), the diagnosis reviewer passed (R-58), saved, version check succeeds (R-64).

### Q8.28 Testing to review
**Review:** narrows R-31; a new decision is needed.

**Recommended:** required tests (reproduction, fixes the problem, existing tests, security, can be undone, config check) block review on any failure; advisory tests (quality, performance) may fail only with a clear warning and the reason no alternative exists.

### Q8.29 Awaiting approval to applying
**Review:** correct; add the approval checks.

**Recommended:** plus the fingerprint matches (R-48), within 30 minutes (D-48), production unchanged (R-34), an idempotency key (R-50), only the executor runs it (R-52).

### Q8.30 Rejected
**Review:** correct, with one guard.

**Recommended:** the action becomes **rejected** (reason required); the workflow goes back to Fix testing or Investigating depending on the reason. Checking the reason can only add evidence to the next proposal; it never overrides the rejection.

### Q8.31 Unanswered past expiry
**Review:** ties to Q8.21.

**Recommended:** the action becomes **expired**; the incident stays in Awaiting approval while it's re-checked and asked again one level higher; Escalated / Handed off only if that also gets no answer.

### Q8.32 A crash during a production operation
**Review:** conflicts with R-50 and R-38.

**Recommended:** never retry blindly. The attempt stays executing with no finish time; the new worker marks it **unknown** and reconciles before anything else.

### Q8.33 The dispatcher timed out
**Review:** asking the dispatcher won't work.

**Recommended:** ask the external system (the pipeline) by idempotency key or pipeline run ID. The attempt and the action are **unknown**. Testing becomes part of reconciliation.

### Q8.34 Reconciliation
**Review:** correct.

**Recommended:** a reconciliation activity with fixed rules: ask the pipeline about the key or run ID, read the deployed version, check the target, decide done / not done / still unknown. If still unknown, nothing is repeated and the human is asked (R-50).

### Q8.35 Applied, verification still fails
**Review:** correct.

**Recommended:** verification says not recovered; a rollback approval is requested (R-34); back to Investigating with the failed fix as evidence; an unrelated new error becomes a new linked incident (R-25).

### Q8.36 Cancel before any external change
**Review:** conflicts with R-36 and D-73.

**Recommended:** from any stage before Mitigating, cancel goes to Handed off; everything kept; it can resume.

### Q8.37 Cancel after a production write started
**Review:** correct; the human chooses (R-36).

**Recommended:** the write is recorded as it happened and never shown as reversed; a rollback is a new action with its own approval.

### Q8.38 Incompatible transitions
**Review:** Correct.

**Recommended:** a table of allowed moves; only the workflow changes the stage; the version check makes a second writer fail and re-read (R-64).

### Q8.39 Canonical business state
**Review:** correct.

**Recommended:** the `incidents` table in the platform's PostgreSQL; Temporal, logs and the SSE stream are copies or internal.

## D. Distributed Systems Failures

### Q8.40 More than once
**Review:** Correct.

**Recommended:** at-least-once; duplicates stopped by idempotency keys.

### Q8.41 Discarded if unsure
**Review:** wrong name.

**Recommended:** **at-most-once**: never twice, but maybe never.

### Q8.42 Why exactly-once is hard
**Review:** not answered.

**Recommended:** a timeout doesn't say whether the write happened; the platform can't wrap the external system in its own transaction; many systems don't accept an idempotency key. So exactly-once is approximated: at-least-once plus idempotency keys plus reconciliation.

### Q8.43 Retries multiplying
**Review:** partial.

**Recommended:** they multiply: 3 × 3 × 3 = 27 calls on a struggling provider, a **retry storm**.

### Q8.44 One retry owner
**Review:** keep the first idea; drop the second (fragile).

**Recommended:** the Temporal activity's retry policy is the only owner; SDK retries switched off; the API never retries for it.

### Q8.45 Timed out but maybe still running
**Review:** not answered.

**Recommended:** don't start a second one; mark it unknown; check its state by ID or key (long steps heartbeat); cancel it if possible; reconcile before deciding.

### Q8.46 PostgreSQL down while collecting evidence
**Review:** conflicts with R-39.

**Recommended:** collection continues (read-only) into the local append-only buffer, copied back later; stage changes, approvals and production actions stop; after 2 minutes (P0) or 5 minutes (D-49), hand off.

### Q8.47 Temporal down while incidents arrive
**Review:** Correct.

**Recommended:** the queue is the outbox (R-66); the dispatcher starts them in priority order when Temporal is back (R-43).

### Q8.48 An unknown production write
**Review:** correct.

**Recommended:** as Q8.34: ask the pipeline about the key, check the deployed version and target, then decide; if still unknown, nothing new runs and the human decides (R-50).
