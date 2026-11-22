# Layer 2 — AI Answers (review, challenges and recommendations)

Reviewer: Claude (Anthropic).
Input: my original answers (`02_Original_Answers.md`) and Artifact 1 (`Artifacts/Artifact_01_Product_Requirements_Document.md`).

For each question there is a review of the original answer, then a recommended answer, with knowns, unknowns and assumptions where they change the answer. Assumptions are marked *provisional*.

This is the AI's first review, **before** my feedback. The agreed version will be in `04_Final_Answers.md`.

**Layer focus kept in mind:** constraints and boundaries first; no tool gets chosen here.

---

## A. Environment

### Q2.1 One organisation or many?
**Review:** Agree. One organisation is consistent with Artifact 1, whose reference scenario is one organisation. One cheap addition: even in v1, keep each piece of data clearly marked with which organisation it belongs to. That costs almost nothing now and avoids a rebuild if the platform is extended to many organisations later (Q2.13). Don't build anything else for multiple organisations yet.

**Recommended:** The initial system serves **one engineering organisation** (one company, many teams). Make it work, customised, for that company first. Prove results, then extend it into a product for many organisations. Build nothing multi-organisation in v1, but don't make choices that block it later.
- **Known:** Artifact 1's reference scenario is one organisation.
- **Assumption (provisional):** one organisation is enough to prove the platform's value. Validated when v1 shows results on that organisation's incidents.

### Q2.2 Which languages?
**Review:** Good rule: pick by **which applications send the most regular and the biggest alerts**. But there's a known to add: the reference scenario says the application is a **Python** web application, and every later artifact must stay consistent with it. So v1 must support at least that language. Also, not everything the platform does depends on the language. Alerts, metrics, deployment history and timings work the same for any application. Only reading error traces and understanding the code are language-specific.

**Recommended:** v1 supports **one language: the reference scenario's (Python)**. Further languages are added by the rule: the applications sending the most regular and biggest alerts, not just noise, come first. Keep the language-specific parts (reading errors, understanding code) separate, so adding a language later doesn't change the design. The parts that aren't language-specific (alerts, metrics, deployment history) work for every application from day one.
- **Known:** the reference scenario's application is Python.
- **Unknown:** which languages the organisation's applications use, and each one's share of alerts.
- **Assumption (provisional):** the applications sending the most important alerts include the reference scenario's language. Validated by looking at alert history per application.

### Q2.3 Which deployment environments?
**Review:** Good, and consistent with Q2.2 (same "most alerts" rule). One thing to add: the two environments don't just differ in where the apps run. **Private infrastructure usually blocks access from outside**, so the platform may have to run inside the company's network, or be given a secure way in. That's a boundary worth recording, because it affects where the platform itself runs.

**Recommended:** v1 supports **one environment: the one holding the most applications that send the most and biggest alerts**. The full platform for that organisation supports both cloud and private infrastructure. Whichever environment, the platform only *reads* from it during investigation.
- **Unknown:** how the organisation's applications are split between cloud and private, and how the platform can reach private infrastructure.
- **Assumption (provisional):** one environment covers most of the important alerts. Validated by alert history per environment.

### Q2.4 Integrating with existing monitoring
**Review:** Right, but it's half the picture. Monitoring platforms don't only send alerts. They also **hold the logs, metrics and traces** the investigation needs, so the platform reads from them too. And the platform should **not replace** them.

**Recommended:**
1. The existing monitoring platforms **give the alerts**, and my platform **catches them**.
2. During an investigation, my platform **reads** logs, metrics and traces from those same platforms (Q2.5).
3. My platform **does not replace** the existing monitoring. It stays the source of alerts and data.
4. My platform **never changes** the monitoring setup and never turns alerts off (Artifact 1, never list).

### Q2.5 Data access permissions and integrations
**Review:** Strong answer: groups by sensitivity, read-only always, and everyday data shouldn't be a bottleneck. Four additions:
1. **Only what's needed:** access only to the services involved, not the whole company.
2. **Every access is recorded** in the incident record (Artifact 1: what, where, when, why).
3. **Hide sensitive values** (passwords, card numbers, personal details) before the AI ever sees them.
4. **The company can take access back** at any time.

The question also asks *which* integrations, so name them.

**Recommended:**
- **Permissions:**
  - Read-only for everything; collect evidence and context only, never act, delete or change.
  - Data grouped by sensitivity. Everyday data (logs, metrics, traces) is granted up front so it's never a bottleneck. Highly sensitive data needs a permission each time and should rarely be needed.
  - Only for the services in the incident's scope.
  - Sensitive values hidden before the AI sees them.
  - Every access recorded.
  - The company can revoke access at any time.
- **Integrations needed:**
  1. monitoring alerts
  2. logs, metrics, traces
  3. deployment history, including configuration changes
  4. source repositories
  5. the ownership and on-call record
  6. past incidents and documentation
  7. the channel where engineers get messages (the only place the platform *sends* something: notifications and the initial message)

