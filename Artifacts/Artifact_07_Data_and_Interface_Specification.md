# Artifact 7 — Data and Interface Specification

### AI Site Reliability Agent · Layer 7 — Data Architecture, APIs and Event Design

> **How is the incident lifecycle represented as data?**

| | |
|---|---|
| **Built from** | Artifact 4 — Requirements Specification (`Artifacts/Artifact_04_Requirements_Specification.md`), Artifact 6 — System Architecture Document (`Artifacts/Artifact_06_System_Architecture_Document.md`) |
| **Source answers** | `Question_Answer_Workflow/Layer_07/04_Final_Answers.md` |
| **Conversation log** | `Question_Answer_Workflow/Layer_07/05_Conversation_Log.md` |
| **Author** | Prateek |
| **Agent used** | Claude only (from my past experience, Claude has been better in a lot of things) |

Every incident gets one **master ID** when it's accepted, and everything inside that incident links to it: evidence, hypotheses, the diagnosis, the proposed fixes, approvals, attempts and the verification. Each of those is its own record with its own ID, saved once and never edited. Every change is written as an **event**, so the whole investigation can be rebuilt step by step, at different levels of detail.

The API and the workflow never get out of step: the incident and the "start the workflow" message are saved in **one transaction** (the outbox), and every retry is safe because of **idempotency keys** and a **stable workflow ID**.

---

## 7.1 Entity relationship diagram

**Answers:** Q7.1, Q7.2, Q7.3, Q7.7, Q7.18, Q7.19, Q7.22

The incident is the centre; every other record points back to it. The diagnosis explains the cause, and the actions are the proposed changes that come from it.

```mermaid
erDiagram
    SERVICES ||--o{ INCIDENTS : "has"
    INCIDENTS ||--o{ EVENTS : "records every change"
    INCIDENTS ||--o{ EVIDENCE : "collects"
    INCIDENTS ||--o{ HYPOTHESES : "ranks"
    HYPOTHESES ||--o{ HYPOTHESIS_EVIDENCE : "weighed by"
    EVIDENCE ||--o{ HYPOTHESIS_EVIDENCE : "supports or contradicts"
    INCIDENTS ||--o{ DIAGNOSES : "has"
    HYPOTHESES ||--o{ DIAGNOSES : "selected as"
    DIAGNOSES ||--o{ ACTIONS : "proposes"
    ACTIONS ||--o| PATCHES : "carries"
    ACTIONS ||--o{ APPROVALS : "decided by"
    APPROVALS ||--o{ EXECUTION_ATTEMPTS : "authorises"
    ACTIONS ||--o{ VERIFICATIONS : "checked by"
    INCIDENTS ||--o{ BUDGET_RESERVATIONS : "reserves"
    BUDGET_RESERVATIONS ||--o| MODEL_ATTEMPTS : "pays for"
    INCIDENTS ||--o{ ARTIFACTS : "stores"
    INCIDENTS ||--o{ OUTBOX : "dispatches"
    IDEMPOTENCY_KEYS {
        text caller
        text key
        text request_hash
    }
```

`IDEMPOTENCY_KEYS` stands alone: it belongs to API requests, not to one incident (7.8).

---

## 7.2 PostgreSQL schema

**Answers:** Q7.2, Q7.4 – Q7.6, Q7.8 – Q7.15, Q7.17 – Q7.27

### Rules for every table
- **Primary keys** are UUIDs (version 7, which sort by time), made by the platform. Outside IDs (the monitoring tool's alert ID, the pipeline run ID, the provider's request ID) are stored as plain columns, never as keys.
- **Every record links to its incident** (`incident_id`, a foreign key with an index).
- **Never edited, only added to:** `events`, `evidence`, `hypotheses`, `hypothesis_evidence`, `diagnoses`, `patches`, `approvals`, `execution_attempts`, `verifications`, `model_attempts`. The platform's database account isn't allowed to change or delete rows in them.
- **The few fields that change:** the incident's current-state fields (stage, current step, version, paused, current diagnosis, event counter), an action's status, the outbox delivery status, and the reservation status. Every change is also written as an event.
- **Columns** for what every record has or what is filtered, joined or sorted on. **JSONB** only for the part that differs by type, checked by Pydantic first (7.3).
- **Large content** (logs, diffs, test outputs, prompts, raw responses) lives in the artifact store; tables keep the artifact ID and hash (R-59).

### Tables

**Types used below:** ID = a UUID made by the platform · text · number · yes/no · time (with time zone) · list · JSON (checked by Pydantic first, 7.3). Every field is required unless it says *optional*.

