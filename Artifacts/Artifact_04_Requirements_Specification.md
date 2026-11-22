# Artifact 4 — Requirements Specification

### AI Site Reliability Agent · Layer 4 — Functional and Non-Functional Requirements

> **What must the system do, and how well must it do it?**

| | |
|---|---|
| **Built from** | Artifact 1 — Product Requirements Document (`Artifacts/Artifact_01_Product_Requirements_Document.md`), Artifact 2 — Scope and Constraints Document (`Artifacts/Artifact_02_Scope_and_Constraints_Document.md`), Artifact 3 — Incident and Evidence Catalog (`Artifacts/Artifact_03_Incident_and_Evidence_Catalog.md`) |
| **Source answers** | `Question_Answer_Workflow/Layer_04/04_Final_Answers.md` |
| **Conversation log** | `Question_Answer_Workflow/Layer_04/05_Conversation_Log.md` |
| **Author** | Prateek |
| **Agent used** | Claude only (from my past experience, Claude has been better in a lot of things) |

---

## How to read the requirements

Every requirement has the same seven fields:

| Field | Meaning |
|---|---|
| **ID** | **FR** = functional (what the platform does), **NFR** = non-functional (how well it does it), **QR** = a quantified value |
| **Description** | What the platform must do |
| **Priority** | **Must** = part of the MVP (Decision Log D-15). **Should** = v1, after the MVP |
| **Measurement** | What is measured |
| **Acceptance criterion** | The result that counts as passing |
| **Validation method** | How it's tested |
| **Related milestone** | M1–M5, below |

**Validation data:** sanitized synthetic fixtures first, then cleaned past incidents (D-7). The three incidents from Artifact 3 are the reference cases (D-34):
- **A:** config regression on `/checkout`
- **B:** code regression on `/cart/discount`
- **C:** insufficient evidence

**Priorities P0/P1/P2:** used for incidents, and set by impact (D-27). P0 is the highest. Until the exact impact thresholds are set (U2), they're the incident classes for every limit in this artifact.

**Provisional values:** every number here is provisional until measured, unless it comes from an earlier confirmed decision. Each is replaced by the measured value plus a margin.

### Milestones

Provisional milestones. The full plan is built in Layer 13.

| Milestone | What it delivers |
|---|---|
| **M1** — Intake and record | Receive, validate, deduplicate, set the priority, notify, initial message, incident record and timeline |
| **M2** — Investigation and diagnosis | Connectors, masking, evidence collection, ranked causes, diagnosis, inconclusive hand-off |
| **M3** — Restore and fix testing | Sandbox rollback test, patch candidates, sandbox tests |
| **M4** — Approval, execution and verification | Review package, approval, execution through the pipeline, recovery verification |
| **M5** — Reliability and limits | Crash and database recovery, time and cost limits, concurrency, backups, performance bands |

---

## 4.1 Functional requirements

**Answers:** Q4.1, Q4.2, Q4.3, Q4.4, Q4.5, Q4.6, Q4.7, Q4.8, Q4.9, Q4.10, Q4.11, Q4.12, Q4.13, Q4.14, Q4.15

### What happens after an incident is submitted

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    subgraph ROW1["Intake"]
        direction LR
        A["Accept<br/>validate, ID, record"]:::agent --> B{"Same alert as an<br/>active incident?"}:::check
        B -->|Yes| B1["Attach to it"]:::step
        B -->|No| C["Set priority<br/>P0 / P1 / P2"]:::agent
        C --> D["Notify owner and on-call<br/>initial message within 60 s"]:::human
    end
    subgraph ROW2["Investigation"]
        direction LR
        E["Snapshot<br/>quick evidence"]:::agent --> F["Recent deployment check<br/>priority × timeline"]:::check
        F --> G["Investigate<br/>evidence one by one"]:::agent
        G --> H{"Cause crosses the<br/>threshold, link holds?"}:::check
        H -->|No| X["Inconclusive<br/>escalate, no change"]:::bad
        H -->|Yes| Y["Diagnosis"]:::agent
    end
    subgraph ROW3["Fix, approve, verify"]
        direction LR
        I["Fix + sandbox tests<br/>fail: back to the diagnosis"]:::agent --> J["Human approval<br/>exact version"]:::human
        J --> K["Execute<br/>through the pipeline"]:::agent
        K --> L["Verify recovery<br/>independently"]:::check
        L --> M["Resolved → Closed"]:::good
    end
    ROW1 --> ROW2
    ROW2 -->|"cause found, link holds"| ROW3

    classDef step  fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good  fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad   fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style ROW1 fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style ROW2 fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style ROW3 fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