### Q2.6 Accessing deployment history and source repositories
**Review:** Right direction. Read-only through a program-to-program connection (an API) is how this is normally done. Most tools that deploy code or store code offer one. One important gap from Artifact 1: the reference scenario is a **configuration change**, and configuration often lives **outside** the code repository. So the platform needs that too, with old and new values.

**Recommended:** Through the **read-only programming access (API)** that deployment tools and code repositories provide. The platform needs, for each service:
- recent deployments: when, by whom, and what changed
- **configuration changes, with old and new values**, wherever they're stored
- the code involved

Read-only: it reads and gets context, never acts. No tool is chosen yet (later layer).
- **Unknown:** where the organisation records deployments and configuration changes.
- **Assumption (provisional):** deployment and configuration history is recorded somewhere the platform can read. Validated when access is set up.

### Q2.7 Real incidents or sanitized synthetic fixtures?
**Review:** Agree: fixtures for v1, real use later, keep improving, don't wait for perfect. Two points:
1. Make the fixtures from the **reference scenario plus a few variations**, including one where the evidence is insufficient. That matches Artifact 1's demo and proof run.
2. There's a middle step: **past real incidents, cleaned of private information**. Artifact 1 already says the platform must be run on past incidents before going live, so this is the bridge from fixtures to real use.

**Recommended:**
- **v1:** sanitized synthetic fixtures built from the reference scenario and its variations, including the insufficient-evidence case.
- **Before going live:** run on cleaned copies of past real incidents (the track record from Artifact 1).
- **Then:** deploy into the organisation and keep improving on real incidents.
- **Assumption (provisional):** synthetic fixtures are realistic enough to prove the platform works. Validated when results on fixtures match results on cleaned past incidents.

## B. Scope

### Q2.8 Only a CLI and HTTP API?
**Review:** Agree: prove first, dashboard later. One check against Artifact 1: the human must see **everything cleanly with evidence** and **approve the exact change**. So the CLI/API output can't be a raw dump. It must be a clear, readable report, and approving or rejecting must be possible from the CLI/API. The initial message goes to wherever engineers already get messages.

**Recommended:** Yes. v1 uses **only a CLI and HTTP API**. The API lets the monitoring trigger investigations and lets other tools fetch results. The CLI lets engineers read the full report (evidence, sources, ranking, tests) and approve or reject. Messages to engineers go through their existing channel. A dashboard is a non-goal for v1.

### Q2.9 Kubernetes
**Review:** Your answer is correct. Here's what Kubernetes actually solves, so the answer is complete. It **runs many copies of many programs across many machines** and handles the hard parts automatically:
- restarting programs that crash
- spreading load across machines
- adding or removing copies as traffic grows or shrinks
- updating programs without downtime

**Is that problem present yet?** No. v1 serves one organisation with a small workload and a few programs. Kubernetes is also heavy to learn and run, especially for one builder.

**Recommended:** **Not in v1.** v1 runs as one simple deployment. Revisit Kubernetes only when: there are many separate programs, load must grow and shrink automatically, or updates must happen with zero downtime.
- **Assumption (provisional):** the v1 workload stays small. Validated by measured incident volume (Q2.17).

### Q2.10 Every component as a microservice
**Review:** Good. Your point about one failing service making others fail and errors being hard to trace is exactly right. More problems to add:
- the parts talk over the network, so each call can be slow or fail
- every service needs its own deployment, monitoring and updates
- data gets split across services, so keeping **one consistent incident record** (Artifact 1) is harder
- more running cost
- too much to manage for one builder

**Recommended:** **Not justified.** v1 is **one program with clearly separated internal parts** (receiving alerts, collecting evidence, ranking causes, testing, notifying, recording), so a part can be split out later if it ever needs to be. Revisit when one part must handle much more load than the rest, or must be updated independently.

### Q2.11 Training a custom model
**Review:** Good: an accuracy threshold that only a custom model can reach, and long-term cost. Two additions:
1. Training needs **a lot of good incident data**, which v1 doesn't have.
2. Before training, try the cheaper fixes first: better instructions and better context given to an existing model.

Also, fine-tuning (adjusting an existing model) is much cheaper than training from scratch.

**Recommended:** v1 uses an **existing general model** from a provider. A custom model is justified only when **all** of these are true:
- an existing model, even with better instructions and context, **can't reach the accuracy threshold** on past incidents
- there is **enough good incident data** to train on
- the long-term **money works out**: a custom model costs less than the general model for the same or better quality
- or, data **can't legally leave the company**, so no outside model can be used

