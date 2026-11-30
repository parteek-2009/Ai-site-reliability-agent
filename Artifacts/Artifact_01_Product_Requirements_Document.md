# Artifact 1 — Product Requirements Document

### AI Site Reliability Agent · Layer 1 — Problem Discovery

> **What problem are we actually solving?**

| | |
|---|---|
| **Built from** | None. This layer begins the worksheet. |
| **Source answers** | `Question_Answer_Workflow/Layer_01/04_Final_Answers.md` |
| **Conversation log** | `Question_Answer_Workflow/Layer_01/05_Conversation_Log.md` |
| **Author** | Parteek |
| **Agent used** | Claude only (from my past experience, Claude has been better in a lot of things) |

---

## 1.1 Problem statement

**Answers:** Q1.1, Q1.3, Q1.4, Q1.7, Q1.8

The organisation runs many services and engineers keep getting alerts. The real problem is not one alert. It's how alerts are handled today:

- many alerts are just **noise**
- the information needed is **scattered in many places** (logs, metrics, code, deployments and configuration changes, dependencies, environment differences, past incidents)
- it's **not clear who owns what**
- the **same failures keep coming back**
- most of the time goes into **collecting information and jumping between places, not actually thinking**

Before an engineer even finds the cause, they get woken up, decide noise vs. actionable, set the priority (P0/P1/P2), tell others, collect logs from many places, check recent deployments and configuration changes, check dependencies, look through past documentation and fixes, find other people who know the system, and make guesses until something fits.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    ALERT(["Alert fires"]):::bad

    subgraph PAIN["Why it takes so long today"]
        direction TB
        P1["Many alerts are just noise"]:::step
        P2["Information scattered in many places"]:::step
        P3["Not clear who owns what"]:::step
        P4["Same failures keep coming back"]:::step
        P5["Time goes into collecting, not deciding"]:::step
    end

    ALERT --> PAIN
    PAIN --> SLOW["Slow diagnosis"]:::step
    SLOW --> WRONG["Tired engineer at 2 AM<br/>can misdiagnose"]:::step
    WRONG --> FIX["Unnecessary fix or<br/>even more problems"]:::step
    FIX --> DOWN(["More downtime"]):::bad

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style PAIN fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
```

### What a 2 AM outage costs

| Who | What happens |
|---|---|
| **Business** | Money and reputation (credibility) loss. Depends on what broke: payment failing is worse than cart failing. If a shared dependency goes down, everything using it breaks. Contract penalties and support load from users complaining. |
| **Users** | They can't use the service. How much it hurts depends on how often they use it and how critical it is for them. 2 AM for us can be peak hours for users in another region. |
| **Engineering** | Someone has to wake up and fix it; there's no alternative. Fewer people are available, so escalation is slower. Tired engineers can misdiagnose, apply an unnecessary fix or create more problems, which means more time and more downtime. |

### Why a wrong fix is dangerous

- The original problem continues, so the outage lasts longer.
- Users who were told it's fixed hit the error again, which badly hurts trust.
- The engineering effort is wasted.
- At worst it breaks something that was working, which is worse than not fixing at all.
- It can damage or corrupt data.
- It gets recorded as the "resolution", which spoils the history we depend on for future incidents.

**Problem statement in one line:**
> Engineers lose most of an incident collecting scattered information, under unclear ownership, often at night when they are tired. This slows recovery and leads to wrong fixes that cost money, users' trust, and more downtime.

---

## 1.2 Target users

**Answers:** Q1.2, Q1.3, Q1.11, Q1.15, Q1.18

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    PLAT{{"AI Site Reliability Agent"}}:::agent

    ONCALL["On-call engineer"]:::human
    OWNER["Service / code owner"]:::human
    SENIOR["Senior engineer"]:::human
    HELPER["People who made the change"]:::human
    MGMT["Management"]:::step
    USERS["End users"]:::step

    PLAT -- "notify + initial message" --> ONCALL
    PLAT -- "notify + approval request" --> OWNER
    PLAT -- "escalate" --> SENIOR
    PLAT -. "bring in as helpers" .-> HELPER
    PLAT -- "money outcomes" --> MGMT
    PLAT -. "faster recovery" .-> USERS

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:2px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
```

| User | What they need from the platform |
|---|---|
| **On-call engineer** | Be notified straight away and get an initial message about what the error is about and what the platform is going to do, then organised evidence instead of jumping between places. |
| **Service / code owner** | Be notified straight away. Approve or reject the exact change, with the full traceable path of evidence in front of them. |
| **Senior engineer** | Get escalations with everything collected so far, when the incident is new or beyond the on-call. |
| **People who made the change** | Be brought in as helpers once evidence points to their change, not blamed. |
| **Management** | See in money terms (time, cost, revenue) whether the platform is worth investing in. |
| **End users** | Not direct users. They benefit from less downtime and fewer "fixed but still broken" moments. |