#### `services`: each service with its owner and on-call (Q7.2)
| Field | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | The service's own ID |
| name | text | Unique | One row per service |
| owner_group | text | | Who owns it, from the organisation's login groups |
| on_call_ref | text | | Where the current on-call is looked up |

#### `incidents`: the master ID and the current state (Q7.1, Q7.2, Q7.20, Q7.25)
| Field | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | The master ID |
| service_id | ID | Links to `services` | Which service |
| environment | text | | Which environment |
| source | text | Unique together with alert_id | Which monitoring tool; the same alert is never saved twice |
| alert_id | text | Unique together with source | The tool's own ID, never used as the incident ID |
| fingerprint | text | Only one **active** incident per fingerprint | Duplicates are attached, not created (R-25) |
| severity | text | P0, P1 or P2 | Priority |
| title, description | text | Description optional | What the alert says |
| labels, links | JSON | Empty by default | Extra details from the alert |
| stage | text | One of the 11 stages, Escalated or Handed off (D-28) | The big stage it's in now |
| current_step | text | Optional | The small operation running now |
| is_active | yes/no | | Used by the fingerprint rule |
| paused_at | time | Optional | Set while paused (D-73) |
| version | number | Starts at 1, +1 on every change | The version check (Q7.25) |
| last_sequence | number | Starts at 0 | The event counter (7.6) |
| current_diagnosis_id | ID | Optional, links to `diagnoses` | Only one current diagnosis |
| linked_incident_id | ID | Optional, links to `incidents` | A new incident after resolve links to the old one (R-25) |
| budget_cap | number | | The money cap (R-16) |
| summary | text | Optional | The readable summary (Q7.17) |
| started_at | time | Optional | When the problem started |
| received_at | time | Set on arrival | When the platform got it |

#### `events`: every change, in order (Q7.16, Q7.42)
| Field | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key, given once at creation | Two identical events still differ (Q7.46) |
| incident_id | ID | Links to `incidents` | |
| sequence | number | Unique within the incident | The order (7.6) |
| type | text | From the list in 7.5 | What happened |
| source, actor | text | | Which component, and who or what caused it |
| occurred_at | time | | For people to read |
| schema_version | number | | The shape of the payload |
| detail_level | text | summary or full | The detail levels (7.9) |
| data | JSON | | The payload: what changed, why, the 5 W's and 1 H |
| traceparent | text | Optional | W3C Trace Context (D-32) |
| prev_hash, hash | text | prev_hash empty only for the first event | Hash chain per incident (R-53) |

#### `evidence`: each log, metric, trace, deploy or config record (Q7.3, Q7.4)
| Field | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | The evidence's own ID |
| incident_id | ID | Links to `incidents` | |
| type | text | log, metric, trace, deploy or config | |
| connector, query | text | | Which read-only connector collected it, and what it ran (D-30) |
| range_start, range_end | time | Optional | The time range it covers |
| collected_at | time | | When it was extracted |
| source_link | text | | The **original** source, not the saved copy |
| content_hash | text | Unique within the incident | Verified independently, counted once (R-50) |
| masked | yes/no | | R-40 |
| artifact_id | ID | Optional, links to `artifacts` | The saved copy, when large |
| body | JSON | Checked per type (7.3) | The type-specific fields |

#### `hypotheses` and `hypothesis_evidence`: the competing causes (Q7.5, Q7.22)
| Field | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | Each hypothesis is distinguished by its own ID |
| incident_id | ID | Links to `incidents` | |
| round, rank | number | Unique together within the incident | Which ranking round, and its place |
| title | text | | The possible cause |
| probability | number | Between 0 and 1 | |
| why_chosen, why_probability | text | | Why it's a possible cause (from history), and why that much |
| is_unknown_cause | yes/no | | The "unknown / new cause" option |
| status | text | open, ruled out or selected | |

| Field (`hypothesis_evidence`) | Type | Rule | Why |
|---|---|---|---|
| hypothesis_id, evidence_id | ID | Together the primary key | Which hypothesis, which evidence |
| relation | text | supports or contradicts | |
| weight | number | Between 0 and 1 | Which evidence holds more weightage |

#### `diagnoses`: the chosen cause, each attempt in order (Q7.6, Q7.19)
| Field | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | |
| incident_id | ID | Links to `incidents` | One incident, many diagnoses |
| hypothesis_id | ID | Links to `hypotheses` | The one it selected |
| attempt_number | number | Unique within the incident | The order they were tried in |
| probability | number | | |
| why | text | | Why it was chosen |
| review_result | text | passed or failed | The diagnosis reviewer (R-58) |
| replaces_id, replaced_because | ID, text | Optional | Which one it replaces and why that one failed |