```

### The recent deployment check (priority × deployment timeline)

"Close" means within about the last hour (provisional).

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    S["Snapshot collected<br/>cheap, read-only"]:::step --> P{"Priority?"}:::check
    P -->|High| H{"Deployment<br/>close?"}:::check
    P -->|Low| L{"Deployment<br/>close?"}:::check

    H -->|Close| HC["Sandbox rollback test<br/>expensive reasoning waits"]:::agent
    HC --> HQ{"Deployment<br/>is the cause?"}:::check
    HQ -->|Yes| HY["Fast rollback approval<br/>one click, escalate at 5 min"]:::human
    HY --> HY2["Then find what was wrong<br/>in the deployment and fix it"]:::agent
    HQ -->|No| HN["Full investigation<br/>and notify the human"]:::agent
    H -->|Far| HF["Quick mitigation for approval<br/>and investigation in parallel"]:::human

    L -->|Close| LC["Sandbox rollback test"]:::agent
    LC --> LQ{"Deployment<br/>is the cause?"}:::check
    LQ -->|Yes| LY["Ask the human: roll back first,<br/>or fix and deploy a new version?"]:::human
    LQ -->|No| LN["Normal investigation"]:::agent
    L -->|Far| LF["Straight to the investigation"]:::agent

    classDef step  fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
```

The general rule:
- how close the deployment is sets where it starts in the ranking
- priority sets how fast to restore
- the sandbox test decides whether the deployment is really the cause (R-19)
- every production change, rollback included, waits for human approval (R-2, R-9)

A far deployment isn't ruled out, because some changes show up late (a slow memory leak, a flag turned on later, a nightly job, a cache expiring). Config changes made outside deployments, and other services' deployments, are checked too.

### From evidence to a diagnosis

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    A["Alert + free, instant information"]:::step --> B["Starting odds from history<br/>hidden states + unknown/new cause"]:::agent
    B --> C["Pick the next evidence<br/>most information gain per cost"]:::agent
    C --> D["Collect it<br/>read-only connector, masked"]:::agent
    D --> E["Update the odds<br/>Bayes, estimates"]:::agent
    E --> F{"A cause crosses the threshold<br/>and its link holds?"}:::check
    F -->|Yes| G["Diagnosis<br/>cause, confidence, evidence"]:::good
    F -->|No| H{"Time and budget<br/>left?"}:::check
    H -->|Yes| C
    H -->|No| I["Inconclusive<br/>escalate with everything"]:::bad

    classDef step  fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good  fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad   fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

### Requirements