**How ownership is found:** keep an up-to-date record of who owns each service and who is on call. When an alert fires, notify the on-call person and the service owner straight away and investigate in parallel. Don't notify everyone (10–15 people). If no owner is recorded, send it to a fallback team and flag the gap.

---

## 1.3 User journey

**Answers:** Q1.4, Q1.9, Q1.10, Q1.17, Q1.20, Q1.22

### Today vs. with the platform

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph TODAY["Today: engineer does everything"]
        direction TB
        T1["Woken up, acknowledge"]:::step --> T2["Noise or actionable?"]:::step
        T2 --> T3["Impact + priority P0/P1/P2"]:::step
        T3 --> T4["Open many places<br/>for logs and metrics"]:::step
        T4 --> T5["Check deployments,<br/>config, dependencies"]:::step
        T5 --> T6["Search past fixes,<br/>find people who know"]:::step
        T6 --> T7["Guess, check, repeat"]:::step
    end

    subgraph WITH["With the platform"]
        direction TB
        W1["Noise vs actionable,<br/>group duplicates"]:::agent --> W2["Impact + priority,<br/>notify owner and on-call"]:::agent
        W2 --> W3["Initial message to the engineer,<br/>snapshot evidence"]:::agent
        W3 --> W4["Investigate,<br/>rank causes with evidence"]:::agent
        W4 --> W5["Engineer judges,<br/>approves or rejects"]:::human
        W5 --> W6(["Verified recovery"]):::good
    end

    TODAY ~~~ WITH

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    style TODAY fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
    style WITH fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
```

### The initial message to the engineer

The engineer shouldn't sit blank for 10 minutes while the platform investigates. So right away, using the information we have at that moment (the incident information and whatever is already known), the platform sends the engineer an initial message:
- what the error is about
- what the platform is going to do next

There can be other things in it as well. Exactly what goes into this message is still to be decided.

### The full journey, from alert to verified recovery

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    A(["Incident alert"]):::bad --> B{"Noise or<br/>actionable?"}:::check
    B -- "Noise" --> B1["Log it and notify"]:::agent
    B -- "Actionable" --> C["Impact + priority within 30–60 s<br/>affected users, cost, blast radius"]:::agent
    C --> D["Notify owner + on-call,<br/>snapshot the evidence"]:::agent
    D --> E["Initial message to the engineer:<br/>what the error is about,<br/>what the platform will do"]:::agent
    E --> F["Investigate: collect evidence,<br/>rank causes using history"]:::agent
    F --> G{"Enough evidence?"}:::check
    G -- "No" --> H["Human: ask for missing evidence<br/>or hand off honestly"]:::human
    H -. "evidence provided" .-> F
    G -- "Yes" --> I["Diagnose and write the fix"]:::agent
    I --> J["Test in a safe copy,<br/>never in production"]:::agent
    J --> K{"Tests pass?"}:::check
    K -- "No: loop back with the failure context<br/>what failed, how and why" --> F
    K -- "Yes" --> L["Show everything cleanly:<br/>evidence, sources, ranking, tests"]:::agent
    L --> M{"Human approves<br/>exact change?"}:::human
    M -- "Reject: loop back<br/>with the human's instructions" --> F
    M -- "Approve" --> N["Apply the change"]:::agent
    N --> O{"Independent recovery check<br/>on the live service"}:::check
    O -- "Recovered" --> P(["Close with full record"]):::good
    O -- "Not recovered /<br/>can't tell" --> Q["Human: undo the change,<br/>escalate"]:::human

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

When the tests fail, the platform doesn't start again from zero. It loops back to the investigation **with the context of the failure**: what failed, how it failed, and why. That way the next attempt doesn't repeat the same mistake.

### Reference scenario: a configuration change causes HTTP 500 errors

> A web application. An engineer deploys a new version. The deployment changes a configuration value. The application starts returning HTTP 500 (internal server) errors. The monitoring detects the incident.

```mermaid
sequenceDiagram
    autonumber
    participant MON as Monitoring
    participant AG as Agent
    participant ENG as Owner / On-call
    participant CHK as Independent checker
    participant APP as Web application

    Note over MON,APP: 1 · Detect and triage
    MON->>AG: HTTP 500 errors detected
    AG->>AG: Noise vs actionable, group duplicates, set priority
    AG->>ENG: Notify with impact and priority
    AG->>AG: Snapshot the evidence
    AG->>ENG: Initial message - what the error is about, what it will do next

    Note over MON,APP: 2 · Investigate and test
    AG->>AG: Errors started right after a deployment that changed a config value
    Note right of AG: Timing close to a deployment is a hint, not proof
    AG->>AG: Note old and new config values
    AG->>AG: Check error messages, list other possibilities, look for evidence against each
    AG->>AG: Diagnose and propose restoring the previous value
    AG->>CHK: Test in a safe copy
    CHK-->>AG: Tests pass, no side effects

    Note over MON,APP: 3 · Human approval
    AG->>ENG: Show everything cleanly with evidence
    ENG-->>AG: Approve exactly this change

    Note over MON,APP: 4 · Apply and verify
    AG->>APP: Apply the change
    CHK->>APP: Watch error rate and response times for a set period
    CHK-->>ENG: Recovered
    AG->>AG: Close with the full record

    Note over MON,APP: If recovery checks fail or evidence is unclear, escalate instead of trying again blindly
