# Layer 2 — Final Answers (agreed after review)

These are the agreed answers after I reviewed the AI's recommendations (`03_AI_Answers.md`) against my originals (`02_Original_Answers.md`). They are the input for **Artifact 2 — Scope and Constraints Document**.

Assumptions are marked *provisional*, with a validation condition. No owner names are recorded.

### Review decisions
| Q | Decision |
|---|---|
| 2.1–2.4 | AI answer approved |
| 2.5 | My final answer: two cases of data, 8 integrations, two-way message channel |
| 2.6–2.14 | AI answer approved |
| 2.15 | My final answer: hard limit with warnings; hand off and ask to extend in the same message |
| 2.16–2.18 | AI answer approved |
| 2.19 | AI answer approved; last point rewritten: always switch to the backup first, priority only matters if the backup is also down |
| 2.20, 2.21 | AI answer approved |
| 2.22 | My analogy and the AI's list merged |
| 2.23 | AI answer approved |

---

## A. Environment

### Q2.1 Should the initial system serve one engineering organization or multiple independent organizations?
The initial system serves **one engineering organisation** (one company, many teams). First make it work, customised, for that company. Prove the results, then extend it into a product for many organisations. Nothing for multiple organisations is built in v1, but no choice is made that blocks it later. Even in v1, every piece of data is marked with which organisation it belongs to. That costs nothing now and avoids a rebuild later.
- **Known:** Artifact 1's reference scenario is one organisation.
- **Assumption (provisional):** one organisation is enough to prove the platform's value. Validated when v1 shows results on that organisation's incidents.

### Q2.2 Which languages should the initial platform support?
v1 supports **one language: the reference scenario's (Python)**. The next languages come by one rule: **the applications sending the most regular and biggest alerts, not just noise, come first.** The language-specific parts (reading errors, understanding code) are kept separate, so adding a language later doesn't change the design. The parts that don't depend on the language (alerts, metrics, deployment history) work for every application from day one.
- **Known:** the reference scenario's application is Python.
- **Unknown:** which languages the organisation's applications use, and each one's share of alerts.
- **Assumption (provisional):** the applications sending the most important alerts include the reference scenario's language. Validated by looking at the alert history per application.

### Q2.3 Which deployment environments should the platform support?
v1 supports **one environment: the one holding the most applications that send the most and biggest alerts**. The full platform for that organisation supports both cloud and private infrastructure. Private infrastructure usually blocks access from outside, so the platform may have to run inside the company's network, or be given a secure way in. Whichever environment, my platform only **reads** from it during the investigation.
- **Unknown:** how the organisation's applications are split between cloud and private, and how the platform can reach private infrastructure.
- **Assumption (provisional):** one environment covers most of the important alerts. Validated by the alert history per environment.

### Q2.4 How should the new platform integrate with the existing monitoring systems?
1. The existing monitoring platforms **give the alerts**, and my platform **catches them**.
2. During an investigation, my platform **reads** the logs, metrics and traces from those same platforms (Q2.5).
3. My platform **does not replace** the existing monitoring. It stays the source of alerts and data.
4. My platform **never changes** the monitoring setup and never turns alerts off (Artifact 1, never list).

### Q2.5 Which data access permissions and integrations must be established?
**Permissions:**
- Everything is **read-only**: collect evidence and context only, never act, delete or change.
- **Case 1: everyday data** (logs, metrics, traces). Access is granted up front, so it's never a bottleneck. Sensitive bits inside it (card numbers, passwords, emails) are filtered or masked automatically before the AI sees them. No approval is needed each time.
- **Case 2: sources that are sensitive by nature and needed less often** (for example a customer database). These are locked by default. When an investigation needs one, the platform asks a human for permission through the message channel. If approved, access is read-only, only for that incident, and recorded in the incident record. Values that don't matter for the investigation can still be masked.
- Access only for the services in the incident's scope. Every access is recorded. The company can revoke access at any time.