| ID | Description | Priority | Measurement | Acceptance criterion | Validation method | Related milestone |
|---|---|---|---|---|---|---|
| **FR-1** (Q4.1) | After submission:<br/>① accept and record<br/>② duplicate check<br/>③ priority<br/>④ notify and initial message<br/>⑤ snapshot<br/>⑥ recent deployment check by priority × deployment timeline<br/>⑦ investigate<br/>⑧ diagnose<br/>⑨ fix and sandbox test<br/>⑩ approval, execute, verify, resolve, close<br/><br/>Every step is recorded with the 5 W's and 1 H. | Must | The order of steps in the incident record; whether expensive reasoning started before the sandbox rollback result | Incidents A and B take the "close deployment" path: the rollback test comes first, and no model reasoning runs before its result. Incident C goes to the full investigation. No production change happens without approval. | Replay fixtures of A, B and C, at high and at low priority | M1 |
| **FR-2** (Q4.2) | Alerts are matched by fingerprint (service, alert name, environment, endpoint/error type):<br/>- same alert ID → ignored<br/>- same fingerprint while the incident is active → always attached, with no time limit<br/>- after the incident is resolved → a new incident linked to the old one<br/><br/>Different alerts with a likely shared cause are linked as related. | Must | Investigations opened per fingerprint while an incident is active | 100 repeats of the same alert over 2 hours → 1 investigation, attached count 100. The same ID sent twice is counted once. A repeat after resolve opens a linked new incident. | Alert replay test | M1 |
| **FR-3** (Q4.3) | Mandatory fields:<br/>- application or service<br/>- environment<br/>- alert or symptom message<br/>- start time<br/>- source<br/><br/>The application is checked against the known services and owners. Without it, the incident is marked "needs information" and the submitter is asked for exactly what's missing. | Must | Investigations started without an identified application | 0. Each missing field produces "needs information" naming that field. | Submit incidents with each field missing in turn | M1 |
| **FR-4** (Q4.4) | Evidence is collected through read-only connectors:<br/>- a snapshot in parallel first, limited to the service and time window<br/>- then one piece at a time by information gain per cost<br/>- every source has its own timeout and retry limit<br/>- a failed source is marked missing<br/>- every item is masked and saved with its source, link and time | Must | Share of evidence items with source, link and time; the effect of one failed connector | 100% of items have source, link and time. With one connector switched off, the others still return and that source shows as missing. | Fixtures with one connector disabled | M2 |
| **FR-5** (Q4.5) | Hypotheses are ranked top to bottom. Each one has:<br/>- ID and statement<br/>- probability estimate and rank, with the reason<br/>- supporting and contradicting evidence with links<br/>- evidence still to check<br/>- how it would be confirmed<br/><br/>An "unknown/new cause" entry is always present. Ruled-out causes stay, with the reason. | Must | Fields present per hypothesis | Every hypothesis has all the parts, and every ranking includes "unknown/new cause". | Structure check on the outputs for A, B and C | M2 |
| **FR-6** (Q4.6) | Diagnosis: starting odds from history, an evidence loop by information gain per cost, Bayes updates. The model reasons only from collected evidence, and every claim is linked. A cause becomes the diagnosis only when it crosses the threshold **and** its link holds (R-19). | Must | Correct cause vs the known cause; claims without evidence links | A and B are diagnosed correctly, with link and sandbox confirmation. 0 claims without evidence. C is not diagnosed. | Fixtures, then cleaned past incidents | M2 |
| **FR-7** (Q4.7) | Conflicting evidence:<br/>- check history for the evidence in hand<br/>- weigh, don't count (direct beats indirect, trusted beats doubtful)<br/>- check whether one cause produces the other's evidence<br/>- collect more evidence if needed<br/>- a tie escalates with no change proposed | Must | Outcome on conflicting-evidence cases | In a variant of A with database errors, the config cause wins and the database errors are linked as its effect. In a true tie case, it escalates and proposes no change. | Two crafted fixtures | M2 |
| **FR-8** (Q4.8) | Inconclusive diagnosis, shown as status Inconclusive → Escalated / Handed off, with:<br/>- the R-23 condition that stopped it<br/>- ranked remaining causes<br/>- evidence collected, used and missing, and what would decide the case<br/>- every step with the 5 W's and 1 H, and the time and cost used<br/><br/>Summary first. Explicit acceptance is required. | Must | Report contents for an inconclusive case | Incident C produces this report with every part present, proposes no change, and waits for acceptance. | Incident C fixture | M2 |
| **FR-9** (Q4.9) | Patch:<br/>- restore first<br/>- use history<br/>- write a reproduction test<br/>- 2–3 smallest-change candidates within the budget, each as a branch or pull request with the diagnosis link, explanation, risk and rollback plan<br/>- never edit existing tests or rules<br/><br/>If a candidate passes, the best one goes to review. | Should | Candidates with a reproduction test; edits to existing tests | For incident B, every candidate has a reproduction test that fails before and passes after. 0 edits to existing tests. Nothing is pushed to production. | Incident B fixture | M3 |
| **FR-10** (Q4.10) | Sandbox tests in a fresh sandbox, with deterministic pass/fail:<br/>- reproduce first<br/>- fixes the problem<br/>- existing tests<br/>- dependencies<br/>- quality and security<br/>- performance<br/>- config check<br/>- can be undone<br/>- a future-design note for the human<br/><br/>Any failure goes back with context. | Must | Angles run per candidate; result on known-bad patches | Every angle runs on every candidate. Seeded bad patches (breaks another endpoint, leaks a secret, invalid config) are all rejected. | Seeded good and bad patches | M3 |
| **FR-11** (Q4.11) | Review package:<br/>- diagnosis and evidence<br/>- diff<br/>- test results<br/>- risk and blast radius<br/>- production effect<br/>- rollback plan<br/>- every step<br/><br/>The owner or on-call approves, rejects or asks for changes in the CLI. The approval is tied to the exact version and recorded. | Must | Production changes without a matching approval | 0. Changing the diff after approval voids it. Who and when are recorded for every approval. | Tamper test: edit the change after approval | M4 |
| **FR-12** (Q4.12) | Before running, check the version, the approval validity and that production is unchanged. Then:<br/>- deploy through the organisation's pipeline, gradually where possible<br/>- the rollback is ready<br/>- if health checks fail, stop and ask for rollback approval at once<br/>- every step is recorded | Must | Changes run outside the pipeline; behaviour on a failing health check | 0 changes outside the pipeline. A failing health check stops the rollout and sends the rollback request. | Pipeline run in a test environment with a forced health-check failure | M4 |
| **FR-13** (Q4.13) | Recovery is verified independently (R-5):<br/>- the same signals as the alert<br/>- synthetic requests<br/>- new alerts checked for a link<br/>- a 15-minute window<br/><br/>Result: recovered / not recovered / can't tell. Monitoring continues before Closed. | Must | Outcome per case | A after rollback → recovered after the window. A with the fix not applied → not recovered. A with monitoring switched off → can't tell. | Fixtures | M4 |
| **FR-14** (Q4.14) | Cancel: an engineer on the incident cancels, with a reason.<br/>- no new steps start<br/>- read-only steps stop<br/>- approvals become void and sandboxes are deleted<br/>- a production change mid-way → ask: finish or roll back<br/>- where it stopped and the context are saved<br/>- Handed off with acceptance<br/>- it can resume from that point | Must | Steps after cancel; repeated steps after resume | 0 new steps after cancel. A resumed investigation doesn't repeat finished steps. | Cancel at every stage on fixtures | M2 |
| **FR-15** (Q4.15) | Timeline built from the incident record, never edited:<br/>- every decision and step in time order, with the 5 W's and 1 H, evidence links, stage changes, model calls, approvals and actor<br/>- CLI and API, summary first, filter and export | Must | Actions missing from the timeline; edits | 100% of actions appear. Any edit attempt is rejected. | Compare the action log with the timeline on fixtures; edit attempt | M1 |

