# Artifact 8 — Workflow Specification

### AI Site Reliability Agent · Layer 8 — Distributed Workflows and State Machines

> **How does long-running work survive failure?**

| | |
|---|---|
| **Built from** | Artifact 6 — System Architecture Document (`Artifacts/Artifact_06_System_Architecture_Document.md`), Artifact 7 — Data and Interface Specification (`Artifacts/Artifact_07_Data_and_Interface_Specification.md`) |
| **Source answers** | `Question_Answer_Workflow/Layer_08/04_Final_Answers.md` |
| **Conversation log** | `Question_Answer_Workflow/Layer_08/05_Conversation_Log.md` |
| **Author** | Prateek |
| **Agent used** | Claude only (from my past experience, Claude has been better in a lot of things) |

An investigation takes minutes or hours, and a worker can crash, a deploy can restart everything, and an external system can time out halfway through a change. So the investigation isn't one function held in memory. It's a **Temporal workflow**: a series of steps whose results are saved side by side, so any worker can continue from the last saved step.

Every state the incident and each action can be in is named, and every move between them has a **guard**: a condition checked by deterministic code before the move happens. When the platform can't tell whether an external change happened, it **never repeats it blindly**: it asks the external system first.

---

## 8.1 Temporal workflow definition

**Answers:** Q8.1, Q8.2, Q8.3, Q8.10, Q8.12, Q8.16, Q8.24, Q8.39

### Why ordinary application code isn't enough

| Ordinary code | What goes wrong | The workflow's answer |
|---|---|---|
| The whole investigation inside one HTTP request | One very big timeout: a stuck component isn't noticed until it runs out. HTTP times out in seconds; a disconnect or an API restart loses the work; a retry starts everything again (R-55). | The API only accepts the incident and returns its ID. Each component is its own step with its own, much smaller timeout, so a failure is known at once. |
| One Python function from start to end | Its local variables and in-memory state die with the process. | Progress lives outside the process: each step's result is saved before the next step starts. |
| Background threads and custom database flags | Progress is lost after crashes; retries and timers are written by hand. | **Temporal** (D-61) saves every finished step, retries, timers and waits for humans. |

### The workflow

| | |
|---|---|
| **Name** | Incident workflow, one per incident |
| **Workflow ID** | `incident-<incident ID>`; Temporal refuses a second one with the same ID (R-66) |
| **Started by** | The outbox dispatcher, never the API directly (R-66) |
| **Input** | Only the incident ID; everything else is read from PostgreSQL by activities |
| **Task queue** | `investigation` (8.2) |
| **Owns** | The order of the steps, the waits and the decisions; it is the **only** writer of the incident's stage (R-64) |
| **Never does** | Call a database, a model, a connector or production itself; those are activities (8.2) |

**Who owns what:**
- **The canonical business state is the `incidents` table in the platform's PostgreSQL.** The workflow changes it only through an activity, with the version check (R-64).
- **Temporal's history** is internal and used only for replay. The public timeline is built only from the platform's own `events` (R-69).
- Logs and the SSE stream are copies.

### The steps, in order

Some steps are fixed and run in an order decided in advance. Others run only in an edge case, or run in parallel because they don't depend on each other's output.

| # | Stage (D-28) | What the workflow does | Activities (8.2) | Runs |
|---|---|---|---|---|
| 1 | Detected | Checks the incident record exists, otherwise stops (R-66); checks the mandatory fields (R-26) | `check_incident` | Sequence |
| 2 | Triaged | Classifies severity and service; groups by shared cause (R-43) | `triage` | Sequence |
| 3 | Notified | Sends the initial message to the owner or on-call; waits for a slot if all 10 are busy (R-43) | `notify` | Sequence |
| 4 | Investigating | Takes the parallel snapshot, then one source at a time by information gain per cost (R-27); ranks hypotheses; repeats until a diagnosis or a stopping condition | `collect_evidence` (parallel for the snapshot), `rank_hypotheses`, `write_context_file` | Parallel, then a loop |
| 5 | Diagnosed | Has the diagnosis reviewed before any fix is written (R-58) | `review_diagnosis` | Sequence |
| 6 | Fix testing | Proposes ranked actions; writes 2–3 patch candidates; tests each in the sandbox (R-31, R-32) | `propose_actions`, `write_patch`, `run_sandbox_tests` | Candidates in parallel |
| 7 | Awaiting approval | Builds the review package; waits on a signal and a durable timer (8.6) | `build_review_package`, `notify` | Wait |
| 8 | Mitigating | Checks the approval conditions and runs the action through the executor (R-34, R-52) | `execute_action`, `reconcile_action` | Sequence |
| 9 | Verifying | Watches the live service over the 15-minute window (D-49) | `verify_recovery` | Sequence |
| 10 | Resolved | Records the result; links any new alert (R-25) | `record_result` | Sequence |
| 11 | Closed | Saves the final report and timeline | `write_report` | Sequence |

