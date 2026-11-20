# Layer 8 — Final Answers (agreed after review)

These are the agreed answers after I reviewed the AI's recommendations (`03_AI_Answers.md`) against my originals (`02_Original_Answers.md`). They are the input for **Artifact 8 — Workflow Specification**.

No owner names are recorded.

### Review decisions
| Q | Decision |
|---|---|
| 8.1 | My answer and the AI's merged |
| 8.2 | My correct points and the AI's merged; progress lives outside the process |
| 8.3 | My answer kept, the AI's points added |
| 8.4, 8.7, 8.12, 8.17, 8.23, 8.24 | My answer and the AI's merged |
| 8.5, 8.6 | My answer and the AI's merged; my summary kept as the context file |
| 8.8 | My correct points and the AI's merged; replay added beside my summary |
| 8.9 | AI answer approved (I misread the question); my incident-ID check kept as the workflow's first step |
| 8.10 | My answer and the AI's merged; split by role as well |
| 8.11 | My answer and the AI's merged |
| 8.13 | AI answer approved (already answered in earlier questions) |
| 8.14 | AI answer approved (not answered) |
| 8.15 | My correct points and the AI's merged; task queues route, the incident ID identifies |
| 8.16 | My answer and the AI's merged; the separate component is an activity |
| 8.18 | My answer and the AI's merged; the per-call limit is per model-call class |
| 8.19, 8.20 | My correct points and the AI's merged; signal and durable timer added |
| 8.21 | My correct points and the AI's merged; the expiry stays (D-48), my "never delete" and "escalate higher" kept |
| 8.22 | My answer and the AI's merged; matches R-36 |
| 8.25 | My later answer (high level only) and the AI's merged; the action gets its own states |
| 8.26 | AI answer approved (I misread the question) |
| 8.27, 8.29 | My answer and the AI's merged |
| 8.28 | My answer and the AI's merged; the AI's required / advisory split is the general rule, my case is the exception |
| 8.30 | My answer and the AI's merged; checking the reason never overrides the rejection |
| 8.31 | My answer and the AI's merged; ties to 8.21 |
| 8.32 | My correct points and the AI's merged; no blind retry (R-50) |
| 8.33 | My correct points and the AI's merged; the external system is asked, not the dispatcher |
| 8.34, 8.48 | My answer and the AI's merged; my deterministic checker is the reconciliation activity |
| 8.35 | My answer and the AI's merged |
| 8.36 | AI answer approved; cancel ends Handed off (R-36) |
| 8.37 | My answer and the AI's merged; the human chooses |
| 8.38 | My answer and the AI's merged; my state checker kept |
| 8.39 | My answer and the AI's merged |
| 8.40 | My answer and the AI's merged |
| 8.41 | AI answer approved (wrong name) |
| 8.42, 8.45 | AI answer approved (not known) |
| 8.43 | My correct points and the AI's merged; the retries multiply |
| 8.44 | My first idea and the AI's merged; my second idea dropped |
| 8.46 | My correct points and the AI's merged; collection continues into the local buffer (R-39) |
| 8.47 | My answer and the AI's merged; my queue is the outbox |

---

## A. Workflow Fundamentals

### Q8.1 An incident investigation requires several operations that must happen in a particular order. How would you represent and coordinate this sequence?
- Some steps are deterministic: their sequence is already decided. Others only come up in an edge case, or don't need a particular sequence.
- It's represented as the **Temporal workflow**: a written definition of which steps run in sequence, which run in parallel, and the conditions for the edge-case branches. Temporal runs it and coordinates it.
- The state machine diagram (Artifact 8, 8.3) is its visual.
- Every step that happens is recorded with a **sequence number** (R-68), so the order in which steps actually ran is always known.

### Q8.2 A normal Python function executes from beginning to end inside a process. How would its behavior need to change to support operations that continue independently of that process?
- **Progress lives outside the process.** The work is split into steps, and each step's result is saved before the next step starts. Any other process can then continue from the last saved step.
- The function stops being one run held in memory and becomes a series of saved steps.
- Pre-decide which steps depend on another step's output:
  - the ones not dependent run in parallel
  - the dependent ones wait, in sequence