---

## 4.2 Non-functional requirements

**Answers:** Q4.16, Q4.17, Q4.18, Q4.19, Q4.20, Q4.21, Q4.22, Q4.23, Q4.24, Q4.25, Q4.26, Q4.27

### Many incidents at once

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    A["New incident"]:::step --> B{"Shares a cause with<br/>a running investigation?"}:::check
    B -->|Yes| B1["Group into it"]:::step
    B -->|No| C{"A slot free?"}:::check
    C -->|Yes| R["Run"]:::agent
    C -->|No| D{"Is it P0?"}:::check
    D -->|Yes| E["Pause a running P2<br/>at its checkpoint"]:::agent
    E --> R
    E -. "when the P0 finishes" .-> F["P2 continues<br/>from where it stopped"]:::good
    D -->|No| Q["Priority queue<br/>nothing dropped, waiting raises priority"]:::step
    Q --> M["Initial message within 60 s<br/>says it's queued and its position"]:::human

    classDef step  fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good  fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

### How slow steps are found

- Testing and experiments give **p50 and p95** for each step and each incident class, across the whole journey from the alert arriving to the incident being closed.
- Each step time is then labelled:
  - **early:** well under p50
  - **ideal:** around p50 up to p95
  - **late:** above p95
- p50 and p95 are recalculated on live data. If they keep growing, or many steps are late, the AI SRE needs maintenance.
- Time waiting for humans is kept separate.
- Counts (model calls, tokens, errors, retries) use a normal range from testing, and anything above it is flagged.

