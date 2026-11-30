# Artifact 2 — Scope and Constraints Document

### AI Site Reliability Agent · Layer 2 — Scope and Constraints

> **What are we allowed to build?**

| | |
|---|---|
| **Built from** | Artifact 1 — Product Requirements Document (`Artifacts/Artifact_01_Product_Requirements_Document.md`) |
| **Source answers** | `Question_Answer_Workflow/Layer_02/04_Final_Answers.md` |
| **Conversation log** | `Question_Answer_Workflow/Layer_02/05_Conversation_Log.md` |
| **Author** | Parteek |
| **Agent used** | Claude only (from my past experience, Claude has been better in a lot of things) |

---

## 2.1 Supported environments

**Answers:** Q2.1, Q2.3, Q2.4, Q2.5, Q2.6

### Who it serves
v1 serves **one engineering organisation**: one company with many teams. First make it work, customised, for that company, prove the results, then extend it into a product for many organisations. Even in v1, every piece of data is marked with which organisation it belongs to, so nothing has to be rebuilt later.

### Where the applications run
v1 supports **one environment**: whichever of cloud or private infrastructure holds the most applications sending the most and biggest alerts. The full platform for that organisation supports both. Private infrastructure usually blocks access from outside, so the platform may have to run inside the company's network or be given a secure way in. Whichever environment, my platform only **reads** from it.

### How it connects to what already exists

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph ORG["The organisation's existing systems"]
        direction TB
        MON["Monitoring platforms"]:::step
        LMT["Logs, metrics, traces"]:::step
        DEP["Deployment history<br/>+ configuration changes"]:::step
        REPO["Source repositories"]:::step
        OWN["Ownership and<br/>on-call record"]:::step
        PAST["Past incidents<br/>and documentation"]:::step
        SENS["Sensitive data sources<br/>locked by default"]:::bad
    end

    PLAT{{"AI Site Reliability Agent<br/>read-only"}}:::agent
    CH["Message channel<br/>two-way"]:::human
    ENG["Engineer"]:::human

    MON -- "gives the alerts" --> PLAT
    LMT -- "read" --> PLAT
    DEP -- "read" --> PLAT
    REPO -- "read" --> PLAT
    OWN -- "read" --> PLAT
    PAST -- "read" --> PLAT
    SENS -. "read only after<br/>human approval" .-> PLAT
    PLAT -- "messages, initial message,<br/>approval requests" --> CH
    CH -- "approvals" --> PLAT
    CH <--> ENG

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:2px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style ORG fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
```

- **Monitoring:** the existing monitoring platforms **give the alerts**, and my platform **catches them**. During the investigation it also reads their logs, metrics and traces. It **doesn't replace** them and **never changes** their setup or turns alerts off.
- **Deployment history and repositories:** through the read-only programming access (API) those tools provide. For each service: recent deployments (when, by whom, what changed), **configuration changes with old and new values** wherever they're stored (config often lives outside the code repository), and the code involved. Which tool is used is decided in a later layer.

### Data access: two cases

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    NEED(["Investigation needs data"]):::agent --> Q{"Which kind of data?"}:::check
    Q -- "Case 1: everyday data<br/>logs, metrics, traces" --> C1["Granted up front,<br/>never a bottleneck"]:::step
    C1 --> M1["Sensitive bits masked automatically:<br/>card numbers, passwords, emails"]:::step
    M1 --> READ(["Read-only, recorded<br/>in the incident record"]):::good
    Q -- "Case 2: sensitive by nature<br/>e.g. customer database" --> C2["Locked by default"]:::bad
    C2 --> ASK["Ask a human through<br/>the message channel"]:::human
    ASK --> OK{"Approved?"}:::check
    OK -- "Yes" --> C2R["Read-only, only for this incident,<br/>unneeded values still masked"]:::step
    C2R --> READ
    OK -- "No" --> NO(["No access"]):::bad

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

- Everything is **read-only**: collect evidence and context only, never act, delete or change.
- Access only for the **services in the incident's scope**. **Every access is recorded.** The company can **revoke access** at any time.

**Integrations (8):**
1. monitoring alerts
2. logs, metrics, traces
3. deployment history, including configuration changes
4. source repositories
5. ownership and on-call record
6. past incidents and documentation
7. the message channel: two-way, for sending messages and the initial message, and for receiving approvals
8. sensitive data sources: locked by default, read-only after human approval

---

## 2.2 Supported application types

**Answers:** Q2.2

v1 supports **web applications written in one language: Python**, the reference scenario's language. The next languages come by one rule: **the applications sending the most regular and biggest alerts, not just noise, come first.**

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph ANY["Works for every application from day one"]
        direction TB
        X1["Alerts"]:::agent
        X2["Metrics"]:::agent
        X3["Deployment and<br/>config history"]:::agent
        X4["Timings"]:::agent
    end

    subgraph LANG["Language-specific, kept separate"]
        direction TB
        L1["Reading the errors"]:::step
        L2["Understanding the code"]:::step
    end

    LANG --> V1(["v1: Python"]):::good
    LANG -.-> NEXT["Next languages:<br/>most regular and<br/>biggest alerts first"]:::step

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    style ANY fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style LANG fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
```

