# Layer 13 — Conversation Log

**Layer:** 13 — Implementation Planning and Delivery
**Artifact supported:** Artifact 13 — Complete Implementation Plan (`Artifacts/Artifact_13_Complete_Implementation_Plan.md`)
**Built from:** Artifacts 1 to 12
**Author:** Parteek
**Date:** 2026-11-28

---

## Agent used

| Agent | Used? |
|---|---|
| **C** — Claude | ✅ Yes |
| **G** — ChatGPT | ❌ No |

**Why only Claude:** the worksheet asks to take every question to both Claude and ChatGPT. I used only Claude, because from my past experience Claude has been better in a lot of things. So every answer here was challenged and extended by Claude alone.

## How I worked

For Layer 13 I changed how the review was done. Each point of my answer was marked **keep / change / drop** with the reason, and checked: is it practical, does the problem really happen, is there a simpler option, does it satisfy every stakeholder, would engineers adopt it. My assumptions and unknowns were checked too: which are really knowns, which are wrongly classified, which I missed, and when each assumption is validated. With no real company, "validated when" means a milestone and a test or demo.

For the milestone questions (Q13.10, Q13.38 – Q13.48) the v1 reference is D-15 (the MVP) plus Incident A, not Artifact 4's "Must" list. Disagreements with Artifact 4 are recorded as **Conflict with Artifact 4**, and Artifact 4 isn't changed now.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    A["My answers<br/>to all 58 questions"]:::me --> B["Transcript<br/>Transcripts/Layer_13.md"]:::me
    B --> C["Claude polishes<br/>my messy answers"]:::ai
    C --> D["Keep / change / drop per point,<br/>checked against the Decision Log"]:::ai
    D --> E["Assumptions and unknowns<br/>reclassified, validated at a milestone"]:::ai
    E --> F["I review<br/>the whole review"]:::me
    F --> G["Final answers<br/>04_Final_Answers.md"]:::final
    G --> H["Artifact 13<br/>Complete Implementation Plan"]:::final

    classDef me fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef ai fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef final fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