**Integrations (8):**
1. monitoring alerts
2. logs, metrics, traces
3. deployment history, including configuration changes
4. source repositories
5. ownership and on-call record
6. past incidents and documentation
7. the message channel: two-way, for sending messages and the initial message, and for receiving approvals
8. sensitive data sources: locked by default, read-only after human approval

### Q2.6 How could the platform access deployment history and source repositories?
Through the **read-only programming access (API)** that deployment tools and code repositories provide. My platform reads and gets context, never acts. For each service it needs:
- recent deployments: when, by whom, and what changed
- **configuration changes, with old and new values**, wherever they're stored (configuration often lives outside the code repository)
- the code involved

No tool is chosen yet; that's for a later layer.
- **Unknown:** where the organisation records deployments and configuration changes.
- **Assumption (provisional):** deployment and configuration history is recorded somewhere the platform can read. Validated when access is set up.

### Q2.7 Should the initial implementation use real incidents or sanitized synthetic fixtures?
- **v1:** sanitized synthetic fixtures, built from the reference scenario and its variations, including the case where the evidence isn't enough.
- **Before going live:** run on cleaned copies of past real incidents (the track record from Artifact 1).
- **Then:** deploy into the organisation and keep improving on real incidents. Don't wait for a perfect version.
- **Assumption (provisional):** synthetic fixtures are realistic enough to prove the platform works. Validated when results on fixtures match results on cleaned past incidents.

## B. Scope

### Q2.8 Could the first version operate using only a CLI and HTTP API?
**Yes.** v1 uses **only a CLI and HTTP API**, because v1 is about proving it works and time is limited.
- The **API** lets the monitoring trigger investigations and lets other tools fetch results.
- The **CLI** lets engineers read the full report cleanly (evidence, sources, ranking, tests) and approve or reject. It's not a raw dump.
- Messages to engineers go through their existing channel.

A dashboard is a non-goal for v1.

### Q2.9 What operational problem would Kubernetes solve, and is that problem present yet?
Kubernetes **runs many copies of many programs across many machines** and handles the hard parts automatically:
- restarting programs that crash
- spreading load across machines
- adding or removing copies as traffic grows or shrinks
- updating programs without downtime

**Is that problem present yet? No.** v1 serves one organisation with a small workload and a few programs, and Kubernetes is heavy to learn and run. **Not in v1**: v1 runs as one simple deployment. Revisit Kubernetes only when there are many separate programs, the load must grow and shrink automatically, or updates must happen with zero downtime.
- **Assumption (provisional):** the v1 workload stays small. Validated by the measured incident volume (Q2.17).

### Q2.10 What problems would splitting every component into an independent microservice introduce, and does the initial workload justify them?
Problems:
- unnecessarily complex and hard to manage
- when something goes wrong, it's hard to find where the error came from; one service failing can make others fail
- the parts talk over the network, so each call can be slow or fail
- every service needs its own deployment, monitoring and updates
- the data gets split across services, so keeping **one consistent incident record** (Artifact 1) is harder
- more running cost, and too much to manage for one builder

**Not justified.** v1 is **one program with clearly separated internal parts** (catching alerts, collecting evidence, ranking causes, testing, notifying, recording), so a part can be split out later if it ever needs to be. Revisit when one part must handle much more load than the rest, or must be updated on its own.

### Q2.11 What capabilities would justify developing a custom model?
v1 uses an **existing general model** from a provider. A custom model is justified only when **all** of these are true:
- an existing model, even with better instructions and context, **can't reach the accuracy threshold** on past incidents
- there is **enough good incident data** to train on
- the long-term **money works out**: the custom model costs less than the general model for the same or better quality

Or: the data **can't legally leave the company**, so no outside model can be used. Fine-tuning an existing model is much cheaper than training from scratch.

### Q2.12 What workload, cost or control requirements would justify operating its own GPU infrastructure?
Owned GPUs only save money when they're **busy most of the time**. Incidents come in bursts, so owned GPUs would sit idle while still costing money. If even the smallest rented GPU is too much, that means not renting a GPU at all, just paying the model provider per call.