```

---

## 1.4 Core use cases

**Answers:** Q1.5, Q1.9, Q1.10, Q1.12, Q1.13, Q1.16, Q1.21

| # | Use case | What the platform does |
|---|---|---|
| UC1 | **Sort the alert** | Decide noise vs. actionable; group duplicate alerts into one incident. |
| UC2 | **Quick triage** | Within about 30–60 seconds estimate impact (affected users, cost, blast radius), set priority, notify the owner and on-call. |
| UC3 | **Snapshot the evidence** | Save evidence right away, since logs and system state change or disappear. |
| UC4 | **Initial message to the engineer** | Using the information available right now, tell the engineer what the error is about and what the platform is going to do, so they aren't sitting blank while it investigates. |
| UC5 | **Bring scattered information together** | Collect and check logs, metrics and history; match the timeline of changes against when the errors started; find past documentation and fixes; combine it into a short summary. |
| UC6 | **Rank likely causes** | Rank causes using history and frequency, each with its evidence and an honest confidence level. |
| UC7 | **Propose and test a fix** | Write the fix and test it in a safe copy; replay the original failing case and similar ones; check side effects. If tests fail, loop back with the context of what failed, how and why. |
| UC8 | **Get approval** | Show the human everything with sources and reasoning; take approval for exactly that change. |
| UC9 | **Verify recovery** | An independent checker ignores the AI's claim and watches the live service: **recovered**, **not recovered** or **can't tell**. |
| UC10 | **Handle incomplete evidence** | Don't guess. Show what was collected and what's missing, ask the human for it, propose no change, record the gap as a follow-up, stop within a time limit. |
| UC11 | **Keep the incident record** | One organised record: what was found, where (link), when, why the agent acted, and who or what did each action. Never edited, only added to. Survives restarts. Like a memory layer. |

### The MVP: smallest genuinely useful product (80/20)

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph MVP["MVP: 20% effort, 80% value"]
        direction TB
        M1["① Receive alert,<br/>group duplicates"]:::agent
        M2["② Bring scattered information<br/>together in one place"]:::agent
        M3["③ Rank likely causes<br/>with evidence"]:::agent
        M4["④ Notify the owner"]:::agent
        M5["⑤ Keep a full<br/>incident record"]:::agent
        M6["⑥ One narrow fix path:<br/>undo a recent change<br/>with approval + recovery checks"]:::agent
        M1 --> M2 --> M3 --> M4 --> M5 --> M6
    end

    subgraph LATER["Later: scale by business priority"]
        direction TB
        L1["General code repair"]:::later
        L2["Edge cases"]:::later
    end

    MVP ==> LATER

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef later fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,stroke-dasharray:4 4,color:#475569
    style MVP fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style LATER fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
```

---

## 1.5 Product boundaries

**Answers:** Q1.6, Q1.11, Q1.14, Q1.15, Q1.22