#### `actions` and `patches`: the proposed changes (Q7.7 – Q7.9)
| Field (`actions`) | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | Each proposed operation on its own |
| incident_id, diagnosis_id | ID | Link to `incidents` and `diagnoses` | The diagnosis it fixes |
| type | text | restart, rollback, config change or patch | |
| target, parameters | text, JSON | | What it changes |
| rank, risk | number, text | | Which to test first, and how risky |
| why_may_work, why_may_not | text | | |
| status | text | proposed → testing → passed / failed → awaiting approval → approved / rejected → executing → done / execution failed | Every change is also an event |

| Field (`patches`) | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | |
| action_id | ID | Unique, links to `actions` | One patch per patch action |
| incident_id, diagnosis_id | ID | Links | |
| base_commit | text | | What it was written against |
| files_changed | list | | |
| lines_added, lines_removed | number | | |
| diff_artifact_id, diff_hash | ID, text | Links to `artifacts` | The diff, with its hash |
| branch_or_pr | text | Optional | R-31 |
| why, origin | text | | Why these lines and how they fix it; from history or new |
| test_artifact_id | ID | Optional | The sandbox test results |

#### `approvals`: every decision, append-only (Q7.10, Q7.23)
| Field | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | |
| incident_id, action_id, patch_id | ID | Links; patch_id optional | What was decided on |
| decision | text | approved, rejected, expired or withdrawn | An expiry or withdrawal is a new row |
| approver, role, verified_by | text | | Who (login identity, never a password or code), owner or on-call at that moment, and how verified (R-48) |
| fingerprint | text | | The exact patch, version and target |
| reason | text | **Required when rejected** | The context the agent goes back with |
| expires_at | time | Optional | D-48 |
| decided_at | time | | |

#### `execution_attempts`: each attempt (Q7.11, Q7.12)
| Field | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | |
| incident_id, action_id | ID | Links | |
| approval_id | ID | Links to `approvals`, required | No attempt without an approval |
| attempt_number | number | Unique within the action | The sequence |
| idempotency_key | text | The same on every attempt of the action | Never run twice (R-50) |
| component | text | | The production executor |
| started_at, finished_at | time | finished_at optional | |
| status | text | succeeded, failed or unknown | |
| error | text | Optional | For example a network failure |
| pipeline_run_id, deployed_version | text | Optional | R-53 |
| response_artifact_id | ID | Optional | The raw response, with its hash |
| next_retry_at | time | Optional | |

#### `verifications`: the review window (Q7.13)
| Field | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | |
| incident_id, action_id | ID | Links | |
| window_start, window_end | time | 15 minutes (D-49) | |
| checks | JSON | | The alert's own signal and synthetic requests |
| intervals | JSON | | Per part: latency breaches, errors, related to the fix or not |
| baseline | JSON | | What normal looks like |
| samples_artifact_id | ID | Optional | All samples |
| result | text | recovered, not recovered or can't tell | R-5 |
| reasons | text | | |

#### `budget_reservations` and `model_attempts`: the money and every model call (Q7.14, Q7.15)
| Field (`budget_reservations`) | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | |
| incident_id, step | ID, text | | |
| provider, model | text | | |
| max_input_tokens, max_output_tokens | number | | The token limit |
| price_snapshot, max_cost | JSON, number | | Tokens converted into money at today's price |
| status | text | reserved, settled or released | |
| actual tokens, actual_cost | number | Filled when settled | What was actually used |

| Field (`model_attempts`) | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | |
| incident_id | ID | Links | |
| reservation_id | ID | Unique, links to `budget_reservations` | Every call is paid for in advance |
| step, purpose | text | | Why the call was made |
| attempt_number | number | 1 to 3 | D-47 |
| provider | text | anthropic or openai | D-62 |
| model, model_size | text | size large or small | |
| prompt_template_version | text | | |
| prompt_artifact_id, output_artifact_id | ID | Output optional | Masked prompt and output (R-40) |
| input_tokens, output_tokens, cost, latency_ms | number | Optional | |
| provider_request_id | text | Optional | |
| format_valid, error_type | yes/no, text | Optional | |

#### `artifacts`: links to large files (Q7.17)
| Field | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | The opaque ID the API gives out |
| incident_id | ID | Links | |
| kind | text | log, report, diff, test output, prompt, model output, response, context file or samples | |
| storage_key | text | **Never returned by the API** | Where it is in object storage |
| sha256, size_bytes, content_type | text, number, text | | Proves it wasn't changed |
| masked | yes/no | | |
| expires_at | time | Optional | Retention (U3) |