### Q2.12 Own GPU infrastructure
**Review:** Partly disagree. Owning GPUs saves money only when they're **busy most of the time**. Incidents come in bursts: busy for minutes, idle for hours. Owned GPUs would sit idle most of the time while still costing money to buy, run and maintain. Your point that "even the smallest rented GPU is too much" actually argues for **not renting a GPU at all**, just paying the model provider per call. Control and sensitive data are valid reasons, though.

**Recommended:** **No own GPUs in v1.** Pay the model provider per use. Own GPU infrastructure is justified only when:
- **workload:** heavy and steady enough to keep GPUs busy most of the time
- **cost:** that steady usage makes owning cheaper than paying per call
- **control:** data can't leave the company, or a custom model (Q2.11) must run in-house

### Q2.13 Multi-tenant requirements
**Review:** Good start. Workflows differ per company, and the security worries (leakage, prompt injection) are real. The biggest requirement is missing: **complete separation between companies.**

**Recommended:**
- **Technical:**
  - each company's data, incident records, settings and permissions kept fully separate
  - past-incident history used for ranking stays **per company**
  - one company's big outage can't slow another's investigation (each gets its fair share)
  - separate budgets and cost tracking per company (Q2.15, Q2.16)
  - each company's workflow customisable through settings and add-ons
- **Security:**
  - company A can **never** see company B's data, not even through the AI's memory or history
  - separate access keys per company
  - protection against prompt injection (Artifact 1: never follow instructions found inside data)
  - every access recorded per company
- **Not in v1** (Q2.1).

### Q2.14 Restricting execution to a disposable environment
**Review:** Good, and it matches Artifact 1 (test in a safe copy, independent check, loop back with the reason, human approval, rollback). But the question asks specifically **how to restrict** execution, so add the walls that keep the sandbox from touching production.

**Recommended:** The repair runs only in a **sandbox: a fresh throwaway copy, created for each test and deleted after**, so nothing carries over. Its walls:
- **no production access:** no production passwords or keys, and network to production blocked
- **no real customer data:** copies or fixture data only
- **time and resource limits**
- the AI has **no permission to change production** at all; the only path to production is a human-approved change

Then the flow stays as in my answer: tests, then an independent verifier. If it fails, loop back with the reason. If it passes, the human gets everything, approves, and the change is applied with rollback ready.

## C. Constraints

### Q2.15 Bounding infrastructure spending
**Review:** Good: a hard limit plus a request to the human to extend. Two challenges:
1. **Don't stop silently in the middle of an incident.** If the limit is hit, hand off to the human with all the evidence (Artifact 1: never leave the engineer blank).
2. **Warn before the limit**, not only at it.

Also, storage grows quietly, so set how long evidence is kept.

**Recommended:**
- A **hard monthly limit**, plus **warnings at, for example, 50% and 80%**.
- Spending **tracked by part** (servers, storage, model) so you can see what's growing.
- **Pay only for what's used** where possible.
- Evidence kept only as long as needed.
- If the limit is hit during an incident: hand off to the human with all evidence collected, and allow a request to the human to extend a bit.
- **Unknown:** the exact budget (50,000 rupees per 30 days is only an example).

### Q2.16 Acceptable model cost per incident
**Review:** Good, and it matches Artifact 1's money framing (much less than a human). Additions:
1. **Where to measure:** on the fixtures and past incidents (Q2.7), recording average and worst case.
2. **The cap can depend on priority:** a P0 can spend more than a P2.
3. **Noise alerts** should use very few calls.
4. **Track model cost in each incident's record.**

**Recommended:**
1. Work out the human cost of one incident (hours × pay, plus lost time).
2. Measure model calls and cost per incident on fixtures and past incidents: average and worst case, then add a margin.
3. Set a **per-incident cap by priority**.
4. It must stay **well below the human cost**.
5. If the cap is reached: hand off to the human with the evidence.
- **Unknown:** human cost per incident; the model price.

### Q2.17 Concurrent incidents
**Review:** **Not answered in the transcript.** I've given a recommendation for you to react to.

**Recommended:**
1. First, **group alerts that share one cause into one incident**. When traffic spikes and many services fail together, it's often one cause (Artifact 1: group duplicates).
2. Then support a **small fixed number of incidents at once**, set from history: the most incidents the organisation has had at the same time, plus a margin.
3. Any extra incidents **wait in a queue by priority** (P0 first). Nothing is dropped, and humans are told what's waiting.
- **Unknown:** the organisation's peak number of simultaneous incidents.
- **Assumption (provisional):** most simultaneous failures share one cause. Validated by incident history.

### Q2.18 How long an investigation may run
**Review:** Good and measurable: at most one-third of the human's average time. Two additions:
1. The engineer still gets the **initial message within 30–60 seconds** (Artifact 1). The time limit is for the full investigation.
2. When the limit is hit, **hand off with all evidence** (Artifact 1, Q1.13: stop within a time limit).

Higher priority could also get a shorter limit.