### Requirements

| ID | Description | Priority | Measurement | Acceptance criterion | Validation method | Related milestone |
|---|---|---|---|---|---|---|
| **NFR-1** (Q4.16) | Intake reliability:<br/>- two copies behind a load balancer, with health checks<br/>- no accepted alert is lost; monitoring retries cover short gaps<br/>- a separate health check notifies the platform owner | Must | Share of minutes the intake health check passes, per month; lost alerts | **99.9%** per month (provisional). **0** lost alerts. | Kill one intake copy during an alert replay | M5 |
| **NFR-2** (Q4.17) | Worker crash:<br/>- a checkpoint after every step, plus the context file<br/>- heartbeat; a quiet worker's investigation goes back to the queue after **60 s** (provisional)<br/>- a new worker resumes from the last checkpoint<br/>- a production action is never repeated blindly | Must | Saved steps lost; repeated production actions | 0 saved steps lost. 0 repeated production actions. The investigation resumes after the heartbeat timeout. | Kill a worker at every stage | M5 |
| **NFR-3** (Q4.18) | PostgreSQL down:<br/>- steps that don't need it continue<br/>- results go to a local append-only buffer and are copied back in order<br/>- no stage change, approval or production action while it's down<br/>- humans are told through the message channel<br/>- wait **2 min (P0) / 5 min** (provisional), then hand off | Must | Records lost after recovery; actions taken while it's down | 0 records lost. 0 stage changes, approvals or actions during the outage. Hand-off after the wait limit. | Stop the database for 1 minute and for 10 minutes during fixtures | M5 |
| **NFR-4** (Q4.19) | Acknowledgement latency, split into fired → received (the monitoring delay) and received → acknowledged (the platform delay). A watchdog calls out the platform owner. On-call is still paged directly by monitoring. | Must | Timestamps on every incident | Received → acknowledged: **p95 ≤ 5 s, max 60 s**. Initial message **≤ 60 s** (R-7). Provisional. | Fault injection: slow database, worker crash, a burst of alerts | M1 |
| **NFR-5** (Q4.20) | Maximum execution duration: **one-third of the organisation's average human investigation time, per incident class** (R-14). Until it's measured: **30 min** for P0/P1 and **60 min** for P2, and **10 min** per step (provisional). At the limit, hand off with all the evidence. | Must | Investigation and step durations | No investigation or step goes over its limit. Every limit hit ends in a hand-off with the evidence. | Fixture with a stuck connector and a looping step | M5 |
| **NFR-6** (Q4.21) | Expenditure:<br/>- caps per incident class on model calls, tokens and money<br/>- a daily and monthly budget with warnings at 50% and 80%<br/>- checked before every call<br/>- at a cap: hand off and ask to extend in the same message<br/>- caps set by experiment (worst case plus a margin) | Must | Calls and money per incident; warnings sent | 0 calls beyond a cap. Warnings at 50% and 80%. Every cap hit ends in a hand-off with an extend request. Starting caps: **P0 200, P1 100, P2 50 calls** (provisional). | Fixture with a model that keeps asking for more evidence | M5 |
| **NFR-7** (Q4.22) | Concurrency:<br/>- group by shared cause<br/>- fixed slots (QR-7)<br/>- priority queue, oldest first within a priority, waiting raises priority<br/>- one slot kept for P0; a P0 can pause a running P2 at its checkpoint, and the P2 continues after<br/>- queued incidents get the initial message | Must | Dropped incidents; P0 start delay; P2 resume | 0 dropped. A P0 starts right away even when the slots are full. A paused P2 resumes without repeating steps. Every queued incident gets its initial message within 60 s. | Burst test: 30 incidents with mixed priorities | M5 |
| **NFR-8** (Q4.23) | A separate deterministic masking layer runs before the investigation, the model provider and the record:<br/>- it detects emails, phone numbers, card numbers, passwords, tokens, keys, connection strings and customer IDs<br/>- consistent placeholders<br/>- credentials are never shown, sent or stored<br/>- it fails closed<br/>- originals stay in the company's systems | Must | Planted secrets that get through; behaviour when masking fails | **0** planted secrets reach the model provider or the record. A masking failure blocks the data. | Planted fake secrets in fixture logs; forced masking failure | M2 |
| **NFR-9** (Q4.24) | Recovery guarantees. Most important data (incident records with steps and reasoning, approvals):<br/>- at most **5 min** of data lost<br/>- restored within **1 hour**<br/><br/>Evidence can be re-fetched. Daily full backup plus a continuous change log, stored separately. Restore tested **monthly**. Afterwards, resume or hand off. All provisional. | Must | Data lost and restore time in a drill | Drill: ≤ 5 min of records lost, restored ≤ 1 hour, investigations resumed or handed off. | Monthly restore drill | M5 |
| **NFR-10** (Q4.25) | The platform is never the only path for alerts: monitoring keeps paging on-call (D-4). Restore within **4 hours** normally and **1 hour** at peak (festivals, sales, busy hours of the day), provisional. No platform changes before known peaks. | Must | On-call paging while the platform is down; restore time | With the platform fully down, on-call still gets every page. Restore within the target in a drill. | Platform shutdown drill | M5 |
| **NFR-11** (Q4.26) | Performance: p50/p95 bands (early / ideal / late) per step and incident class over the whole journey, recalculated on live data. Human waiting is kept separate. Counts use a normal range. | Should | Step times, labels, counts | Every step of every incident gets a label. Human waiting is never counted as platform time. A growing p95 or many late steps raises a maintenance flag. | Fixture runs to set the bands, then a slowed-down connector to trigger the flag | M5 |
| **NFR-12** (Q4.27) | Degraded dependency:<br/>- each component has its own timeout and retry limit<br/>- retries wait longer each time<br/>- a breaker<br/>- the backup where one exists (D-13)<br/>- otherwise continue at lower confidence and mark the source partial or missing<br/>- tries are recorded<br/>- the human is notified when it slows or blocks the investigation | Must | Retries per call; investigation outcome with a degraded source | Retries stay within each limit. The breaker opens after repeated failures. The investigation continues or hands off, and never stalls silently. | Fault injection: a connector failing half its calls, and a slow model provider | M2 |