**No own GPUs in v1.** Pay the model provider per use. Own GPU infrastructure is justified only when:
- **workload:** heavy and steady enough to keep the GPUs busy most of the time
- **cost:** that steady usage makes owning cheaper than paying per call
- **control:** the data can't leave the company, or a custom model (Q2.11) must run in-house

### Q2.13 Which technical and security requirements would multi-tenant operation introduce?
**Technical:**
- each company's data, incident records, settings and permissions kept fully separate
- past-incident history used for ranking stays **per company**
- one company's big outage can't slow another's investigation; each gets its fair share
- separate budgets and cost tracking per company (Q2.15, Q2.16)
- each company's workflow customisable through settings and add-ons

**Security:**
- company A can **never** see company B's data, not even through the AI's memory or history
- separate access keys per company
- protection against prompt injection (Artifact 1: never follow instructions found inside data)
- every access recorded per company

**Not in v1** (Q2.1).

### Q2.14 How could execution be restricted to a disposable environment?
The repair runs only in a **sandbox: a fresh throwaway copy, created for each test and deleted after**, so nothing carries over. Its walls:
- **no production access:** no production passwords or keys, and the network to production blocked
- **no real customer data:** copies or fixture data only
- **time and resource limits**
- the AI has **no permission to change production** at all; the only way to production is a human-approved change

The flow: tests, then an independent verifier. If it fails, loop back to the investigation with the reason it failed. If it passes, the human gets everything and approves, and the change is applied with a rollback ready.

## C. Constraints

### Q2.15 How should infrastructure spending be bounded?
There will be a **hard limit** on infrastructure spending, for example 50,000 rupees per 30 days (the exact budget is still unknown). It gives a **warning at 50% and 80%**, not only when the limit is reached. Spending is **tracked by part** (servers, storage, model) so I can see what is growing, and evidence is kept only as long as it's needed.

If the budget runs out in the middle of an incident, the platform **doesn't stop silently**. It pauses its AI work and **straight away hands off to the human with all the evidence collected so far**, so the engineer can start working and isn't sitting blank. **In the same message, it asks the human whether they want to extend the budget** so it can continue.
- If the human extends it, the platform continues from where it stopped, with the same evidence and context.
- If the human says no or doesn't reply, the human finishes the incident using the evidence. Nothing is lost.
- **Unknown:** the exact budget.

### Q2.16 How would you establish an acceptable model expenditure per incident?
1. Work out the human cost of one incident (hours × pay, plus lost time).
2. Measure model calls and cost per incident on the fixtures and past incidents: the average and the worst case, then add a margin.
3. Set a **per-incident cap by priority** (a P0 can spend more than a P2). Noise alerts should use very few calls.
4. The cost must stay **well below the human cost**.
5. Track the model cost in each incident's record.
6. If the cap is reached: hand off to the human with the evidence.
- **Unknown:** the human cost per incident, and the model price.

### Q2.17 How many concurrent incidents should the system support?
1. First, **group alerts that share one cause into one incident**. When traffic spikes and many services fail together, it's often one cause (Artifact 1: group duplicates).
2. Then support a **small fixed number of incidents at once**, set from history: the most incidents the organisation has had at the same time, plus a margin.
3. Any extra incidents **wait in a queue by priority** (P0 first). Nothing is dropped, and humans are told what's waiting.
- **Unknown:** the organisation's peak number of simultaneous incidents.
- **Assumption (provisional):** most simultaneous failures share one cause. Validated by the incident history.

### Q2.18 How long should an investigation be allowed to run?
The limit is **at most one-third of the organisation's average human investigation time** (90 minutes → 30 minutes max).
- The **initial message goes out within 30–60 seconds** (Artifact 1), so the engineer isn't sitting blank. The time limit is for the full investigation.
- When the limit is hit: hand off to the human with everything collected.
- Testing in the sandbox has its own separate limit.
- **Unknown:** the organisation's average human investigation time.