Only reading the errors and understanding the code depend on the language. Those parts are kept separate, so adding a language later doesn't change the design.

---

## 2.3 Deployment boundaries

**Answers:** Q2.7, Q2.8, Q2.9, Q2.10, Q2.14, Q2.17, Q2.18

### What v1 is, and what it is not

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph V1["v1"]
        direction TB
        A1["One organisation"]:::agent
        A2["One program with clearly<br/>separated internal parts"]:::agent
        A3["One simple deployment"]:::agent
        A4["CLI + HTTP API only"]:::agent
        A5["Sanitized synthetic fixtures"]:::agent
    end

    subgraph LATER["Later, only when needed"]
        direction TB
        B1["Many organisations"]:::later
        B2["Split parts out"]:::later
        B3["Kubernetes"]:::later
        B4["Dashboard"]:::later
        B5["Real incidents"]:::later
    end

    V1 ==> LATER

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef later fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,stroke-dasharray:4 4,color:#475569
    style V1 fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style LATER fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
```

- **Interface:** only a CLI and HTTP API, because v1 is about proving it works and time is limited. The API lets the monitoring trigger investigations and other tools fetch results. The CLI lets engineers read the full report cleanly (evidence, sources, ranking, tests) and approve or reject. Messages go through the engineers' existing channel.
- **One program, not microservices:** splitting everything brings complexity, errors that are hard to trace, one service failing others, network calls that can fail, separate deployments, and a split incident record. Revisit when one part must handle much more load than the rest, or must be updated on its own.
- **One simple deployment, not Kubernetes:** Kubernetes runs many copies of many programs across many machines (restarting crashed programs, spreading load, scaling, updating without downtime). That problem isn't present with one organisation and a small workload. Revisit when there are many separate programs, the load must grow and shrink automatically, or updates need zero downtime.
- **Data for testing:** v1 uses sanitized synthetic fixtures built from the reference scenario and its variations, including the insufficient-evidence case. Before going live it runs on cleaned copies of past real incidents. Then it's deployed into the organisation and keeps improving on real incidents. I don't wait for a perfect version.

### Repairs stay in a disposable sandbox

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    FIX["AI generates a repair"]:::agent --> SB

    subgraph SB["Sandbox: fresh throwaway copy, deleted after each test"]
        direction TB
        W1["No production passwords or keys"]:::step
        W2["Network to production blocked"]:::step
        W3["No real customer data"]:::step
        W4["Time and resource limits"]:::step
    end

    SB --> VER{"Independent verifier:<br/>passed?"}:::check
    VER -- "No: loop back<br/>with the reason" --> INV["Investigation"]:::agent
    VER -- "Yes" --> HUM{"Human approves?"}:::human
    HUM -- "Approve" --> PROD(["Production,<br/>rollback ready"]):::good
    HUM -- "Reject" --> INV

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    style SB fill:transparent,stroke:#DC2626,stroke-width:1px,stroke-dasharray:4 4
```

The AI has **no permission to change production at all**. The only way to production is a human-approved change.

### How much work at once, and for how long

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    SPIKE(["Traffic spike:<br/>many alerts"]):::bad --> GROUP["Group alerts that share<br/>one cause into one incident"]:::agent
    GROUP --> SLOTS{"Free slot?<br/>small fixed number,<br/>set from history's peak"}:::check
    SLOTS -- "Yes" --> RUN["Investigate"]:::agent
    SLOTS -- "No" --> QUEUE["Queue by priority, P0 first,<br/>nothing dropped, humans told"]:::human
    QUEUE --> SLOTS
    RUN --> MSG["Initial message<br/>within 30–60 s"]:::agent
    MSG --> LIMIT{"Within one-third of the<br/>human's average time?"}:::check
    LIMIT -- "Yes" --> CONT["Continue"]:::agent
    LIMIT -- "Limit hit" --> HAND(["Hand off to the human<br/>with all the evidence"]):::human

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

