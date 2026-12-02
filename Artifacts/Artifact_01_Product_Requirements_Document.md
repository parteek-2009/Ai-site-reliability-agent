# Product Requirements Document

### AI Site Reliability Agent · Layer 1 — Problem Discovery

> **What problem are we actually solving?**

---

## 1.1 Problem statement

The organisation runs many services and engineers keep getting alerts. The real problem is not one alert. It's how alerts are handled today:

- many alerts are just **noise**
- the information needed is **scattered in many places** (logs, metrics, code, deployments and configuration changes, dependencies, environment differences, past incidents)
- if it's not clear who should handle an alert, people either wait for someone else to act or several jump in at once
- the **same failures keep coming back**
- most of the time goes into **collecting information and jumping between places, not actually thinking**

Before an engineer even finds the cause, they get woken up, decide noise vs. actionable, set the severity (High/Mid/Low), tell others, collect logs from many places, check recent deployments and configuration changes, check dependencies, look through past documentation and fixes, find other people who know the system, and make guesses until something fits.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    ALERT(["Alert fires"]):::bad

    subgraph PAIN["Why it takes so long today"]
        direction TB
        P1["Many alerts are just noise"]:::step
        P2["Information scattered in many places"]:::step
        P3["Not clear who should handle it"]:::step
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
| **Business** | Money and reputation (credibility) loss. Depends on what broke: payment failing is worse than cart failing. If a shared dependency goes down, every service using it breaks at once, so the loss is much bigger. Contract penalties (money paid back to customers when the company breaks its promise of how long the service stays up) and support load from users complaining. On an e-commerce platform: if payment fails, customers can't buy and will go to another platform to buy that same thing, so the company loses sales directly and may users in future prefer that platform more just due to one purchase because they got good experience or if they like something from platform so its about that thing as well so long term thing is also getting compromised. If only the cart fails, people can still browse and come back later because we can assure them that come back after this time or suggest them an alternative method like direct buy without adding to cart if it supports, so the loss is there but it is smaller. If the shared database goes down, search, cart and payment all stop together and no one can buy anything. Customers flood support with complaints, and sellers on the platform can ask for penalties if the contract promised them a set uptime. |
| **Users** | They can't use the service. How much it hurts depends on how often they use it and how critical it is for them. 2 AM for us can be peak hours for users in another region. On an e-commerce platform: a user can't place an order, or gets charged but the order doesn't show. During a big sale this hurts more, because users may lose the deal and buy from another site instead. If our 2 AM is daytime for users in another country, they are shopping right then and hit the error. |
| **Engineering** | Someone has to wake up and fix it; there's no alternative. Fewer people are available, so escalation is slower. Tired engineers can misdiagnose, apply an unnecessary fix or create more problems, which means more time and more downtime. |

### Why a wrong fix is dangerous

- The original problem continues, so the outage lasts longer.
- Users who were told it's fixed hit the error again, which badly hurts trust.
- The engineering effort is wasted.
- At worst it breaks something that was working, which is worse than not fixing at all.
- It can damage or corrupt data.

---