#### `outbox` and `idempotency_keys`: reliable dispatch and safe retries (Q7.54 – Q7.63)
| Field (`outbox`) | Type | Rule | Why |
|---|---|---|---|
| id | ID | Primary key | |
| incident_id | ID | Links | |
| kind, payload | text, JSON | | For example "start the workflow" |
| status | text | pending, delivered or flagged | |
| attempts, next_attempt_at, last_error | number, time, text | | Retries with growing delays (7.7) |
| created_at, delivered_at | time | delivered_at optional | |

| Field (`idempotency_keys`) | Type | Rule | Why |
|---|---|---|---|
| caller, key | text | Together the primary key | One key per caller |
| request_hash | text | | Spots a different request with the same key |
| response_status, response_body | number, JSON | | Returned to any repeat |
| created_at, expires_at | time | | |

### Concurrency (Q7.24, Q7.25)
- **One writer:** only the incident's workflow changes the incident's stage. Parallel steps write **their own rows**, so they never overwrite each other.
- **Version check** on the incident row: a change is saved only if the version is still the one that was read, and the version goes up by 1. If it isn't, someone changed it first: reload and decide again.
- **Row lock** (the second one waits until the first is saved) where a step must read and then change the same row: assigning the next event sequence (7.6) and checking the budget (below).

### Budget check (Q7.15)
In one transaction: lock the incident row; the sum of `max_cost` of reserved rows plus `actual_cost` of settled rows plus the new `max_cost` must stay within `budget_cap` (R-16); insert the reservation. The 50% and 80% warnings are events. After the call, the row is settled and the unused amount is released.

### Migrations (Q7.27)
- Numbered Alembic migrations in Git, tested on a copy, a backup first (R-57).
- **Two steps:** add the new structure first (new tables, new nullable columns, backfill); remove an old column only in a later release, after the code no longer uses it and after a backup.
- Rows in the never-edited tables are never deleted, and existing foreign keys are never broken.

---

## 7.3 Pydantic contracts

**Answers:** Q7.26, Q7.28, Q7.38, Q7.45

A contract is the form the data has to fit before the platform accepts it. Every request and every JSON payload is checked by its Pydantic contract before it's saved.

**Rules for every contract:**
- Unknown fields are **rejected**.
- Once checked, the data **can't be changed**.
- Text fields have a maximum length, so nobody can send something huge.
- Severity is only P0, P1 or P2; the stage is only one of the 11 stages, Escalated or Handed off (D-28).

### Intake and state

| Contract | Used for | Fields and rules |
|---|---|---|
| **IncidentCreate** | `POST /v1/incidents` (Q7.28) | source (up to 100 characters), alert ID (200), fingerprint (200), service (100), environment (50), severity (P0/P1/P2), title (300), description (optional, 10,000), start time (optional), labels (key and value text), links (valid web links) |
| **IncidentAccepted** | The answer to intake | incident ID, status URL, duplicate (yes when attached to an active incident, R-25) |
| **IncidentView** | `GET /v1/incidents/{id}` (Q7.29) | ID, service, environment, severity, stage, current step, paused (yes/no), version, current diagnosis ID, links to the timeline, diagnosis and actions |

### Evidence: shared fields plus a body per type (Q7.26)

Every evidence record has the same shared fields: ID, incident ID, connector, query, collected at, original source link, content hash, masked. The **body** is checked by the contract for its type:

| Body | Fields |
|---|---|
| **Log** | level, message, logger (optional) |
| **Metric** | name, labels, data points (time and value) |
| **Trace** | trace ID, number of spans, the spans with errors |

New evidence types (deploy, config) get their own body contract the same way.

### Decisions (Q7.32 – Q7.34)

| Contract | Used for | Fields and rules |
|---|---|---|
| **ApproveRequest** | Approve | fingerprint of what the engineer reviewed (R-48) |
| **RejectRequest** | Reject | reason: **required**, at least 10 characters |
| **StopRequest** | Pause and cancel | reason: **required**, at least 5 characters |

### Events (Q7.45)

| Contract | Fields |
|---|---|
| **Event** (the CloudEvents envelope) | specversion (always 1.0), ID, source, type, subject (the incident ID), time, datacontenttype (always JSON), sequence, traceparent (optional), actor, schema version, data (the payload) |

### Errors (Q7.38)

| Contract | Fields |
|---|---|
| **Problem** (RFC 9457) | type, title, status, detail, instance (which request), request ID |

The exact code for these contracts is written when the platform is built; the fields and rules above are what it must follow.

---

## 7.4 API specification

**Answers:** Q7.28 – Q7.41

### Endpoints