- **Concurrent incidents:** first group alerts that share one cause, since a spike is often one cause behind many failing services. Then a small fixed number of incidents run at once, set from the most the organisation has had at the same time, plus a margin. Extra incidents wait in a queue by priority (P0 first). Nothing is dropped, and the humans are told what's waiting.
- **Investigation time:** at most **one-third of the organisation's average human investigation time** (90 minutes → 30 minutes max). The initial message still goes out within 30–60 seconds, so the engineer isn't sitting blank. When the limit is hit, hand off with all the evidence. Testing in the sandbox has its own separate limit.

---

## 2.4 Budget constraints

**Answers:** Q2.12, Q2.15, Q2.16

### Infrastructure spending
There will be a **hard limit** on infrastructure spending, for example 50,000 rupees per 30 days (the exact budget is still unknown). It gives a **warning at 50% and 80%**, not only when the limit is reached. Spending is **tracked by part** (servers, storage, model) so I can see what is growing, and evidence is kept only as long as it's needed.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    SPEND["Spending tracked by part:<br/>servers, storage, model"]:::step --> W50{"50% reached"}:::check
    W50 --> WARN1["Warning"]:::step
    WARN1 --> W80{"80% reached"}:::check
    W80 --> WARN2["Warning"]:::step
    WARN2 --> OUT{"Budget runs out<br/>mid-incident"}:::check
    OUT --> HAND["Pause AI work, hand off to the human<br/>with all the evidence, and ask<br/>to extend in the same message"]:::human
    HAND --> EXT{"Human extends?"}:::check
    EXT -- "Yes" --> CONT(["Continue from where it stopped,<br/>same evidence and context"]):::good
    EXT -- "No / no reply" --> HUM(["Human finishes the incident<br/>using the evidence"]):::human

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

If the budget runs out in the middle of an incident, the platform **doesn't stop silently**. It pauses its AI work and straight away hands off to the human with all the evidence, so the engineer can start working and isn't sitting blank. In the same message it asks whether to extend the budget. Either way, nothing is lost.

### Model cost per incident
1. Work out the human cost of one incident (hours × pay, plus lost time).
2. Measure model calls and cost per incident on the fixtures and past incidents: the average and the worst case, then add a margin.
3. Set a **per-incident cap by priority** (a P0 can spend more than a P2). Noise alerts use very few calls.
4. The cost must stay **well below the human cost**.
5. Track the model cost in each incident's record.
6. If the cap is reached, hand off to the human with the evidence.

### No own GPUs
Owned GPUs only save money when they're busy most of the time. Incidents come in bursts, so owned GPUs would sit idle while still costing money. **v1 pays the model provider per use.** Own GPUs are justified only by a heavy, steady workload, the cost math that comes with it, or control needs (data can't leave the company, or a custom model must run in-house).

---

## 2.5 Provider assumptions

**Answers:** Q2.11, Q2.12, Q2.19, Q2.22

### Which model
v1 uses an **existing general model** from a provider. A custom model is justified only when an existing model, even with better instructions and context, can't reach the accuracy threshold on past incidents, **and** there is enough good incident data to train on, **and** the long-term money works out. It's also justified when the data can't legally leave the company. Fine-tuning is tried before training from scratch.

### When the provider goes down

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    DOWN(["Primary provider down"]):::bad --> BACK["Always switch to the backup first,<br/>every priority, P0 included,<br/>with full context from the incident record"]:::agent
    BACK --> UP{"Backup working?"}:::check
    UP -- "Yes" --> CONT(["Continue"]):::good
    UP -- "No: both down" --> PRI{"Priority?"}:::check
    PRI -- "Low" --> WAIT["Wait 2–3 minutes<br/>for a provider to come back"]:::step
    WAIT --> CONT
    PRI -- "P0" --> P0["Hand everything to the human now,<br/>keep checking, help in parallel<br/>if a provider comes back"]:::human
    PRI -- "Long outage,<br/>any priority" --> LONG(["Hand off to the human<br/>with all the evidence"]):::human

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

- There's always a **primary and a backup provider**, set up to behave similarly.
- While no provider is available: evidence collection and notifications continue, there's no guessing and no actions, and the engineer is told the AI part is down.