## 1.2 Target users

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    PLAT{{"AI Site Reliability Agent"}}:::agent

    ONCALL["On-call engineer"]:::human
    OWNER["Service / code owner"]:::human
    SENIOR["Senior engineer"]:::human
    MGMT["Management"]:::step
    USERS["End users"]:::step

    PLAT --> ONCALL
    PLAT --> OWNER
    PLAT --> SENIOR
    PLAT --> MGMT
    PLAT -.-> USERS

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:2px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
```

| User | What they need from the platform |
|---|---|
| **On-call engineer** | Be notified straight away with an initial message (what the error is about and what the platform will do, from the alert alone, before investigation), then start working right away. |
| **Service / code owner** | Be notified straight away. Approve or reject the exact change, seeing everything the platform did, with its reasoning and sources. |
| **Senior engineer** | Get escalations with everything collected so far when the incident is new, or when only they have the authority to approve the change. |
| **Management** | See in money terms (time, cost, revenue) whether the platform is worth investing in. |
| **End users** | Not direct users. They benefit from less downtime and fewer "fixed but still broken" moments. |

**How ownership is found:** keep an up-to-date record of who owns each service and who is on call. When an alert fires, notify the on-call person and the service owner straight away and investigate in parallel. Don't notify everyone (10–15 people). For now, we assume this record exists and is accurate.

---

## 1.3 User journey

### What the engineer does today

1. Wake up → Acknowledge the alert.
2. Quickly check the alert and dashboards → Is it real, noise, or already part of an existing incident?
3. Assess the impact and severity → High/Mid/Low, based mainly on customer/business impact.
4. Inform the team / escalate if necessary.
5. Check recent changes → deployments, configuration, feature flags, infrastructure, dependencies, etc. To see whether a change is the likely cause, look not only at the timing but also at the logs, metrics by version, which services are failing, and traces.
6. Look for an immediate mitigation (e.g. roll back). Decide between rolling back now or keeping it running and fixing forward, based on four factors: severity / damage, how easy and safe the rollback is, how quick the fix could be, and what else was in the deploy.
   - If rolling back → apply it and check whether the impact decreases.
   - If fixing forward, or no mitigation is available → continue investigating.
7. Check previous/similar incidents for clues.
8. Investigate using logs, metrics, traces, dashboards, documentation, and dependencies. These were already looked at in step 5, but they answer a different question: step 5 asks "is the change the likely cause?", step 8 asks "what exactly is wrong?"
9. Form a hypothesis → test it → confirm/reject it → repeat.
10. Once enough is understood, mitigate/recover the service if it hasn't already been recovered because it can only be mitigated by knowing the cause first. Decide between rolling back or fixing forward using the four factors (severity / damage, how easy and safe the rollback is, how quick the fix could be, what else was in the deploy). Skip this if fix forward was already chosen in step 6.
11. Determine the permanent fix → develop it → test it in a non-production environment.
12. Deploy the fix to production using the appropriate change/release process.
13. Monitor production → verify that the problem is actually gone and the service is stable.
14. Resolve/close the incident → document the important timeline, cause, actions, and follow-up items.

**Throughout steps 5–10:** ask for help/escalate when stuck, when another team's service is involved, or when the incident is too large for one person.
**If additional alerts arrive:** first determine whether they're symptoms of the same incident; if so, handle them as part of the existing incident rather than starting a separate investigation.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    T1["① Wake up,<br/>acknowledge the alert"]:::step --> T2{"② Quickly check the alert<br/>and dashboards: real, noise,<br/>or part of an existing incident?"}:::step
    T2 -- "Part of an existing incident" --> D1["Handle it as part of that<br/>incident, don't start a<br/>separate investigation"]:::side
    T2 -- "Real" --> T3["③ Assess the impact and severity:<br/>High / Mid / Low, mainly by<br/>customer / business impact"]:::step
    T3 --> T4["④ Inform the team /<br/>escalate if necessary"]:::step
    T4 --> T5["⑤ Check recent changes: deployments,<br/>configuration, feature flags,<br/>infrastructure, dependencies.<br/>Likely cause? Timing, logs, metrics<br/>by version, failing services, traces"]:::step
    T5 --> T6{"⑥ Roll back or fix forward?<br/>Severity, rollback safety,<br/>fix speed, what else in the deploy"}:::step
    T6 -- "Roll back" --> M1["Apply it and check whether<br/>the impact decreases"]:::step
    T6 -- "Fix forward / none" --> T7
    M1 --> T7["⑦ Check previous / similar<br/>incidents for clues"]:::step
    T7 --> T8["⑧ Investigate: logs, metrics, traces,<br/>dashboards, documentation,<br/>dependencies"]:::step
    T8 --> T9["⑨ Form a hypothesis, test it,<br/>confirm or reject it, repeat"]:::step
    T9 --> T10["⑩ Once enough is understood:<br/>mitigate / recover the service<br/>if not already recovered"]:::step
    T10 --> T11["⑪ Determine the permanent fix,<br/>develop it, test it in a<br/>non-production environment"]:::step
    T11 --> T12["⑫ Deploy the fix to production<br/>using the change / release process"]:::step
    T12 --> T13["⑬ Monitor production: problem<br/>actually gone, service stable"]:::step
    T13 --> T14["⑭ Resolve / close the incident:<br/>document timeline, cause,<br/>actions, follow-up items"]:::step

    HELP["Ask for help / escalate any time in ⑤–⑩:<br/>stuck, another team's service,<br/>or too large for one person"]:::side
    T5 -.- HELP
    T10 -.- HELP

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef side fill:transparent,stroke:#94A3B8,stroke-width:1.5px,stroke-dasharray:4 4,color:#64748B
```