| Method and path | Who can call it | Request | Success | Answers |
|---|---|---|---|---|
| `POST /v1/incidents` | Monitoring service account | `IncidentCreate`, `Idempotency-Key` header | `202` `IncidentAccepted` (new); `200` with `duplicate: true` (attached) | Q7.28 |
| `GET /v1/incidents/{id}` | Viewer and above, for that service | — | `200` `IncidentView` | Q7.29 |
| `GET /v1/incidents/{id}/events?after=&detail=summary\|full&limit=` | Viewer and above | — | `200` a page of `Event`, in sequence order | Q7.30 |
| `GET /v1/incidents/{id}/stream?detail=` | Viewer and above | `Last-Event-ID` header | `200` `text/event-stream` (7.9) | Q7.52 |
| `GET /v1/incidents/{id}/patches/{patch_id}` | Engineer and above | — | `200` patch, diagnosis, test results, risks, what couldn't be tested, artifact IDs | Q7.31 |
| `GET /v1/artifacts/{artifact_id}` | Engineer and above, for that service | — | `200` content as `text/plain`, or `302` to a short-lived signed link | Q7.31, Q7.41 |
| `POST /v1/actions/{action_id}/approve` | Approver: owner or on-call at that moment | `ApproveRequest`, `Idempotency-Key` | `200` | Q7.32 |
| `POST /v1/actions/{action_id}/reject` | Approver | `RejectRequest` | `200` | Q7.33 |
| `POST /v1/incidents/{id}/pause` | Operator | `StopRequest` | `202` stops at the next checkpoint | Q7.34 |
| `POST /v1/incidents/{id}/resume` | Operator | — | `202` | Q7.34 |
| `POST /v1/incidents/{id}/cancel` | Operator | `StopRequest` | `202` (R-36, ends Handed off) | Q7.34 |
| `GET /livez` | The process manager | — | `200` while the process is alive; no dependency checks | Q7.35 |
| `GET /readyz` | The deployment system | — | `200` when PostgreSQL and Temporal are reachable and migrations are applied, otherwise `503` | Q7.36 |
| `GET /metrics` | Prometheus, internal network only | — | Prometheus text format: R-44 bands, latency, load, queue length, model errors, cost | Q7.37 |

### Errors (Q7.38)
Every error is a `Problem` (RFC 9457), with `Content-Type: application/problem+json`.

| Status | When |
|---|---|
| `400` | The request can't be read |
| `401` | Not logged in, or the token expired |
| `403` | Logged in, but no permission for this action or this service; recorded as a security event (R-53), repeated denials notify the owner and the security owner |
| `404` | No such incident, action or artifact |
| `409` | Version conflict, an approval fingerprint that doesn't match, or an approval that expired (D-48) |
| `422` | Validation failed, or an idempotency key reused with a different request (7.8) |
| `429` | Too many requests |
| `503` | A dependency is down (R-39); safe to retry with the same idempotency key |

### Authentication and authorization (Q7.39)
- Login through the organisation's single sign-on with a second factor and short-lived tokens (D-55). The monitoring tool uses a service account token.
- Deny by default. Every endpoint names the role it needs, and the check also covers the service.

| Role | Can do |
|---|---|
| Viewer | Read incidents, timelines and the stream for their own services |
| Engineer | Viewer, plus patches and artifacts |
| Approver | Approve or reject, only as the owner or on-call **at that moment**; never the requester, never the system (R-48) |
| Operator | Pause, resume and cancel |
| Admin | Platform settings; no approval rights by being admin |
| Monitoring service account | `POST /v1/incidents` only |

### Versioning (Q7.40)
- The version is in the path (`/v1/`). Adding fields doesn't change it; clients ignore fields they don't know.
- A breaking change gets `/v2/`, running beside `/v1/`. `/v1/` requests are translated to the new version and passed on, so whatever depends on it keeps working until an announced deprecation date.

### Artifact access (Q7.41)
- Responses carry **opaque artifact IDs**, never storage keys or file paths. `storage_key` never leaves the database.
- `GET /v1/artifacts/{id}` checks the permission, checks the hash, then streams the content or gives a short-lived signed link.
- Diffs and logs are served as `text/plain`, never rendered or run. A response filter that removes anything sensitive stays as a backup.

---

## 7.5 Event schemas

**Answers:** Q7.16, Q7.42 – Q7.46

Every event uses the **CloudEvents** envelope (7.3 `Event`). The payload (`data`) holds what changed and why: the 5 W's and 1 H, the evidence sources, the reasoning.

An example, for incident A moving from Investigating to Diagnosed:

| Field | Example value |
|---|---|
| specversion | 1.0 |
| id | a new UUID, given once |
| source | the worker |
| type | `incident.stage_changed` |
| subject | the incident's master ID |
| time | 2026-11-20 02:41:07 UTC |
| datacontenttype | JSON |
| sequence | 14 |
| traceparent | the W3C trace ID of this step |
| actor | the investigation orchestrator |
| schema version | 1 |
| data | from Investigating to Diagnosed; why: `PAYMENT_PROVIDER_URL` is missing `https://` since v1.8.0; the evidence IDs and the diagnosis ID |