Every stage change, step and decision is also an event with a sequence number (R-68), so the order the steps actually ran in is always known. Escalated and Handed off can be reached from several stages (8.4).

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TD
    D["① Dispatcher starts<br/>incident-ID"]:::step --> C["Check the record exists<br/>and the mandatory fields"]:::check
    C --> T["Triage and notify"]:::agent
    T --> S["Evidence snapshot<br/>sources in parallel"]:::agent
    S --> L["Next source by<br/>information gain per cost"]:::agent
    L --> H["Rank hypotheses"]:::agent
    H -->|"below the threshold"| L
    H -->|"crosses the threshold"| R["Diagnosis reviewer"]:::check
    R --> P["Patch candidates<br/>tested in the sandbox"]:::agent
    P --> W["② Wait for approval<br/>signal or timer"]:::human
    W --> E["③ Executor runs the action"]:::agent
    E --> V["Verify for 15 minutes"]:::check
    V -->|"recovered"| OK["Resolved, then Closed"]:::good
    V -->|"not recovered"| L

    classDef step  fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good  fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

---

## 8.2 Activity inventory

**Answers:** Q8.10, Q8.11, Q8.14, Q8.15, Q8.16

The workflow only coordinates. Every operation that talks to something outside it, whether a database, a model provider, a connector or production, is an **activity**. External systems are things the platform doesn't control; it only sees what they produce, so each activity has its own timeout, retry policy and backup.

### Workers and task queues

A **worker** is a process the platform runs that keeps asking Temporal for work (polling) on its task queues and runs the next step. If no worker is running, the work waits safely in Temporal; a missing worker shows on `/readyz` and in the metrics.

| Task queue | Listened to by | What runs there |
|---|---|---|
| `investigation` | Worker process | The incident workflow and every read-only activity |
| `sandbox` | Only where the sandbox runs | `run_sandbox_tests` |
| `executor` | Only the executor process (R-56) | `execute_action`, `reconcile_action` |

So production work can only ever reach the executor. The incident ID identifies the work; the task queue routes it.

### Activities

| Activity | What it does | Queue | Reads or writes | Safe to repeat? |
|---|---|---|---|---|
| `check_incident` | Reads the incident; checks it exists and has the mandatory fields | investigation | Reads PostgreSQL | Yes |
| `record_state` | Changes the stage or current step with the version check, writes the event | investigation | Writes PostgreSQL | Yes, by event ID and version |
| `triage` | Severity, service, grouping (small model) | investigation | Model call | Yes, costs money |
| `notify` | Sends a message to the owner, on-call or a higher level | investigation | Notification channel | Yes, by message key |
| `collect_evidence` | Runs one read-only connector query; masks and saves the result (R-27, R-40) | investigation | Reads the source, writes evidence | Yes, evidence counted once by hash (R-50) |
| `rank_hypotheses` | Ranks causes with probabilities (large model) | investigation | Model call | Yes, costs money |
| `write_context_file` | Saves the compact summary for the next worker and the human (R-38) | investigation | Writes PostgreSQL and the artifact store | Yes |
| `review_diagnosis` | Checks claims cite real evidence and the probabilities follow the rules (R-58) | investigation | Model call and code checks | Yes |
| `propose_actions` | Ranked actions with risk (large model) | investigation | Model call | Yes |
| `write_patch` | Writes a patch candidate as a branch (R-31) | investigation | Model call, repository branch | Yes, by branch name |
| `run_sandbox_tests` | Runs the tests in the isolated sandbox (R-32, R-54) | sandbox | Sandbox only | Yes, sandbox is thrown away |
| `build_review_package` | Diff, test results, risk, fingerprint (R-33, R-48) | investigation | Reads records | Yes |
| `reserve_budget`, `settle_budget` | Reserves before a model call, settles after (R-62) | investigation | Writes PostgreSQL | Yes, by reservation ID |
| `execute_action` | Checks approval, fingerprint and unchanged production, then runs it through the pipeline (R-34, R-52) | executor | **Writes production** | **Never blindly** (8.9) |
| `reconcile_action` | Asks the external system what actually happened (8.9) | executor | Reads the pipeline and target | Yes |
| `verify_recovery` | Alert signals and synthetic requests over the window (R-35) | investigation | Reads monitoring | Yes |
| `record_result`, `write_report` | Saves the result, report and timeline | investigation | Writes PostgreSQL and the artifact store | Yes |