**About the order:** in real incidents, some of these steps can be done in a different order. It's not a fixed rule. For example, an engineer may check the logs first. This is the order that usually happens, and it makes sense: it's the right approach for an SRE and the efficient one.

### The initial message to the engineer

The engineer shouldn't sit blank for 10 minutes while the platform investigates. So right away, using the information we have at that moment (the incident information and whatever is already known), the platform sends the engineer an initial message:
- what the error is about
- what the platform is going to do next

### What the platform does: general version

1. Alert received.
2. Check the alert and dashboards → is it real, noise, or already part of an existing incident?
   - Part of an existing incident → group it into that incident.
   - Noise → log it with the reason, notify the team, stop.
   - Real → snapshot the evidence (logs, metrics, settings, recent deployments, saved as they are).
3. Assess the impact and severity → High/Mid/Low, based mainly on customer/business impact.
4. Inform the team → wake up the on-call and send the initial message (what the error is about and what the platform will do). Escalate if necessary.
5. Check recent changes → deployments, configuration, feature flags, infrastructure, dependencies. To see whether a change is the likely cause, look not only at the timing but also at the logs, metrics by version, which services are failing, and traces.
6. Look for an immediate mitigation (e.g. roll back). The platform shows the human the facts for this incident on four factors: severity / damage, how easy and safe the rollback is, how quick the fix could be, and what else was in the deploy, and suggests rolling back or fixing forward. The human decides.
   - If rolling back → apply it → check whether the impact decreases.
   - If fixing forward, or no mitigation is available → continue investigating.