- If a step crashes, it's retried from the saved point, not from the start.

### Q8.3 Incident investigations can take several minutes or hours. What problems arise when the entire investigation is tied to one HTTP request?
- If anything goes wrong with that one request, the entire investigation stops.
- One request means **only one timeout, and it's very big**, because it covers the whole investigation. If one component gets stuck or fails and gives no output, there's no notification. The platform waits until the big timeout is hit, and only then find out it was stuck on the first one.
- If every component has its own call with its own, much lower timeout, the platform knows **exactly at that time** which component failed, and a lot of time is saved.
- Also:
  - HTTP requests time out in seconds; investigations take minutes or hours (R-55).
  - If the caller disconnects, or a deploy restarts the API, the work is lost.
  - Retrying the request starts the whole investigation again.
- So the API only accepts the incident and returns its ID; the work runs in the workflow.

### Q8.4 A worker crashes halfway through an investigation. What happens to its local variables and in-memory execution state?
- The local variables and in-memory state are **lost**, including the model's current context.
- The things saved side by side are not affected: every finished step, its result and the context file.
- Another worker continues from that point; the context is fed into it (R-38).

### Q8.5 The platform restarts after a deployment, but several investigations are still active. Which information must survive the restart?
- Every information must survive, and it does, because everything is saved side by side:
  - the incident and its current stage
  - all records and events
  - Temporal's workflow history: which steps finished, timers in progress, approvals being waited for
  - outbox rows and budget reservations
  - the context file (the summary)
- Nothing important may live only in memory. From the point where it left, each investigation continues.

### Q8.6 An investigation needs to continue from its last completed step after a crash. Which execution guarantees would make this possible?
- **Durable:** every completed step's result is saved in detail, side by side, before the next step starts.
- **Resumable:** the workflow is rebuilt from that saved history (Q8.8).
- **Retried:** a failed step is retried by its own policy.
- **Safe to repeat:** every external action has an idempotency key (R-50).
- **A compact, very valuable summary** (the context file, R-38), built so that a worker reading it continues with the same behaviour and the same policies. The summary is for the model's reasoning; Temporal rebuilds where the workflow is.

### Q8.7 Engineers need to understand which operations were completed before a worker crashed. How should execution history be preserved?
- Every step is saved side by side as an event, in the format already decided: the 5 W's and 1 H and every decision it made (R-37).
- Engineers can see which steps finished, at the level of detail they want (summary or full, D-77).
- It's built from the platform's own events, never from Temporal's history (R-69).

### Q8.8 A workflow restarts after a failure and must reconstruct its previous progress. How could historical execution records be used to reproduce that progress?
Two things are rebuilt:
- **Where the workflow is, by replay:**
  1. Temporal runs the workflow code again from the start.
  2. For every step that already finished, it hands back the saved result instead of running the step again.
  3. At the first step with no saved result, the workflow continues for real.
- **What the model knows, by the summary:**
  - A new worker comes in place of the crashed one, but it has to know the previous things.
  - A summary is made from what was saved, in a way that the model continues from that point without any problem.
  - The summary is built to give exactly the information that's needed after the crash.

