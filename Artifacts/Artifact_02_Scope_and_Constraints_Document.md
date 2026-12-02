# Scope and Constraints Document

### AI Site Reliability Agent · Layer 2 — Scope and Constraints

> **What are we allowed to build?**

---

## 2.1 Supported environments

### Who it serves
v1 serves **one engineering organisation**: one company with many teams. First make it work, customised, for that company, prove the results, then extend it into a product for many organisations because most of the things and core functionality will be same and there will only be a few things to tweak depending on the specific organisation that we are building it for. Even in v1, every piece of data is marked with which organisation it belongs to, so nothing has to be rebuilt later.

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
        DASH["Dashboards"]:::step
        NOISE["Noise history"]:::step
        DEP["Deployment history<br/>+ configuration changes"]:::step
        FLAG["Feature flag history"]:::step
        INFRA["Infrastructure changes<br/>(servers, database etc)"]:::step
        ENV["Environment differences:<br/>staging vs production,<br/>region vs region"]:::step
        REPO["Source repositories"]:::step
        DEPS["Dependencies"]:::step
        IMP["Service importance"]:::step
        OWN["Ownership and<br/>on-call record"]:::step
        PAST["Past incidents +<br/>documentation: runbooks,<br/>service docs, architecture docs"]:::step
    end

    PLAT{{"AI Site Reliability Agent"}}:::agent
    CH["Message channel<br/>two-way"]:::human
    ENG["Engineer"]:::human

    MON -- "gives the alerts" --> PLAT
    LMT -- "read" --> PLAT
    DASH -- "read" --> PLAT
    NOISE -- "read" --> PLAT
    DEP -- "read" --> PLAT
    FLAG -- "read" --> PLAT
    INFRA -- "read" --> PLAT
    ENV -- "read" --> PLAT
    REPO -- "read" --> PLAT
    DEPS -- "read" --> PLAT
    IMP -- "read" --> PLAT
    OWN -- "read" --> PLAT
    PAST -- "read" --> PLAT
    PLAT -- "initial message, updates,<br/>approval requests, questions,<br/>hand-offs, escalations, closing, etc." --> CH
    CH -- "approve / reject, instructions,<br/>answers, rollback or fix-forward choice, etc." --> PLAT
    CH <--> ENG

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:2px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style ORG fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
```

- **Monitoring:** the existing monitoring platforms **give the alerts**, and my platform **catches them**. During the investigation it also reads their logs, metrics and traces, dashboards, and the alert tool's history (when each alert fired, acknowledgment notes, alert descriptions, other alerts firing at the same time). It **doesn't replace** them and **never changes** their setup or turns alerts off.
- **Deployment history and repositories:** through the read-only programming access (API) those tools provide. For each service: recent deployments (when, by whom, what changed, the commit history between the old and new version), **configuration changes with old and new values** wherever they're stored (config often lives outside the code repository), and the code involved.
- **Other changes:** feature flag history (from the flag tool), infrastructure changes (servers, database etc., from infrastructure-as-code history or cloud audit logs), and the config, versions and settings of each environment to compare them.

### Data access

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    SRC["Source<br/>where the data lives"]:::step --> FETCH["Fetch layer<br/>(deterministic)<br/>picks the needed part,<br/>makes a copy"]:::check
    FETCH --> CLEAN["Cleaning layer<br/>(deterministic)<br/>removes prohibited<br/>sensitive information"]:::check
    CLEAN --> AGENT{{"AI agent<br/>gets only the<br/>cleaned copy"}}:::agent

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:2px,color:#312E81
```

The platform has access to the data mentioned above, but since it can contain some sensitive bits of information, the agent doesn't get the raw original information. Two deterministic layers sit in between:

1. Fetch layer: goes inside the source where the data lives, picks that particular data or that particular part of the data, and makes a copy.
2. Cleaning layer: removes any sensitive information that the platform prohibits from that copy.
3. The cleaned copy moves to the AI platform.

- **Read or write depends on the stage:** during investigation it only reads from the organisation's systems (through the fetch and cleaning layers). It writes only its own things: the incident record, messages, and the patch in the safe copy. Production changes only after human approval.
- Access only for the **services in the incident's scope**. **Every access is recorded.** The company can **revoke access** at any time.