7. Check previous/similar incidents for clues.
8. Investigate using logs, metrics, traces, dashboards, documentation and dependencies. These were already looked at in step 5, but they answer a different question: step 5 asks "is the change the likely cause?", step 8 asks "what exactly is wrong?"
9. Form a hypothesis → test it in a safe copy → confirm/reject it → repeat.
10. Once the cause is known, if the service hasn't already been recovered and fix forward wasn't chosen in step 6: the platform shows the four factors, suggests rolling back or fixing forward, and the human decides → if mitigating: apply → check.
11. Determine the permanent fix → write it → test it in a safe copy → repeat until the tests pass.
12. Human approves the exact change (seeing everything the platform did, with reasoning and sources) → apply it to production.
13. Independent check on production → is the problem actually gone and the service stable?
14. Close the incident with the full record: timeline, cause, actions and follow-up items. The record is kept from step 1, not written at the end.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    G1(["① Alert received"]):::bad
    G1 --> G2{"② Check the alert and dashboards:<br/>real, noise, or part of<br/>an existing incident?"}:::check
    G2 -- "Existing incident" --> DUP["Group it into<br/>that incident"]:::agent
    G2 -- "Noise" --> N1["Log it with the reason,<br/>notify the team, stop"]:::agent
    G2 -- "Real" --> SNAP["Snapshot the evidence:<br/>logs, metrics, settings,<br/>recent deployments, as they are"]:::agent
    SNAP --> G3["③ Assess the impact and severity:<br/>High / Mid / Low, mainly by<br/>customer / business impact"]:::agent
    G3 --> G4["④ Inform the team, wake up the on-call,<br/>send the initial message,<br/>escalate if necessary"]:::agent
    G4 --> G5["⑤ Check recent changes: deployments,<br/>configuration, feature flags,<br/>infrastructure, dependencies.<br/>Likely cause? Timing, logs, metrics<br/>by version, failing services, traces"]:::agent
    G5 --> G6{"⑥ Immediate mitigation<br/>(e.g. roll back) available?"}:::check
    G6 -- "Yes" --> F6["Platform shows the 4 factors:<br/>severity, rollback safety,<br/>fix speed, what else in the deploy.<br/>Suggests roll back or fix forward"]:::agent
    F6 --> M1{"Human decides"}:::human
    M1 -- "Roll back" --> M2["Apply it, check whether<br/>the impact decreases"]:::agent
    M1 -- "Fix forward" --> G7
    G6 -- "No" --> G7
    M2 --> G7["⑦ Check previous / similar<br/>incidents for clues"]:::agent
    G7 --> G8["⑧ Investigate: logs, metrics, traces,<br/>dashboards, documentation,<br/>dependencies"]:::agent
    G8 --> G9["⑨ Form a hypothesis, test it in a<br/>safe copy, confirm or reject it, repeat"]:::check
    G9 --> G10{"⑩ Cause known:<br/>already recovered, or<br/>fix forward chosen in ⑥?"}:::check
    G10 -- "No" --> R1{"Platform shows the 4 factors,<br/>human decides"}:::human
    R1 -- "Mitigate" --> R2["Mitigate / recover the service,<br/>then check"]:::agent
    R1 -- "Fix forward" --> G11
    G10 -- "Yes" --> G11
    R2 --> G11["⑪ Determine the permanent fix, write it,<br/>test it in a safe copy,<br/>repeat until the tests pass"]:::check
    G11 --> G12{"⑫ Human approves the exact change,<br/>seeing everything the platform did,<br/>with reasoning and sources"}:::human
    G12 --> G12A["Apply it to production"]:::agent
    G12A --> G13["⑬ Independent check on production:<br/>problem actually gone,<br/>service stable?"]:::check
    G13 --> G14(["⑭ Close the incident with the full record:<br/>timeline, cause, actions, follow-up items"]):::good

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    classDef side fill:transparent,stroke:#94A3B8,stroke-width:1.5px,stroke-dasharray:4 4,color:#64748B
```

### Reference scenario: a configuration change causes HTTP 500 errors

> A web application. An engineer deploys a new version. The deployment changes a configuration value. The application starts returning HTTP 500 (internal server) errors. The monitoring detects the incident.

1. Alert received: the web application is returning HTTP 500 errors.
2. Real, noise, or existing incident? The dashboard shows the errors are real and continuing, and it's not part of an open incident. → Snapshot the evidence: logs, error rate, configuration values, last deployment.
3. Impact and severity: many requests are failing on the main application users depend on → severity set (for example Mid).
4. Notify the team, wake up the on-call, send the initial message.
5. Recent changes: a new version was deployed just before the errors started, and it changed one configuration value. The logs show the errors come only from the new version, and only this service is failing.
6. Immediate mitigation: the change clearly matches the error. The platform shows the four factors: severity Mid, rollback is safe (no database changes), fix time unclear (cause not confirmed yet), nothing urgent in the deploy → suggests rolling back → human decides to roll back → roll back to the previous version → the errors stop.
7. Previous incidents: check for similar configuration mistakes before.
8. Investigate: the logs link the errors to the changed configuration value.
9. Hypothesis: the new configuration value is wrong → test it in a safe copy: the new value fails and the old value works → confirmed.
10. Mitigate: already done by the rollback in step 6, so skipped.
11. Permanent fix: put the correct value into the new version → test it in a safe copy → the failing request works and nothing else breaks.
12. Human approves the exact change → the fixed new version is deployed to production.
13. Independent check: error rate and response times are back to normal, with no new errors.
14. Close the incident with the full record.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    S1(["① Alert: the web application<br/>is returning HTTP 500 errors"]):::bad
    S1 --> S2["② Real, noise, or existing incident?<br/>Real: errors continuing,<br/>not part of an open incident"]:::check
    S2 --> SNAP["Snapshot the evidence:<br/>logs, error rate, configuration<br/>values, last deployment"]:::agent
    SNAP --> S3["③ Impact and severity: many requests<br/>failing on the main application<br/>→ severity set (for example Mid)"]:::agent
    S3 --> S4["④ Notify the team, wake up the on-call,<br/>send the initial message"]:::agent
    S4 --> S5["⑤ Recent changes: a new version deployed<br/>just before the errors started,<br/>it changed one configuration value.<br/>Errors only from the new version"]:::agent
    S5 --> S6{"⑥ Mid severity, rollback safe,<br/>fix time unclear, nothing urgent<br/>in the deploy. Human decides:<br/>roll back"}:::human
    S6 --> S6A["Roll back to the previous version:<br/>the errors stop"]:::agent
    S6A --> S7["⑦ Previous incidents: check for<br/>similar configuration mistakes"]:::agent
    S7 --> S8["⑧ Investigate: the logs link<br/>the errors to the changed<br/>configuration value"]:::agent
    S8 --> S9["⑨ Hypothesis: the new value is wrong.<br/>Safe copy: new value fails,<br/>old value works → confirmed"]:::check
    S9 --> S10["⑩ Mitigate: already done by<br/>the rollback in ⑥, so skipped"]:::side
    S10 --> S11["⑪ Permanent fix: correct value in the<br/>new version. Safe copy: failing request<br/>works, nothing else breaks"]:::check
    S11 --> S12{"⑫ Human approves<br/>the exact change"}:::human
    S12 --> S12A["Fixed new version<br/>deployed to production"]:::agent
    S12A --> S13["⑬ Independent check: error rate and<br/>response times back to normal,<br/>no new errors"]:::check
    S13 --> S14(["⑭ Close the incident<br/>with the full record"]):::good

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    classDef side fill:transparent,stroke:#94A3B8,stroke-width:1.5px,stroke-dasharray:4 4,color:#64748B
```

