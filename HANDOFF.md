# HANDOFF — Read this first

This file is for Claude (or anyone) picking up this project after the context resets. It holds the crux: how the work is done, the rules, the mistakes already made (don't repeat them), and where Layer 1 ended.

**Last updated:** 2026-12-01 (artifact revisions started on branch `artifact-revisions`: Artifact 1 reviewed, new artifact format for all 13)

---

## 1. The project in one paragraph

Parteek is building an **AI Site Reliability Agent** by working through `AI_SRE_Engineering_Worksheet_1.pdf`: 13 layers and 645 questions, and each layer ends in one artifact. Parteek answers each question. Claude polishes the answers, then extends or challenges them. Parteek reviews and decides. Only after the answers are final are the layer's artifact and conversation log built.

**Author:** Parteek, working **solo**. There is no team. Never mention a team, team members or teammates anywhere in the repo; write "I" / "my" / "Parteek", never "the team" / "we" / "our" when talking about who made the project. (The worksheet's own question text, like "The team has six months…", stays word for word. Domain words like "engineering team" or "fallback team" inside answers are fine.)

**Reference scenario** (every artifact must stay consistent with it): a web application; an engineer deploys a new version; the deployment changes a configuration value; the app starts returning HTTP 500 errors; the monitoring detects the incident.

### Layer sizes
| Layer | Name | Qs | Artifact |
|---|---|---|---|
| 1 | Problem Discovery | 22 | Product Requirements Document ✅ **done** |
| 2 | Scope and Constraints | 23 | Scope and Constraints Document (built from A1) ✅ **done** |
| 3 | SRE Fundamentals | 37 | Incident and Evidence Catalog (A1, A2) ✅ **done** |
| 4 | Requirements | 34 | Requirements Specification (A1–A3) ✅ **done** |
| 5 | Threat Modeling | 28 | Threat Model (A3, A4) ✅ **done** |
| 6 | System Architecture | 39 | System Architecture Document (A4, A5) ✅ **done** |
| 7 | Data, APIs and Events | 64 | Data and Interface Specification (A4, A6) ✅ **done** |
| 8 | Workflows and State Machines | 48 | Workflow Specification (A6, A7) ✅ **done** |
| 9 | Agent Architecture | 53 | Agent Design Specification (A3, A7, A8) ✅ **done** |
| 10 | Inference and Retrieval | 64 | Inference and Retrieval Spec (A2, A9) ✅ **done** |
| 11 | Safe Remediation | 92 | Safe Remediation Specification (A5, A8, A9) ✅ **done** |
| 12 | Reliability and Evaluation | 83 | Reliability and Evaluation Spec (A3, A4, A10, A11) ✅ **done** |
| 13 | Implementation Planning | 58 | Complete Implementation Plan (A1–A12) ✅ **done** |

The question text can be extracted with `pdftotext -layout AI_SRE_Engineering_Worksheet_1.pdf -` (pdftotext is installed).

---

## 2. Golden rules (non-negotiable)

1. **Ask before every action.** Parteek said: *"whichever action you will take ask me first."* No file is created, edited or committed without his go-ahead. Explaining or answering in chat is fine.
2. **Only Claude is used, no ChatGPT.** The reason, in Parteek's words: *"from my past experience Claude has been better in a lot of things."* The worksheet's "Claude vs ChatGPT disagreements" section becomes **"Where Claude and I disagreed"**.
3. **Use Parteek's own language.** When an answer builds on his points, keep his words and phrasing: "noise vs actionable", "bucket it", "give the engineer…", "show everything cleanly with evidence", "loop back", "money and reputation (credibility) loss", "work with humans, not replace them". Write simply, the way he talks. Don't rewrite it into formal or corporate English.
4. **No owner names anywhere.** No "Owner: TBD", no owner column, no names on assumptions or unknowns, in any file. Assumptions are still marked *provisional*, with a "validated when" condition.
5. **This is not a real organisation.** It's a project. Don't add steps like "ask the engineers separately" or anything that needs real people in a real company.
6. **No technology, vendor or model names in the answers** where a layer's focus forbids it (Layer 1 did). But **don't print the layer's rule or policy text inside the artifact**; just follow it silently.
7. **Everything is done by Parteek, not blindly by AI.** Claude proposes and Parteek decides. Never treat something as final until he has said so.

---

## 3. The workflow for every layer

1. Parteek records his answers, transcribed into `Transcripts/Layer_N.md` (messy Hindi and English, Wispr Flow). **Read all of it**, in chunks of about 250 lines, since big reads hit the token limit.
2. **Present the review in chat** (not in files), question by question, in this exact format:
   - **The question** (worksheet text)
   - **My answer**: Parteek's answer, polished, in his language
   - **Claude's review / recommended answer**: extend or challenge it, adding knowns, unknowns and assumptions only where they change the answer
3. Parteek reviews and gives short notes per question ("good", "drop point 1", "mix mine and yours", "use my language").
4. Apply his notes and show the updated final answers in chat. Flag anything he didn't comment on, and ask about it.
   - **Merge rule (from Layer 3):** where his point is correct and Claude extends it, the final answer **mixes both** (his correct points + Claude's additions). Points Claude flagged as wrong are **dropped**, not kept. Final answers in 04 don't say "your point" or "Claude's point"; they just read as one answer.
   - "His language" means his **vocabulary/wording** only, not his original answers verbatim and not extra content.
   - **From Layer 4:** when he gives notes, first reply only "yes, I got it" with a short list of what will change, and **wait for "proceed"** before showing the final answers.
   - **Dropped ideas:** when he drops one of his own ideas but wants his thinking seen, record it in an **"Ideas I considered and dropped"** table (idea + why dropped) in 05 and in the artifact, and as a "considered and dropped" decision in the Decision Log. It is not used in the design.
   - In final answers, write **"the platform"** instead of his "we" about what the system does, so it never reads as a team.
   - **From Layer 5:** if he says he has already reviewed and approved the answers in chat, skip showing the final answers again and write the files directly (still no commits without his approval).
   - **Points he worked out himself later:** if he first answers a question one way and later, without AI, works out the right answer in another question, record both in 02 ("First answer" / "Later, without AI") and count those points as his in 04, not as Claude's.
   - A question that asks only for the damage or the risk gets only the damage in 04; the fixes go to the artifact's controls.
5. After he approves, create the files (asking first):
   - `Question_Answer_Workflow/Layer_N/01_Questions.md`: worksheet questions, copied word for word
   - `Question_Answer_Workflow/Layer_N/02_Original_Answers.md`: Parteek's answers without AI (only cleaned-up wording)
   - `Question_Answer_Workflow/Layer_N/03_AI_Answers.md`: Claude's first review, before Parteek's feedback
   - `Question_Answer_Workflow/Layer_N/04_Final_Answers.md`: the agreed answers, with a "Review decisions" table
   - `Question_Answer_Workflow/Layer_N/05_Conversation_Log.md`: the conversation log
   - `Artifacts/Artifact_N_<Full_Official_Name>.md`: the layer's artifact. **Naming rule:** use the worksheet's full official artifact name, words joined by `_`, no short forms. E.g. `Artifact_01_Product_Requirements_Document.md`, `Artifact_02_Scope_and_Constraints_Document.md`, `Artifact_03_Incident_and_Evidence_Catalog.md`.
   - **Numbers are always two digits** (`01`–`13`) in artifact, layer-folder and transcript names, so GitHub lists them in order: `Artifact_11_…`, `Layer_11/`, `Transcripts/Layer_11.md`. Text such as "Layer 11" or "Artifact 11" stays as normal words.
   - **Update `Decision_Log.md`** (repo root, one log for the whole project): add the layer's new requirements (R-), decisions (D-) and assumptions (A-), with rationale, depends on, status, validated when, source and date. Never delete entries; mark changed ones "Changed" and add a new entry. No owner column.
6. **02 and 03 are history and are never edited later.** When a decision changes, update **04, 05 and the artifact together**, and keep them in sync. After any change, grep all three to confirm.

**Tip to save time:** review one section at a time (A, B, C…) instead of all questions at once. Layer 1 took 2.5 hours, mostly on setup that is now decided.

---

## 4. How artifacts must look

- **Format:** Markdown (`.md`), in `Artifacts/`.
- **Title:** just the artifact's name, with no number: `# Product Requirements Document`, not `# Artifact 1 — Product Requirements Document`. The file names keep their numbers (`Artifact_01_…`).
- **No header table** (no Built from, Source answers, Conversation log, Author or Agent used rows). **No layer rule line.**
- **Don't mention the worksheet anywhere** in an artifact.
- **No "Answers: Q…" lines** under the section headings. Every question in the layer must still be covered by the artifact; check it against the layer's 04 file.
- **Don't include** the worksheet's **completion table** (section / questions / done) or the **acceptance checks checklist**. Parteek asked for both to be left out.
- **Do include:** an Assumptions table (provisional, validated when, no owners) and an Open unknowns table (no owners). The "Where Claude and I disagreed" table belongs in the layer's 05 conversation log; Artifact 1 no longer has it (removed in its review on 2026-12-01), and Artifacts 2–13 still do until they are revised.
- **No "Reviewed by" or "Date" lines** at the end.
- **Mermaid diagrams are wanted:** they should look good, with a **moderate** amount of colour. The look should be sleek and calm, not a rainbow.
  - **No colour key or legend table.** The reader shouldn't have to remember what each colour means.
  - **No coloured `rect` blocks in sequence diagrams**: they made the text unreadable in dark mode. Use `Note over A,B: 1 · Phase name` bars for the phases instead.
  - **No emojis in diagram labels.**
  - Palette (pale fill, thin stroke, dark text; works in light and dark mode):
    ```
    classDef step  fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A   %% neutral steps
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81   %% what the agent does
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E   %% humans
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F   %% decisions / checks
    classDef good  fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B   %% final good outcome only
    classDef bad   fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D   %% failure / NEVER only
    style SUBGRAPH fill:transparent,stroke:#6366F1,stroke-width:1px,stroke-dasharray:4 4
    ```
  - **Mermaid gotcha:** a label that starts with `1. ` renders as **"Unsupported markdown list"**. Use `①②③` or `Step 1:` instead.
  - **GitHub clipping fix (always):** start every `flowchart` block with `%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%` on its first line. Without it, GitHub cuts off the end of longer labels (it sizes boxes with one font and draws with another). Both keys are needed: newer Mermaid reads the top-level one, older reads the `flowchart` one.
  - **Boxes with no arrows** in a subgraph get laid out in one long tiny row. Add invisible links (`A ~~~ B ~~~ C`) to stack them.
  - Put labels with special characters in quotes: `A["text (with brackets)"]`. Avoid `;` in sequence-diagram messages.
  - **Render-check every diagram before saying it's done.** Build a page in the scratchpad that loads `https://cdn.jsdelivr.net/npm/mermaid@11.4.1/dist/mermaid.min.js`, render each ```` ```mermaid ```` block with `theme:'dark'`, serve it with `python -m http.server` on 127.0.0.1, open it in the built-in browser, and check that there are no errors and no "Unsupported" text. `file://` pages can't run JS in the browser pane, so a local server is needed. Stop the server afterwards.

---

## 5. Mistakes Claude made in Layer 1 (don't repeat them)

| Mistake | What to do instead |
|---|---|
| Kept the acceptance checklist and removed the completion table when Parteek said to leave out the table (he wanted both out) | Neither goes in the artifact. If an instruction is ambiguous, ask which item he means. |
| Added a colour key/legend table to the PRD | No legends. Diagrams must be readable on their own. |
| Printed the layer rule ("No technology… is named") inside the artifact | Follow the rule silently and don't print it. |
| Used too many strong colours, plus coloured `rect` blocks in the sequence diagram, so the text was unreadable in dark mode | Use the moderate palette above and phase `Note` bars. |
| Numbered diagram labels like `"1. Receive alert"` showed as "Unsupported markdown list", and this wasn't caught at first | Use ①②③ and always render-check. |
| Polished answers into formal English instead of Parteek's words | Use his own language and phrasing. |
| Files listed several team members and said "the team decided", though Parteek is building it alone | Parteek is the only author. Write "I" / "my" / "Author: Parteek". |
| Added "We can ask engineers separately…" | This isn't a real organisation, so don't add steps that need real people. |
| Left "Owner: TBD" in answers | No owners at all. |
| The PRD got overwritten by an old copy (an editor tab or OneDrive saved the stale version at 16:03), and Claude didn't notice | After writing, check on disk (grep for new and old content, look at the timestamp). Ask Parteek to close open editor tabs of files before Claude rewrites them. |
| Updated one file but not the others that contain the same content | After any change, update 04, 05 and the artifact together, then grep all three. |
| Wrote "Quality can even improve" | Parteek wants confident wording: "Quality will improve." |
| Built Artifact 7 without reading the worksheet's ARTIFACT 7 page, and put SQL, Python and JSON code in it | Read the worksheet's ARTIFACT N page (required sections and acceptance checks) before building. **No code in artifacts**: plain tables and Mermaid diagrams only. |
| After the context was summarised (Layer 8), the chat review drifted: emoji marks, and the questions not written out | Keep the review format: the full question text first, then his answer, then the recommended answer, with a plain **Flag** line. No emojis. |
| Wrote "chatbot" for the model while polishing his answers (Layer 9) | Write LLM or SLM, never chatbot. |
| Cited a wrong Decision Log row in the chat review (D-44 for budget caps; it's the restore target) | Check every cited ID against `Decision_Log.md` before writing files. |

---

## 6. Layer 1: final state and key decisions

**Files:**
- `Question_Answer_Workflow/Layer_01/01_Questions.md` … `05_Conversation_Log.md`
- `Artifacts/Artifact_01_Product_Requirements_Document.md`: sections 1.1 Problem statement, 1.2 Target users, 1.3 User journey, 1.4 Core use cases, 1.5 Product boundaries, 1.6 Success definition, 1.7 Explicit non-goals. Revised after Parteek's word-by-word review on 2026-12-01 (branch `artifact-revisions`).
- `Transcripts/Layer_01.md`: the raw recording of the Layer 1 answers.

**Decisions later layers must stay consistent with:**
- **The underlying problem:** alerts are noisy, information is scattered, it's not clear who should handle an alert (people wait for someone else or several jump in at once), failures repeat, and time goes into collecting rather than deciding. At 2 AM tired engineers misdiagnose, which leads to unnecessary fixes and more downtime.
- **Ownership:** keep a record of owners and on-call. Notify the owner and on-call first and investigate in parallel. For now, assume the record exists and is accurate (A3 in Artifact 1, A-61). (Helpers and the fallback team were removed in the 2026-12-01 review.)
- **What the engineer does today:** Parteek's 14 steps in Artifact 1 section 1.3. Step 6 looks for a safe immediate mitigation (apply it and check whether the impact decreases, or keep investigating); this replaced the old "guilty-looking change is undone straight away" shortcut. Ask for help / escalate in steps 5–10; extra alerts are handled as part of the existing incident.
- **Right after an incident:** check the alert and dashboards: real, noise, or part of an existing incident (noise history is used; noise is logged with the reason), snapshot the evidence, severity **High / Mid / Low** for now, mainly by customer/business impact (D-117: exact levels decided later; conflicts with D-35 P0/P1/P2; no 30–60 s), then notify the team and wake up the on-call with the **initial message**: what the error is about and what the platform will do, from the alert alone, before investigation (R-143; its content is decided).
- **The platform's general workflow (D-116, 14 steps, replaced D-114):** check recent changes (deployments, configuration, feature flags, infrastructure, dependencies) → safe immediate mitigation if obvious (human approves → apply → check the impact decreases) → previous/similar incidents → investigate (logs, metrics, traces, dashboards, documentation, dependencies) → hypothesis tested in a safe copy, confirm or reject, repeat → mitigate/recover if not already recovered (human approves → apply → check) → permanent fix tested in a safe copy until the tests pass → human approves the exact change → apply to production → independent check → close with the full record (timeline, cause, actions, follow-up items; the record is kept from step 1). If recovery isn't confirmed or can't be told, hand it to the on-call. Throughout steps 5–10, hand off when the evidence isn't enough, another team's service is involved, or it's a new kind of failure. The reference scenario follows the same 14 steps (rollback at step 6, step 10 skipped). **Loop back when tests fail (R-4)** stays in the Decision Log, but Artifact 1 leaves it out for now; Parteek will add it later.
- **Approver:** the service or code owner, or on-call acting for them, or a senior engineer when only they have the authority (R-142). The system never approves itself, and an approval covers only the exact change.
- **Humans come in at three points (R-144):** before any production change (including undo), when evidence isn't enough, and when it's a new kind of failure.
- **Incomplete evidence:** don't guess, ask for the specific missing evidence, propose no change, record the gap, stop within a time limit.
- **Trust:** evidence with links; controls (no irreversible actions alone, every change can be undone, engineers can override and turn it off); no guessing; documented steps; a track record on past incidents; and a proof demo (the reference scenario plus a second run that escalates instead of guessing).
- **MVP (80/20, D-113):** sort the alert and group duplicates, find the evidence from scattered information, find the cause and test it, a small fix (undo a recent change or put back an old setting) tested in a safe copy, into production after human approval, monitor it, record everything, inform people at each stage, hand off honestly. Later: edge cases and general code repair.
- **Why it works:** a new part in Artifact 1 section 1.5 (it follows the steps engineers already take, nothing new to learn, sources on every step, history used every time).
- **Success:** verified recovery (not claimed), the end-to-end demo, and money (human-only cost vs AI + human, e.g. 5 days → 2), **making sure quality stays the same — work with humans, not replace them. Quality will improve.**
- **Never:** a production change without approval, self-approval, deleting or overwriting data, changing access, permissions or secrets, turning off monitoring, editing its own tests or rules, acting outside scope, following instructions inside logs or data, exposing sensitive info, repeating a change whose outcome is unknown.
- **Record:** one organised, never-edited record of what, where (link), when, why, and who or what. Keep copies of the original evidence. It survives restarts and works like a memory layer.

**Assumptions (provisional):** A1: history is complete and accurate; A2: every service has an owner; A3: the organisation keeps an up-to-date ownership record and on-call rotation (replaced "scattered information is the biggest pain point").
**Open unknowns:** alert action rate, phase timings, repeat rate, whether an ownership record exists, blast radius and availability commitments, approval rules / two approvers. (The initial-message content is no longer open.)

---

## 7. Where things stand and what's next

- Layers 1–13 are **complete**: `Artifacts/Artifact_01_Product_Requirements_Document.md`, `Artifacts/Artifact_02_Scope_and_Constraints_Document.md`, `Artifacts/Artifact_03_Incident_and_Evidence_Catalog.md`, `Artifacts/Artifact_04_Requirements_Specification.md`, `Artifacts/Artifact_05_Threat_Model.md`, `Artifacts/Artifact_06_System_Architecture_Document.md`, `Artifacts/Artifact_07_Data_and_Interface_Specification.md`, `Artifacts/Artifact_08_Workflow_Specification.md`, `Artifacts/Artifact_09_Agent_Design_Specification.md`, `Artifacts/Artifact_10_Inference_and_Retrieval_Specification.md`, `Artifacts/Artifact_11_Safe_Remediation_Specification.md`, `Artifacts/Artifact_12_Reliability_and_Evaluation_Specification.md`, `Artifacts/Artifact_13_Complete_Implementation_Plan.md`, `Question_Answer_Workflow/Layer_01–13/`, and `Decision_Log.md` (R-1…R-141, D-1…D-112, A-1…A-60). Ask Parteek before committing anything; he wants one commit per file with good messages, then push.
- **Layer 2 key decisions:** v1 = one organisation, Python only, one environment, CLI + HTTP API only, one program (no microservices, no Kubernetes), an existing general model (no custom model, no own GPUs), sanitized synthetic fixtures first, primary + backup provider (always switch to the backup first), hard budget with warnings and a hand-off. The project = an imaginary organisation (the reference scenario's company); v1 is proven for one organisation and could become a product later.
- **Layer 3 key decisions:**
  - **Three modelled incidents** (the reference cases for later layers), all in the reference Python web shop:
    - **A:** v1.8.0 changes `PAYMENT_PROVIDER_URL` (missing `https://`), so `/checkout` returns 500
    - **B:** v1.9.0 adds a defect in the discount function, so `/cart/discount` returns 500, rolled out gradually
    - **C:** 25% 502s at 02:40 with logs missing, no traces and no recent change, so it escalates
  - **The lifecycle has 11 named stages:** Detected, Triaged, Notified, Investigating, Diagnosed, Fix testing, Awaiting approval, Mitigating, Verifying, Resolved, Closed, plus Escalated / Handed off.
  - **The incident record has two parts:** the error, and the steps taken, with the **5 W's and 1 H** per step.
  - **Restore first, fix later.**
  - **Timing is never proof:** a cause needs linkage plus undo/sandbox confirmation.
  - **Hand-offs** need explicit acceptance.
  - **Monitoring down:** continue at lower confidence, wait minutes not days, recovery is "can't tell".
  - **Six stop-and-escalate conditions.**
  - **Read-only connectors** into one common format.
  - **OpenTelemetry / W3C Trace Context** are named as standards (not tool choices).
- **Layer 4 key decisions:**
  - **Requirement IDs:** FR-1…FR-15 (functional), NFR-1…NFR-12 (non-functional), QR-1…QR-7 (quantified values). Priority is **Must** (MVP, D-15) or **Should** (v1 after the MVP). Provisional milestones are M1 Intake and record, M2 Investigation and diagnosis, M3 Restore and fix testing, M4 Approval, execution and verification, M5 Reliability and limits.
  - **After submission:** a recent deployment check by **priority × deployment timeline** ("close" = about the last hour). The sandbox rollback test comes first, and only the cheap snapshot runs until its result.
  - **Causes are hidden states** ranked with Bayes from history (estimates), always with an "unknown/new cause". Evidence is collected one by one by **information gain per cost**.
  - **Duplicates:** fingerprint matching with **no time window**.
  - **Approval** is tied to the exact version, with timers per priority. **Incident classes = P0/P1/P2** for now.
  - **Provisional values:**
    - intake p95 ≤ 500 ms; event p95 ≤ 1 s; acknowledgement p95 ≤ 5 s
    - model calls 30 s / 120 s; 3 attempts
    - 10 concurrent investigations, and a P0 can pause a P2
    - 30/60-minute time limits until R-14 is measured
    - call caps 200/100/50; token caps 1M/500k/250k
    - restore 5 min loss / 1 h
  - **The platform is never the only path for alerts.** Masking is deterministic and fails closed.
  - **Performance** uses p50/p95 bands (early / ideal / late) over the whole incident journey.
  - **Dropped idea (Q4.20):** minimum human time ÷ 2, kept only as visible thinking.
- **Layer 5 key decisions:**
  - **Artifact 5 sections:** assets AS-1…8, threat actors TA-1…7, attack surfaces SF-1…9, trust boundaries (with 2 diagrams), abuse cases AB-1…13, security controls SC-1…15, residual risks RR-1…8, security test cases ST-1…15.
  - **The model is never trusted** and has no power: instructions and data are separated and labelled, output is a fixed format with fixed action types, deterministic code checks every proposal.
  - **Trust boundaries (D-56):** untrusted = model and output, incoming data, generated code, sandbox inside, API edge; trusted = deterministic platform code and the append-only record; production = the protected asset, reached only by the **executor** (the only write access). A deterministic **verifier** owns the tests.
  - **No shell, no model-written SQL on production, no fetching URLs from logs by default.** Connectors hold credentials; credentials never reach the model.
  - **Permissions:** each engineer only their own services, deny by default, access to another service granted by its owner; owner notified, repeated attempts reach the platform owner.
  - **Approval:** second factor, owner or on-call, no self-approval or requester approval, a **fingerprint** of the exact change compared at the moment of use.
  - **Exactly once:** idempotency key per action, intent recorded first, the external system asked after a crash.
  - **3 model attempts = 1 normal call + 2 retries** (main, main with the error fed back, backup).
  - **Identity (D-55):** the organisation's single sign-on with a second factor; no dashboard in v1.
  - **The audit record** is hash-chained; passwords and codes are never stored.
- **Layer 6 key decisions:**
  - **The work leaves the request:** the API answers with an incident ID within seconds; a background worker does the actual investigation (R-55, R-56).
  - **Modular monolith (D-57):** one codebase, folders `api` / `worker` / `shared`, separate entry points for the **API, worker and executor** processes; the executor is apart because it holds production credentials. Plus disposable sandbox containers, Temporal, PostgreSQL, an artifact store (object storage), Prometheus + Grafana.
  - **Components by responsibility (D-58), CO-1…CO-18:** incident receiver, incident record store, investigation orchestrator, model gateway, knowledge retriever, evidence collector, connectors, masking layer, root cause finder, **diagnosis reviewer** (before any fix), fix writer, sandbox test runner + verifier, approval service, production executor (trusted dispatcher), recovery verifier, artifact store, platform health monitor (R-44 bands), notifier.
  - **ADR-1…ADR-14:** FastAPI + Pydantic, PostgreSQL + SQLAlchemy + Alembic, Temporal (implements R-38 checkpoints), BM25, hardened disposable container, OpenTelemetry + Prometheus + Grafana (internal only, D-8 holds), Docker Compose, uv.
  - **Model providers (D-62):** Anthropic primary, OpenAI backup; **both have a large model for big reasoning tasks and a smaller, cheaper model for small tasks; on failure each task goes to the same-size OpenAI model**; an adapter per provider in the gateway. **Tinker rejected** for v1 (fine-tuning, D-11).
  - **Large files** go to object storage with a link + hash in PostgreSQL (R-59). **No path from the sandbox to the executor** (R-60).
  - **Open:** hosting, object storage, data policy for both providers, exact models per size, stronger sandbox runtime, whether Temporal gets its own database server (a shared PostgreSQL outage pauses workflows).
- **Layer 7 key decisions:**
  - **Identity (R-61):** a UUID (v7) master ID given by the API on acceptance; every record has its own ID and links to it; the incident points to a services catalog; workflow ID `incident-<id>`.
  - **17 PostgreSQL tables (D-69)**, written as plain tables in Artifact 7 section 7.2. **Append-only (R-63)** except the incident's current-state fields, an action's status, outbox status and reservation status; every change is also an event.
  - **Concurrency (R-64):** only the workflow changes the stage; a version column; parallel steps write their own rows. **Duplicates (R-65):** unique (source, alert ID), a partial unique index on the active fingerprint, the idempotency key.
  - **API (D-72):** `/v1/` endpoints for intake (202), state, events, stream, patches, artifacts, approve, reject, pause, resume, cancel; `/livez`, `/readyz`, `/metrics`. RFC 9457 errors (R-71); roles (D-74); `/v2/` beside `/v1/` (D-75); opaque artifact IDs, never paths (R-70).
  - **Events (D-76, R-68):** CloudEvents envelope, a UUID per event, a per-incident sequence number, hash-chained, summary/full detail levels; the public timeline never comes from Temporal's history (R-69). **SSE** with `Last-Event-ID` replay; the CLI follows it in v1 (D-77).
  - **Outbox (R-66):** incident + outbox row in one transaction; dispatcher with `SKIP LOCKED`; reconciliation sweep; the workflow's first step checks the record exists. **Idempotency keys (R-67)** with a request hash, `422` on a different payload. **Kafka** only with high volume or many independent consumers (D-79).
  - **Q7.57 – Q7.63** were answered aloud but not recorded, so Claude's answers were used; Q7.56 and Q7.64 were not known / not answered.
  - **Open:** monitoring tools' fields, real event volume, retention periods, login groups to roles, signed links, the dispatcher's retry limit.
- **Layer 8 key decisions:**
  - **One incident workflow per incident (R-72):** `incident-<id>`, started by the outbox dispatcher; the workflow only coordinates and is the only writer of the stage; every outside call is an activity. **Task queues (R-73):** `investigation`, `sandbox`, `executor` (executor only on the executor process).
  - **States (R-74):** incident states stay high level (the 11 stages plus Escalated / Handed off, starting at Detected); each action has its own states, including **expired** and **unknown**; a deterministic state checker with an allowed-moves table.
  - **Testing to review (R-75):** required tests block; advisory checks may fail with a warning; Parteek's exceptional case (a test that can't pass in any possible way, no alternative) may reach review, clearly explained.
  - **Approval wait (R-76):** durable timer and signal; an expiry is recorded, re-checked and asked again one level higher, never deleted.
  - **Unknown outcomes (R-77):** never repeated blindly; reconcile by asking the pipeline (key or run ID), the deployed version and the target. **One retry owner (R-78):** the activity's policy; SDK retries off.
  - **Replay (R-79):** deterministic workflow code, worker versioning or version markers, replay tests before deploys. **Cancellation (R-80):** Handed off before Mitigating; during a write the human chooses, never shown as reversed.
  - **Activity limits (D-81)** provisional; **delivery guarantees (D-82):** at-least-once plus idempotency, never at-most-once for actions.
  - **Open:** whether the pipeline can be queried by key, measured activity limits, advisory checks per service, Temporal SDK versioning.
- **Layer 9 key decisions:**
  - **Instructor and doer (R-81):** the LLM plans, proposes and requests tools; the harness performs. The **coordinator**, deterministic code inside the workflow, controls the cycle (information gain per cost, Bayes update, threshold, stopping). Skills: evidence collection, hypothesis generation, diagnosis, patch writing, critic, instruction labeller; each a skill file with deterministic steps, structured output and very detailed instructions; contracts also checked by code. Approval, policy and writes stay outside the agent.
  - **Tool registry (R-82):** allowlist; classes read / sandbox / write (write only the executor); each tool checks its own parameters; scope and caps enforced by code; credentials only in connectors, scoped to the incident; a tool-call ledger stops repeats.
  - **Hypotheses (R-83):** mutually exclusive, with Parteek's **"other rare causes"** box (own state above about 2–3%, below about 1% combined, D-83) plus "unknown / new cause".
  - **Evidence (R-84):** three times (happened, range queried, collected), source link, content hash re-checked before use; fake or foreign evidence IDs removed by code.
  - **Missing evidence (R-85):** never escalated blindly: noted, skipped, asked of the human at the end, escalated if still uncertain.
  - **Critic (R-86):** separate, no power; accept / revise / escalate; can request evidence; a human can ask for evidence after the threshold (probabilities only); invalid response fails closed.
  - **Near-threshold exception (R-87, Parteek's):** within 1–2% (D-84) with no evidence left, ask the human and move to testing.
  - **Revision and stop (R-88):** at most 2 revisions (D-85), no-improvement rule, budget extension by priority with D-48 timers.
  - **Model agreement isn't ground truth (R-89)** — Parteek's fight example is in Artifact 9 section 9.8. **Instruction detector (R-90):** scanner, then a small model with no power; labelled, never cut out.
  - **Evaluation (R-91):** calibration (threshold plus n), accuracy top-1/top-3, coverage, unsupported claims ratio, unnecessary and missed escalations, critic catches and false rejections, efficiency per class.
  - **Open:** real hypothesis cut-offs, near-threshold margin, revision cap, retrieval caps per priority (D-86), metric targets.
- **Layer 10 key decisions:**
  - **Gateway (R-92):** the agent sends one ModelRequest to the model gateway; one deterministic adapter per provider (Parteek's "deterministic layer"); ModelResult with the exact model snapshot, typed content blocks, stop reason and usage; ToolProposals checked against the registry; capability matrix routing.
  - **Completeness (R-93):** stop reason and the stream's final event; malformed output never acted on and never repaired by a model; schema plus meaning checks. **Refusals (D-87):** both approaches recorded, decided later (Parteek's: retry, then the other provider, then change the request; Claude's: no retry, to the human).
  - **Budget (R-94):** the token is the unit; input, output and cached tokens separately; worst-case reservation before every call, held when usage is unknown; maximum output per purpose set in the API (D-89).
  - **Concurrency and time (R-95, R-96):** the incident limit still applies with APIs; gateway rate limiter; per-incident parallel call limit (D-88); call timeouts nested inside the deadline, provider delays don't stop the clock.
  - **Fallback (R-97):** automatic (D-13), turned on only after the second provider passes the fixtures.
  - **Retrieval (R-98, R-99, R-102):** BM25 over runbooks and past incidents, heading-aware chunks with heading paths, catalog, masking; immutable index revisions, citations with version, span and hash, staleness signals, tombstones, permission filtering; measured with recall@10, precision@10, MRR on a labelled test set.
  - **Context and versions (R-100, R-101):** deterministic selection first, a small model never silently drops; evidence versus guidance; contradictions side by side; summaries keep evidence IDs and never replace the records; everything needed to reproduce a diagnosis is kept.
  - **Parteek's ideas:** incident memory as hints, never evidence (R-103); the open-source small-model experiment (D-90); optional runbook drafts reviewed by a human (D-91); the two-children example for fine-tuning (Artifact 10 section 10.4); **research after all the layers** (D-93, in Artifact 10).
  - **Later versions are kept apart:** semantic, hybrid and semantic-chunking retrieval (D-92), open-source small models, Tinker and fine-tuning, own GPUs and runbook drafts sit in Artifact 10's "Later versions (not v1)" section with the condition for each. Keep doing this in later artifacts: never mix later-version or optional items into the v1 sections.
  - **Open:** refusal handling, parallel call limits, maximum output per purpose, chunks per search and the staleness period (D-94), index revision retention (D-26).
- **Layer 11 key decisions:**
  - **Six separate steps, six owners:** the agent proposes, the launcher isolates, the trusted harness tests, a human approves, the dispatcher executes, the verifier verifies; no component both proposes and authorizes.
  - **Patch (R-104 – R-106):** an append-only patch record with the base commit, structured diff (hunks), a reason per hunk and a SHA-256 fingerprint over diff + base commit + target, recalculated at every step; an editable-file boundary list per service (D-100); 2–3 candidates (R-31); each unique fix gets at most 2 revisions after it fails (D-95, Parteek's note).
  - **Sandbox (R-107 – R-109):** a hardened disposable container on a separate sandbox host, namespaces, non-root, seccomp, no network, no Docker socket; cgroup limits measured from normal runs (D-96); timeouts from outside; Parteek's copy-of-copy idea is the base image, rebuilt per version; deleted after each run with a cleanup sweep; the platform owns the sandbox config, the model only requests from a fixed menu.
  - **Tests (R-110, R-111):** the trusted suite is never written by a model and is mounted read-only; reproduction fails before and passes after; a separate test writer (Parteek's idea) writes only the new reproduction test; results only come out, tied to a run ID; candidates run one at a time.
  - **Approval (R-112, R-113):** the approval binds the fingerprint and the policy version; endpoints take only the action ID and decision; a changed policy is re-checked by code; the approver's authority is re-checked at execution; a rejection wins (two approvers still open, D-24).
  - **Dispatcher (R-114 – R-116):** no write tools for the model; a fixed set of action types; loads by ID from trusted storage; checks right before execution; compare and stop on a version mismatch; the idempotency key is recorded before the action; a timeout means unknown and goes to reconciliation; no automatic retry while unknown.
  - **Verification and rollback (R-117 – R-119):** required and advisory predicates in every part of the window; verified, failed, inconclusive by code; a verification window (15 min minimum) decides Resolved, then Parteek's 24–72 h watch period (D-97) before Closed; rollback is its own approved action linked "reverses".
  - **Later versions:** fix-size classes (D-98) and parallel candidate testing (D-99) are in Artifact 11's "Later versions (not v1)" section.
- **Layer 12 key decisions:**
  - **Self-observability (R-120 – R-123):** the platform's own telemetry is separate from customer telemetry, labelled `system="ai-sre"` on its own dashboard; platform alerts go to the platform owner, never into the AI SRE; a metrics catalog with queue wait and oldest wait, stalls by no progress, model latency split into time to first token and total, provider errors by class, budget exposure, approval backlog, unknown actions and verification failures; OpenTelemetry tracing with W3C trace context through Temporal; Parteek's story view is the timeline; masking before export, IDs only; a bounded telemetry buffer that never blocks.
  - **Operational reliability (R-124, R-125):** liveness checks the process, readiness the dependencies; a breaker per provider; a concurrency limit with a bounded queue and a busy answer; graceful draining; a failure matrix per dependency; approvals fail closed; a write kill-switch list.
  - **Backup and recovery (R-126 – R-128):** a quiesced backup at one consistent point that waits for running actions (never redo an action); monthly timed restore drills ending in one full fixture incident; a fenced restore environment; dispatch off until reconciliation, the external target wins; retention per data type (D-101) with holds in code; tombstones with IDs only.
  - **Evaluation (R-129 – R-131):** a frozen, versioned suite with a structured answer key only the scorer reads, kept out of retrieval and incident memory, with a held-out part; every rate with its denominator and a confidence interval; correct escalations count as success; cost per verified repair = total ÷ verified, "not defined" at 0; absolute safety gates; promotion on measured outcomes, not convincing explanations.
  - **Experiments (R-132):** the baseline on the frozen suite; a candidate is one versioned bundle; one variable at a time; shadow with no path to production; a canary from P2 to P1 to P0 with stop rules (D-103); rollback is a pointer switch.
  - **Later versions:** the visual incident story page (D-105) and separate provider billing (D-106) are in Artifact 12's "Later versions (not v1)" section.
- **Layer 13 key decisions:**
  - **A different review process (Layer 13 only):** one section at a time; per question the original question, framed question and knowns first; then each point of Parteek's answer marked **keep / change / drop** with the reason (practical? does the problem really happen? a simpler option? every stakeholder? would engineers adopt it?) and a merged answer; assumptions and unknowns reclassified (known = a checkable source; unknown = the design continues without it; assumption = the design can't continue without it, "validated at milestone M_, by test or demo _"). The milestone questions use **D-15 plus Incident A** as the v1 reference and flag "Conflict with Artifact 4" without fixing it.
  - **Repository (R-133, R-134):** one folder per D-58 component, one file per job; `shared/contracts` as Pydantic models; the `workflows` module is the only Temporal client; adapters in `gateway/adapters/`, one provider at a time; skill files in one place; retrieval its own module; the verifier outside the application; `evals/` with answer keys apart; three entry points; config, secrets and production credentials in three tiers with a secrets scan; prompt commits never deleted.
  - **Toolchain (R-135 – R-137, D-108, D-111):** uv with a frozen `uv.lock`; Docker Compose with pinned images and health checks; one command with fakes for every outside system; CI cheap checks first with merging blocked; Ruff, a type checker (mypy or pyright, open), pytest with markers; paid tests skipped by default; production credentials can't reach a test.
  - **Testing (R-138):** an exact test per failure case (duplicates, worker crashes, approval replay, tampering, a crash after a write, restore with active investigations, injection, sandbox isolation); seven manual demos (D-112).
  - **Milestones (D-107, replaces D-50):** M0 Foundation (no AI, the Incident A history fixture), M1 Intake and record (scripted diagnosis stub), M2 Investigation and diagnosis (fake model first, then real providers, retrieval at the end; the code runs the maths, the model reads evidence), M3 the sandbox rollback test that confirms the cause, M4 approval, execution and verification, M5 reliability, production monitoring, baseline and release gates. The suite is frozen at the end of M4.
  - **Conflicts with Artifact 4 (D-109, open, resolve before M2):** no M0 there; FR-10 every sandbox angle; NFR-7 a P0 pausing a P2; NFR-1 two intake copies.
  - **Project management (R-139 – R-141):** completion criteria and an evidence pack per milestone; seven absolute release blockers; a review list of safety modules; stop before writing code that crosses a boundary. Experiments moved out of v1 (D-110) are in Artifact 13's "Later versions (not v1)" section.
- **Next:** all 13 layers are done. When Parteek comes back, first show him the after-all-layers reminder list (his review, story-mode and research to-do list, kept in Claude's memory), ending with his exact closing line. Then the research in D-93.
- **After Layer 13:** the research in D-93 (read every artifact in detail, check every component's value; form the research process first).