### Event types

| Type | Written when | Detail level |
|---|---|---|
| `incident.received` | The incident is accepted | summary |
| `incident.duplicate_attached` | A duplicate alert is attached (R-25) | summary |
| `incident.stage_changed` | The stage changes (D-28) | summary |
| `incident.step_started`, `incident.step_finished` | A small operation inside a stage starts or finishes | full |
| `incident.paused`, `incident.resumed`, `incident.cancelled` | An operator stops or continues it | summary |
| `evidence.collected` | A piece of evidence is saved | full |
| `hypothesis.ranked` | A ranking round finishes | summary |
| `model.attempted` | A model call finishes | full |
| `budget.warning` | 50% or 80% of the cap is used (R-16) | summary |
| `diagnosis.made`, `diagnosis.reviewed` | A diagnosis is chosen, and reviewed (R-58) | summary |
| `action.proposed`, `action.status_changed` | A change is proposed, or its status moves | summary |
| `patch.tested` | Sandbox tests finish | summary |
| `approval.requested`, `approval.decided` | Approval is asked for, or decided | summary |
| `execution.intended` | Before every production action, with the idempotency key (R-50) | full |
| `execution.attempted` | An attempt finishes | summary |
| `verification.completed` | The window ends: recovered / not recovered / can't tell | summary |
| `security.denied` | A request is refused for permission | full |

**Detail levels:** `summary` is the high-level timeline for the engineer; `full` adds every small operation. Both come from the same events, so nothing is ever recorded twice.

---

## 7.6 Event sequencing rules

**Answers:** Q7.24, Q7.25, Q7.47 – Q7.50, Q7.53

1. **One event per change, written in the same transaction as the change**, so the record and its event can never disagree.
2. **The ID is a random UUID given once at creation.** Two events with identical payloads still have different IDs; a redelivered event keeps its ID.
3. **Sequence numbers are per incident.** In the same transaction, the incident row is locked and `last_sequence` is increased by 1; the new number goes on the event. `UNIQUE (incident_id, sequence)` stops any duplicate number.
4. **No global order.** Incidents never wait on each other.
5. **Time is for people, the sequence is for order.** Clocks on different processes can disagree, and two events can share a time.
6. **Hash chain:** each event stores the hash of the previous event in its incident, so a missing or changed event shows up (R-53).
7. **Consumers skip duplicates:** each consumer records the event IDs it has processed (a unique key) and skips repeats.
8. **Consumers detect gaps:** each consumer remembers the last sequence it saw per incident. If 7 arrives after 5, it waits briefly, then fetches 6 from `GET /v1/incidents/{id}/events?after=5`.
9. **The public timeline comes only from these events, never from Temporal's history.** Temporal's history is in its own internal format, changes with the workflow code and Temporal versions, is full of retries, timers and replays, misses what happens outside the workflow (API requests, approvals), and step inputs can hold sensitive data.

---

## 7.7 Outbox design

**Answers:** Q7.43, Q7.54 – Q7.59, Q7.63, Q7.64

PostgreSQL and Temporal are two separate systems. A PostgreSQL transaction covers only PostgreSQL: a call to Temporal can't be rolled back with it, and Temporal doesn't take part in a shared commit. So the API never calls Temporal directly. It saves the incident **and** an outbox row in one transaction, and a dispatcher delivers the row.

```mermaid
sequenceDiagram
    participant M as Monitoring tool
    participant A as API
    participant P as PostgreSQL
    participant D as Dispatcher
    participant T as Temporal

    Note over M,P: ① Save, in one transaction
    M->>A: POST /v1/incidents with Idempotency-Key
    A->>P: insert incident, event 1 and an outbox row, then commit
    A-->>M: 202 Accepted with the incident ID

    Note over P,T: ② Deliver
    D->>P: take pending rows, skipping locked ones
    D->>T: start workflow incident-ID
    T-->>D: started
    D->>P: mark the row delivered

    Note over D,T: ③ Crash after starting, before marking
    D->>T: start workflow incident-ID again
    T-->>D: already started
    D->>P: treat as success and mark delivered

    Note over T,P: ④ First step of the workflow
    T->>P: does the incident record exist?
    P-->>T: yes, so continue (no means stop)
```

### Dispatcher rules
- Runs inside the worker process and checks every second for pending rows whose retry time has come, and locks each row it takes while skipping rows already locked (SKIP LOCKED), so two dispatchers never take the same row.
- On failure (for example Temporal is down): `attempts + 1`, `next_attempt_at` grows (1 s, 2 s, 4 s … up to 5 min), `last_error` saved. After the limit, the row is `flagged` and a human is notified.
- **Stable workflow ID** `incident-<incident ID>`: Temporal refuses a second running workflow with the same ID, so "already started" counts as success.
- **The workflow's first step checks that the incident exists**, and stops if it doesn't. A workflow is never started before the record is committed.