---

## 1.4 Core use cases

| # | Use case | What the platform does |
|---|---|---|
| UC1 | **Sort the alert** | Check the alert and dashboards (and the history of noise for that alert): is it real, noise, or already part of an existing incident? If it's part of an existing incident, group it into that incident. If it's noise, log it with the reason, notify the team and stop. |
| UC2 | **Snapshot the evidence** | As soon as the alert is real, save the evidence as it is (logs, metrics, settings, recent deployments), since it can change or disappear. |
| UC3 | **Assess impact and severity** | Quickly estimate the impact (affected users, cost, blast radius (how much else breaks along with it)), using the dashboard and how important the service is. Set the severity (High/Mid/Low), based mainly on customer/business impact. |
| UC4 | **Notify with the initial message** | Notify the owning team and wake up the on-call engineer, with an initial message: what the error is about and what the platform is going to do, using only what the alert shows before any investigation. Escalate if necessary. |
| UC5 | **Check recent changes** | Check recent deployments, configuration, feature flags, infrastructure and dependencies, and match when they changed against when the errors started. Also check the logs, metrics by version, which services are failing, and traces, to see whether a change is the likely cause. |
| UC6 | **Bring scattered information together** | Check previous/similar incidents for clues, then investigate the logs, metrics, traces, dashboards, documentation and dependencies. Combine everything into a short summary. The same data was used in UC5 to find the likely cause; here it is used to find what exactly is wrong. |
| UC7 | **Form a hypothesis** | Use the evidence and the history to form the most likely cause, with its evidence and an honest confidence level. |
| UC8 | **Test the hypothesis** | Test it in a safe copy, confirm or reject it, and repeat until the cause is known. |
| UC9 | **Reduce the damage** | Right after checking recent changes, look for an immediate mitigation (e.g. roll back). Show the human the facts on four factors (severity / damage, how easy and safe the rollback is, how quick the fix could be, what else was in the deploy) and suggest rolling back or fixing forward. The human decides. If rolling back, apply it and check whether the impact decreases. If not, keep investigating, and once the cause is known, if the service isn't already recovered and fix forward wasn't chosen earlier, show the four factors again and let the human decide; if mitigating, apply it after human approval, then check. |
| UC10 | **Write and test the permanent fix** | Determine the permanent fix, write it, and test it in a safe copy: replay the original failing case and check that nothing else breaks. Repeat until the tests pass. |
| UC11 | **Get approval** | Show the human everything the platform did, with reasoning and sources, and take approval for exactly that change. |
| UC12 | **Apply and verify recovery** | Apply the approved fix to production. An independent checker ignores the AI's claim and watches the live service: recovered, not recovered or can't tell. Keep monitoring for a set time. |
| UC13 | **Handle incomplete evidence** | Don't guess. Show what was collected and what's missing, ask the human for it, propose no change, record the gap as a follow-up, and stop within a time limit. |
| UC14 | **Keep the incident record** | One organised record: what was found, where (link), when, why the agent acted, and who or what did each action. Never edited, only added to. Survives restarts. Like a memory layer. Kept from the first step, not written at the end. When the incident is closed, the record has the timeline, cause, actions and follow-up items. |

### The MVP: smallest genuinely useful product (80/20)

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph MVP["MVP: 20% effort, 80% value"]
        direction TB
        M0["① Sort the alert:<br/>noise vs actionable,<br/>group duplicates"]:::agent
        M1["② Find the evidence<br/>from scattered information"]:::agent
        M2["③ Find the cause<br/>and test it"]:::agent
        M3["④ Write a small fix and test it:<br/>undo a recent change<br/>or put back an old setting"]:::agent
        M4["⑤ Get it into production<br/>after human approval"]:::agent
        M5["⑥ Monitor it"]:::agent
        M0 --> M1 --> M2 --> M3 --> M4 --> M5
        M6["Record and log everything:<br/>what, why, who"]:::agent
        M7["Inform people at<br/>each stage when needed"]:::agent
        M8["Hand off honestly when<br/>the evidence isn't enough"]:::agent
        M5 ~~~ M6 ~~~ M7 ~~~ M8
    end

    subgraph LATER["Later: scale by business priority"]
        direction TB
        L1["Edge cases"]:::later
        L2["General code repair"]:::later
    end

    MVP ==> LATER

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef later fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,stroke-dasharray:4 4,color:#475569
    style MVP fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style LATER fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