---

## 4.3 Quantified values

**Answers:** Q4.28, Q4.29, Q4.30, Q4.31, Q4.32, Q4.33, Q4.34

Every value in this section is **provisional**. None of them has been measured yet.

| ID | Description (value and rationale) | Priority | Measurement | Acceptance criterion | Validation method | Related milestone |
|---|---|---|---|---|---|---|
| **QR-1** (Q4.28) | **API intake p95 ≤ 500 ms.** Intake only validates, writes once, queues and returns the incident ID. A slow accept makes monitoring tools resend, which means more duplicates. The direction (the first possible causes) comes in the initial message within 60 s (R-7). | Must | Server time from request to response with the ID | p95 ≤ 500 ms under a burst of alerts | Load test | M1 |
| **QR-2** (Q4.29) | **Event publication p95 ≤ 1 s**, ideally milliseconds, from "accepted" to "available to workers". Saving the incident and publishing its event happen together. Queue waiting because workers are full is measured separately. | Must | Accepted time vs available time | p95 ≤ 1 s. 0 accepted incidents without an event. | Load test; kill the process between the save and the publish | M1 |
| **QR-3** (Q4.30) | **Model-call maximum by class: small calls 30 s, large reasoning calls 120 s.** On timeout, retry once, then the backup provider (D-13). Keeps any one call well inside the time limit. Replaced by the measured p99 per class plus a margin. | Must | Call duration per class | No call goes over its maximum. Timeouts switch to the backup. | Slow-provider simulation | M2 |
| **QR-4** (Q4.31) | **3 model attempts per step:**<br/>① normal<br/>② retry with a different prompt and the exact error fed back<br/>③ backup provider<br/><br/>Then the step fails and the incident is handed off. "Malformed" means it fails the deterministic structure check. Malformed output is never acted on. | Must | Attempts per step; actions taken on malformed output | ≤ 3 attempts. 0 actions on malformed output. | A simulated model that returns broken output | M2 |
| **QR-5** (Q4.32) | **Approval timers by priority:**<br/>- P0: remind 5 min, escalate 10 min, expires 1 h<br/>- P1: 15 min, 30 min, 4 h<br/>- P2: 2 h, 4 h, 24 h<br/><br/>A given approval must be used within **30 min**, and is void if the change or production changes. Expired → check the evidence again and ask again. The fast rollback approval escalates at 5 min. | Must | Request age; approval age at execution | No change runs on an expired or void approval. Reminders and escalations go out on time. | Approval fixtures with no reply, a late reply, and a new deployment after approval | M4 |
| **QR-6** (Q4.33) | **Token limits:** per-step input and output limits by stage. Per incident: **P0 1,000,000, P1 500,000, P2 250,000** tokens. Checked before each call, with warnings at 50% and 80%. Trimmed, masked evidence. Replaced by the measured worst case per stage plus a margin. | Must | Tokens per step and per incident | 0 calls beyond a limit. Warnings at 50% and 80%. Hand-off at the limit. | Fixture with very large logs | M5 |
| **QR-7** (Q4.34) | **10 concurrent investigations.** v1 is one small organisation (D-1, A-9), and grouping makes most bursts one investigation (A-10). It stays inside provider rate limits and the budget. Replaced by the measured peak plus a margin (D-14). Beyond 10: priority queue, P0 can pause P2. | Must | Investigations running at once | Never more than 10 running. 0 dropped. | Burst test | M5 |