### Reconciliation sweep (the backup)
Every few minutes, a check compares the active incidents in the database with the workflows that are running in Temporal. Anything in the database that isn't running and has no pending outbox row is started again (through a new outbox row), and an event records it.

### Reacting to changes
Temporal orchestrates the operations inside each stage (which run in parallel, which wait for which). Other components react to the `events` table: the notifier, the live stream (7.9) and the metrics. There is no message broker in v1 (D-67).

### When Kafka would be justified
| PostgreSQL plus the outbox is enough when | Kafka becomes justified when |
|---|---|
| The event volume is modest (hundreds per incident, a few per second) | The volume reaches many thousands per second |
| There are few consumers, all in the platform | Many independent systems consume the same events |
| Consumers read recent events | Consumers must replay long history at their own pace |
| Everything is one deployment | Several separately deployed services share events |
| The order matters per incident | — |

v1 is the left column (A-9, D-67).

---

## 7.8 Idempotency rules

**Answers:** Q7.11, Q7.20, Q7.49, Q7.60 – Q7.63

Repeating the same operation never produces a second effect. There are four places where it matters:

| Where | The key | How it's enforced |
|---|---|---|
| **API requests** (`POST /v1/incidents`, approve) | `Idempotency-Key` header: a UUID the client makes once per logical operation and reuses on every retry | `idempotency_keys` table, primary key (caller, key) |
| **Starting the workflow** | The workflow ID `incident-<incident ID>` | Temporal refuses a second running workflow with the same ID |
| **Production actions** | The action's idempotency key, the same on every attempt (R-50) | Recorded in `execution.intended` before the call; after a crash the external system is asked about the key; if unknown, never repeated and the human is asked |
| **Event consumers** | The event ID | Each consumer's processed-IDs table, a unique key |

### The API request flow
1. In the same transaction as the operation: look up (caller, key).
2. **Not found:** do the operation, save the key with the hash of the request and the response, commit.
3. **Found, same request hash:** return the saved response. Nothing is done again.
4. **Found, different request hash:** `422`: the key was already used with a different request. Nothing runs, and the original isn't overwritten.
5. Keys expire after 24 hours (U3).

### Duplicate incidents (Q7.20)
Three constraints stop duplicate incidents even without a key: `UNIQUE (source, alert_id)`, the partial unique index on the fingerprint while active, and the idempotency key. When the active-fingerprint index blocks an insert, the alert is attached to the existing incident instead (R-25).

---

## 7.9 SSE timeline design

**Answers:** Q7.30, Q7.42, Q7.51, Q7.52

Live updates use **Server-Sent Events**: one-way from the server, plain HTTP, with built-in reconnect. In v1 the CLI follows the stream (D-8); a visual page can use the same stream later (D-55).

```mermaid
sequenceDiagram
    participant C as CLI
    participant A as API
    participant P as PostgreSQL

    Note over C,P: ① Connect
    C->>A: GET /v1/incidents/ID/stream?detail=summary
    A->>P: events of this incident, in sequence order
    P-->>A: events 1 to 40
    A-->>C: id 1 to id 40, then keeps the stream open

    Note over C,P: ② Live
    P-->>A: notified of a new event
    A-->>C: id 41 incident.stage_changed
    A-->>C: keep-alive comment every 15 seconds

    Note over C,P: ③ Disconnect and resume
    C->>A: reconnect with Last-Event-ID 41
    A->>P: events after 41
    P-->>A: events 42 to 45
    A-->>C: id 42 to id 45, then live again
```

### Stream rules
- Each message carries `id:` (the sequence number), `event:` (the event type) and `data:` (the event JSON).
- On reconnect the client sends `Last-Event-ID`; the server **replays everything after it from PostgreSQL**, then continues live. Nothing is missed, because the timeline lives in the database, not on the screen.
- New events reach the API through PostgreSQL `LISTEN/NOTIFY`, with a one-second check as the fallback. No broker.
- `detail=summary` shows the high-level timeline; `detail=full` adds every small operation. The same choice works on `GET /v1/incidents/{id}/events`, so a past incident and a live one read the same way, level by level.
- The permission is checked when the stream opens, and again when the token expires.

---

## Open unknowns

