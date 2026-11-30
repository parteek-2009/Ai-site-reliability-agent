# Layer 8 — Conversation Log

**Layer:** 8 — Distributed Workflows and State Machines
**Artifact supported:** Artifact 8 — Workflow Specification (`Artifacts/Artifact_08_Workflow_Specification.md`)
**Built from:** Artifact 6 — System Architecture Document, Artifact 7 — Data and Interface Specification
**Author:** Parteek
**Date:** 2026-11-20

---

## Agent used

| Agent | Used? |
|---|---|
| **C** — Claude | ✅ Yes |
| **G** — ChatGPT | ❌ No |

**Why only Claude:** the worksheet asks to take every question to both Claude and ChatGPT. I used only Claude, because from my past experience Claude has been better in a lot of things. So every answer here was challenged and extended by Claude alone.

## How I worked

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    A["My answers<br/>to every question"]:::me --> B["Transcript<br/>Transcripts/Layer_08.md"]:::me
    B --> C["Claude polishes<br/>my messy answers"]:::ai
    C --> D["Claude checks them against<br/>the Decision Log, extends, challenges"]:::ai
    D --> E["I review<br/>my correct points and Claude's"]:::me
    E --> F["Final answers<br/>04_Final_Answers.md"]:::final
    F --> G["Artifact 8<br/>Workflow Specification"]:::final

    classDef me fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef ai fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef final fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

**Not answered:** Q8.13 (already answered in earlier questions), Q8.14, Q8.42 and Q8.45 (I didn't know), so Claude's answers were used for those.

---

## Log

| # | Questions | Agent | Conversation | Decision reached | Open unknowns | Artifact section |
|---|---|---|---|---|---|---|
| 1 | Q8.1 – Q8.11<br/>(A. Workflow Fundamentals) | C | Layer 8 Claude session, 2026-11-20 | The investigation is a Temporal workflow: steps in sequence or parallel, each result saved side by side before the next step. One HTTP request has one big timeout and loses the work; each component gets its own small timeout. After a crash, replay rebuilds where the workflow is and the summary (context file) rebuilds what the model knows. Workflow code is deterministic and only coordinates; activities do all outside calls. | — | Temporal workflow definition; Replay strategy |
| 2 | Q8.12 – Q8.24<br/>(B. Temporal) | C | Layer 8 Claude session, 2026-11-20 | Temporal with workers polling task queues (investigation, executor, sandbox). Activities with limits per attempt, across attempts and by heartbeat; the three attempts then the backup. Approval by a signal, waiting on a durable timer; an expiry is recorded, re-checked and escalated higher, never deleted. Cancellation cleans up and ends Handed off. Old runs keep old code (worker versioning, replay tests). Temporal's history never becomes the timeline. | Exact per-attempt limits for non-model activities | Activity inventory; Retry and timeout policies; Approval wait design; Cancellation behavior; Replay strategy |
| 3 | Q8.25 – Q8.39<br/>(C. State Machine Design) | C | Layer 8 Claude session, 2026-11-20 | Incident states stay high level: the 11 stages plus Escalated / Handed off, starting at Detected. The action has its own states, including expired and unknown. Guards for every move: threshold and reviewer to Diagnosed; required tests to review, with my exceptional case; authority, fingerprint, 30 minutes and unchanged production to applying. A crash or timeout during a write is unknown and reconciled, never retried blindly. A state checker with an allowed-moves table, one writer and a version check. PostgreSQL owns the business state. | Which checks are advisory per service | State machine diagram; State transition table; Reconciliation strategy |
| 4 | Q8.40 – Q8.48<br/>(D. Distributed Systems Failures) | C | Layer 8 Claude session, 2026-11-20 | At-least-once plus idempotency keys; at-most-once is never used for actions. Exactly-once is approximated with keys and reconciliation. Retries multiply, so the activity's retry policy is the only owner. Unknown outcomes are checked against the external system before anything else runs. PostgreSQL down: collection continues into the local buffer, writes and stage changes stop. Temporal down: the outbox keeps incoming work, started in priority order. | Whether the pipeline can be queried by idempotency key | Failure scenarios; Reconciliation strategy |

---

## Where Claude and I disagreed

The worksheet asks for disagreements between Claude and ChatGPT. Since I only used Claude, I recorded every place where **my original answer and Claude's answer differed**, and how I resolved it.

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

**Reviewed by:** Parteek
**Date:** 2026-11-20