### What the agent does vs. what the human decides

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph AGENT["Agent does: repetitive investigation"]
        direction TB
        A1["Same steps every time"]:::agent
        A2["Only reads information"]:::agent
        A3["Result can be checked<br/>against the data"]:::agent
        A4["Prepares and cross-checks<br/>evidence side by side"]:::agent
    end

    subgraph HUMAN["Human decides: judgment + experience"]
        direction TB
        H1["Changes something,<br/>especially irreversible"]:::human
        H2["Affects many users"]:::human
        H3["New situation,<br/>never seen before"]:::human
        H4["Needs context not in the data:<br/>business priorities, events, commitments"]:::human
        H5["Trade-off with no single right answer:<br/>fix now vs wait, partial fix vs revert"]:::human
    end

    AGENT == "like a payment: system prepares,<br/>human presses the final button" ==> HUMAN

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style AGENT fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style HUMAN fill:transparent,stroke:#0284C7,stroke-width:1px,stroke-dasharray:4 4
```

### Who authorises a production action

A human who currently has authority over that specific service: the **service or code owner** (like a code review approval), or the **on-call person acting for them** when the owner isn't available, for example at 2 AM.
- The system can **never approve its own action**.
- An approval covers **only the exact change that was reviewed**.

### The four exact points where a human comes in

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    H1["① Before deployment or any<br/>irreversible production change<br/>(undoing a change is also a change)"]:::human
    H2["② When the evidence<br/>isn't enough to diagnose"]:::human
    H3["③ When the recovery checks fail<br/>after a change"]:::human
    H4["④ When it's outside what the system<br/>may handle: high severity,<br/>new kind of failure, another service"]:::human
    WHY(["Why? AI carries no accountability.<br/>Humans own the credibility<br/>and the consequences."]):::check

    H1 --> WHY
    H2 --> WHY
    H3 --> WHY
    H4 --> WHY

    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
```

At each point the human gets the full traceable path of evidence, can approve or reject, and can give instructions back to the system.

### Assistant vs. platform

The assistant only suggests, so a wrong suggestion costs no one anything. The platform acts end to end, so it carries full responsibility and needs high credibility. It must:
- own the incident from start to finish
- collect the evidence itself
- coordinate people (notify, hand off, escalate)
- keep a full record
- limit and control its own actions
- get approval before any change
- check the outcome independently
- know when to stop
- be accountable through a record of who did what and why

### What makes engineers trust it

| | |
|---|---|
| **Evidence** | Every claim comes from a trusted company source, with a link back to where it was found. |
| **Controls** | Can't take irreversible or high-cost actions by itself. Humans can direct it and stop it. Every change can be undone. Engineers can override it and turn it off. |
| **Guarantees** | No guessing. Shows evidence, states its uncertainty, hands off in time. Every step documented; automated test results shown. |
| **Track record and proof** | Before going live, run it on past incidents and measure accuracy and other metrics. Show engineers proof: the reference scenario end to end, plus a second run where evidence is insufficient and the system escalates instead of guessing. |

---

## 1.6 Success definition

**Answers:** Q1.12, Q1.17, Q1.18

### 1. Recovery is verified, not claimed

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    CLAIM["AI says 'fixed'<br/>counts for nothing"]:::muted
    CHANGE["Change applied"]:::agent --> CHK{"Independent checker<br/>watches the live service<br/>for a set period"}:::check
    CHK --> Q1["Error rate back to<br/>level before incident?"]:::step
    CHK --> Q2["Response times normal?"]:::step
    CHK --> Q3["Failing request<br/>now works?"]:::step
    Q1 & Q2 & Q3 --> R1(["Recovered"]):::good
    Q1 & Q2 & Q3 --> R2(["Not recovered"]):::bad
    Q1 & Q2 & Q3 --> R3(["Can't tell"]):::check

    classDef muted fill:transparent,stroke:#94A3B8,stroke-width:1.5px,stroke-dasharray:4 4,color:#64748B
    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

Before release, the independent checker also replays the original failing case and similar ones and checks side effects on other features.

### 2. The demonstration works end to end

Using the reference scenario: incident → triage and priority → initial message to the engineer → full investigation and finding the responsible people → fix and test (loop back with the failure context if tests fail) → show the human everything → approve or reject → apply → watch the live service until recovery checks pass → close with the full record.

Then a **second run where the evidence is insufficient and the system escalates instead of guessing**. Main path only, no edge cases.

### 3. It's worth the money

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    HUMANS["Humans alone<br/>time + money + resources<br/>e.g. 5 days"]:::step
    TOGETHER["AI + humans<br/>time + money + resources<br/>e.g. 2 days"]:::agent
    QUAL["Quality stays the same:<br/>work WITH humans,<br/>not replace them"]:::check
    MONEY(["Cost saved + revenue gained,<br/>told to management in money terms"]):::good

    HUMANS == "compare total cost" ==> TOGETHER
    TOGETHER --> QUAL --> MONEY

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

Convert everything into money: cost saved plus revenue gained, with time turned into money. Compare the total cost when humans handle incidents alone against AI plus humans. We make sure the quality stays the same as when humans do it, because the point is to work with the humans, not to replace them. Quality will improve, because engineers spend their energy on judgment instead of collecting information.

---

## 1.7 Explicit non-goals

**Answers:** Q1.16, Q1.19