| # | Unknown | Why it matters |
|---|---|---|
| U1 | Which fields each monitoring tool sends | Decides how alerts are mapped onto `IncidentCreate` (A-35). |
| U2 | The real event volume per incident and per second | Decides when the Kafka condition in 7.7 is met (A-36). |
| U3 | How long artifacts and idempotency keys are kept | Decides `expires_at` and the retention rules; events and audit records are never deleted. |
| U4 | Whether the organisation's login provides groups that map to the six roles | Decides how roles are assigned (A-37). |
| U5 | Whether the object storage can give short-lived signed links | Otherwise `GET /v1/artifacts/{id}` always streams the content itself (A-32). |
| U6 | The dispatcher's retry limit before a row is flagged | Balances waiting for Temporal against telling a human. |

## Assumptions

All provisional.

| # | Assumption | Validated when |
|---|---|---|
| A1 | Every monitoring tool can be mapped onto the intake contract and resends an alert with the same alert ID (A-35). | The organisation's monitoring tools are listed and a sample alert from each is mapped. |
| A2 | The event volume stays modest: hundreds of events per incident and a few per second overall (A-36). | The volume is measured on fixtures and in the first weeks. |
| A3 | The organisation's single sign-on provides groups that can be mapped to the platform's roles (A-37). | The organisation's login setup is checked. |

---

## Consistency with Artifacts 4 and 6

It stays consistent with Artifacts 4 and 6:
- **The 11 stages plus Escalated / Handed off** (D-28) are the `stage` values.
- **One never-edited record** (R-11) and **the hash-chained audit record** (R-53) are the append-only tables and the hash-chained `events`.
- **The timeline** (R-37) is built from `events`, through the CLI and API (D-8).
- **Duplicates** (R-25) are the partial unique index on the active fingerprint, with `linked_incident_id` after resolve.
- **Exactly once** (R-50): evidence counted once by its hash, the same idempotency key on every execution attempt, `execution.intended` recorded first.
- **Approvals** (R-48, D-48): fingerprint, role, how verified, expiry, checked at the moment of approval.
- **Large files** go to the artifact store with a link and hash (R-59).
- **The work leaves the request** (R-55): the intake answers `202` after saving the incident and the outbox row.
- **No broker, no Kafka in v1** (D-67).

Explicit decisions where they touch:
- **Cancellation (R-36)** stays as decided: everything is saved and it can resume. Pause is added for stopping for a while; both keep every record.
- **Starting the workflow (R-55)**: "start the background work" happens through the outbox, not a direct call, so a crash or a Temporal outage can't lose an incident.
- **PostgreSQL down (R-39):** no incident, event or outbox row can be saved, so the intake answers `503` and the monitoring tool retries with the same idempotency key.
- **Temporal down:** incidents are still accepted; the outbox rows wait, and the dispatcher delivers them when Temporal is back.
- **Schema changes (R-57)** gain the two-step rule: add first, remove later.

---

## Where Claude and I disagreed

Only Claude was used (no ChatGPT), so this records where **my original answer and Claude's answer differed**, and how I resolved it.

| Q | My original view | Claude's view | My resolution |
|---|---|---|---|
| 7.2, 7.3 | One master ID for everything, also given to the service | The master ID links; each record has its own ID; the incident points to the service | Took Claude's; kept the master ID as the link |
| 7.7 | Separate parts of the saved files | Separate tables | Took Claude's |
| 7.18 | Hypotheses inside the incidents table | Hypotheses get their own table | Took Claude's |
| 7.20 | The incident ID made from the alert's wording | The wording is the fingerprint; after resolve a new incident needs a new ID (R-25) | Took Claude's; kept my wording idea as the fingerprint |
| 7.34 | Cancelling deletes everything, with a second password check | Cancelling keeps everything and can resume (R-11, R-36) | Took Claude's; kept my pause |
| 7.38 | Notify the owner, temporarily stop and escalate | One error shape (401/403, RFC 9457); denials as security events | Took Claude's; kept my escalation for repeated failures |
| 7.41 | Filter sensitive paths out of responses | Opaque IDs, never paths | Took Claude's; kept my filter as a backup |
| 7.44 | A prepared shared file for repeated information | CloudEvents | Took Claude's |
| 7.45 | Evidence sources and the why behind decisions | The envelope fields; those go in the payload | Took Claude's |
| 7.46, 7.49 | An ID made from the wording, time and reasoning | A random UUID given once at creation | Took Claude's; kept "a matching ID is a duplicate" |
| 7.47, 7.50 | Order by time | A per-incident sequence number | Took Claude's |
| 7.51 | Continue from the current time | Replay from the last sequence number | Took Claude's; my second idea (the timeline saved apart from the screen) is the base |
| 7.52 | A separate visual page | SSE; the CLI in v1 (D-8) | Took Claude's; the visual page later |

---

**Reviewed by:** Prateek
**Date:** 2026-11-20