---

## Ideas I considered and dropped

These ideas are **not used in the design**. They're kept so the thinking, and the reason for dropping it, can be seen.

| Q | My idea | Why I dropped it |
|---|---|---|
| 4.20 | Classify incidents into types. For each type, take the **minimum** time a human takes to fix it without the AI SRE, and divide it by half (or by 0.8) as the hard time limit. | It was overengineering and didn't add much. The minimum is a single fastest case and moves around a lot, and dividing by 0.8 would make the limit longer than the human time. I kept R-14, one-third of the average human time, applied per incident class. |

---

## Open unknowns

No owner names are recorded.

| # | Unknown | Source |
|---|---|---|
| U1 | The diagnosis threshold value | Q4.6 |
| U2 | The exact impact thresholds for P0, P1 and P2 | Q4.1, Q4.20, Q4.21 |
| U3 | The organisation's average human investigation time per incident class (replaces the provisional 30/60 min) | Q4.20 |
| U4 | The peak number of simultaneous incidents (replaces the provisional 10) | Q4.22, Q4.34 |
| U5 | The model provider's rate limits and price (replace the provisional call and token caps) | Q4.21, Q4.33 |
| U6 | Whether the organisation's deployment pipeline supports gradual rollout and can be triggered by the platform | Q4.12 |
| U7 | p50 and p95 for every step and the normal range for every count | Q4.26 |

---

## Assumptions

All assumptions are **provisional** until validated. No owner names are recorded.

| # | Assumption | Status | Validated when |
|---|---|---|---|
| A1 | Monitoring tools retry alert delivery when intake doesn't answer. (Q4.16) | Provisional | The monitoring tools' delivery settings are checked. |
| A2 | The organisation has a deployment pipeline the platform can use, with health checks. (Q4.12) | Provisional | Access to the pipeline is set up. |
| A3 | The application has an automated test suite that can run in the sandbox. (Q4.10) | Provisional | The reference application's tests run in a sandbox copy. |
| A4 | The model provider's rate limits allow 10 investigations at once. (Q4.34) | Provisional | The provider's limits are checked against a burst test. |
| A5 | Sensitive values in logs follow patterns a deterministic layer can detect. (Q4.23) | Provisional | The planted-secrets test passes on fixtures and cleaned past logs. |
| A6 | Incident history has enough cases per class to set the starting odds and the time bands. (Q4.6, Q4.26) | Provisional | Past incident records are sampled and counted per class. |

---

