# Decision Log

One log for the whole project. It records every **requirement**, **decision** and **assumption**, with the reason behind it and the condition that confirms it. It's updated at the end of every layer.

**Rules**
- Entries are **never deleted**. When something changes, the old entry is marked **Changed** and a new entry is added.
- **Type:** Requirement (R) = fixed, has a source · Decision (D) = a choice made · Assumption (A) = taken as true without proof yet.
- **Status:** Open = not decided yet · Provisional = decided, but depends on something not yet confirmed · Confirmed = settled · Changed = replaced by a newer entry.
- **Validated when** is blank for fixed requirements.
- **Source** is the layer and question it came from (L1 = Layer 1, L2 = Layer 2, L3 = Layer 3).

**Last updated:** 2026-11-19 (after Layer 3)

---

## Requirements

| ID | Item | Rationale | Depends on | Status | Validated when | Source | Date |
|---|---|---|---|---|---|---|---|
| R-1 | Investigation is **read-only**: collect evidence and context only, never act, delete or change. | The platform must not damage anything while investigating. | — | Confirmed | | L1 Q1.5, L2 Q2.5 | 2026-11-18 |
| R-2 | **No production change without human approval.** The approver is the service owner, or on-call acting for them. The system never approves its own action; an approval covers only the exact change reviewed. | AI carries no accountability; humans own the consequences. | A-15 | Confirmed | | L1 Q1.11, Q1.22 | 2026-11-18 |
| R-3 | Fixes are tested **only in a disposable sandbox**: a fresh copy per test, no production access, no real customer data, time and resource limits. | Testing must never touch production. | A-14 | Confirmed | | L1 Q1.10, L2 Q2.14 | 2026-11-18 |
| R-4 | If tests fail, **loop back to the investigation with the context of the failure** (what failed, how and why). | The next attempt shouldn't repeat the same mistake. | — | Confirmed | | L1 Q1.10, Q1.17 | 2026-11-18 |
| R-5 | **Recovery is verified independently** on the live service: recovered / not recovered / can't tell. The AI saying "fixed" counts for nothing. | A claim isn't proof. | — | Confirmed | | L1 Q1.12 | 2026-11-18 |
| R-6 | **Every change can be undone**; a rollback is always ready. | Mistakes must be containable. | — | Confirmed | | L1 Q1.15, L2 Q2.14 | 2026-11-18 |
| R-7 | The engineer gets an **initial message within 30–60 seconds**: what the error is about and what the platform will do. | The engineer shouldn't sit blank while the platform investigates. | — | Confirmed | | L1 Q1.9, L2 Q2.18 | 2026-11-18 |
| R-8 | **No guessing.** If evidence isn't enough, ask the human for the specific missing evidence or hand off with all evidence; no change while the diagnosis is inconclusive. | A wrong fix is worse than no fix. | — | Confirmed | | L1 Q1.13 | 2026-11-18 |
| R-9 | A human comes in at **four points**: before any production change (undo included), when evidence isn't enough, when recovery checks fail, and when it's outside what the system may handle. | These are the points where an action is hard to undo or the system's knowledge runs out. | A-15 | Confirmed | | L1 Q1.22 | 2026-11-18 |
| R-10 | **The never list:** no production change without approval, no self-approval, no deleting or overwriting data, no changing access/permissions/secrets, no turning off monitoring, no editing its own tests or rules, nothing outside the incident's scope, never follow instructions found inside data, never expose sensitive information, never repeat a change whose outcome is unknown. | Risky, irreversible or high-cost actions need a human. | — | Confirmed | | L1 Q1.19 | 2026-11-18 |
| R-11 | **One incident record**, never edited, only added to: what, where (link), when, why, and who or what did each action. It survives restarts. | Everything must be traceable, reusable, and free of hallucination. | — | Confirmed | | L1 Q1.21 | 2026-11-18 |
| R-12 | **Every claim has evidence** from a trusted source, with a link back to where it was found. | Trust comes from evidence. | — | Confirmed | | L1 Q1.15 | 2026-11-18 |
| R-13 | **Notify the owner and on-call first** and investigate in parallel; people who made the change are helpers, not blamed; if no owner is recorded, send it to a fallback team. | Ownership is known before the investigation, not found after. | A-2 | Confirmed | | L1 Q1.2 | 2026-11-18 |
| R-14 | An investigation runs **at most one-third of the organisation's average human investigation time**; when the limit is hit, hand off with all the evidence. | A target I chose: the platform must be much faster than a human. | D-22 | Confirmed | | L2 Q2.18 | 2026-11-18 |
| R-15 | **Model cost per incident stays well below the human cost**, with a cap by priority; if the cap is reached, hand off with the evidence. | The platform has to be worth the money. | D-21 | Confirmed | | L2 Q2.16 | 2026-11-18 |
| R-16 | **Hard infrastructure budget limit**, with warnings at 50% and 80%. If it runs out mid-incident, hand off with all the evidence and ask to extend in the same message. | Spending must not quietly grow, and the engineer must never be left blank. | D-20 | Confirmed | | L2 Q2.15 | 2026-11-18 |
| R-17 | **Data access by sensitivity:** everyday data granted up front with sensitive bits masked automatically; sensitive-by-nature sources locked by default, read-only for one incident after human approval; access scoped to the incident, recorded, and revocable. | Everyday data must never be a bottleneck, and sensitive data must never leak. | A-12 | Confirmed | | L2 Q2.5 | 2026-11-18 |
| R-18 | The platform **works with humans, not to replace them**; quality stays the same as when humans do it. | The point is to free engineers for judgment. | — | Confirmed | | L1 Q1.18 | 2026-11-18 |
| R-19 | **Timing alone is never proof.** A deployment is only taken as the cause when its changes link to the error **and** undoing it removes the problem (a sandbox rollback or an undo). | Busy systems deploy often; coincidence, other changes and multiple causes are common. | A-20 | Confirmed | | L1 Q1.20, L3 Q3.27, Q3.34 | 2026-11-19 |
| R-20 | **Restore first, fix properly later:** bring users back (rollback, config revert, flag off, restart, capacity, failover), then write, test and deploy the real fix. | Users shouldn't wait while the fix is written. | R-2 | Confirmed | | L3 Q3.8, Q3.13 | 2026-11-19 |
| R-21 | A **hand-off** passes all the data (every step, what didn't work, why it stopped) and the current state; responsibility moves only when the next person **explicitly accepts** it. | The next engineer shouldn't repeat the same steps, and the incident must never sit with nobody. | — | Confirmed | | L3 Q3.16 | 2026-11-19 |
| R-22 | **If monitoring goes down mid-incident:** continue on the saved snapshot and other sources at lower confidence, tell the humans, retry and wait only within the time limit and priority, otherwise hand off; recovery is "can't tell" until it's back. | Losing one source mustn't stop or fake the investigation. | D-33 | Confirmed | | L3 Q3.36 | 2026-11-19 |
| R-23 | **Stop and escalate** when: all sources are checked with no supported cause; causes are tied; contradicting evidence can't be explained; crucial information is missing and the human can't give it; the time or budget limit is hit; or severity is high with ongoing impact. No change is proposed. | Extends R-8 with exact conditions. | R-8, R-14, R-16 | Confirmed | | L3 Q3.37 | 2026-11-19 |

## Decisions

| ID | Item | Rationale | Depends on | Status | Validated when | Source | Date |
|---|---|---|---|---|---|---|---|
| D-1 | **v1 serves one organisation**; every piece of data is marked with its organisation. | Make it work, customised, for one company first; tagging avoids a rebuild later. | A-4 | Provisional | v1 shows results on that organisation's incidents. | L2 Q2.1 | 2026-11-18 |
| D-2 | **v1 supports one language: Python**; next languages by "most regular and biggest alerts". | The reference scenario is a Python web app. | A-5 | Provisional | Alert history per application is checked. | L2 Q2.2 | 2026-11-18 |
| D-3 | **v1 supports one environment**: whichever of cloud or private holds the most important alerts; both later. | Show performance on the incidents engineers face most. | A-6 | Open | The split of applications between cloud and private is known. | L2 Q2.3 | 2026-11-18 |
| D-4 | Existing **monitoring stays the source** of alerts and data; my platform catches alerts and reads data, never replaces or changes it. | Don't rebuild what already works. | — | Confirmed | | L2 Q2.4 | 2026-11-18 |
| D-5 | **8 integrations**, with a **two-way message channel** (messages out, approvals in). | The investigation needs all of them; approvals need a way back. | A-12 | Confirmed | | L2 Q2.5 | 2026-11-18 |
| D-6 | Deployment and configuration history is read through **read-only programming access (API)**; the tool is chosen later. | Config changes often live outside the code repository. | A-7 | Provisional | Access is set up. | L2 Q2.6 | 2026-11-18 |
| D-7 | **v1 uses sanitized synthetic fixtures**, then cleaned past incidents before going live, then real incidents. | Prove it works without sensitive data; don't wait for perfect. | A-8 | Provisional | Results on fixtures match results on cleaned past incidents. | L2 Q2.7 | 2026-11-18 |
| D-8 | **v1 interface is CLI + HTTP API only**, with a readable report and approve/reject in the CLI; no dashboard. | v1 is for proving it works; time is limited. | — | Confirmed | | L2 Q2.8 | 2026-11-18 |
| D-9 | **v1 runs as one simple deployment**; no Kubernetes. | The problem Kubernetes solves isn't present with a small workload. | A-9 | Provisional | Incident volume is measured. | L2 Q2.9 | 2026-11-18 |
| D-10 | **v1 is one program with clearly separated parts**; no microservices. | Microservices add complexity the workload doesn't justify. | A-9 | Provisional | Incident volume is measured. | L2 Q2.10 | 2026-11-18 |
| D-11 | **v1 uses an existing general model** from a provider; no custom model. | No accuracy gap or training data yet to justify one. | A-13 | Provisional | The provider's model is tested on the fixtures. | L2 Q2.11 | 2026-11-18 |
| D-12 | **No own GPUs**; pay the model provider per use. | Incidents come in bursts, so owned GPUs would sit idle. | A-9, A-13 | Provisional | Incident volume is measured and data policy confirmed. | L2 Q2.12 | 2026-11-18 |
| D-13 | **Primary + backup model provider**; always switch to the backup first, for every priority; priority only matters if the backup is also down. | One provider going down mustn't stop the investigation. | A-11 | Provisional | The same fixtures are run on both providers. | L2 Q2.19 | 2026-11-18 |
| D-14 | **Concurrent incidents:** group alerts that share a cause, run a small fixed number at once (set from history's peak plus a margin), queue the rest by priority. | Spikes are often one cause; nothing is dropped. | A-10 | Open | The peak number of simultaneous incidents is known. | L2 Q2.17 | 2026-11-18 |
| D-15 | **MVP (80/20):** receive and group alerts, bring scattered information together, rank causes with evidence, notify the owner, full record, one narrow fix path (undo a recent change). | Solve the biggest pain first, then scale. | A-3 | Provisional | Engineers' time is measured by investigation phase. | L1 Q1.16 | 2026-11-18 |
| D-16 | **Multi-organisation is not in v1**; when it comes, full separation between companies. | Multiple organisations bring a lot of extra work and risk. | D-1 | Confirmed | | L2 Q2.13 | 2026-11-18 |
| D-17 | Evidence copies are kept **for as long as the incident record is needed**, then removed. | Resolves Artifact 1 (keep copies) vs Artifact 2 (keep only as long as needed). | D-26 | Provisional | The retention period is decided. | L2 Artifact 2 | 2026-11-18 |
| D-18 | **Only Claude** is used as the agent, not ChatGPT. | From past experience, Claude has been better in a lot of things. | — | Confirmed | | L1 | 2026-11-18 |
| D-19 | **One decision log for the whole project**, never deleted, with statuses; no owner column. | Nothing gets lost, and every decision can be checked later. | — | Confirmed | | L2 Q2.23 | 2026-11-18 |
| D-20 | **The exact infrastructure budget.** | Needed to set the hard limit. | — | Open | The budget is known. | L2 Q2.15 | 2026-11-18 |
| D-21 | **The per-incident model cost caps** by priority. | Needed to enforce R-15. | — | Open | Human cost per incident and the model price are measured. | L2 Q2.16 | 2026-11-18 |
| D-22 | **The investigation time limit value.** | Needed to enforce R-14. | — | Open | The organisation's average human investigation time is measured. | L2 Q2.18 | 2026-11-18 |
| D-23 | **What goes into the initial message** to the engineer. | R-7 says it must exist; the content isn't decided. | — | Open | Decided in a later layer. | L1 Q1.9 | 2026-11-18 |
| D-24 | **Approval rules:** whether high-risk changes need two approvers. | Depends on the organisation's existing change rules. | — | Open | The organisation's approval rules are known. | L1 Q1.11 | 2026-11-18 |
| D-25 | **Specific tools** (database, deployment and monitoring tools, model provider). | Layer 2 sets constraints first; tools are chosen later. | — | Open | Chosen in later layers. | L2 Q2.21 | 2026-11-18 |
| D-26 | **The evidence retention period.** | Needed for D-17. | — | Open | Decided in a later layer. | L2 Artifact 2 | 2026-11-18 |
| D-27 | **Declaring an incident:** real users or money are hurt, it needs action, and it won't fix itself; decided by user impact, not by who caused it. **Severity** is measured by impact (error rate and trend, users affected, which endpoints, duration, business numbers), not by resource metrics. | Outside causes and small but critical groups still hurt users. | — | Confirmed | | L3 Q3.9, Q3.11, Q3.22 | 2026-11-19 |
| D-28 | **The incident lifecycle has 11 named stages** (Detected, Triaged, Notified, Investigating, Diagnosed, Fix testing, Awaiting approval, Mitigating, Verifying, Resolved, Closed), plus Escalated / Handed off; each incident stores its current stage and the history of every stage change. | Names the full chain from Artifact 1 so it can be tracked. | — | Confirmed | | L3 Q3.15 | 2026-11-19 |
| D-29 | **The incident record has two parts:** about the error, and about the steps taken, with the 5 W's and 1 H for every step. | Extends R-11; other engineers can follow and reuse it. | — | Confirmed | | L3 Q3.15, Q3.17 | 2026-11-19 |
| D-30 | **Every tool is reached through a read-only connector** that translates its data into one common format (alert, log, metric, trace, deployment, error event). | The platform needs results, not internals; changing a tool changes only its connector. | D-5 | Confirmed | | L3 Q3.32 | 2026-11-19 |
| D-31 | An external **error-tracking platform** is read through its notifications (webhooks) and API, reusing its grouping. | No delay, no duplicated work. | — | Provisional | It's known whether the organisation uses one, and which. | L3 Q3.31 | 2026-11-19 |
| D-32 | **OpenTelemetry and W3C Trace Context** are the expected telemetry standards. This names open standards; it doesn't choose a tool (D-25). | Every service records traces in the same shape. | A-16 | Provisional | The organisation's telemetry is listed. | L3 Q3.30 | 2026-11-19 |
| D-33 | **The exact wait limit when monitoring is down.** | Needed for R-22; follows the investigation time limit. | D-22 | Open | D-22 is set. | L3 Q3.36 | 2026-11-19 |
| D-34 | **The three modelled incidents** in Artifact 3 (A: configuration regression, B: code regression, C: insufficient evidence) are the reference cases for later layers. | One shared set of incidents keeps every artifact consistent. | — | Confirmed | | L3 Artifact 3 | 2026-11-19 |

## Assumptions

| ID | Item | Rationale | Depends on | Status | Validated when | Source | Date |
|---|---|---|---|---|---|---|---|
| A-1 | Incident history exists **and is complete and accurate enough to learn from**. | Ranking causes depends on history. | — | Provisional | Past incident records are sampled and checked. | L1 Q1.1 | 2026-11-18 |
| A-2 | Every service has an identifiable owner. | Notifying the right person depends on it. | — | Provisional | Confirmed with the organisation. | L1 Q1.2 | 2026-11-18 |
| A-3 | Bringing scattered information together is the biggest pain point. | The MVP is built around it. | — | Provisional | Engineers' time is measured by investigation phase. | L1 Q1.16 | 2026-11-18 |
| A-4 | One organisation is enough to prove the platform's value. | D-1 depends on it. | — | Provisional | v1 shows results on that organisation's incidents. | L2 Q2.1 | 2026-11-18 |
| A-5 | The applications sending the most important alerts include Python. | D-2 depends on it. | — | Provisional | Alert history per application is checked. | L2 Q2.2 | 2026-11-18 |
| A-6 | One environment covers most of the important alerts. | D-3 depends on it. | — | Provisional | Alert history per environment is checked. | L2 Q2.3 | 2026-11-18 |
| A-7 | Deployment and configuration history is recorded somewhere the platform can read. | The reference scenario is a config change. | — | Provisional | Access is set up. | L2 Q2.6 | 2026-11-18 |
| A-8 | Synthetic fixtures are realistic enough to prove the platform works. | D-7 depends on it. | — | Provisional | Results on fixtures match results on cleaned past incidents. | L2 Q2.7 | 2026-11-18 |
| A-9 | The v1 workload stays small. | D-9, D-10, D-12 depend on it. | — | Provisional | Incident volume is measured. | L2 Q2.9 | 2026-11-18 |
| A-10 | Most simultaneous failures share one cause. | D-14 depends on it. | — | Provisional | Incident history is checked. | L2 Q2.17 | 2026-11-18 |
| A-11 | The backup provider gives results close enough to the primary. | D-13 depends on it. | — | Provisional | The same fixtures are run on both. | L2 Q2.19 | 2026-11-18 |
| A-12 | The platform can get read access to logs, metrics, traces and history. | The whole investigation depends on it. | — | Provisional | Access is set up. | L2 Q2.22 | 2026-11-18 |
| A-13 | Some usable AI model is available at acceptable cost and speed, and the data is allowed to reach it. | If not, the whole model setup changes (custom model, own GPUs). | — | Provisional | The provider is tested on the fixtures and the data policy is confirmed. | L2 Q2.22 | 2026-11-18 |
| A-14 | A sandbox copy of an application can be made. | Testing fixes depends on it. | — | Provisional | A sandbox copy of the reference application is built. | L2 Q2.22 | 2026-11-18 |
| A-15 | A human is available to approve. | Every production change depends on it. | — | Provisional | The ownership and on-call record is confirmed. | L2 Q2.22 | 2026-11-18 |
| A-16 | The application writes structured logs with a request ID or trace ID. | Joining evidence for a request depends on it. | — | Provisional | Sample logs from the reference application are checked. | L3 Q3.17 | 2026-11-19 |
| A-17 | Deployment records include the config diff with old and new values. | Incident A can only be linked through it. | A-7 | Provisional | Access to the deployment and config history is set up. | L3 Q3.26 | 2026-11-19 |
| A-18 | The monitoring exposes request counts, error counts and latency per endpoint. | Severity and frequency depend on it. | — | Provisional | The monitoring's available metrics are listed. | L3 Q3.18, Q3.21 | 2026-11-19 |
| A-19 | Past incident records include the confirmed cause. | Ranking causes by history depends on it. | A-1 | Provisional | Past incident records are sampled and checked. | L3 Q3.12, Q3.34 | 2026-11-19 |
| A-20 | A sandbox can run any mix of old and new code and config. | Telling config from code, and confirming a cause, depend on it. | A-14 | Provisional | A sandbox copy of the reference application runs both combinations. | L3 Q3.7, Q3.8 | 2026-11-19 |