**Not answered (I didn't know):** Q13.13 (only a guess), Q13.14, Q13.19, Q13.21, Q13.30 and Q13.47, so Claude's answers were used. Q13.10, Q13.11, Q13.16, Q13.22, Q13.25, Q13.27, Q13.28, Q13.40 and Q13.46 I wasn't sure about.

**My notes on the review:** "everything looks good": approved as reviewed, my correct points merged with Claude's recommendations.

---

## Log

| # | Questions | Agent | Conversation | Decision reached | Open unknowns | Artifact section |
|---|---|---|---|---|---|---|
| 1 | Q13.1 – Q13.13<br/>(A. Repository Design) | C | Layer 13 Claude session, 2026-11-27 | One codebase with one folder per D-58 component and one file per job; three entry points (API, worker, executor). Contracts in `shared/contracts` as Pydantic models, imported as a package. The `workflows` module owns the Temporal client; the outbox dispatcher starts workflows, the API only signals. One adapter file per provider in the gateway, one provider at a time. Skill files in one place for versioning; retrieval its own module; the sandbox isolated by where it runs; the verifier platform code watching from outside; `evals/` with answer keys apart. M0 is the foundation with no AI, including the Incident A history fixture. Config, secrets and production credentials in three tiers. Prompts versioned in Git, never deleted. `uv.lock` for reproducible installs. | Whether a third provider adapter is needed (D-90) | Repository structure; Milestones; Human approval gates |
| 2 | Q13.14 – Q13.23<br/>(B. Development Toolchain) | C | Layer 13 Claude session, 2026-11-27 | uv with a frozen lockfile; Docker Compose with pinned images and health checks; one command brings up the dependencies, the three processes and fakes for every outside system. CI runs cheap checks first and blocks merging; Ruff for format and lint; type hints with a type checker, strict on the safety modules; pytest with markers. Paid tests skipped by default and run on a schedule with a test key and a spend cap. Production credentials never outside production's executor, enforced by the test setup. | mypy or pyright; the CI minutes; the cost of a paid run | Technology versions to verify; Testing commands |
| 3 | Q13.24 – Q13.37<br/>(C. Testing Strategy) | C | Layer 13 Claude session, 2026-11-27 | Parametrized and property-based unit tests; real-PostgreSQL integration tests for links, constraints, append-only and the outbox; time-skipping workflow tests plus replay tests; paid contract tests whose recordings feed the fakes; sandbox isolation tests with seeded bad code; an injection suite checked by outcomes; seven manual demos; exact duplicate counts; worker kills at every stage; one decision per action version; tamper tests at the workflow and the executor; fault injection after a write; restore drills with four backup moments; an evidence pack per milestone. | — | Testing commands; Acceptance criteria; Manual demos |
| 4 | Q13.38 – Q13.48<br/>(D. Milestone Design) | C | Layer 13 Claude session, 2026-11-27 | M0 Foundation; M1 intake and record with no AI and a scripted diagnosis stub; M2 investigation and diagnosis (a fake model first, then real providers; retrieval at the end); M3 the sandbox rollback test that confirms the cause; M4 approval, execution and verification together; M5 reliability, production monitoring, the baseline run and the release gates. The code runs the math, the model reads evidence and proposes causes. The suite is frozen at the end of M4. Ten improvements moved to optional experimentation. | — | Milestones M0-M5; Task breakdown; Deliverables |
| 5 | Q13.49 – Q13.58<br/>(E. Project Management) | C | Layer 13 Claude session, 2026-11-27 | A dependency graph plus a table with the reason for each dependency; contracts first for parallel work; only the expensive-to-change decisions must be final before M0; one risk and dependency table linked to the A- IDs; a review list of safety modules; completion criteria written before each milestone; per-milestone demos and a measured manual comparison at M5; the final report contents; stop before coding anything that crosses a boundary; seven absolute release blockers. | — | Dependency graph; File ownership; Risks and unresolved dependencies; Human approval gates |

---

## Conflicts with Artifact 4

Recorded, not fixed now. The v1 reference is D-15 plus Incident A.

| Artifact 4 item | Its tag | Layer 13's view | Q |
|---|---|---|---|
| Milestones start at M1 | — | An M0 foundation milestone comes first | 13.10 |
| **FR-10** every sandbox test angle on every candidate, seeded bad patches | Must | v1 needs only the sandbox rollback test for Incident A | 13.10, 13.43, 13.48 |
| **NFR-7** a P0 pausing a running P2, fixed slots | Must | Incident A is one incident; optional for v1 | 13.48 |
| **NFR-1** two intake copies behind a load balancer | Must | One copy plus monitoring retries (A-21) and R-41 is enough for the v1 demo | 13.48 |

---

## Where Claude and I disagreed

The worksheet asks for disagreements between Claude and ChatGPT. Since I only used Claude, I recorded every place where **my original answer and Claude's answer differed**, and how I resolved it.

| Q | My original view | Claude's view | My resolution |
|---|---|---|---|
| 13.1 | One folder per stage (investigation, diagnosis, fix, sandbox, testing) | One folder per component (D-58); shared components would be copied across stages | Both: my folder and file structure, by component |
| 13.4 | The adapter sends the request to all of the models | One provider at a time, primary then backup (D-13, R-89, R-97) | Took Claude's; my adapter per provider kept |
| 13.5 | Skills inside the folder of the part they belong to | One place, for versioning and rollback (R-101, R-132) | Took Claude's; one folder per skill kept |
| 13.6 | Retrieval inside investigation or diagnosis | Its own module: offline ingestion, used by several skills | Took Claude's |
| 13.8 | The verifier in the application code or the production environment | Platform code watching from outside (R-117, R-52) | Both: my "safest place that can monitor", as platform code |
| 13.10 | History first, then security or testing, then human-in-the-loop | The foundation first with the history as a fixture; human-in-the-loop in M4 | Both |
| 13.12 | Go back by deleting the commit | Never delete; revert or switch the pointer (R-101) | Took Claude's; Git kept |
| 13.16 | Give each service's local path | Docker Compose with addresses in `.env` (D-66) | Took Claude's |
| 13.23 | If it passes in test, it passes in production | A test environment is never an exact copy; separation enforced (R-5, R-52) | Both: my separate environments, enforced |
| 13.38 | Without AI, the platform diagnoses and the human writes the fix | Without AI is the plumbing with a scripted diagnosis; v1's fix is a rollback (R-114) | Both: my deterministic core kept |
| 13.39 | The first milestone gets to the possible root causes | That needs evidence and Bayes (M2); M1 is intake and record | Both: my demo moved to M2 |
| 13.40 | The model runs the maths; models in the third or fourth milestone | The coordinator code runs the maths (R-81); models in M2 | Took Claude's; "the model turns raw text into evidence" kept |
| 13.42 | Retrieval in the third milestone | The end of M2 (M3 is the sandbox) | Both: my manual-first order kept |
| 13.43 | The sandbox in the fourth or fifth milestone | M3, because it confirms the cause (R-19) | Took Claude's |
| 13.44 | Approval in the sixth milestone | M4, with execution and verification | Took Claude's |
| 13.46 | Monitoring only at the end | Health from M0, telemetry with each milestone, production monitoring at M5 | Both |
| 13.51 | Every assumption validated and every unknown resolved before coding | That can't be a gate; only the expensive-to-change decisions | Both: my stakeholder and adoption checks kept |
| 13.55 | Show revenue, burnout and money saved for each milestone | No real company; the comparison is measured at M5 | Both: my manual comparison kept |
| 13.58 | "The model lies" and "components stopping" block the release | Unsupported claims are a quality metric; a stop blocks only if it fails open | Both: my dangerous failures kept as blockers |

---

**Reviewed by:** Parteek
**Date:** 2026-11-28