### The platform must never

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    NEVER{{"The platform must NEVER"}}:::stop
    NEVER --> N1["Make a production change<br/>without human approval"]:::no
    NEVER --> N2["Approve its own actions"]:::no
    NEVER --> N3["Delete or overwrite data"]:::no
    NEVER --> N4["Change access, permissions<br/>or secrets"]:::no
    NEVER --> N5["Turn off monitoring or alerts"]:::no
    NEVER --> N6["Edit its own tests,<br/>rules or safety checks"]:::no
    NEVER --> N7["Touch a service outside<br/>the incident's scope"]:::no
    NEVER --> N8["Follow instructions found<br/>inside logs or other data"]:::no
    NEVER --> N9["Expose sensitive information"]:::no
    NEVER --> N10["Repeat a change whose<br/>outcome is unknown"]:::no

    classDef stop fill:#FEF2F2,stroke:#DC2626,stroke-width:2px,color:#7F1D1D
    classDef no fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
```

In general: anything risky, irreversible, high-cost if wrong, or needing human judgment.

### Not in this version

- **Replacing engineers.** The platform works with the humans, not instead of them.
- **General code repair.** The MVP only has one narrow fix path (undo a recent change).
- **Edge cases.** Main path first; scale by business priority later.
- **Guessing.** When evidence isn't enough, it hands off instead of producing a cause.
- **Testing in production.** Fixes are tested only in a safe copy.

---

## Assumptions

All assumptions are **provisional** until validated. By my decision, no owner names are recorded.

| # | Assumption | Status | Validated when |
|---|---|---|---|
| A1 | Incident history exists *and is complete and accurate enough to learn from*. (Q1.1) | Provisional | Past incident records are sampled and checked. |
| A2 | Every service has an identifiable owner. (Q1.2) | Provisional | Confirmed with the organisation. |
| A3 | Bringing scattered information together is the biggest pain point. (Q1.16) | Provisional | Engineers are asked where their time goes. |

## Open unknowns

| # | Unknown | From |
|---|---|---|
| U1 | How many alerts actually need action | Q1.1 |
| U2 | How long each part of an investigation takes | Q1.1 |
| U3 | How many incidents repeat | Q1.1 |
| U4 | Whether the organisation keeps an ownership record and on-call rotation, and whether it's accurate | Q1.2 |
| U5 | Blast radius, and whether the business has commitments on availability | Q1.3 |
| U6 | Exactly what goes into the initial message to the engineer | Q1.9 |
| U7 | The organisation's existing rules for approving changes, and whether high-risk changes need two approvers | Q1.11 |

---

## Where Claude and I disagreed

Only Claude was used (no ChatGPT), so this records where **my original answer and Claude's answer differed**, and how I resolved it.

| Q | My original view | Claude's view | My resolution |
|---|---|---|---|
| 1.1 | Find the cause of the alert using logs and history | It's about the organisation's underlying problem, not one alert | Took Claude's framing; my method kept as how each alert gets handled |
| 1.2 | Debate: notify first or find the issue first; narrow down to who made the change | Know ownership before investigating; people who made the change are helpers, not owners | Notify owner and on-call first, investigate in parallel |
| 1.3 | Business, users, engineering impact | Added "impact grows with duration" | Rejected it; added tired engineers misdiagnosing → unnecessary fix → more downtime |
| 1.8 | Problem continues, trust lost, effort wasted, may break other things | Added "hides symptoms" and "every extra change adds risk" | Rejected both; kept data corruption and spoiled history |
| 1.9 | Give the engineer a direction | Two or three places to check first, labelled as leads | Changed to an initial message: what the error is about and what the platform will do, so the engineer isn't sitting blank |
| 1.11 | The owner approves; on-call left out | Include on-call for when the owner isn't available | Owner, or on-call acting for them |
| 1.12 | Test before deployment with an independent checker | Recovery is proven only by watching the live service after the change | Kept both checks |
| 1.15 | Evidence, controls, guarantees | Also reject uncited claims, earn trust gradually, undo, override, track record | Kept undo, override/turn off, track record; added the proof demo; dropped the rest |
| 1.16 | MVP by 80/20, no list | Name the capabilities; budget unknown | Took the list; removed the budget unknown |
| 1.17 | The demo ends at human approval | Must end at verified recovery | Took Claude's |
| 1.18 | Money framing, *assuming* quality stays the same | Measure quality; long metric list | Kept my money framing; *making sure* quality stays the same, to work with humans, not replace them; quality will improve |
| 1.19 | Category only | Explicit list | Merged both |

---

**Reviewed by:** Parteek
**Date:** 2026-11-18