**Recommended:** The limit is **at most one-third of the organisation's average human investigation time** (90 minutes → 30 minutes max). The initial message goes out within 30–60 seconds. When the limit is hit: hand off to the human with everything collected. Testing in the sandbox has its own separate limit.
- **Unknown:** the organisation's average human investigation time.

### Q2.19 Model provider becomes unavailable
**Review:** Good: a backup provider, similar behaviour, takeover with context, and hand-off if both are down. Additions:
1. The evidence collected so far is **already saved** in the incident record, so switching loses nothing.
2. Work that doesn't need the model **keeps going**: collecting logs, deployment history, notifying.
3. **No guessing and no actions** while no model is available.
4. **Tell the engineer** that the AI part is down.
5. **Priority only matters when both providers are down.** The switch to the backup always comes first.

**Recommended:** Always a **primary and a backup provider**, set up to behave similarly.
- If the primary goes down, the platform **always switches to the backup first, for every priority (P0 included)**, with the full context from the incident record.
- Only if the backup is also down does priority matter:
  - **Low priority:** wait a short while (2–3 minutes) for a provider to come back, then continue.
  - **P0:** don't spend that time waiting. Hand everything collected so far to the human immediately so they can start working, while the platform keeps checking. If a provider comes back, it continues and helps in parallel.
- While no provider is available:
  - evidence collection and notifications continue
  - no guessing, no actions
  - the engineer is told the AI part is down
- If the outage looks long (hours or days), hand off to the human with all evidence, whatever the priority.
- **Assumption (provisional):** the backup gives results close enough to the primary. Validated by running the same fixtures on both.

### Q2.20 Fixed requirements vs assumptions
**Review:** Good framing. Keep the funny line ("assumption false → design breaks; requirement ignored → company breaks"). One correction: not all requirements are about safety. Some are **targets I chose**, like "investigation at most one-third of human time". Add a simple test.

**Recommended:**
- A **fixed requirement** has a **source**: something I decided, a rule from Artifact 1, or a hard fact. It's non-negotiable.
- An **assumption** has **no proof yet**. It needs a "validated when" condition.
- **Simple test:** *"Can I point to where this came from?"* If yes, it's a requirement. If it's "I think so", it's an assumption.
- Label every item **Requirement** or **Assumption** in the decision log (Q2.23).
- When a requirement depends on an assumption (e.g. "must check history" depends on "history exists"), **link them**.

## D. Decisions and Assumptions

### Q2.21 A decision vs the assumption behind it
**Review:** Good: a separate notebook, with the decision, the assumption and the reasoning written separately. Additions:
1. **Link them explicitly:** the decision says which assumption it depends on.
2. **Write what would change** if the assumption is false (the fallback).
3. The decision stays **provisional until the assumption is confirmed**.

Also note: the actual storage choice belongs to a later layer. This layer only records the method.

**Recommended:**
- In the decision log, the **decision** and the **assumption** are **separate entries, linked to each other**:
  - **Decision:** "use database X". Rationale: why. Depends on: assumption A-n. Status: provisional.
  - **Assumption A-n:** "data volume stays below N". Validated when: real volume is measured. If false: what changes.
- When the assumption is confirmed, the decision becomes confirmed. If it's proven false, the decision is revisited.

### Q2.22 Assumptions that could invalidate the architecture
**Review:** Great distinction: replaceable ones (only the brand changes) vs ones the whole design depends on (only the design breaks). Now **name them**.

**Recommended:**
- **Could invalidate the architecture** (the design depends on them):
  - the organisation keeps logs, metrics and history (Artifact 1, A1)
  - the platform can get read access to that data (Q2.5)
  - deployment and **configuration changes are recorded** somewhere readable (Q2.6)
  - **some** usable AI model is available at acceptable cost and speed; if data can't leave the company, the whole model setup changes (Q2.11, Q2.12)
  - a sandbox copy of an application can be made (Q2.14)
  - a human is available to approve
  - one organisation only; needing many organisations soon changes data separation (Q2.13)
  - the workload is small (Q2.9, Q2.10, Q2.17)
- **Only change a component** (the brand changes, the design stays): a specific model or provider, a specific monitoring or deployment tool.

### Q2.23 Recording unresolved decisions
**Review:** Good: a **decision log** separate from the conversation log, recording every decision (not only unresolved ones), with reason, status and validation condition, and blank for fixed requirements. You asked me to decide the format, so here it is.

**Recommended:** **One decision log for the whole project** (it carries across all 13 layers), separate from each layer's conversation log. One row per item:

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
| Date | when recorded or last changed |

- Entries are **never deleted**. When a decision changes, mark it "Changed" and add a new entry (same idea as Artifact 1's never-edited record).
- **Owner:** the question asks for one. In Layer 1 you chose not to record owner names. It's your call whether to leave the owner column out or add it.