```

- **Sort the alert first:** noise vs. actionable, and group duplicates.
- **Find the evidence from scattered information:** recent changes, logs, metrics, traces, documentation and past incidents, brought together in one place.
- **Find the cause** from that evidence, and test that it's really the cause.
- **Write a small fix and test it properly** in a safe copy. In the MVP, the fix is only undoing a recent change or putting back an old setting. Replay the failing case and check that nothing else breaks.
- **Get it into production,** only after human approval.
- **Monitor it.** Check it's working, then keep watching for a set time.
- **Record and log everything:** what was done, why it was done, and who or what did it, the same way an engineer writes it down.
- **Inform people at different stages, when needed:** at the start (the initial message), when approval is needed, when it hands off, and when it's closed.
- **Hand off honestly when the evidence isn't enough.** Don't guess; pass it to a human with what was found.
- **Later (not in the MVP):** edge cases and general code repair.

---

## 1.5 Product boundaries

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

    AGENT ==> HUMAN

    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style AGENT fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    style HUMAN fill:transparent,stroke:#0284C7,stroke-width:1px,stroke-dasharray:4 4
```

### Who authorises a production action

A human who currently has authority over that specific service: the **service or code owner** (like a code review approval), or the **on-call person acting for them** when the owner isn't available, for example at 2 AM. When only a **senior engineer** has the authority for that change, the approval goes to them.
- The system can **never approve its own action**.
- An approval covers **only the exact change that was reviewed**.

### The three exact points where a human comes in

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    H1["① Before deployment or any<br/>irreversible production change<br/>(undoing a change is also a change)"]:::human
    H2["② When the evidence<br/>isn't enough to diagnose"]:::human
    H4["③ When it's a new kind of failure"]:::human
    WHY(["Why? AI carries no accountability.<br/>Humans own the credibility<br/>and the consequences."]):::check

    H1 --> WHY
    H2 --> WHY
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

### Why it works
- **It follows how things really happen.** The platform goes through the same steps an engineer already goes through.
- **Nothing new to learn.** Engineers are already familiar with the workflow, so it doesn't change how they work.
- **It brings the scattered information together,** which is the part that takes the most time today.
- **It does it the way the engineer actually does it:** check what changed, look at the logs, look at the history, test the guess.
- **Quality isn't compromised,** because engineers are there to look at each step and judge it.
- **It doesn't get tired at 2 AM,** so steps aren't skipped or rushed when the engineer is half asleep.
- **It does the same steps every time,** whoever is on call and however busy the night is.
- **Every step comes with its sources,** so the engineer can check where each piece of information came from instead of just trusting it.
- **The engineer starts from a summary, not from zero,** and spends their energy on judgment instead of collecting.
- **Nothing changes in production without a human saying yes,** whether it's reducing the damage or applying the fix.
- **It uses the history every time.** Past causes and fixes are checked on every incident, so repeat failures get solved faster.
- **Noise is recorded with the reason,** so the team can later fix the alerts that keep being noise.

---

## 1.6 Success definition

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

Using the reference scenario: alert → real, noise, or existing incident → snapshot the evidence → impact and severity → notify the team, wake up the on-call, send the initial message → check recent changes → safe immediate mitigation: human approves the rollback, errors stop → check previous incidents → investigate → form a hypothesis and test it in a safe copy → confirmed → write the permanent fix and test it in a safe copy → human approves the exact change → deploy to production → independent check → close the incident with the full record.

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
| A3 | The organisation keeps an up-to-date ownership record and on-call rotation for every service. (Q1.2) | Provisional | The record is checked against real services and teams. |

## Open unknowns

| # | Unknown | From |
|---|---|---|
| U1 | How many alerts actually need action | Q1.1 |
| U2 | How long each part of an investigation takes | Q1.1 |
| U3 | How many incidents repeat | Q1.1 |
| U4 | Blast radius, and whether the business has commitments on availability | Q1.3 |
| U5 | The organisation's existing rules for approving changes, and whether high-risk changes need two approvers | Q1.11 |
