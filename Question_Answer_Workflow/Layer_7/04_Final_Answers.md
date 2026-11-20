# Layer 7 — Final Answers (agreed after review)

These are the agreed answers after I reviewed the AI's recommendations (`03_AI_Answers.md`) against my originals (`02_Original_Answers.md`). They are the input for **Artifact 7 — Data and Interface Specification**.

No owner names are recorded.

### Review decisions
| Q | Decision |
|---|---|
| 7.1 | My answer and the AI's merged |
| 7.2, 7.3 | My correct points and the AI's merged; the master ID links everything, but each record has its own ID and the incident points to the service |
| 7.4 | My answer and the AI's merged; my original-source-versus-saved-copy point kept |
| 7.5, 7.6, 7.8 | My answer and the AI's merged |
| 7.7 | My answer and the AI's merged; separate tables, not parts of one file |
| 7.9 | My answer and the AI's merged; the testing order is already in R-31 |
| 7.10, 7.11, 7.12, 7.14 | My answer and the AI's merged |
| 7.13 | My answer and the AI's merged; my intervals kept |
| 7.15 | My answer and the AI's merged; my token-to-money conversion kept |
| 7.16 | My answer and the AI's merged |
| 7.17 | AI answer approved (my question to Claude): both the full files and a summary |
| 7.18 | My correct points and the AI's merged; hypotheses get their own table |
| 7.19, 7.23 | My answer and the AI's merged |
| 7.20 | My correct points and the AI's merged; my wording idea becomes the fingerprint, not the ID |
| 7.21 | My answer and the AI's merged; the few changing fields named |
| 7.22 | My answer and the AI's merged; link table for the evidence weights |
| 7.24, 7.25 | My answer and the AI's merged; my "one writer, or it's an architecture problem" point kept |
| 7.26 | AI answer approved (I was unsure) |
| 7.27 | My answer and the AI's merged; matches R-57 |
| 7.28, 7.29, 7.30 | My answer and the AI's merged; my levels kept as the detail option |
| 7.31 | My answer and the AI's merged; my sandbox-isn't-production risk kept |
| 7.32, 7.33 | My answer and the AI's merged |
| 7.34 | My correct points and the AI's merged; my pause kept; cancelling keeps everything (R-36), no deletion |
| 7.35, 7.36 | AI answer approved (not known) |
| 7.37, 7.39, 7.40 | My answer and the AI's merged |
| 7.38 | My correct points and the AI's merged; my repeated-failure escalation kept as a security event |
| 7.41 | My correct points and the AI's merged; opaque IDs, my filter kept as a backup |
| 7.42 | My answer and the AI's merged; the levels in the CLI for v1 (D-8) |
| 7.43 | My answer and the AI's merged; my operation design is Temporal's orchestration |
| 7.44 | AI answer approved; CloudEvents |
| 7.45 | AI answer approved; my fields kept as the payload |
| 7.46, 7.49 | AI answer approved; a random ID given once; my "a match means a duplicate" kept |
| 7.47, 7.50 | My correct points and the AI's merged; a per-incident sequence number instead of time |
| 7.48 | My answer and the AI's merged |
| 7.51 | My second idea and the AI's merged; replay from the last sequence number |
| 7.52 | My answer and the AI's merged; SSE; the visual page later (D-8) |
| 7.53 | My answer and the AI's merged |
| 7.54 | My answer and the AI's merged; my check kept as the reconciliation sweep |
| 7.55 | My answer and the AI's merged |
| 7.56 | AI answer approved (not known) |
| 7.57 – 7.63 | AI answer approved (my answers weren't recorded) |
| 7.64 | AI answer approved (not answered) |

---

## A. Data Modeling

### Q7.1 An incident arrives without a globally unique reference. How should the platform identify it across requests, workflows and services?
- When the incident is received and accepted, the platform gives it a **unique ID**. The API makes it: a UUID (version 7, which sorts by time). The monitoring tool's own alert ID is never used as the incident ID.
- Everything that runs under that incident gets the same ID, so later everything can be matched:
  - the workflow ID is built from it (`incident-<id>`)
  - every saved record carries it
  - logs and the W3C trace context carry it (D-32)

### Q7.2 The platform supports hundreds of applications and multiple environments. How should each incident be associated with its corresponding service and environment?
- When the incident gets its ID, the platform already knows which service and which environment it belongs to.
- A **`services` catalog** holds each service with its owner and on-call. Each incident has `service_id` pointing to it, and an `environment` column.
- The incident ID is the **master ID** for everything inside that incident: from it, the service, evidence, diagnosis, patches and approvals can all be reached. The service itself keeps its own ID, because one service has many incidents.

### Q7.3 An engineer collects a log, a metric and a distributed trace. How should each piece of collected information be represented as a reusable record?
- One **`evidence` table** with a `type` column: log, metric, trace, deploy, config.
- Each piece gets **its own evidence ID** (R-50) plus the incident's master ID that links it.
- Because it has the IDs, it's a reusable record: the incident ID finds all the records of that incident, and the evidence ID refers to one exact piece, for whatever purpose is needed.

### Q7.4 Evidence records need to be independently verified and traced back to their origin. Which attributes should every evidence record contain?
- Two different things: the **saved copy** and the **original source**. The agent sees the saved, masked copy; the record also links to the original source, the exact point it came from.
- Every evidence record contains:
  - evidence ID and incident ID
  - type
  - the connector that collected it and the query it ran
  - the time range it covers, and when it was extracted
  - the link to the original source
  - a content hash, so it can be verified independently
  - whether it was masked (R-40)
  - the link to the saved copy in the artifact store when it's large (R-59)

### Q7.5 An investigation generates four competing explanations for the same failure. How should the platform represent and distinguish these hypotheses?
- Each hypothesis is **its own record with its own ID**, so the four are distinguished, plus its rank and a status: open, ruled out, selected.
- Each one has:
  - why it was chosen as a possible cause (from history)
  - its probability, and why it's that much
  - which evidence supports it and which evidence contradicts it
  - the weight of each piece of evidence: which one holds more weightage
- The for/against evidence and the weights are kept in a link table (Q7.22).

### Q7.6 The agent selects one likely explanation after evaluating evidence. How should the resulting diagnosis be represented?
- The why behind it, the exact percentage, the evidence that supports it, the evidence that contradicts it, and why it was chosen.
- Plus:
  - which hypothesis it selected
  - the diagnosis reviewer's result (R-58)
  - the model attempts that produced it
  - a version number, because a rejection can lead to a new diagnosis

### Q7.7 A diagnosis explains the cause, but an action describes a proposed change. How should the platform distinguish these two objects?
- The diagnosis is **what the cause is**; the action is **what is done to fix that cause**. They are never mixed.
- They are **separate tables**. An action points to the diagnosis it fixes, and one diagnosis can have several actions.
- An action stays *proposed* until it's actually executed.

### Q7.8 An agent proposes changing three lines of code. How should the resulting patch be represented and stored?
- It's saved as a **proposed fix**, not a fix, linked to the diagnosis it fixes.
- The **diff** itself is saved in the artifact store as a standard diff file, with its hash.
- The `patches` record holds:
  - the diagnosis and action IDs
  - the time
  - the why behind the three lines and how they fix the diagnosis
  - how the agent came up with them (from history or not)
  - the base commit, the files changed, lines added and removed
  - the diff link and hash
  - the branch or pull request (R-31)
  - the link to the test results
- Its status is its action's status (Q7.9).

### Q7.9 An investigation produces multiple possible changes. How should each proposed operation be represented independently?
- Each proposed operation is **its own record** in an `actions` table:
  - type: restart, rollback, config change or patch
  - target and parameters
  - rank and risk
  - why it can fix the problem, and why it may not
  - status: proposed → testing → passed / failed → awaiting approval → approved → executing → done / failed
- The best and most likely one is tested first; if it fails and there's a reason another one could work, the next one is tested. This order is already recorded in R-31.

### Q7.10 A production action requires human authorization. What information should an approval record preserve?
- The name, the time, which action, which incident and what production change.
- Plus (R-48, R-53):
  - the approver's role, and how they were verified (second factor)
  - the decision: approved or rejected
  - the fingerprint of the exact patch, version and target
  - when the approval expires (D-48)
  - the reason or comment

### Q7.11 A production action is attempted several times because of network failures. How should each attempt be represented?
- The attempts are in sequence; each attempt is **a new record**:
  - the exact time and the attempt number
  - the exact production action
  - the reason it failed (for example the network), the response and the error
  - the next retry time
- **Every attempt carries the same idempotency key** (R-50), so the external system knows it's the same operation and never runs it twice.

### Q7.12 An external system returns an execution response. How should the platform preserve the execution outcome?
- What the result was, which incident it was for, the time, and which component ran it.
- Plus:
  - the action and attempt IDs
  - the idempotency key and the pipeline run ID (R-53)
  - the status, and the version that was deployed
  - the raw response saved as an artifact, with its hash

### Q7.13 A repair needs to be evaluated against service health. How should the resulting verification record be represented?
- After the fix is applied there's a review window (15 minutes, D-49) where the service is continuously monitored: is the fix working in production, is it returning any error.
- The window is **divided into parts**, and the metrics are checked in each part: how many times the latency crossed the limit and by how much, which errors came, and whether they relate to the incident or to the fix.
- The record holds:
  - the action ID, and the window's start and end
  - the checks run: the alert's own signal and synthetic requests
  - the samples per part, compared with the baseline
  - the result: pass, fail or inconclusive (recovered / not recovered / can't tell, R-5)
  - the reasons

### Q7.14 The model makes several calls during an investigation. Which information should be preserved for every model attempt?
- The prompt, the output, the purpose of the call, the time, which number of call it was, which provider and model (Anthropic or OpenAI, large or small), and whether it failed.
- Plus:
  - which of the 3 attempts it was (D-47)
  - the prompt template version
  - tokens, cost and latency
  - the provider's request ID
  - whether the output passed format validation, and the error type
- The prompt and output are the masked versions (R-40), stored as artifacts with a hash.

### Q7.15 The platform needs to limit financial exposure before executing model calls. How should budget reservations be represented?
- The token limit is linked with money, so the reservation converts tokens into money at the current price.
- Before every call, a **reservation record**: the incident and step, the model, the maximum input and output tokens, the maximum cost at today's price, status *reserved*.
- The call goes ahead only if **spent + reserved** stays within the incident's cap (R-16).
- After the call, the record is *settled* with the tokens actually used and the actual cost, and the unused amount is *released*.

### Q7.16 Multiple components need to communicate changes in incident state. How should those changes be represented as events?
- Every change is an **event**: a never-edited record of what changed, when and why. For example, the stage jumps from Investigating to Diagnosed.
- Each event holds:
  - event ID and incident ID
  - a sequence number within the incident
  - the type, for example `incident.stage_changed`
  - the time, and who or what caused it
  - the payload: from → to, and the reason or what was found
  - the schema version

### Q7.17 An investigation produces large logs, reports and patch files. How should the platform reference and manage these artifacts?
- Both the full detail and a summary are kept:
  - the **full files** go to the artifact store (object storage, R-59); PostgreSQL's `artifacts` table keeps the link, hash, size, type and incident ID
  - a **summary** is saved in PostgreSQL, with the important things for both purposes: if the worker crashes, it reads the summary and continues (R-38), and the human reads it too
- Retention rules decide when old files are removed.

## B. Database Design

### Q7.18 The incident lifecycle contains incidents, evidence, hypotheses, diagnoses, patches, approvals and execution attempts. Which of these should become independent PostgreSQL tables?
- All of them, each in its own table. Hypotheses get their own table too, because there are several per incident, each with its own evidence links.
- The full list:
  - `services`, `incidents`, `events` (which also hold the stage history)
  - `evidence`, `hypotheses`, `hypothesis_evidence`, `diagnoses`
  - `actions`, `patches`, `approvals`, `execution_attempts`, `verifications`
  - `model_attempts`, `budget_reservations`, `artifacts`
  - `outbox`, `idempotency_keys`

### Q7.19 A diagnosis belongs to an incident, but an incident may have multiple diagnoses. How should the database enforce this relationship?
- **One-to-many**: an incident can have a first, second, third diagnosis.
- `diagnoses.incident_id` is NOT NULL and is a foreign key to `incidents`, with an index.
- The order they were tried in is an `attempt_number`, unique per incident. A new diagnosis says which one it replaces and why that one failed, so the old row is never edited.
- The incident points to its current diagnosis (`current_diagnosis_id`), so there's only ever one current one.

### Q7.20 Two incoming requests accidentally attempt to create the same incident. Which database constraints could prevent duplicate records?
- The exact wording that comes with the incident becomes the **fingerprint**, not the ID. After an incident is resolved, the same alert has to start a new incident with a new ID (R-25), so the ID itself can't come from the wording.
- Constraints:
  - unique on (source, alert ID): the same alert is never saved twice
  - a partial unique index on the fingerprint **while the incident is active**: one request creates it, the other is attached
  - unique on the idempotency key

### Q7.21 Approval decisions and execution history must remain auditable. Which records should be immutable?
- Once something is saved (what the agent did, what humans did, what happened at which time), it is never changed later. Read-only:
  - evidence, hypotheses, diagnoses, model attempts
  - approvals, execution attempts, verifications
  - events and the audit record
- Only a few fields change:
  - the incident's current-state fields: stage, current step, version, paused, current diagnosis, event counter
  - an action's status
  - the outbox delivery status and the reservation status
- Every such change is also written as an event, so nothing is lost.

### Q7.22 An incident has hundreds of evidence records and several patch candidates. How should relationships between these records be represented?
- Every evidence record and every patch has the incident's ID as a **foreign key**, so that's how they are linked.
- Patches also point to their diagnosis.
- A **link table** `hypothesis_evidence` connects hypotheses and evidence, with *supports* or *contradicts* and a weight (the weightage from Q7.5).

### Q7.23 An engineer needs to inspect every previous approval decision. How should approval history be stored?
- A separate `approvals` table, **append-only**: one row per decision, never updated. For every decision:
  - the incident and its summary
  - who approved or rejected, their role and how they were verified
  - which action, which diagnosis and which patch (with the fingerprint)
  - approved or rejected, and the time
  - for a rejection, the message and context, so the agent can go back and do the thing
- An expiry or a withdrawal is a **new** row, never a change to the old one.

### Q7.24 Two workers attempt to update the same incident simultaneously. How should the database prevent inconsistent updates?
- There's one workflow per incident, but there can be parallel steps inside it. Parallel steps each save **their own records**, so both can write at the same time without overwriting anything, and the record shows what each one wrote.
- If two really have to change the same row, only one can be saved: the second **waits** until the first change is saved (a row lock, `SELECT … FOR UPDATE`).
- The shared incident row also has a version check (Q7.25).

### Q7.25 An incident progresses through several states, and two components attempt to modify it concurrently. How should state versions be tracked?
- If two parts overwrite each other's changes, that's a problem in the architecture. So **only the workflow changes the stage**: one writer.
- As a safety net:
  - a `version` column on the incident
  - each update says `… WHERE version = <the one I read>` and adds 1
  - if no row matches, someone changed it first: reload and decide again
- Every stage change is written to the history (the events) with its version, so the timeline shows each one.

### Q7.26 Some information is highly structured while other information varies between evidence types. Which fields should be normalized into columns, and which could be represented using JSONB?
- **Columns:** anything every record has, or that is filtered, joined or sorted on: IDs, incident ID, type, source, times, status, hash, service, environment.
- **JSONB:** the part that differs by evidence type: a log line's fields, a metric's labels, a trace's span attributes. Pydantic checks that part per type before it's saved.

### Q7.27 The application schema changes as new features are introduced. How should database migrations be managed without losing existing information?
- When new features are added, new tables and columns can be added and linked; existing information is never deleted, and the linkage between existing tables isn't broken.
- Changes go in **two steps**: add the new structure first; remove an old column only in a later release, after the code no longer uses it and after a backup.
- Records in the never-edited tables are never deleted.
- The rest is R-57: numbered Alembic migrations in Git, tested on a copy, a backup first, backward compatible.

## C. API Design

### Q7.28 An external monitoring system needs to submit an incident. Which endpoint and request contract should the platform expose?
- The incident receiver's endpoint: **`POST /v1/incidents`**, called with a service account token and an `Idempotency-Key` header.
- Request contract: source, alert ID, fingerprint, service, environment, severity, title, description, start time, labels, links.
- Answer: **`202 Accepted`** with the incident ID and the status URL. A duplicate of an active incident gets the existing incident's ID (R-25).

### Q7.29 An engineer needs to inspect an existing incident. How should the API retrieve its current state?
- Everything is in one of the big stages (D-28), and inside each stage there are different, different small operations.
- **`GET /v1/incidents/{id}`** shows the current stage **and the small operation running inside it**, because "investigation is running" isn't enough without seeing what exactly is running. Plus when it started, the version, and links to the timeline, diagnosis and actions.

### Q7.30 An engineer wants to reconstruct the complete investigation. How should the API expose its event timeline?
- Each small operation has its timeline: started here, finished here.
- **`GET /v1/incidents/{id}/events?after=<sequence>&detail=summary|full`**, paged and in sequence order.
- The engineer gets **different levels**: the most high-level one (what it did for the incident, what evidence it collected), then more detailed levels, down to every single exact step with its timeline. The levels are the `detail` option, shown in the CLI in v1 (D-8).

### Q7.31 An engineer needs to review an AI-generated patch. How should the API expose the corresponding artifact safely?
- **`GET /v1/incidents/{id}/patches/{patch_id}`** gives the engineer every single information:
  - the patch, the diagnosis and the test results
  - what the risks are if the patch turns out to be wrong
  - every decision the AI took, with the reasoning and the 5 W's and 1 H
  - what couldn't be determined by the tests: the sandbox can't replicate production exactly, so a patch that does great in the sandbox most likely does good in production, but the chance of a difference isn't zero
- "Safely" means:
  - the permission is checked
  - the content is the masked version
  - the diff comes from the artifact endpoint (Q7.41) as plain text, never run or shown as a web page
  - the hash is checked before it's shown

### Q7.32 An engineer wants to authorize a proposed production action. Which API operation should accept the approval?
- The approval API, the one that moves the action to execution: **`POST /v1/actions/{action_id}/approve`**, with the fingerprint of what the engineer reviewed and an idempotency key.
- The R-48 checks run at that exact moment: second factor, owner or on-call, not the requester or the system, fingerprint match.

### Q7.33 An engineer determines that a proposed patch is unsafe. How should the API record the rejection?
- **`POST /v1/actions/{action_id}/reject`** with a **required reason**: why it's unsafe.
- The rejection is recorded with the reason, the name and the time (append-only, Q7.23).
- The reason goes back to the agent as context, so it can go back to the investigation, the diagnosis or the patch if needed.

### Q7.34 An operator needs to stop an ongoing investigation. How should cancellation be requested?
- **Pause:** `POST /v1/incidents/{id}/pause` and `POST /v1/incidents/{id}/resume`. Pause stops at the next checkpoint and saves everything, so when it continues the worker catches up from the saved info. The worker slot is freed meanwhile.
- **Cancel:** `POST /v1/incidents/{id}/cancel`, following R-36: no new steps, approvals void, sandboxes deleted, everything saved, the incident ends Handed off, and it can resume from where it stopped.
- Both need the permission to do it and a reason, notify the people involved, and are recorded with the name and time. Nothing is deleted, so no second password check is needed.

### Q7.35 An orchestrator needs to determine whether the API process is running. Which endpoint should expose this information?
- **`GET /livez`**: it only answers "I'm alive" and checks no dependencies, so a database outage doesn't get the API restarted for nothing.

### Q7.36 A deployment system needs to determine whether the API is ready to accept traffic. How should readiness be exposed?
- **`GET /readyz`**: it checks that PostgreSQL and Temporal can be reached and that the migrations are applied. `200` when ready, `503` when not.

### Q7.37 The observability stack needs access to application metrics. Which endpoint should expose them?
- **`GET /metrics`** in Prometheus format (D-65), on the internal network only.
- It serves the numbers already decided: the early / ideal / late bands per stage (R-44), latency and load, plus queue length, model errors and cost.

### Q7.38 An API request fails because the user lacks permission. How should the platform communicate this failure consistently?
- Every error has the **same shape**: `401` when the caller isn't logged in, `403` when they are but lack permission, and a standard error object (RFC 9457): type, title, status, detail and a request ID.
- Every denial is recorded as a security event (R-53). If it keeps happening, the owner and the security owner are notified and it's escalated.

### Q7.39 Different user types need different access rights. How should authentication and authorization be incorporated into API design?
- Only people with permission can log in, through the organisation's single sign-on with short-lived tokens (D-55).
- Each account has a list of what it can and can't do, by role: viewer, engineer, approver, operator, admin, and a service account for the monitoring tool.
- Every endpoint is designed around it: deny by default, checked per service (for example, the approver must be the owner or on-call at that moment, R-48). Without access, the request fails with `403`.

### Q7.40 External integrations depend on API contracts that may evolve over time. How should the platform support versioning?
- The version is in the path: `/v1/`.
- Adding fields doesn't change the version. A breaking change gets `/v2/`, which runs beside `/v1/`.
- Whatever depends on the old API keeps working: `/v1/` stays there and its requests are translated to the new version and passed on. It's removed only after an announced deprecation period.

### Q7.41 An engineer requests a patch artifact, but its internal filesystem path is exposed in the response. How should artifact access be abstracted?
- Paths are **never put in responses**. Every artifact has an opaque ID.
- **`GET /v1/artifacts/{id}`** checks the permission, then streams the content or gives a short-lived signed link.
- A filter on responses that removes anything sensitive stays as a backup.

## D. Event Architecture

### Q7.42 An incident passes through 20 operations, but the dashboard only shows its current status. How could engineers reconstruct the entire history of the investigation?
- Every operation writes **events**, so the history is rebuilt from the event log; the current status is just the latest one (R-37).
- The events are shown in **different levels of understanding**: the most high-level one with the timeline and a summary, then two or three more levels where the operations are split and grouped under the level above, down to the lowest level, where each small operation has its timeline, the reasoning, the 5 W's and 1 H, what it did, what it received and what it produced.
- In v1 these levels are shown in the CLI (D-8).

### Q7.43 Multiple components need to react when an incident changes state. How could the architecture support event-driven communication?
- The operations inside each stage are designed first: which run in parallel, which depend on which, when each starts. For example, three run in parallel and one needs all three results, then two run in parallel after it. This is **orchestration**, and Temporal runs it (D-61).
- For reacting to changes, the workflow writes each change to the `events` table, and a few readers react to it, like a notifier: the notifier, the live stream (Q7.52) and the metrics.
- No message broker (D-67).

### Q7.44 Several independent systems need to exchange events with consistent metadata. Which standard could provide a common event envelope?
- **CloudEvents**: an open standard for the fields every event carries, whatever system produced it.

### Q7.45 An event is generated by the workflow engine, but downstream consumers cannot identify its source or destination. Which common fields should every event contain?
- The envelope (CloudEvents): `id`, `source`, `type`, `specversion`, `time`, `subject` (the incident ID), `datacontenttype`.
- Extra fields: `sequence`, `traceparent`, the actor, the schema version.
- The payload holds the rest: the sources of the evidence it found, the why behind each decision, what happened to each step.

### Q7.46 Two events have identical payloads but represent different occurrences. How should each event be uniquely identified?
- The wording alone can't be relied on. Each event gets a random **UUID, given once when the event is created**. Even with identical content, two events have different IDs.

### Q7.47 Events arrive in a different order from the order in which operations occurred. How should sequencing be handled?
- Every event under an incident gets a **sequence number** (1, 2, 3, …), given by the database in the same transaction that saves the event. Clocks on different processes can disagree and two events can have the same time, so the order comes from the sequence number.
- The time is still stored, for people to read.

### Q7.48 Several incidents progress simultaneously. Should events be globally ordered or ordered independently within each incident?
- **Independently, per incident.** The timeline is recorded per incident; global order would make every incident wait on one counter, for no gain.

### Q7.49 A consumer receives the same event multiple times. How should it prevent duplicate processing?
- A redelivered event carries the same event ID. If the ID matches exactly, it's a duplicate, not a new event.
- Each consumer records the IDs it has processed (a unique key) and skips repeats.

### Q7.50 A consumer receives an event before receiving an earlier event. How should it detect and handle out-of-order delivery?
- The consumer remembers the last sequence number it saw. If 7 arrives after 5, the gap shows that 6 is missing.
- It waits briefly, then fetches the missing one from the API (the database has it) and puts it first.

### Q7.51 A dashboard disconnects while receiving an incident timeline. How should it resume receiving updates without losing events?
- The timeline is saved in PostgreSQL, not only on the screen, so it's always there to take from.
- On reconnect, the client sends the last sequence number it saw (the `Last-Event-ID` header). The server first replays everything after it, then continues live. Nothing is missed.

### Q7.52 An engineer needs to receive real-time incident updates without repeatedly polling the API. Which streaming mechanism could support this?
- **Server-Sent Events (SSE)** at `GET /v1/incidents/{id}/stream`: one-way from the server, plain HTTP, with built-in reconnect using `Last-Event-ID`.
- The live incident has the same levels as past ones (high, mid, low): same updates, different amounts of detail, in a good format and easy to read.
- In v1 the CLI follows the stream (D-8); a visual page comes later (D-55).

### Q7.53 The Temporal workflow engine maintains its own execution history. Why would exposing that internal history directly as the public incident timeline create architectural coupling?
- It can contain information engineers aren't meant to see: internal details, and step inputs that can hold sensitive data.
- And it couples the public timeline to Temporal:
  - Temporal's history is in its own internal format, which changes when the workflow code or the Temporal version changes
  - it's full of retries, timers and replays
  - it misses things that happen outside the workflow, like API requests and approvals
  - the public timeline would be tied to Temporal forever
- So the public timeline is built from the platform's own events (R-37).

## E. The Distributed Transaction Problem

### Q7.54 PostgreSQL successfully creates an incident, but Temporal becomes unavailable before the corresponding workflow starts. How can the platform prevent the incident from remaining permanently unprocessed?
- The incident is saved together with an **outbox** row that says "start the workflow" (Q7.57). The dispatcher keeps retrying until Temporal is back.
- A **reconciliation sweep** as the backup: it compares the incidents in the database with the investigations that are running, and starts anything that's in the database but isn't running yet.

### Q7.55 Temporal successfully starts a workflow, but PostgreSQL fails to save the corresponding incident record. How could this create inconsistent application state?
- There's no context: nothing to show the engineer, no idea which state it's in, why, or the reasoning. Nothing to summarise, and the engineer can't trust it.
- Worse, the workflow acts for an incident that doesn't exist, with nothing in the audit record.
- So this must not happen: the workflow is never started before the record is committed, and the workflow's first step checks that the record exists, and stops if it doesn't.

### Q7.56 Two independent systems need to commit related changes. Why would an ordinary PostgreSQL transaction be insufficient to guarantee atomicity across both systems?
- A PostgreSQL transaction covers only PostgreSQL.
- Temporal is a separate system with its own storage. A call to it can't be rolled back with the database, and Temporal doesn't take part in a shared commit (two-phase commit).
- If the process crashes between the two, one side has the change and the other doesn't.

### Q7.57 The API needs to save an incident and reliably arrange for a background workflow to start, even if the process crashes between these operations. Which transactional messaging pattern could solve this?
- The **transactional outbox**: in the same transaction that saves the incident, an outbox row is inserted saying "start the workflow for incident X". Either both are saved or neither is.

### Q7.58 A durable event has been stored but has not yet been delivered to Temporal. How should a background dispatcher discover and process pending events?
- A dispatcher in the worker process polls for undelivered outbox rows with `SELECT … FOR UPDATE SKIP LOCKED`, so two dispatchers never take the same row.
- It starts the workflow, then marks the row as delivered.
- Failures are retried with growing delays; after a limit, the row is flagged for a human.

### Q7.59 The dispatcher starts a Temporal workflow successfully but crashes before marking the event as delivered. What should happen when the dispatcher restarts?
- It simply tries again. Because the workflow ID is stable (Q7.63), Temporal answers "already started"; the dispatcher treats that as success and marks the row as delivered.

### Q7.60 An API request is repeated because the client never received the original response. How could the system ensure that repeating the same operation does not produce duplicate effects?
- An **idempotency key**: the server saves the key with the first answer, and any repeat gets that same answer back, without doing the work again.

### Q7.61 Multiple requests need to be recognized as attempts to perform the same logical operation. How should an idempotency key be generated, stored and enforced?
- **Generated** by the client: one UUID per logical operation, reused on every retry.
- **Stored** in an `idempotency_keys` table: the key, the caller, a hash of the request, the response, and an expiry time. Unique per caller.
- **Enforced** in the same transaction as the operation itself.
- This is for API requests; actions against external systems use R-50's idempotency key the same way.

### Q7.62 A client reuses an existing idempotency key but sends a completely different payload. How should the API respond?
- **`422`**: the key was already used with a different request. It's never run, and the original isn't overwritten. The stored request hash is how the difference is spotted.

### Q7.63 The dispatcher retries workflow creation after losing the previous response. How could a stable workflow identifier prevent duplicate workflow creation?
- The workflow ID is **`incident-<incident ID>`**, always the same for that incident. Temporal refuses a second running workflow with the same ID, so retries can't create duplicates.

### Q7.64 The team proposes Kafka to solve event delivery, but the initial platform has modest event volume. Under what workload or architectural conditions would Kafka become justified, and when would PostgreSQL plus an outbox be sufficient?
- **Kafka is justified when** any of these show up:
  - very high event volume (many thousands per second)
  - many independent systems consuming the same events
  - consumers that must replay long history at their own pace
  - several separately deployed services sharing events
- **PostgreSQL plus an outbox is enough when** the volume is modest, there are few consumers, everything is one deployment and the order matters per incident. That's v1 (A-9, D-67).