### Assumptions that can and can't change

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph SWAP["Only the brand changes, design stays the same"]
        direction TB
        S1["A specific model"]:::step
        S2["A specific provider"]:::step
        S3["A specific monitoring<br/>or deployment tool"]:::step
    end

    subgraph BREAK["The whole design depends on these"]
        direction TB
        K1["The organisation keeps<br/>logs, metrics, history"]:::bad
        K2["Read access to that data"]:::bad
        K3["Deployment and config<br/>changes are recorded"]:::bad
        K4["Some usable AI model<br/>at acceptable cost and speed"]:::bad
        K5["A sandbox copy<br/>can be made"]:::bad
        K6["A human is available<br/>to approve"]:::bad
        K7["One organisation only"]:::bad
        K8["The workload is small"]:::bad
    end

    S1 ~~~ S2 ~~~ S3
    K1 ~~~ K2 ~~~ K3 ~~~ K4 ~~~ K5 ~~~ K6 ~~~ K7 ~~~ K8
    SWAP ~~~ BREAK

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style SWAP fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
    style BREAK fill:transparent,stroke:#DC2626,stroke-width:1px,stroke-dasharray:4 4
```

- **Replaceable:** if a specific model's availability turns out false, there are other models in the market, and I work around one to behave like the previous one. The brand changes; the pipeline and design stay the same.
- **Design-breaking:** if the company doesn't log its data and my system depends on that data for everything, I can't do anything at all. If data can't leave the company, the whole model setup changes (custom model, own GPUs).

---

## 2.6 Explicit non-goals

**Answers:** Q2.1, Q2.8, Q2.9, Q2.10, Q2.11, Q2.12, Q2.13

Not in v1:
- **Many organisations.** v1 serves one. When it does come, multi-organisation needs **full separation between companies**: separate data, records, settings, past-incident history, access keys and budgets; one company's outage can't slow another's investigation; company A can never see company B's data, not even through the AI's memory; protection against prompt injection; and every access recorded per company.
- **A dashboard.** CLI and HTTP API only.
- **Kubernetes.** One simple deployment.
- **Microservices.** One program with clearly separated parts.
- **A custom model.** An existing general model.
- **Own GPU infrastructure.** Pay the provider per use.
- **Real incidents in v1.** Sanitized synthetic fixtures first.
- **Any change to production by the AI.** Repairs run only in the sandbox; production changes only through human approval.
- **Replacing or changing the existing monitoring.**
- **Choosing specific tools.** Databases, deployment tools and providers are chosen in later layers.

---

## 2.7 Unresolved dependencies

**Answers:** Q2.20, Q2.21, Q2.22, Q2.23

### Requirements vs assumptions
- A **fixed requirement** has a **source**: something I decided, a rule from Artifact 1, or a hard fact. Some are about safety ("never change the data"); some are targets I chose ("investigation at most one-third of human time").
- An **assumption** has **no proof yet**: something I take as true so I can proceed with the design. It needs a "validated when".
- **Simple test:** *"Can I point to where this came from?"* If yes, it's a requirement. If it's "I think so", it's an assumption.
- In a funny way: **if an assumption turns out false, my design breaks; if a requirement is ignored, the company breaks.**

### How decisions are recorded

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    D["Decision D-n<br/>e.g. use database X<br/>Status: provisional"]:::agent -- "depends on" --> A["Assumption A-n<br/>e.g. data volume stays below N"]:::check
    A --> V{"Validated when:<br/>real volume measured"}:::check
    V -- "Confirmed" --> OK(["Decision becomes confirmed"]):::good
    V -- "Proven false" --> RE(["Decision revisited:<br/>marked Changed, new entry added"]):::bad

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

**One decision log for the whole project**, carried across all 13 layers and separate from each layer's conversation log. One row per item:

| Column | What goes in it |
|---|---|
| ID | D-1, A-1, R-1 (decision / assumption / requirement) |
| Item | the decision, assumption or requirement itself |
| Type | Decision / Assumption / Requirement |
| Rationale | why |
| Depends on | linked assumption IDs |
| Status | Open / Provisional / Confirmed / Changed |
| Validated when | the condition (blank for fixed requirements) |
| Source | layer and question (e.g. Q2.21) |
| Date | when it was recorded or last changed |

Entries are **never deleted**. When a decision changes, it's marked "Changed" and a new entry is added. There's no owner column, the same as Layer 1.

### Dependencies still open

| # | Unknown | From |
|---|---|---|
| U1 | Which languages the organisation's applications use, and each one's share of alerts | Q2.2 |
| U2 | How the applications are split between cloud and private, and how the platform can reach private infrastructure | Q2.3 |
| U3 | Where the organisation records deployments and configuration changes | Q2.6 |
| U4 | The exact infrastructure budget | Q2.15 |
| U5 | The human cost per incident, and the model price | Q2.16 |
| U6 | The organisation's peak number of simultaneous incidents | Q2.17 |
| U7 | The organisation's average human investigation time | Q2.18 |

---

## Assumptions

All assumptions are **provisional** until validated. No owner names are recorded.

| # | Assumption | Status | Validated when |
|---|---|---|---|
| A1 | One organisation is enough to prove the platform's value. (Q2.1) | Provisional | v1 shows results on that organisation's incidents. |
| A2 | The applications sending the most important alerts include Python. (Q2.2) | Provisional | The alert history per application is checked. |
| A3 | One environment covers most of the important alerts. (Q2.3) | Provisional | The alert history per environment is checked. |
| A4 | Deployment and configuration history is recorded somewhere the platform can read. (Q2.6) | Provisional | Access is set up. |
| A5 | Synthetic fixtures are realistic enough to prove the platform works. (Q2.7) | Provisional | Results on fixtures match results on cleaned past incidents. |
| A6 | The v1 workload stays small. (Q2.9) | Provisional | The incident volume is measured. |
| A7 | Most simultaneous failures share one cause. (Q2.17) | Provisional | The incident history is checked. |
| A8 | The backup provider gives results close enough to the primary. (Q2.19) | Provisional | The same fixtures are run on both. |

---

## Consistency with Artifact 1

Artifact 2 stays consistent with Artifact 1: read-only investigation, human approval before any production change, testing only in a safe copy, the initial message within 30–60 seconds, hand-off with all the evidence instead of guessing, and the never list.

One explicit decision where the two touch:
- Artifact 1 says to **keep copies of the original evidence**. Artifact 2 says evidence is kept **only as long as it's needed** (budget). **Decision:** copies of the evidence are kept for as long as the incident record is needed, then removed. The retention period is decided in a later layer.

---

## Where Claude and I disagreed

Only Claude was used (no ChatGPT), so this records where **my original answer and Claude's answer differed**, and how I resolved it.

| Q | My original view | Claude's view | My resolution |
|---|---|---|---|
| 2.2 | Languages of the apps sending the most regular and biggest alerts | The reference scenario is Python, so v1 must support it | Took both: Python in v1, then my rule |
| 2.4 | Monitoring gives the alerts, my platform catches them | Also read its data; never replace or change it | Took Claude's |
| 2.5 | Sensitivity groups; read-only; everyday data not a bottleneck | Mask values, scope access, record and revoke; name the integrations | My final answer: two cases of data, 8 integrations, two-way channel |
| 2.6 | Through an API, read-only | Config changes often live outside the code repository | Took Claude's |
| 2.7 | Fixtures for v1, real incidents in v2/v3 | Add cleaned past incidents before going live | Took Claude's |
| 2.12 | Own GPUs avoid overpaying | Incidents come in bursts, so owned GPUs sit idle | Took Claude's: no own GPUs in v1 |
| 2.13 | Workflows differ; leakage and prompt injection | Full separation between companies | Took Claude's |
| 2.14 | Sandbox, verifier, human, rollback | Add the sandbox's walls | Took Claude's |
| 2.15 | Hard limit; stop when reached; ask to extend | Don't stop silently; warn before the limit | My final answer: warnings at 50% and 80%; hand off and ask to extend in the same message |
| 2.17 | Not answered | Group by cause, small fixed number, queue by priority | Took Claude's |
| 2.19 | Backup provider; wait or hand off if both down | For a P0, don't wait | Rewrote that point: always switch to the backup first; priority only matters if the backup is also down |
| 2.20 | Requirements stop the AI harming the company | Some are targets I chose; add a test | Took Claude's, kept my "design breaks / company breaks" line |
| 2.22 | Replaceable vs design-breaking (analogy) | Named list | Merged both |
| 2.23 | Decision log, owner is me | Format with columns and statuses | Took Claude's format; owner column left out |

---

**Reviewed by:** Parteek
**Date:** 2026-11-18