## Consistency with Artifacts 1, 2 and 3

Artifact 4 stays consistent with Artifact 1:
- every production change, a rollback included, needs **human approval**, and the approval covers only the exact change
- **no guessing:** an inconclusive diagnosis proposes no change
- if tests fail, **loop back with the context of the failure**
- recovery is **verified independently** (recovered / not recovered / can't tell)
- the incident record is **never edited**, and it's the source of the timeline
- the engineer gets the **initial message within 30–60 s**

It stays consistent with Artifact 2:
- everything is read **read-only** through connectors
- the **time limit** (one-third of the average human time) and the **budget limits** with warnings at 50% and 80% are kept
- the **backup model provider** is used first when the primary fails
- the interface is **CLI + HTTP API**

It stays consistent with Artifact 3:
- **timing is a hint, not proof**
- **restore first, fix later**
- the **11-stage lifecycle** and hand-off with acceptance
- the **six escalate conditions**
- the three incidents A, B and C are the validation cases

Explicit decisions where they touch:
- **Two intake copies (NFR-1)** are two copies of the same program behind a load balancer. That's still one simple deployment, so Artifact 2's "no microservices, no Kubernetes" holds.
- **Concurrency is limited by the provider's rate limits and the budget, not GPUs (NFR-7, QR-7).** Artifact 2's "no own GPUs" holds.
- **The time limit (NFR-5)** keeps Artifact 2's one-third of the average human time and applies it per incident class. The 30/60-minute values only fill in until the average is measured.
- **PostgreSQL (NFR-3)** is named because the question names it, so it's taken as the platform's database (provisional). The other tools are still chosen in a later layer.
- **"Needs information" (FR-3)** isn't a new lifecycle stage. The incident stays at Detected until the missing fields are given.
- **The initial message** now has two known parts: the direction (the first possible causes, QR-1) and, if queued, its queue position (NFR-7). The rest of its content is still open.

---

## Where Claude and I disagreed

Only Claude was used (no ChatGPT), so this records where **my original answer and Claude's answer differed**, and how I resolved it.

| Q | My original view | Claude's view | My resolution |
|---|---|---|---|
| 4.1 | If urgent and the deployment is close, check the rollback first | A close deployment is a hint, not proof; a production rollback needs approval | Merged both, and wrote my own priority × deployment timeline sequence |
| 4.1 | Not sure whether to apply Bayes | Bayes fits as a way of reasoning; the numbers are estimates | Took Claude's |
| 4.2 | Group the same alerts against the running investigation | Add a fingerprint and a 30-minute window | Kept the fingerprint, removed the time window |
| 4.3 | Logs, alert, past history, alert message | Logs and history are fetched, not input | Took Claude's |
| 4.4 | Not answered | Connectors, snapshot in parallel, then information gain per cost | Took Claude's, built on my idea from 4.1 |
| 4.5 | Rank with probabilities and evidence | Add a status per hypothesis | Dropped the status |
| 4.7 | Get more evidence; 50-50 is an edge case | Weigh evidence, check whether one explains the other, a tie escalates | Took the weighing and the explain-each-other check, kept my answer |
| 4.10 | Not sure whether tests are done by the model or are deterministic | The pass/fail decision is deterministic | Took Claude's |
| 4.18 | Two live databases | A local buffer file is simpler | Took Claude's; kept my step rule and wait/hand-off rule |
| 4.20 | Minimum human time divided by half, per class | R-14 says one-third of the average | Took Claude's |
| 4.21 | Run without limits first | Conflicts with the hard caps | Took Claude's; kept the experiment and the classes |
| 4.22 | Capacity set by GPUs, for example 50 | No own GPUs; limits come from rate limits and budget | Took Claude's; added P0 pausing P2 |
| 4.26 | Early / ideal / late time bands per class and step | A list of components to measure | Kept my bands, defined with p50/p95, over the whole journey |
| 4.28 | 5–10 s, the response gives a direction | The direction is the initial message; intake ≤ 500 ms | Took Claude's |
| 4.34 | 50 | 10 for a small v1 | Took Claude's |

---

**Reviewed by:** Prateek
**Date:** 2026-11-19
