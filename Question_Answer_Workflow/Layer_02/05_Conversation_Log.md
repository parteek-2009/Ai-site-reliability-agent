# Layer 2 — Conversation Log

**Layer:** 2 — Scope and Constraints
**Artifact supported:** Artifact 2 — Scope and Constraints Document (`Artifacts/Artifact_02_Scope_and_Constraints_Document.md`)
**Built from:** Artifact 1 — Product Requirements Document
**Author:** Parteek
**Date:** 2026-11-18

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
    A["My answers<br/>to every question"]:::me --> B["Transcript<br/>Transcripts/Layer_02.md"]:::me
    B --> C["Claude polishes<br/>my messy answers"]:::ai
    C --> D["Claude extends / challenges<br/>knowns, unknowns, assumptions"]:::ai
    D --> E["I review<br/>what to keep, drop, change"]:::me
    E --> F["Final answers<br/>04_Final_Answers.md"]:::final
    F --> G["Artifact 2<br/>Scope and Constraints Document"]:::final

    classDef me fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef ai fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef final fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

---

## Log

| # | Questions | Agent | Conversation | Decision reached | Open unknowns | Artifact section |
|---|---|---|---|---|---|---|
| 1 | Q2.1 – Q2.7<br/>(A. Environment) | C | Layer 2 Claude session, 2026-11-18 | v1 serves one organisation; every piece of data marked with its organisation. One language (Python, from the reference scenario), then by "most regular and biggest alerts". One environment (the one with the most important alerts); both later. My platform catches alerts from the existing monitoring and reads its data, never replaces or changes it. Everything read-only: everyday data granted up front with sensitive bits masked; sensitive-by-nature sources locked until a human approves through the two-way message channel. 8 integrations. Deployment and config history read through read-only API access. v1 on sanitized synthetic fixtures, then cleaned past incidents, then real use. | Which languages the apps use and their share of alerts; how apps are split between cloud and private, and how to reach private infrastructure; where deployments and config changes are recorded | 2.1 Supported environments, 2.2 Supported application types, 2.3 Deployment boundaries |
| 2 | Q2.8 – Q2.14<br/>(B. Scope) | C | Layer 2 Claude session, 2026-11-18 | v1 is CLI + HTTP API only, with a clean readable report and approve/reject in the CLI; no dashboard. No Kubernetes and no microservices in v1: one program with clearly separated parts. An existing general model, no custom model, no own GPUs (incidents come in bursts). Multi-organisation needs full separation between companies, so not in v1. Repairs run only in a fresh throwaway sandbox with no production access, no real customer data, and time and resource limits. | — | 2.3 Deployment boundaries, 2.5 Provider assumptions, 2.6 Explicit non-goals |
| 3 | Q2.15 – Q2.20<br/>(C. Constraints) | C | Layer 2 Claude session, 2026-11-18 | Hard monthly infrastructure limit with warnings at 50% and 80%; if it runs out mid-incident, hand off with all evidence and ask to extend in the same message. Model cost per incident capped by priority and well below the human cost. Group alerts that share a cause, a small fixed number of incidents at once, the rest queued by priority. Investigation at most one-third of the human's average time, initial message within 30–60 s. Always switch to the backup provider first; priority only matters if the backup is also down. Requirements have a source; assumptions need a "validated when". | Exact budget; human cost per incident and the model price; peak number of simultaneous incidents; average human investigation time | 2.3 Deployment boundaries, 2.4 Budget constraints, 2.5 Provider assumptions, 2.7 Unresolved dependencies |
| 4 | Q2.21 – Q2.23<br/>(D. Decisions and assumptions) | C | Layer 2 Claude session, 2026-11-18 | A decision and its assumption are separate, linked entries; the decision stays provisional until the assumption is confirmed. Two kinds of assumptions: replaceable (only the brand changes) and ones the whole design depends on (listed). One decision log for the whole project, never deleted, with status and "validated when". No owner column. | — | 2.5 Provider assumptions, 2.7 Unresolved dependencies |

---

## Where Claude and I disagreed

The worksheet asks for disagreements between Claude and ChatGPT. Since I only used Claude, I recorded every place where **my original answer and Claude's answer differed**, and how I resolved it.

| Q | My original view | Claude's view | My resolution |
|---|---|---|---|
| 2.2 | Support the languages of the apps sending the most regular and biggest alerts | Also a known: the reference scenario is Python, so v1 must support it | Took both: Python in v1, then my rule for the next languages |
| 2.4 | Monitoring gives the alerts, my platform catches them | Also read logs, metrics and traces from it; never replace or change it | Took Claude's |
| 2.5 | Classify data into sensitivity groups; read-only; everyday data not a bottleneck | Also mask sensitive values, scope access, record every access, allow revoking; name the integrations | My final answer: two cases of data, 8 integrations, two-way message channel |
| 2.6 | Through an API, read-only (wasn't sure) | Config changes often live outside the code repository, so read them too | Took Claude's |
| 2.7 | Fixtures for v1, real incidents in v2/v3 | Add a middle step: cleaned past incidents before going live | Took Claude's |
| 2.12 | Own GPUs avoid overpaying for a rented GPU | Incidents come in bursts, so owned GPUs sit idle; pay the provider per use | Took Claude's: no own GPUs in v1 |
| 2.13 | Workflows differ; leakage and prompt injection | Biggest requirement: full separation between companies | Took Claude's |
| 2.14 | Sandbox, verifier, human, rollback | The question asks how to restrict; add the sandbox's walls | Took Claude's |
| 2.15 | Hard limit; stop when reached; ask to extend | Don't stop silently; warn before the limit | My final answer: warnings at 50% and 80%; hand off with evidence and ask to extend in the same message |
| 2.17 | Not answered | Group by cause, a small fixed number at once, queue by priority | Took Claude's |
| 2.19 | Backup provider; if both down, wait or hand off | For a P0, don't wait; hand off straight away | That point was misleading. Rewrote it: always switch to the backup first; priority only matters if the backup is also down |
| 2.20 | Requirements stop the AI harming the company | Some requirements are targets I chose; add a simple test | Took Claude's, kept my "design breaks / company breaks" line |
| 2.22 | Replaceable vs design-breaking (analogy) | Named list of the assumptions | Merged both |
| 2.23 | Decision log, owner is me | Format with columns and statuses | Took Claude's format; owner column left out |

---

**Reviewed by:** Parteek
**Date:** 2026-11-18