### Q2.19 How should the platform behave if the model provider becomes unavailable during an incident?
Always a **primary and a backup provider**, set up to behave similarly.
- If the primary goes down, the platform **always switches to the backup first, for every priority (P0 included)**, with the full context from the incident record, so switching loses nothing.
- Only if the backup is also down does priority matter:
  - **Low priority:** wait a short while (2–3 minutes) for a provider to come back, then continue.
  - **P0:** don't spend that time waiting. Hand everything collected so far to the human immediately so they can start working, while the platform keeps checking. If a provider comes back, it continues and helps in parallel.
- While no provider is available:
  - evidence collection and notifications continue
  - no guessing, no actions
  - the engineer is told the AI part is down
- If the outage looks long (hours or days), hand off to the human with all the evidence, whatever the priority.
- **Assumption (provisional):** the backup gives results close enough to the primary. Validated by running the same fixtures on both.

### Q2.20 How would you distinguish fixed requirements from assumptions?
- A **fixed requirement** has a **source**: something I decided, a rule from Artifact 1, or a hard fact. It's non-negotiable. Some are about safety ("never change the data"); some are targets I chose ("investigation at most one-third of human time").
- An **assumption** has **no proof yet**. It's something I take as true so I can proceed with the design, and it needs a "validated when" condition.
- **Simple test:** *"Can I point to where this came from?"* If yes, it's a requirement. If it's "I think so", it's an assumption.
- In a funny way: **if an assumption turns out false, my design breaks; if a requirement is ignored, the company breaks.**
- Every item is labelled **Requirement** or **Assumption** in the decision log (Q2.23). When a requirement depends on an assumption (e.g. "must check history" depends on "history exists"), they're **linked**.

## D. Decisions and Assumptions

### Q2.21 How would you distinguish the architectural decision from the assumption behind it?
In the decision log, the **decision** and the **assumption** are **separate entries, linked to each other**:
- **Decision:** "use database X". Rationale: why. Depends on: assumption A-n. Status: provisional.
- **Assumption A-n:** "data volume stays below N". Validated when: the real volume is measured. If false: what changes.

When the assumption is confirmed, the decision becomes confirmed. If it's proven false, the decision is revisited. The actual storage choice belongs to a later layer; this layer only records the method.

### Q2.22 Which assumptions could invalidate the architecture if they change?
There are two kinds:

**1. Easily replaceable: only the brand changes, the design stays the same.**
If a specific model's availability turns out false, there are other models in the market, and I work around one to behave like the previous one. The component's brand changes, but the pipeline and design stay the same. The same goes for a specific provider, monitoring tool or deployment tool. These **don't invalidate the architecture**.

**2. The whole design depends on them: if they change, the architecture breaks.**
For example, if the company doesn't log its data and my system depends on that data for everything, I can't do anything at all. These are:
- the organisation keeps logs, metrics and history (Artifact 1, A1)
- the platform can get read access to that data (Q2.5)
- deployment and **configuration changes are recorded** somewhere readable (Q2.6)
- **some** usable AI model is available at an acceptable cost and speed; if data can't leave the company, the whole model setup changes (Q2.11, Q2.12)
- a sandbox copy of an application can be made (Q2.14)
- a human is available to approve
- one organisation only; needing many organisations soon changes how data is separated (Q2.13)
- the workload is small (Q2.9, Q2.10, Q2.17)

### Q2.23 How would you record unresolved decisions, their rationale, their owners and the conditions required to validate them?
**One decision log for the whole project** (it carries across all 13 layers), separate from each layer's conversation log. One row per item:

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

- Entries are **never deleted**. When a decision changes, it's marked "Changed" and a new entry is added (same idea as Artifact 1's never-edited record).
- **Owner:** the question asks for one. In Layer 1 I chose not to record owner names, so the owner column is left out.