**A model call that succeeded before a crash** (Q8.11): the result was lost, so the call is made again with the same saved context, to get a similar result. It's safe to repeat because it only reads. It goes through a new budget reservation, and the lost attempt is recorded as an unknown model attempt. Results are always saved **before** the step is marked complete.

---

## 8.3 State machine diagram

**Answers:** Q8.25, Q8.26, Q8.36

The states stay **high level only**: the engineer needs to know whether it's investigating or doing something else, and more would be over-engineering. The details of each step are in the timeline, not in the state.

### The incident

The incident's states are the 11 stages plus Escalated and Handed off (D-28). It starts at **Detected**, even when its type has never been seen before: a new type is still investigated with the "unknown / new cause" option (R-28).

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TD
    N(["Alert accepted"]):::step --> DET["Detected"]:::step
    DET --> TRI["Triaged"]:::agent
    TRI --> NOT["Notified"]:::agent
    NOT --> INV["Investigating"]:::agent
    INV -->|"threshold, link holds,<br/>reviewer passed"| DIA["Diagnosed"]:::check
    DIA --> FIX["Fix testing"]:::agent
    FIX -->|"required tests passed<br/>or the exceptional case"| AWA["Awaiting approval"]:::human
    AWA -->|"approved and<br/>every check holds"| MIT["Mitigating"]:::agent
    MIT -->|"done, or<br/>reconciled as done"| VER["Verifying"]:::check
    VER -->|"recovered"| RES["Resolved"]:::good
    RES --> CLO["Closed"]:::good
    AWA -->|"rejected: the patch"| FIX
    AWA -->|"rejected: the diagnosis"| INV
    AWA -->|"expired: re-check,<br/>ask one level higher"| AWA
    VER -->|"not recovered"| INV
    INV -->|"inconclusive"| ESC["Escalated"]:::bad
    VER -->|"can't tell"| ESC
    AWA -->|"no answer at<br/>the highest level"| ESC
    ESC -->|"a human accepts"| HO["Handed off"]:::human
    INV -.->|"cancel, from any stage<br/>before Mitigating"| HO

    classDef step  fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good  fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad   fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

Cancel is drawn once but works from every stage before Mitigating. A Handed-off incident can resume from the stage it stopped at (R-36). Pause isn't a state: the incident keeps its stage and is marked paused (D-73).

### Each action

Approvals and production writes happen per action, so each proposed action has its own small set of states. They're the action statuses from Artifact 7, plus **expired** and **unknown**.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    P["proposed"]:::step --> T["testing"]:::agent
    T --> PA["passed"]:::check
    T --> F["failed"]:::bad
    PA --> A["awaiting approval"]:::human
    A --> AP["approved"]:::good
    A --> RJ["rejected"]:::bad
    A --> EX["expired"]:::bad
    EX -->|"re-checked,<br/>asked again"| A
    AP --> E["executing"]:::agent
    E --> D["done"]:::good
    E --> EF["execution failed"]:::bad
    E --> U["unknown"]:::check
    U -->|"reconciled"| D
    U -->|"reconciled"| EF

    classDef step  fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good  fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad   fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

---

## 8.4 State transition table

**Answers:** Q8.27, Q8.28, Q8.29, Q8.30, Q8.31, Q8.35, Q8.36, Q8.38, Q8.39

### How invalid moves are stopped (Q8.38, Q8.39)
- **A state checker:** a very simple deterministic layer of if/else rules that knows only the supported states and the moves in the tables below. Any other move is rejected; the checker then reads where the incident actually is and the workflow decides again.
- **One writer:** only the workflow changes the stage (R-64).
- **The version check:** the update succeeds only if the version is the one that was read, so if two writers try, the second fails and re-reads.
- The result lives in the `incidents` table in PostgreSQL, the canonical business state. Every move is also an event.

### Incident transitions