### Q8.9 The workflow engine re-executes workflow code to reconstruct state. Which restrictions must be imposed on workflow code to ensure repeatable behavior?
- Because of replay, workflow code must do **exactly the same thing every time it runs on the same history** (deterministic).
- So workflow code must not:
  - read the clock directly (it uses Temporal's time)
  - make random values or new IDs (it gets them from Temporal or from an activity)
  - call the network, a database, a model or files (activities do that)
  - use threads, or depend on anything unordered
- Changing the workflow code needs versioning (Q8.23).
- The workflow's **first step checks the incident ID**: is there a record and saved progress for it? If yes, it continues from there; if the incident is fresh, it starts from scratch (R-66).

### Q8.10 Workflow code needs to coordinate operations, while external operations need to communicate with databases and model providers. How should these responsibilities be separated?
- **Workflow code is the platform's own.** It's written for the platform, so its behaviour, reliability and design are decided here. If something fails there, it's the platform's responsibility. It **only coordinates**: the order, the waiting and the decisions.
- **External things**: the platform doesn't have access to their code, only to what they produce. They're called only by **activities**: databases, model providers, connectors, the executor.
- Each activity has its own timeout and retry policy. Because the platform doesn't control external systems, the **backups** are decided there: the backup provider, the breaker, continuing at lower confidence (R-42).

### Q8.11 An external model call succeeds, but the workflow process crashes before recording the result. How should the external operation be retried and reconciled?
- If the result isn't recorded, it's done again, because the result is needed.
- Everything put into the model was saved, so it's **retried with that same context**, to get a similar result.
- A model call only reads, so repeating it is safe. It costs money, so:
  - the retry goes through a new budget reservation (R-62)
  - the lost attempt is recorded as an unknown model attempt
- Results are saved **before** the step is marked complete.
- A production action is different: it's never repeated blindly (Q8.48).

## B. Temporal

### Q8.12 The engineering team currently manages long-running tasks using background threads and custom database flags. These tasks frequently lose progress after crashes. Which durable execution system could replace this approach?
- **Temporal** (D-61). If something crashes, it starts from that particular point, so the platform always knows where it is.
- Besides Temporal, the platform's own records save every output side by side, used for the next step if needed.

### Q8.13 Several investigations need to survive worker restarts and resume from their previous state. How should the platform preserve workflow progress?
- Temporal saves every finished step in its workflow history, kept in PostgreSQL for now (D-61), with the platform's own records beside it.
- After a restart, workers replay each workflow (Q8.8) and continue from where it was.

### Q8.14 A workflow exists in the system, but no process is available to execute its next operation. Which component should poll for and execute pending work?
- A **worker**: a process the platform runs that keeps asking Temporal for work (polling) and runs the next workflow or activity step.
- If no worker is running, the work waits safely in Temporal until one starts.
- A missing worker shows on `/readyz` and in the metrics.

### Q8.15 Multiple workflows need to be distributed across different worker processes. How should work be routed to the appropriate workers?
- Every piece of information is connected to the incident ID, and the workflow ID is `incident-<id>`, so the work is always identified.
- The routing is done by **task queues**: named lines that workers listen on.
  - investigation queue: on the worker process
  - executor queue: only on the executor process (R-56)
  - sandbox queue: only where the sandbox runs
- So production work can only ever reach the executor.

### Q8.16 A workflow needs to call an external API or database. Which execution unit should perform this operation?
- A **separate component**, a Temporal **activity**, calls it and receives the output. In diagrams it's drawn in a different shape to show it's external.
- What matters is the information received from it, so it's saved side by side.
- The workflow never makes the call itself (Q8.9).

### Q8.17 A model provider becomes unavailable temporarily. How should the platform retry a failed external operation?
- As already decided: **three attempts** (D-47): normal; the error fed back with a different prompt; the backup provider (D-13, D-62).
- Growing waits between tries (R-42).
- The retry lives only in the activity's retry policy (Q8.44).

### Q8.18 A model request takes too long and blocks workflow progress. Which time limits should be enforced around external operations?
- **Per call:** the worst case extended a bit: small calls 30 s, large calls 120 s (D-46).
- **Per type of incident:** the investigation's overall time budget (R-44).
- Around each activity:
  - a limit per attempt
  - a limit across all attempts
  - a **heartbeat** limit for long steps (60 s, D-49), so a stuck step is noticed early
- If it crosses its limit, retry: first, second, third, then the backup.

### Q8.19 An investigation needs to pause until an engineer approves a patch. How can an external human decision resume the suspended workflow?
1. Once everything is tested from all angles, the workflow waits for the human.
2. The engineer approves or rejects through the API (D-72), which checks the login and the role (R-48) and saves the approval row.
3. The API sends a **signal**: a message delivered to that waiting workflow.
4. The workflow wakes and continues: the fix goes into a new version, through CI/CD testing into deployment (R-34).

### Q8.20 An approval request remains unanswered for 24 hours. How could the workflow wait without occupying a Python process?
- With a **durable timer**: the workflow says "wake me at this time, or when a signal comes", then stops running.
- No Python process is held. Temporal remembers the timer and wakes the workflow, even after restarts.
- The timer values per priority were already decided (D-48): P2 reminds at 2 h, escalates to the higher level at 4 h, expires at 24 h.

### Q8.21 An approval expires while the workflow is waiting. What should happen to the workflow?
- The expiry stays, because an approval is given on a picture of the system, and that picture goes stale (D-48, R-33).
- An expiry **never deletes anything**: an expired approval row is added (R-63).
- The platform won't tolerate nobody answering:
  1. The evidence and production are checked again.
  2. Approval is asked again, **escalated to the higher level** and to more people.
  3. If that level doesn't answer either, escalate again; when nobody is left, it's Handed off (R-21).
- Escalation already starts before expiry (D-48).

### Q8.22 An engineer requests cancellation while the workflow is running. How should the workflow respond?
- Nothing is deleted (R-36, D-73). It depends on which process it is in:
  - **Investigation** (read-only and collecting): stop at that point, or complete to the nearest checkpoint and then stop. No new steps.
  - **Writing a production change:** undoing it right then would be very bad, so it's handled as in Q8.37, in a safe way, so there's no business impact.
- The workflow runs its clean-up: approvals voided, sandboxes deleted, everything saved. It ends Handed off and can resume.
- Pause is different: it stops at the next checkpoint and continues on resume (D-73).

### Q8.23 A new version of the workflow code is deployed while existing investigations are still running. How should the system preserve compatibility with their previous execution histories?
- Anything already running continues in the old way, with the old code. Investigations that start after the update use the new code.
- This is done by:
  - **worker versioning:** old workers keep running until their workflows finish
  - or **version markers** in the code, so old histories take the old path
- Before a deploy, a **replay test** runs the new code against saved old histories.

### Q8.24 Temporal stores detailed internal execution history, while the product needs an auditable business timeline. How should these two representations remain separate?
- Temporal's history is different from the platform's own history, and they stay separate (R-69):
  - **The platform's:** its own tables (`events` and the records), never edited, hash-chained (R-53). The timeline is built only from it.
  - **Temporal's:** internal, used only for replay. It's full of retries, changes with versions and can hold sensitive inputs.

## C. State Machine Design

### Q8.25 An incident can be received, investigated, diagnosed, repaired and resolved. Which states should the incident be allowed to occupy?
- The states stay at the **high level only**. Practically, the engineer just needs to know whether it is investigating or doing something else; more would be over-engineering.
- **Incident states:** the 11 stages (D-28) plus Escalated and Handed off:

  Detected → Triaged → Notified → Investigating → Diagnosed → Fix testing → Awaiting approval → Mitigating → Verifying → Resolved → Closed
- **Action states:** each proposed action has its own small set of states, because approvals and production writes happen per action:

  proposed → testing → passed / failed → awaiting approval → approved / rejected / expired → executing → done / execution failed / unknown

### Q8.26 An incident arrives for the first time and has not yet been investigated. Which initial state should represent this condition?
- **Detected.**
- An incident type with no history is still investigated, with the "unknown / new cause" option (R-28). It escalates only if the diagnosis is inconclusive (R-30).

### Q8.27 An investigation has collected evidence, but no root cause has been validated. What conditions should be satisfied before moving it from investigating to diagnosed?
- The cause **crosses the threshold**, and its link holds (R-28).
- **Everything that exists is saved**: evidence, hypotheses and the diagnosis record.
- The diagnosis reviewer passed (R-58).
- The version check succeeds (R-64).

### Q8.28 A generated patch passes some tests but fails others. Under which conditions should it be allowed to move from testing to review?
- It must **fix the actual error** and must **not cause other problems or errors**.
- **General rule:**
  - Required tests: reproduction, fixes the problem, existing tests, security, can be undone, config check. Any failure blocks review.
  - Advisory tests: quality, performance. A failure may go to review only with a clear warning.
- **The exceptional case:** if a test can't be passed by this change in any possible way, no matter what changes are made, and there is no alternative, the patch can still go from testing to review. The human is told clearly:
  - which test failed
  - why it can't pass
  - that there was no alternative, and why the change is needed
- The exception never covers a failure that means the fix doesn't work or causes other problems: reproduction, fixes the problem, security.

### Q8.29 An action is awaiting human authorization. Which conditions must be satisfied before it can transition into applying?
- Everything is saved, and the tests passed (or the exceptional case in Q8.28 was accepted).
- It got the human authorization, and the human **has the authority**: the owner or on-call at that moment, logged in with a second factor (R-48). If the decision isn't saved, it's retried; it never counts until saved.
- The fingerprint still matches the exact patch, version and target (R-48).
- It's within 30 minutes of approval (D-48), and production is unchanged since the review (R-34).
- An idempotency key exists (R-50), and only the executor runs it (R-52).

### Q8.30 An approver rejects a proposed action. Which state should the action enter, and what should happen to the workflow?
- The action becomes **rejected**; the reason is required.
- The workflow depends on the reason:
  - Something in the patch can create problems in production: back to Fix testing to write the patch again.
  - The diagnosis is wrong: back to Investigating to re-diagnose.
- Before that, it investigates whether the reason is even true, because humans can make mistakes too. That check can only add evidence to the next proposal; it **never overrides** the rejection. A new version needs a new approval.
- If the change is the best possible and fails one or two tests (not the must ones) with no alternative, it goes to the human again under Q8.28's exceptional case, saying so clearly.

### Q8.31 An approval request remains unanswered beyond its expiry time. How should the action and incident state change?
- The action becomes **expired**.
- The incident stays in Awaiting approval while it's checked again and asked again, escalated to the higher level (Q8.21).
- The incident becomes **Escalated** / Handed off only if that also gets no answer.

### Q8.32 An application crashes while a production operation is being executed. How should the platform represent the incomplete execution?
- The execution attempt stays **executing** with no finish time, and the reason is recorded: the application crashed.
- It's **never retried blindly** (R-50, R-38). The new worker marks the attempt **unknown** and reconciles first (Q8.34).
- Then:
  - If it finished: continue from that point.
  - If it never started: retry with the same idempotency key.
  - If it's still unknown: ask the human whether to continue.

### Q8.33 The dispatcher times out, but the external system may already have applied the change. How should this uncertain outcome be represented?
- The attempt and the action are marked **unknown**.
- The dispatcher can't know, because it's the part that timed out. The **external system** is asked instead: the pipeline, by the idempotency key or the pipeline run ID.
- Testing is used too, as part of reconciliation (Q8.34). Time isn't wasted: the quickest reliable check runs first, decided by experiment.

### Q8.34 The platform cannot determine whether an external operation succeeded. Which reconciliation process should establish the actual state?
- A **deterministic checker**, the reconciliation activity, with fixed rules. Everything depends on the output in the end.
  1. Ask the pipeline about the idempotency key or run ID.
  2. Read the deployed version.
  3. Check the target (health, config).
  4. Decide: done, not done, or still unknown.
- If it's still unknown, nothing is repeated and the human is asked (R-50).

### Q8.35 A repair is successfully applied, but independent verification detects continuing failures. How should the incident transition?
- Verification says **not recovered** (R-5). A rollback approval is requested (R-34).
- **The same error** as the incident's: the fix didn't fix that cause. Back to Investigating in the same incident, with the failed fix as evidence.
- **A different error, related to the change:** also back to Investigating, with that information.
- **An unrelated new error:** a new incident, linked to this one (R-25).

### Q8.36 An engineer cancels an investigation before any external changes have occurred. Which state transitions should be permitted?
- From any stage before Mitigating, cancel goes to **Handed off** (R-36, D-73).
- Everything is kept, and it can resume from where it stopped.

### Q8.37 An engineer requests cancellation after a production write has started. How should the system handle cancellation without pretending that the external operation has been reversed?
- First find the **nearest safest checkpoint**:
  - If it's safe to stop there, stop.
  - If not, and going back is safe, go back.
  - If going forward and then going back is safe, do that.
- The human makes that choice (R-36).
- The write is recorded exactly as it happened and is **never shown as reversed**. A rollback is a **new** action with its own approval.

### Q8.38 Two workers attempt to transition an incident into incompatible states. How should invalid transitions be prevented?
- A **state checker**: a very simple deterministic layer of if/else rules with the names of the supported states and the table of allowed moves (Artifact 8, 8.4).
- Only the workflow changes the stage (R-64).
- The version check: if two writers try, the second fails.
- An invalid move is rejected first. Then the checker reads where the incident actually is and decides again.

### Q8.39 Several systems maintain information about incident progress. Which system should own the canonical business state?
- A trusted place that stays private: the **`incidents` table in the platform's PostgreSQL**.
- Temporal, the logs and the SSE stream are copies or internal views.

## D. Distributed Systems Failures

### Q8.40 A workflow retries an operation after a worker crash, and the operation may be delivered more than once. What delivery guarantee does this represent?
- **At-least-once.**
- The duplicates are stopped by what's already designed: idempotency keys (R-50, R-67) and consumers skipping event IDs they've seen (R-68).

### Q8.41 An application discards an operation if it cannot confirm delivery, even if that means the operation may never execute. What delivery guarantee does this represent?
- **At-most-once**: it never happens twice, but it may never happen at all.

### Q8.42 An external API may successfully execute a write even when the caller receives a timeout. Why is guaranteeing exactly-once execution of arbitrary external side effects difficult?
- A timeout doesn't say whether the write happened.
- The platform can't wrap the external system in its own transaction.
- Many external systems don't accept an idempotency key.
- So exactly-once is approximated: at-least-once delivery, plus idempotency keys, plus reconciliation.

### Q8.43 An incident triggers an API retry, a workflow retry and an SDK retry simultaneously. How could these independent retries multiply the number of requests?
- Each layer retries every request the layer above sends, so they **multiply**: 3 × 3 × 3 = **27 calls** for one failing request.
- On a provider that's already struggling, this is a **retry storm**.

### Q8.44 Three components independently retry the same failing model request. How should retry ownership be centralized?
- **No component does the retry itself.** One separate part checks whether the model request is failing and does the retry.
- That part is the Temporal activity's retry policy, the only owner:
  - SDK retries are switched off
  - the API never retries for it

### Q8.45 A remote operation times out, but the external process may still be running. How should the system handle the uncertain execution?
1. Don't start a second one. Mark it **unknown**.
2. Check its state by its ID or key. Long steps send heartbeats.
3. Cancel it if possible.
4. Reconcile before deciding (Q8.48).

### Q8.46 PostgreSQL becomes unavailable while a workflow is collecting evidence. Which operations can safely continue, and which must stop?
- **Continues:** the collection itself, because it's read-only. Results go into the local append-only buffer and are copied back when PostgreSQL returns (R-39). Small parallel steps that don't need the database also continue.
- **Stops:** whatever needs the saved evidence to update the probabilities and move forward. Stage changes, approvals and production actions stop.
- After 2 minutes (P0) or 5 minutes (D-49), it's handed off.

### Q8.47 Temporal becomes unavailable while the API is receiving new incidents. How should the platform preserve incoming work?
- Assuming it's temporary: everything received is saved, given its incident ID and put in a **queue**.
- The queue is the **outbox** table: the incident and its outbox row are saved in one transaction (R-66).
- When Temporal is available again, the dispatcher catches up from the queue, ranked by importance, so P0 goes first (R-43).

### Q8.48 A production write has an unknown outcome after a timeout. How should the platform establish the external state before deciding whether another operation is safe?
- Check whether the outcome is **complete and safe**, using deterministic external checkers (Q8.34):
  1. Ask the pipeline about the idempotency key.
  2. Check the deployed version and the target.
  3. Only then decide.
- If it's still unknown, nothing new runs and the human decides (R-50).