**Integrations (14):**
1. monitoring alerts
2. logs, metrics, traces
3. dashboards (which metrics the team watches for each service)
4. noise history for each alert (alert firing history from the alert tool, plus the platform's own record of why it was noise)
5. deployment history, including configuration changes
6. source repositories
7. feature flag history (which flag changed, on/off, who, when)
8. infrastructure changes (servers, database etc)
9. environment differences(test vs production) : : the config, versions and settings of each environment, to compare them side by side:
   - staging vs production: when the deployment is suspected, to find why it fails only in production
   - one production region vs another: when only some places are failing, whatever the cause
10. dependencies (which service relies on which)
11. how important each service is (e.g. payment more than cart), for setting severity
12. ownership and on-call record
13. past incidents and documentation (runbooks, service docs, architecture/design docs)
14. the message channel: two-way, for sending (initial message, updates, approval requests, questions, hand-offs, escalations, closing, etc.) and receiving (approve / reject, instructions, answers, rollback or fix-forward choice, etc.)

---

## 2.2 Supported application types

v1 is a proof of concept, so it supports web applications written in one language: Python. First, list all the languages the organisation's applications are written in (the languages errors can come from). Python comes first, because if the web app is written in Python, most of the errors will come from that. With each next version the capability increases slowly, adding languages from the biggest to the lower ones (the applications sending the most regular and biggest alerts, not just noise, come first), until most of them are covered.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph ANY["Works for every application from day one"]
        direction TB
        X1["Alerts, noise history"]:::agent
        X2["Metrics, traces,<br/>dashboards"]:::agent
        X3["Timings"]:::agent
        X4["Deployment, config,<br/>feature flag and<br/>infrastructure history"]:::agent
        X5["Environment differences,<br/>dependencies,<br/>service importance"]:::agent
        X6["Ownership, past incidents<br/>and documentation"]:::agent
    end

    subgraph LANG["Language-specific, kept separate"]
        direction TB
        L1["Reading the errors"]:::step
        L2["Understanding the code"]:::step
        L3["Writing and testing<br/>code fixes (after v1)"]:::step
    end

    LANG --> V1(["v1: Python"]):::good
    LANG -.-> NEXT["Next languages:<br/>most regular and biggest<br/>alerts first, biggest to lower,<br/>until most are covered"]:::step

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    style ANY fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style LANG fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
```

Only reading the errors, understanding the code, and writing and testing code fixes depend on the language. Those parts are kept separate, so adding a language later doesn't change the design.

---

## 2.3 Deployment boundaries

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
        A6["One environment"]:::agent
        A7["One language: Python"]:::agent
        A5["Sanitized synthetic fixtures,<br/>then past real incidents<br/>before going live"]:::agent
    end

    subgraph LATER["Later, only when needed"]
        direction TB
        B1["Many organisations"]:::later
        B2["Split parts out"]:::later
        B3["Kubernetes"]:::later
        B4["Dashboard"]:::later
        B6["Both environments"]:::later
        B7["More languages"]:::later
        B5["Real incidents"]:::later
    end

    V1 ==> LATER

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef later fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,stroke-dasharray:4 4,color:#475569
    style V1 fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style LATER fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
```

- **Interface:** only a CLI and HTTP API, because v1 is about proving it works and time is limited. The API lets the monitoring trigger investigations and other tools fetch results. Engineers approve or reject in their existing message channel. The CLI lets them read the full report cleanly. Messages go through the engineers' existing channel.
- **One program, not microservices:** splitting everything brings complexity, errors that are hard to trace, one service failing others, network calls that can fail, separate deployments, and a split incident record. Revisit when one part gets much more work than the others (e.g. alert sorting during a big sale), or when one part needs to be updated often without restarting the whole platform.
- **One simple deployment, not Kubernetes:** Kubernetes runs many copies of many programs across many machines (restarting crashed programs, spreading load, scaling, updating without downtime). That problem isn't present with one organisation and a small workload. Revisit when there are many separate programs to manage, when the number of copies must go up and down by itself with the load, or when the platform must never go offline, even during updates.
- **Data for testing:** v1 uses sanitized synthetic fixtures built from the reference scenario and its variations, including the insufficient-evidence case. Before going live it runs on past real incidents. Then it's deployed into the organisation.

### Repairs stay in a disposable sandbox

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    FIX["AI writes the fix"]:::agent --> SB

    subgraph SB["Sandbox: fresh throwaway copy, deleted after each test"]
        direction TB
        W1["No production passwords or keys"]:::step
        W2["Network to production blocked"]:::step
        W3["No real customer data"]:::step
        W4["Time and resource limits"]:::step
    end

    SB --> VER{"Independent verifier:<br/>passed?"}:::check
    VER -- "No: fix mistake" --> FIX
    VER -- "No: cause was wrong" --> INV["Back to investigation"]:::agent
    VER -- "Yes" --> HUM{"Human approves?"}:::human
    HUM -- "Reject: fix is wrong" --> FIX
    HUM -- "Reject: cause is wrong" --> INV
    HUM -- "Approve" --> PROD["Production,<br/>rollback ready"]:::good
    PROD --> CHK{"Independent check<br/>on the live service"}:::check

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    style SB fill:transparent,stroke:#DC2626,stroke-width:1px,stroke-dasharray:4 4
```

The AI has **no permission to change production at all**. The only way to production is a human-approved change. It will be a deterministic layer which will pick up the approved change by human and then take it to the production.

### How much work at once, and for how long

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    SPIKE(["Traffic spike:<br/>many alerts"]):::bad --> GROUP["Group alerts that share<br/>one cause into one incident"]:::agent
    GROUP --> SLOTS{"Free slot?<br/>small fixed number,<br/>set from history's peak"}:::check
    SLOTS -- "No" --> QUEUE["Queue by severity, High first,<br/>nothing dropped, humans told"]:::human
    QUEUE --> SLOTS
    SLOTS -- "Yes" --> RUN["Investigate"]:::agent
    RUN --> MSG["Initial message straight away,<br/>short status updates<br/>in the incident thread"]:::agent
    MSG --> SOFT{"Soft limit:<br/>one-third of the<br/>human's average time"}:::check
    SOFT --> CHECK{"Progress check:<br/>making progress, close to done,<br/>still faster than a human?"}:::check
    CHECK -- "All yes" --> CONT["Continue, tell the human,<br/>human can take over any time"]:::agent
    CHECK -- "Stuck, evidence not enough,<br/>or new kind of failure" --> HAND(["Hand off: human takes the lead,<br/>platform keeps helping<br/>in parallel"]):::human
    CONT --> HARD["Hard limit:<br/>two-thirds of the human's<br/>average time. Stop and<br/>tell the current status"]:::check
    HARD --> ASK{"Human decides"}:::human
    ASK -- "Take over" --> HAND
    ASK -- "Continue" --> EXTRA["Platform continues<br/>for a set extra time,<br/>then stops and asks again"]:::agent
    EXTRA --> ASK

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

- **Concurrent incidents:** first group alerts that share one cause, since a spike is often one cause behind many failing services. Then a small fixed number of incidents run at once, set from the most the organisation has had at the same time, plus a margin. Extra incidents wait in a queue by severity (High first). Nothing is dropped, and the humans are told what's waiting.
- **Investigation time:** a **soft limit** of one-third of the organisation's average human investigation time (90 minutes → 30 minutes). At the soft limit the platform checks its progress: if it's making progress, close to done and still faster than a human, it continues and tells the human, who can take over any time; if it's stuck, the evidence isn't enough, or it's a new kind of failure, it hands off. A **hard limit** of two-thirds (90 minutes → 60 minutes): the platform stops, tells the current status, and the human decides whether to take over or let it continue for a set extra time. The initial message still goes out straight away and short status updates go in the incident thread, so the engineer isn't sitting blank. Testing in the sandbox has its own separate limit. These numbers (one-third, two-thirds, 90, 30 and 60 minutes) are only a rough estimate, not decided yet.

---

## 2.4 Budget constraints

### Infrastructure spending
There will be a **hard limit** on infrastructure spending, for example 50,000 rupees per 30 days (the exact budget is still unknown). It gives a **warning at 50% and 80%**, not only when the limit is reached. Spending is **tracked by part** (servers, storage, model) so I can see what is growing, and evidence is kept only as long as it's needed: copies of the evidence are kept for as long as the incident record is needed, then removed. The exact period is still open (U2-12).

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
1. Find out how much one incident costs when humans handle it alone (hours × pay, plus the money lost while the service is down).
2. Take N incidents of each type: N Low, N Mid and N High (from the fixtures and past incidents). Run the platform on them and measure how much the AI spends for each severity: the average and the worst case. Then add a safety margin.
3. Assign the cap for each severity according to that result: the most the AI may spend on one incident of that severity. Noise alerts cost very little because the platform stops early.
4. The AI's cost must stay well below the human cost. Otherwise the platform isn't worth using.
5. Write the AI's cost in each incident's record.
6. If an incident reaches its cap, the platform stops, tells the current status, and the human decides: take over, or let it continue.

### No own GPUs
Owned GPUs only save money when they're busy most of the time. Incidents come in bursts, so owned GPUs would sit idle while still costing money. **v1 pays the model provider per use.** Own GPUs are justified only by a heavy, steady workload, the cost math that comes with it, or control needs (data can't leave the company, or a custom model must run in-house).

---

## 2.5 Provider assumptions

### Which model
v1 uses an **existing general model** from a provider. A custom model is justified only when an existing model, even with better instructions and context, can't reach the accuracy threshold on past incidents, **and** there is enough good incident data to train on, **and** the long-term money works out. It's also justified when the data can't legally leave the company. Fine-tuning is tried before training from scratch.

### When the provider goes down

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    DOWN(["Primary provider down<br/>during an incident"]):::bad --> R1["Retry a few times<br/>and wait up to 2 minutes"]:::step
    R1 --> B1{"Primary back?"}:::check
    B1 -- "Yes" --> CONT(["Continue"]):::good
    B1 -- "No" --> BACK["Switch to the backup,<br/>with enough context from the<br/>incident record to continue"]:::agent
    BACK --> B2{"Backup working?"}:::check
    B2 -- "Yes" --> CONT
    B2 -- "No: both down (very rare)" --> R2["Same rule: retry a few times<br/>and wait up to 2 minutes"]:::step
    R2 --> B3{"Either provider back?"}:::check
    B3 -- "Yes" --> CONT
    B3 -- "No" --> HAND(["Hand off to the human<br/>with all the evidence"]):::human

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

- There's always a **primary and a backup provider**, set up to behave similarly.
- While no provider is available, the parts that don't need the model at that moment continue and get completed, if there are any. The engineer is told the AI part is down.

### Assumptions that can and can't change

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph SWAP["Only the brand changes, design stays the same"]
        direction TB
        S1["A specific model"]:::step
        S2["A specific provider"]:::step
        S3["A specific monitoring, alert,<br/>deployment, flag<br/>or message tool"]:::step
    end

    subgraph BREAK["The whole design depends on these"]
        direction TB
        K1["The organisation keeps<br/>logs, metrics, history"]:::bad
        K2["Read access to that data"]:::bad
        K3["Deployment, config, feature flag<br/>and infrastructure changes<br/>are recorded"]:::bad
        K9["Ownership and on-call record<br/>exists and is accurate"]:::bad
        K10["A two-way message channel<br/>the engineers use"]:::bad
        K11["Sensitive bits can be<br/>removed by fixed rules"]:::bad
        K12["The deployment tool can<br/>apply an approved change"]:::bad
        K4["Some usable AI model<br/>at acceptable cost and speed"]:::bad
        K5["A sandbox copy<br/>can be made"]:::bad
        K6["A human is available<br/>to approve"]:::bad
        K7["One organisation only"]:::bad
        K8["The workload is small"]:::bad
    end

    S1 ~~~ S2 ~~~ S3
    K1 ~~~ K2 ~~~ K3 ~~~ K9 ~~~ K10 ~~~ K11 ~~~ K12 ~~~ K4 ~~~ K5 ~~~ K6 ~~~ K7 ~~~ K8
    SWAP ~~~ BREAK

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style SWAP fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
    style BREAK fill:transparent,stroke:#DC2626,stroke-width:1px,stroke-dasharray:4 4
```

- **Replaceable:** if a specific model, provider or tool (monitoring, alert, deployment, flag or message tool) turns out to be unavailable, there are others in the market, and I will work around one to behave like the previous one. The brand changes; the pipeline and design stay the same.
- **Design-breaking:** if any of the things in the right box turns out false, the design itself has to change. For example: if the company doesn't log its data and my system depends on that data for everything, I can't do anything at all. If no human is available to approve, nothing can reach production. If data can't leave the company, the whole model setup changes (custom model, own GPUs).

---

## 2.6 Explicit non-goals

Not in v1:
- **Many organisations.** v1 serves one. When it does come, multi-organisation needs **full separation between companies**: separate data, records, settings, past-incident history, access keys and budgets; one company's outage can't slow another's investigation; company A can never see company B's data, not even through the AI's memory; protection against prompt injection; and every access recorded per company.
- **More than one environment.** v1 supports one.
- **More languages.** v1 is Python only.
- **A dashboard.** CLI and HTTP API only.
- **Kubernetes.** One simple deployment.
- **Microservices.** One program with clearly separated parts.
- **A custom model.** An existing general model.
- **Own GPU infrastructure.** Pay the provider per use.
- **Real incidents in v1.** Synthetic fixtures first, then past real incidents before going live.
- **Any change to production by the AI.** Repairs run only in the sandbox; production changes only through human approval, applied by a deterministic layer, not the AI.
- **Reading sensitive data sources** like the customer database.
- **Code fixes beyond undoing a change or putting back an old setting.**
- **Replacing or changing the existing monitoring.**
- **Choosing specific tools.** Databases, deployment tools and providers are chosen later.

---

## 2.7 Unresolved unknowns

### Requirements vs assumptions
- A **fixed requirement** has a **source**: something I decided, a rule from Artifact 1, or a hard fact. Some are about safety ("never change the data"); some are targets I chose ("investigation at most one-third of human time").
- An **assumption** has **no proof yet**: something I take as true so I can proceed with the design. It needs a "validated when".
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

One decision log for the whole project, carried across all design and separate from each layer's conversation log. One row per item:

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

### Unknowns still open

| # | Unknown |
|---|---|
| U2-1 | Which languages the organisation's applications use, and each one's share of alerts |
| U2-2 | How the applications are split between cloud and private, and how the platform can reach private infrastructure |
| U2-3 | Where the organisation records deployments, configuration, feature flag and infrastructure changes |
| U2-4 | The exact infrastructure budget |
| U2-5 | The human cost per incident, and the model price |
| U2-6 | The organisation's peak number of simultaneous incidents |
| U2-7 | The organisation's average human investigation time |
| U2-8 | What counts as sensitive information that the cleaning layer must remove |
| U2-9 | Which message channel the engineers use |
| U2-10 | Whether the deployment tool lets the apply layer apply an approved change, and how |
| U2-11 | Where dependencies, service importance, environment settings, runbooks and documentation are kept |
| U2-12 | How long evidence is kept |
| U2-13 | The exact soft and hard limit numbers, and N (test incidents per severity) |

---

## Assumptions

All assumptions are **provisional** until validated. No owner names are recorded.

| # | Assumption | Status | Validated when |
|---|---|---|---|
| A2-1 | One organisation is enough to prove the platform's value. | Provisional | v1 shows results on that organisation's incidents. |
| A2-2 | The applications sending the most important alerts include Python. | Provisional | The alert history per application is checked. |
| A2-3 | One environment covers most of the important alerts. | Provisional | The alert history per environment is checked. |
| A2-4 | Deployment, configuration, feature flag and infrastructure history is recorded somewhere the platform can read. | Provisional | Access is set up. |
| A2-5 | Synthetic fixtures are realistic enough to prove the platform works. | Provisional | Results on fixtures match results on past real incidents. |
| A2-6 | The v1 workload stays small. | Provisional | The incident volume is measured. |
| A2-7 | Most simultaneous failures share one cause. | Provisional | The incident history is checked. |
| A2-8 | The backup provider gives results close enough to the primary. | Provisional | The same fixtures are run on both. |
| A2-9 | The cleaning layer can find and remove sensitive information with fixed rules. | Provisional | The cleaning layer is tested on real logs and nothing sensitive gets through. |
| A2-10 | The deployment tool lets the apply layer apply an approved change. | Provisional | Access is set up. |
| A2-11 | The safe copy (sandbox) behaves close enough to production for test results to be trusted. | Provisional | A fix that passes in the copy also works in production. |
| A2-12 | Past real incidents are available to test on before going live. | Provisional | They're collected. |
| A2-13 | The engineers use a two-way message channel the platform can connect to. | Provisional | Access is set up. |