| From | To | Guard (all must hold) | Triggered by |
|---|---|---|---|
| (new) | Detected | Incident, first event and outbox row saved in one transaction (R-66) | API |
| Detected | Triaged | The record exists; the mandatory fields are present (R-26) | Workflow |
| Detected | Escalated | A mandatory field is missing: marked "needs information", no investigation starts (R-26) | Workflow |
| Triaged | Notified | Severity and owner or on-call found; initial message sent | Workflow |
| Notified | Investigating | A slot is free, or a P0 has paused a P2 (R-43) | Workflow |
| Investigating | Diagnosed | The cause crosses the threshold and its link holds (R-28); everything is saved; the diagnosis reviewer passed (R-58) | Workflow |
| Investigating | Escalated | Inconclusive (R-30), a tie (R-29) or the time budget is used up (R-44) | Workflow |
| Diagnosed | Fix testing | At least one action is proposed and saved | Workflow |
| Fix testing | Awaiting approval | At least one action passed (Q8.28 rules below) and the review package is built | Workflow |
| Fix testing | Investigating | Every candidate failed in a way that questions the diagnosis | Workflow |
| Fix testing | Escalated | Every candidate failed and the budget is used up | Workflow |
| Awaiting approval | Mitigating | The action is approved and every check in 8.6 holds | Workflow, after the signal |
| Awaiting approval | Fix testing | Rejected because of the patch | Workflow, after the signal |
| Awaiting approval | Investigating | Rejected because of the diagnosis | Workflow, after the signal |
| Awaiting approval | Awaiting approval | The approval expired: re-checked, asked again one level higher (8.6) | Workflow, after the timer |
| Awaiting approval | Escalated | No answer at the highest level | Workflow, after the timer |
| Mitigating | Verifying | The action is done, or reconciled as done (8.9) | Workflow |
| Mitigating | Escalated | Execution failed, or still unknown after reconciliation (the human decides) | Workflow |
| Verifying | Resolved | Recovered (R-5) | Workflow |
| Verifying | Investigating | Not recovered: a rollback approval is requested (R-34), the failed fix becomes evidence | Workflow |
| Verifying | Escalated | Can't tell (R-5, R-22) | Workflow |
| Resolved | Closed | The final report and timeline are saved | Workflow |
| Any stage before Mitigating | Handed off | Cancelled with a reason, by someone with permission (R-36, D-73) | Workflow, after the cancel request |
| Mitigating | (the human's choice) | Cancelled while a write is running (8.7) | The human |
| Escalated | Handed off | A human explicitly accepts it (R-21) | The human |
| Handed off | The stage it stopped at | Resumed (R-36) | The human |

A new error after the fix that isn't related to it becomes a **new incident** linked to this one (R-25), not a transition.

### Action transitions

| From | To | Guard |
|---|---|---|
| proposed | testing | Its turn by rank |
| testing | passed | Every **required** test passed (below) |
| testing | failed | A required test failed, outside the exceptional case |
| passed | awaiting approval | The review package with the fingerprint is built |
| awaiting approval | approved | The approver is the owner or on-call at that moment, logged in with a second factor (R-48); the decision is saved |
| awaiting approval | rejected | Rejected, with the reason (required) |
| awaiting approval | expired | Past the expiry time (D-48); an expired approval row is added |
| expired | awaiting approval | Evidence and production re-checked; asked again one level higher |
| approved | executing | Fingerprint matches; within 30 minutes of approval (D-48); production unchanged since the review (R-34); an idempotency key recorded (R-50); run only by the executor (R-52) |
| executing | done | The pipeline confirms success |
| executing | execution failed | The pipeline confirms failure |
| executing | unknown | A crash, or a timeout with no confirmation (8.9) |
| unknown | done / execution failed | Reconciliation established it (8.9) |

### Testing to review (Q8.28)
The patch must **fix the actual error** and must **not cause other problems or errors**.

- **General rule:**
  - **Required tests:** reproduction, fixes the problem, existing tests, security, can be undone, config check. Any failure blocks review.
  - **Advisory checks:** quality and performance. A failure may go to review only with a clear warning.
- **The exceptional case:** a test the change can't pass in any possible way, with no alternative. The patch can still go to review, and the human is told clearly:
  - which test failed
  - why it can't pass
  - that there was no alternative, and why the change is needed
- The exception never covers reproduction, fixes the problem or security, because those failures mean the fix doesn't work or causes other problems.

### Rejection (Q8.30)
- The platform may check whether the reason is even true, because humans can make mistakes too. That check can only add evidence to the next proposal; it **never overrides** the rejection.
- A new version needs a new approval.

---

## 8.5 Retry and timeout policies

**Answers:** Q8.17, Q8.18, Q8.40, Q8.41, Q8.42, Q8.43, Q8.44

### One retry owner (Q8.43, Q8.44)
Retries at different layers multiply. If the API, the workflow and the SDK each try 3 times, one failing request becomes 3 × 3 × 3 = **27 calls** on a provider that's already struggling: a **retry storm**.

So **no component does the retry itself**. The only owner is the **activity's retry policy**:
- the model provider SDK's own retries are switched off
- the API never retries on the workflow's behalf
- the backup provider is part of the same policy, not a separate retry

### Limits per activity (Q8.17, Q8.18)

Every activity has three kinds of limit:
- a limit **per attempt**
- a limit **across all attempts**
- a **heartbeat** limit for long steps (60 s, D-49), so a stuck step is noticed early instead of at the end

Values not decided earlier are provisional, set at the worst case extended a bit and measured on fixtures (D-81).

| Activity class | Per attempt | Across attempts | Heartbeat | Retries |
|---|---|---|---|---|
| Model call, small | 30 s (D-46) | 3 attempts | — | 3 attempts (D-47): normal; error fed back with a different prompt; same-size backup provider (D-62) |
| Model call, large | 120 s (D-46) | 3 attempts | — | Same as small |
| Connector query | 30 s | 2 min | — | Growing waits, a breaker; a failed source is marked missing (R-27, R-42) |
| PostgreSQL step | 10 s | 2 min (P0) / 5 min (D-49) | — | Growing waits; then R-39 applies |
| Notification | 10 s | 5 min | — | Growing waits; then the next channel |
| Sandbox tests | 15 min | 1 extra try, only for an infrastructure failure | 60 s | A test failure is a result, never retried |
| Execute action | The pipeline's deploy time | — | 60 s | **No automatic retry**: a timeout makes it unknown (8.9) |
| Reconcile action | 30 s | 10 min | — | Growing waits; then the human |
| Verify recovery | The 15-minute window (D-49) | — | 60 s | — |

The investigation's overall time budget per incident class (R-44) sits above all of these. Errors that won't change on a retry are **not retried**: a validation error, a permission denial, a rejection, malformed output after the last attempt.

### Delivery guarantees (Q8.40 – Q8.42)

| Guarantee | Meaning | Where the platform uses it |
|---|---|---|
| **At-least-once** | It may be delivered more than once, never lost | Activities after a worker crash, the outbox dispatcher, events. Duplicates are stopped by idempotency keys (R-50, R-67) and consumers skipping seen event IDs (R-68). |
| **At-most-once** | Never twice, but it may never happen at all | **Never** for an action or an incident. |
| **Exactly-once** | Exactly one effect | Approximated: at-least-once plus idempotency keys plus reconciliation. |

**Why exactly-once is hard for external writes:**
- A timeout doesn't say whether the write happened.
- The platform can't wrap the external system in its own transaction.
- Many external systems don't accept an idempotency key.

---

## 8.6 Approval wait design

**Answers:** Q8.19, Q8.20, Q8.21, Q8.29, Q8.30, Q8.31

The workflow waits for the human **without holding a Python process**:
- **A durable timer:** the workflow says "wake me at this time, or when a signal comes", then stops running. Temporal remembers the timer and wakes it, even after restarts.
- **A signal:** the human's decision arrives through the API, which sends a message to that waiting workflow.

```mermaid
sequenceDiagram
    participant W as Incident workflow
    participant N as Notifier
    participant H as Approver
    participant A as API
    participant P as PostgreSQL

    Note over W,N: ① Ask and start the timers
    W->>N: send the review package link
    N->>H: approval request
    W->>W: sleep until the remind time or a signal

    Note over W,H: ② No answer yet
    W->>N: reminder, then escalation to the higher level

    Note over H,P: ③ The decision
    H->>A: approve or reject, logged in with a second factor
    A->>P: check the role, save the approval row
    A->>W: signal with the approval ID

    Note over W,P: ④ Before applying
    W->>P: fingerprint, 30 minutes, production unchanged?
    P-->>W: all hold, so the executor runs it
```

### Timers (D-48)

| Priority | Remind | Escalate to the higher level | Expires |
|---|---|---|---|
| P0 | 5 min | 10 min | 1 h |
| P1 | 15 min | 30 min | 4 h |
| P2 | 2 h | 4 h | 24 h |

A given approval must be used within 30 minutes and is void if the change or production changes.

### When it expires (Q8.21, Q8.31)
The expiry stays, because an approval is given on a picture of the system, and that picture goes stale (R-33). The platform won't tolerate nobody answering, and it **never deletes anything**:
1. The action becomes **expired**, and an expired approval row is added (R-63).
2. The evidence and production are checked again.
3. Approval is asked again, **escalated one level higher** and to more people. The incident stays in Awaiting approval.
4. If that level doesn't answer either, it escalates again. When nobody is left, the incident is **Escalated**, and it's Handed off once a human accepts it (R-21).

### When it's rejected (Q8.30)
- The action becomes **rejected**, with the required reason.
- If the reason is the patch, the workflow goes back to Fix testing. If it's the diagnosis, it goes back to Investigating.
- Checking the reason never overrides the rejection (8.4).

### Before applying (Q8.29)
Everything is saved, the tests passed (or the exceptional case was accepted), and the approver has the authority. Then the approval checks in 8.4 (approved → executing) must hold. If saving the decision fails, it's retried; a decision counts only once it's saved.

---

## 8.7 Cancellation behavior

**Answers:** Q8.22, Q8.36, Q8.37

Cancelling **never deletes anything** (R-36, D-73). It needs permission and a reason, and it's recorded. The cancel request reaches the workflow, which responds depending on where it is:

| Where it is | What happens | Ends in |
|---|---|---|
| Before Mitigating: investigation, read-only and collecting steps, testing, waiting for approval | Stops at that point, or completes to the nearest checkpoint and then stops. No new steps; approvals are voided; sandboxes are deleted; everything is saved, including the context file. | **Handed off**, and it can resume from where it stopped |
| Mitigating, a production write running | Undoing it right then would be very bad. Find the **nearest safest checkpoint**: if stopping there is safe, stop; if not and going back is safe, go back; if going forward and then going back is safe, do that. **The human makes that choice** (R-36). | The human's choice, then Handed off |
| Verifying | Verification stops; the result is "can't tell" (R-5) | Handed off |

**Never pretending the write was reversed:**
- The write is recorded exactly as it happened.
- If the outcome isn't known, it's reconciled first (8.9).
- A rollback is a **new** action with its own approval and its own idempotency key.

**Pause is different from cancel:**
- Pause stops at the next checkpoint, saves everything and frees the slot; resume continues (D-73).
- The incident keeps its stage and is marked paused.

---

## 8.8 Replay strategy

**Answers:** Q8.4, Q8.5, Q8.6, Q8.7, Q8.8, Q8.9, Q8.13, Q8.23, Q8.24

### What a crash loses and what it keeps (Q8.4, Q8.5)
- **Lost:** the worker's local variables and in-memory state, including the model's current context.
- **Kept, because everything is saved side by side:**
  - the incident and its stage
  - all records and events
  - Temporal's workflow history: finished steps, timers in progress, approvals being waited for
  - outbox rows and budget reservations
  - the context file

  Nothing important may live only in memory.

### The guarantees (Q8.6)

| Guarantee | How |
|---|---|
| Durable | Each step's result is saved before the next step starts |
| Resumable | The workflow is rebuilt from its saved history (below) |
| Retried | A failed step follows its own policy (8.5) |
| Safe to repeat | Every external action has an idempotency key (R-50) |

### Two things are rebuilt after a crash (Q8.8, Q8.13)
- **Where the workflow is, by replay:**
  1. A worker picks up the workflow and Temporal runs the workflow code again from the start.
  2. For each step that already finished, Temporal hands back the saved result instead of running it again.
  3. At the first step with no saved result, the workflow continues for real.
- **What the model knows, by the context file:** a compact, very valuable summary of what was saved, built so a new worker continues with the same behaviour and the same policies (R-38).

### Rules for workflow code (Q8.9)
Replay works only if the workflow code does exactly the same thing every time it runs on the same history (it's **deterministic**). So workflow code must not:
- read the clock directly (it uses Temporal's time)
- make random values or new IDs (it gets them from Temporal or from an activity)
- call the network, a database, a model or files (activities do that)
- use threads, or depend on anything unordered

The workflow's **first step checks the incident ID**: is there a record and saved progress? If yes, it continues from there; if the incident is fresh, it starts from scratch.

### New workflow code while investigations are running (Q8.23)
- Running investigations continue with the old code; investigations that start after the update use the new code. This is done by:
  - **worker versioning:** old workers keep running until their workflows finish
  - or **version markers** in the code, so old histories take the old path
- Before every deploy, a **replay test** runs the new code against saved histories of old investigations. If any history doesn't replay, the deploy stops.

### Execution history for engineers (Q8.7, Q8.24)
- Engineers see which steps finished from the platform's own `events`: every step with the 5 W's and 1 H and every decision, at summary or full detail (R-37, D-77).
- **Temporal's history is kept separate** and is used only for replay. It's internal, full of retries, changes with versions and can hold sensitive inputs (R-69).

---

## 8.9 Reconciliation strategy

**Answers:** Q8.11, Q8.32, Q8.33, Q8.34, Q8.45, Q8.48

When the platform can't tell whether an external operation happened, after a crash or a timeout, it **never repeats it blindly** (R-50). The attempt and the action are marked **unknown**, and a deterministic checker, the reconciliation activity, establishes the real state by asking the **external system**, not the part that timed out.

```mermaid
sequenceDiagram
    participant W as Incident workflow
    participant X as Executor
    participant CI as Pipeline
    participant T as Target service

    Note over W,CI: ① The write times out
    W->>X: execute_action with idempotency key K
    X->>CI: deploy with key K
    CI--xX: no answer in time
    X-->>W: unknown

    Note over W,T: ② Reconcile
    W->>X: reconcile_action K
    X->>CI: what happened to K or its run ID?
    CI-->>X: run status
    X->>T: deployed version and health
    T-->>X: version and health
    X-->>W: done, not started, failed or still unknown

    Note over W,X: ③ Decide
    W->>W: done goes on, not started retries with K, unknown asks the human
```

### Rules (Q8.34, Q8.48)
1. Ask the pipeline about the idempotency key or the pipeline run ID.
2. Read the deployed version.
3. Check the target: health and config.
4. Decide, using the outcomes below.

Testing is used too. Time isn't wasted: the quickest reliable check runs first, decided by experiment.

| Outcome | What happens next |
|---|---|
| **Done** | The action becomes done; continue from that point to Verifying |
| **Not started** | Retry with the **same** idempotency key |
| **Failed** | The action becomes execution failed; a rollback approval is asked if anything changed |
| **Still unknown** | Nothing new runs on that target; the human decides whether it continues |

### The cases it covers

| Case | Handling |
|---|---|
| The application crashes during a production write (Q8.32) | The attempt stays executing with no finish time and the reason is recorded. The new worker marks it unknown and reconciles before anything else. |
| The dispatcher or executor times out (Q8.33) | The attempt and the action become unknown; reconcile. The dispatcher can't know, because it's the part that timed out. |
| A remote operation times out but may still be running (Q8.45) | Don't start a second one. Mark it unknown; check by its ID or key; long steps heartbeat; cancel it if possible; reconcile. |
| A model call succeeded but the result was lost (Q8.11) | Made again with the same saved context, through a new budget reservation; the lost attempt is recorded as unknown. Safe, because it only reads. |
| The API saved an incident but the workflow didn't start | The outbox dispatcher and the reconciliation sweep (R-66). |

---

## 8.10 Failure scenarios

**Answers:** Q8.3, Q8.4, Q8.14, Q8.32, Q8.33, Q8.35, Q8.43, Q8.46, Q8.47

| # | Failure | What happens | What's kept | Incident state |
|---|---|---|---|---|
| F1 | A worker crashes mid-investigation | A heartbeat is missed (60 s); another worker replays the workflow and continues from the last finished step with the context file | Every finished step and its result | Unchanged |
| F2 | No worker is running | The work waits in Temporal; `/readyz` fails and the metrics alert | Everything | Unchanged |
| F3 | One component gets stuck | Its own small timeout or heartbeat fires, so it's known at once which one; it retries by its policy | The other components' results | Unchanged |
| F4 | The model provider is down | Three attempts, the last on the same-size backup provider (D-47, D-62); if both are down, the human is notified (R-42) | Every attempt recorded | Unchanged, or Escalated if the budget runs out |
| F5 | A model call succeeds, then the worker crashes | Made again with the same context (8.9) | The prompt and context | Unchanged |
| F6 | A crash during a production write | Unknown, then reconcile (8.9); never repeated blindly | The attempt and its key | Mitigating until decided |
| F7 | The executor times out but the change may have happened | Unknown, then the pipeline is asked by key (8.9) | The attempt and its key | Mitigating until decided |
| F8 | The fix is applied but verification still finds failures | Not recovered; a rollback approval is asked (R-34); back to Investigating with the failed fix as evidence; an unrelated new error is a new linked incident (R-25) | The fix, the verification samples | Investigating |
| F9 | PostgreSQL goes down while collecting evidence | Read-only collection **continues** into the local append-only buffer, copied back later (R-39); steps that need the saved evidence wait; no stage change, approval or production action; after 2 min (P0) / 5 min it's handed off (D-49) | The buffer | Unchanged, then Handed off |
| F10 | Temporal goes down while incidents arrive | The API keeps accepting: each incident and its outbox row are saved in one transaction (R-66); when Temporal is back, the dispatcher starts them, P0 first (R-43) | Every incident | Detected |
| F11 | A deploy restarts the platform mid-investigation | Old workflows continue on old code (worker versioning); a replay test guards the deploy (8.8) | Everything | Unchanged |
| F12 | Two workers try incompatible moves | The state checker rejects the invalid move; the version check fails the second writer (8.4) | The first valid move | The valid one |
| F13 | Retries at several layers | Only the activity retries; SDK and API retries are off (8.5), so no retry storm | Every attempt recorded | Unchanged |
| F14 | An approval expires | Recorded as expired; re-checked; asked again one level higher (8.6) | The expired row | Awaiting approval, then Escalated |
| F15 | Cancel during a production write | The human chooses the safest option; never shown as reversed (8.7) | Everything | The human's choice, then Handed off |

### The reference incidents
- **Incident A (`PAYMENT_PROVIDER_URL` missing `https://`)** goes the whole way: Investigating → Diagnosed → Fix testing → Awaiting approval → Mitigating → Verifying → Resolved. If the config deploy times out, it's F7.
- **Incident B (the v1.9.0 discount defect):** the rollback restores users first (R-20). The patch then goes through Fix testing; a failing advisory check reaches review only with a warning, and the exceptional case is shown clearly.
- **Incident C (502s with missing logs)** escalates from Investigating as inconclusive (R-30), with the missing evidence recorded.

---

## Open unknowns

| # | Unknown | Why it matters |
|---|---|---|
| U1 | Whether the organisation's pipeline can be queried by idempotency key or run ID | Reconciliation (8.9) depends on it (A-38). |
| U2 | The measured limits for activities other than model calls | The provisional values in 8.5 (D-81). |
| U3 | Which checks are advisory for each service | Decides which test failures may reach review with a warning (8.4). |
| U4 | Whether worker versioning or version markers suit the Temporal Python SDK version used | Decides how old workflows keep their code (A-39). |

## Assumptions

All provisional.

| # | Assumption | Validated when |
|---|---|---|
| A1 | The organisation's deployment pipeline can report a run's status by its run ID or an idempotency key (A-38). | The pipeline's API is checked with a test deploy. |
| A2 | The Temporal Python SDK supports worker versioning or version markers, and replay tests (A-39). | A replay test of a changed workflow passes locally. |

---

## Consistency with Artifacts 6 and 7

It stays consistent with Artifacts 6 and 7:
- **Temporal** (D-61) is the durable workflow; its database stays on the same PostgreSQL server for now.
- **The modular monolith's processes** (Artifact 6) map to the task queues: the worker on `investigation`, the executor alone on `executor`, the sandbox on `sandbox` (R-56, R-60).
- **The 11 stages plus Escalated / Handed off** (D-28) are the incident states, stored in `incidents.stage`.
- **The action statuses** (Artifact 7) are the action states.
- **One writer and the version check** (R-64) are the state checker's safety net.
- **The outbox, the stable workflow ID and the first-step check** (R-66) start every workflow.
- **The timeline comes only from the platform's events** (R-69).
- **The approval timers and fingerprint** (D-48, R-48) are the durable timers and the checks before applying.
- **Model limits and attempts** (D-46, D-47, D-62) are the model activities' retry policies.

Explicit decisions where they touch:
- **Two action statuses added:** expired and unknown. In Artifact 7 an expiry was only an approval row and an attempt could be unknown; the action now shows both too.
- **Testing to review (R-31)** gains the required / advisory split and the exceptional case (R-75).
- **Approval expiry (D-48)** stays, and it now escalates one level higher each time instead of only being asked again (R-76).
- **Cancellation (R-36)** stays as decided. While a production write is running, the human chooses the safest option, and a rollback is a new action (R-80).
- **PostgreSQL down (R-39)** stays as decided: collection continues into the local buffer.

---

## Where Claude and I disagreed

Only Claude was used (no ChatGPT), so this records where **my original answer and Claude's answer differed**, and how I resolved it.

| Q | My original view | Claude's view | My resolution |
|---|---|---|---|
| 8.9 | A new worker checks the incident ID for saved progress | Workflow code must be deterministic (no clock, random, outside calls, threads) | Took Claude's; kept my incident-ID check as the workflow's first step |
| 8.21 | Approvals should not expire; escalate again and again | Keep the expiry (D-48, R-33); re-check and ask again | Took Claude's; kept my "never delete" and "escalate higher" |
| 8.26 | Escalate, because a first-time incident has no history | The initial state is Detected; a new type is still investigated (R-28, R-30) | Took Claude's |
| 8.28 | A test that can't pass in any possible way can still go to review | Required tests block review; advisory tests may fail with a warning | Both: Claude's split is the general rule, my case is the exception, clearly explained to the human |
| 8.32 | Retry, from the point reached or from the start | Never retry blindly; mark unknown and reconcile first (R-50) | Took Claude's; kept asking the human |
| 8.33 | Ask the dispatcher whether it finished, or test it | The dispatcher can't know; ask the external system by key | Took Claude's; kept testing as part of reconciliation |
| 8.36 | It stays in Investigating | Cancel ends Handed off (R-36, D-73) | Took Claude's |
| 8.41 | At least once, or exactly once | At-most-once | Took Claude's |
| 8.44 | Second idea: components check whether another has already retried | One retry owner; coordination between components is fragile | Took Claude's; dropped my second idea, kept my first |
| 8.46 | Steps that depend on the evidence stop | Collection continues into the local buffer (R-39); writes and stage changes stop | Took Claude's |

---

**Reviewed by:** Prateek
**Date:** 2026-11-20
