# Layer 7 — AI Answers (review, challenges and recommendations)

Reviewer: Claude (Anthropic).
Input: my original answers (`02_Original_Answers.md`), Artifacts 1–6 and `Decision_Log.md` (R-1 to R-60, D-1 to D-68, A-1 to A-34).

For each question there is a review of the original answer, then a recommended answer.

This is the AI's first review, **before** my feedback. The agreed version is in `04_Final_Answers.md`.

**Points flagged in the review:**
- **Q7.2, Q7.3:** "one master ID for everything" works for linking, but each record also needs its own ID; the service isn't given the incident's ID, the incident points to the service.
- **Q7.18:** hypotheses need their own table, not a place inside the incidents table.
- **Q7.20:** the incident ID can't be made from the alert's wording: after resolve, the same alert must start a new incident with a new ID (R-25). The wording becomes the fingerprint.
- **Q7.34:** "cancel deletes everything" conflicts with R-11 and R-36: cancelling saves everything and can resume.
- **Q7.44:** answered a different question (a shared prepared file, which is caching). The standard is CloudEvents.
- **Q7.45:** listed the payload, not the common envelope fields.
- **Q7.46, Q7.49:** an ID built from content, time and reasoning is fragile; a random ID given once at creation.
- **Q7.47, Q7.50:** clocks on different processes disagree, so timestamps can't set the order; a per-incident sequence number does.
- **Q7.51:** resuming from "the current time" loses the events missed while disconnected.
- **Q7.42, Q7.51, Q7.52:** a visual page conflicts with D-8 (no dashboard in v1); the detail levels work in the CLI.
- **Q7.35, Q7.36, Q7.56, Q7.64:** filled in by the AI (not known, or not answered).
- **Q7.57 – Q7.63:** answered but not recorded; filled in by the AI.

---

## A. Data Modeling

### Q7.1 Identifying an incident
**Review:** Correct.

**Recommended:** the API generates the ID on acceptance: a UUID (v7, time-ordered); never the monitoring tool's alert ID. The workflow ID is built from it (`incident-<id>`). The ID goes into logs and the W3C trace context (D-32).

### Q7.2 Service and environment
**Review:** the service doesn't get the incident's ID; a service has many incidents.

**Recommended:** a `services` catalog (service, environment, owner, on-call). Each incident has `service_id` and `environment` pointing to it. From the incident ID everything else can be reached.

### Q7.3 Reusable records
**Review:** right to link by the incident ID; each record also needs its own ID.

**Recommended:** one `evidence` table with a `type` column (log, metric, trace, deploy, config). Each piece gets its own evidence ID (R-50) plus the incident ID. Reuse = refer to the evidence ID.

### Q7.4 Evidence attributes
**Review:** the original-source-versus-saved-copy distinction is a good point.

**Recommended:** evidence ID, incident ID, type, connector, query run, time range covered, collected at, link to the original, content hash, masked flag (R-40), link to the saved copy in the artifact store when large (R-59).

### Q7.5 Four hypotheses
**Review:** Correct.

**Recommended:** each hypothesis is its own row with its own ID, rank, probability, status (open / ruled out / selected), why it was chosen; the for/against evidence and weights in a link table (Q7.22).

### Q7.6 The diagnosis
**Review:** Correct; add links.

**Recommended:** plus the selected hypothesis, the diagnosis reviewer's result (R-58), the model attempts that produced it, a version (a rejection can lead to a new diagnosis).

### Q7.7 Diagnosis versus action
**Review:** right; separate tables, not parts of one file.

**Recommended:** an action points to its diagnosis; one diagnosis can have several actions; an action stays *proposed* until executed.

### Q7.8 The patch
**Review:** Correct; add storage.

**Recommended:** the diff saved in the artifact store as a standard diff file with its hash. The `patches` row: diagnosis and action IDs, base commit, files changed, lines added/removed, diff link and hash, branch or pull request (R-31), test results link, status.

### Q7.9 Several possible changes
**Review:** Correct. The testing order is already recorded in R-31.

**Recommended:** each proposed operation is its own row in `actions`: type (restart, rollback, config change, patch), target, parameters, rank, risk, status (proposed → testing → passed/failed → awaiting approval → approved → executing → done/failed).

### Q7.10 The approval record
**Recommended:** plus R-48 and R-53: role, how verified (second factor), decision, fingerprint of the exact patch, version and target, expiry (D-48), reason or comment.

### Q7.11 Repeated attempts
**Recommended:** each attempt a new row; every attempt carries the same idempotency key (R-50); plus the response, error, next retry time.

### Q7.12 Execution outcome
**Recommended:** plus action and attempt IDs, idempotency key, pipeline run ID (R-53), status, deployed version, raw response as an artifact with its hash.

### Q7.13 Verification record
**Review:** the intervals are a good idea.

**Recommended:** over the 15-minute window (D-49): action ID, window start/end, checks run (the alert's signal, synthetic requests), samples per interval compared with the baseline, result pass / fail / inconclusive, reasons.

### Q7.14 Model attempts
**Recommended:** plus prompt template version, tokens, cost, latency, the provider's request ID, which of the 3 attempts (D-47), format validation result, error type. Prompt and output masked (R-40), stored as artifacts with a hash.

### Q7.15 Budget reservations
**Recommended:** before every call a reservation row: incident, step, model, maximum tokens, maximum cost at today's price, status reserved. The call goes ahead only if spent + reserved stays within the cap (R-16). Afterwards settled with the actual tokens and cost, and the rest released.

### Q7.16 Events
**Review:** time, what changed and why are right.

**Recommended:** a never-edited record: event ID, incident ID, sequence number, type (e.g. `incident.stage_changed`), time, who or what caused it, payload (from → to, reason), schema version.

### Q7.17 Large files
**Recommended (answering the question asked):** both. Full files in the artifact store (R-59) with link, hash, size and type in PostgreSQL's `artifacts` table; a summary in PostgreSQL for the worker's context file (R-38) and the human. Retention rules decide when old files are removed.

## B. Database Design

### Q7.18 Tables
**Review:** hypotheses need their own table.

**Recommended:** incidents, services, events, evidence, hypotheses, hypothesis_evidence, diagnoses, actions, patches, approvals, execution_attempts, verifications, model_attempts, budget_reservations, artifacts, outbox, idempotency_keys.

### Q7.19 One-to-many
**Review:** Correct.

**Recommended:** `diagnoses.incident_id` NOT NULL foreign key, indexed; `attempt_number` unique per incident; a partial unique index for at most one current diagnosis.

### Q7.20 Duplicate incidents
**Review:** after resolve, the same alert must start a new incident (R-25), so the ID can't come from the wording.

**Recommended:** the wording idea becomes the fingerprint: unique on (source, alert ID); a partial unique index on the fingerprint while active; unique idempotency key.

### Q7.21 Immutable records
**Review:** nearly right.

**Recommended:** never edited: evidence, hypotheses, model attempts, approvals, execution attempts, verifications, events, the audit record. The few that change: the incident's current stage and version, outbox delivery status, reservation status; each change is also written as an event.

### Q7.22 Relationships
**Recommended:** foreign keys to the incident; patches also to their diagnosis; a link table `hypothesis_evidence` with supports/contradicts and a weight.

### Q7.23 Approval history
**Review:** Correct.

**Recommended:** append-only, one row per decision, never updated; expiry or withdrawal is a new row; plus fingerprint and how verified (R-48).

### Q7.24 Two workers
**Review:** both ideas are right.

**Recommended:** parallel work writes its own rows; "the second waits" is a row lock (`SELECT … FOR UPDATE`); the shared incident row uses a version check.

### Q7.25 State versions
**Review:** the design point is the main answer.

**Recommended:** only the workflow changes the stage (one writer). Safety net: a `version` column, update `WHERE version = <read>`, no match → reload and decide again; every stage change written to history with its version.

### Q7.26 Columns versus JSONB
**Recommended:** columns for what every record has or what is filtered, joined or sorted on (IDs, incident ID, type, source, times, status, hash, service, environment). JSONB for the part that differs by evidence type (log fields, metric labels, span attributes), checked by Pydantic per type.

### Q7.27 Migrations
**Review:** right; matches R-57.

**Recommended:** two steps: add the new structure first; remove the old one only in a later release, after the code no longer uses it and after a backup. Never-edited records are never deleted.

## C. API Design

### Q7.28 Submitting an incident
**Recommended:** `POST /v1/incidents`, service account token, `Idempotency-Key` header. Body: source, alert ID, fingerprint, service, environment, severity, title, description, start time, labels, links. Answer `202 Accepted` with the incident ID and status URL; a duplicate gets the existing ID (R-25).

### Q7.29 Current state
**Review:** good answer.

**Recommended:** `GET /v1/incidents/{id}`: stage (D-28), the step running inside it, when it started, version, links.

### Q7.30 Timeline
**Recommended:** `GET /v1/incidents/{id}/events?after=<sequence>&detail=summary|full`, paged, in sequence order; the levels become the `detail` option, in the CLI in v1 (D-8).

### Q7.31 Reviewing a patch safely
**Review:** content right; "the sandbox isn't production" is a good point.

**Recommended:** `GET /v1/incidents/{id}/patches/{patch_id}`; diff from the artifact endpoint; permission checked, masked content, diff as plain text never run or rendered, hash checked.

### Q7.32 Approving
**Recommended:** `POST /v1/actions/{action_id}/approve` with the fingerprint and an idempotency key; R-48 checks at that moment.

### Q7.33 Rejecting
**Recommended:** `POST /v1/actions/{action_id}/reject` with a required reason; the reason goes to the agent as context.

### Q7.34 Stopping
**Review:** deleting conflicts with R-11 and R-36.

**Recommended:** `pause` / `resume` (stop at the next checkpoint, free the slot, continue later) and `cancel` (R-36, ends Handed off); both keep every record, need permission and a reason, recorded. No second password check: nothing is destroyed.

### Q7.35 Liveness
**Recommended (filled in):** `GET /livez`: only "I'm alive", no dependency checks.

### Q7.36 Readiness
**Recommended (filled in):** `GET /readyz`: PostgreSQL and Temporal reachable, migrations applied; `200` or `503`.

### Q7.37 Metrics
**Recommended:** `GET /metrics` in Prometheus format (D-65), internal only: the R-44 bands, latency, load, queue length, model errors, cost.

### Q7.38 Permission failure
**Review:** "consistently" means the same error shape.

**Recommended:** `401` not logged in, `403` no permission; a standard error object (RFC 9457: type, title, status, detail, request ID). Repeated failures as a security event (R-53) that alerts the security owner.

### Q7.39 Authentication and authorization
**Recommended:** single sign-on tokens (D-55); roles viewer, engineer, approver, operator, admin, and a service account; deny by default; per-service checks (R-48).

### Q7.40 Versioning
**Review:** translating the old version is a real technique.

**Recommended:** `/v1/` in the path; adding fields doesn't change it; breaking changes get `/v2/` beside it; `/v1/` translated to the new internals, removed after an announced deprecation period.

### Q7.41 Paths
**Recommended:** never put paths in responses: opaque artifact IDs; `GET /v1/artifacts/{id}` checks permission and streams, or gives a short-lived signed link. The filter stays as a backup.

## D. Event Architecture

### Q7.42 History
**Recommended:** rebuilt from the event log (R-37); the levels are views over it, in the CLI for v1 (D-8).

### Q7.43 Event-driven communication
**Review:** the operation design is orchestration, which Temporal does (D-61).

**Recommended:** the workflow writes events to the events table; a few readers react: the notifier, the live stream, the metrics; no message broker (D-67).

### Q7.44 Envelope standard
**Review:** that's caching, a different question.

**Recommended:** CloudEvents.

### Q7.45 Common fields
**Review:** that's the payload; it still belongs there.

**Recommended:** `id`, `source`, `type`, `specversion`, `time`, `subject` (incident ID), `datacontenttype`; extra: `sequence`, `traceparent`, actor, schema version.

### Q7.46 Event identity
**Review:** if the reasoning text changes slightly, the ID changes.

**Recommended:** a random UUID given once at creation.

### Q7.47 Sequencing
**Review:** clocks disagree; timestamps can tie.

**Recommended:** a per-incident sequence number given by the database in the same transaction; time stored for people.

### Q7.48 Per incident
**Review:** Correct.

**Recommended:** per incident; global order would make every incident wait on one counter.

### Q7.49 Duplicates
**Recommended:** redelivered events carry the same event ID; each consumer records processed IDs (unique key) and skips repeats.

### Q7.50 Out of order
**Recommended:** the consumer remembers the last sequence number; a gap → wait briefly, then fetch the missing one from the API.

### Q7.51 Resume
**Review:** "now" loses the events in between; the second idea is the answer.

**Recommended:** the timeline lives in PostgreSQL; on reconnect the client sends `Last-Event-ID`; the server replays everything after it, then continues live.

### Q7.52 Streaming
**Recommended:** Server-Sent Events at `GET /v1/incidents/{id}/stream`; the CLI follows it in v1 (D-8); the visual page later (D-55).

### Q7.53 Temporal history
**Review:** right; activity inputs can hold sensitive data.

**Recommended:** the main reason is coupling: Temporal's internal format changes with code and versions; it's full of retries, timers and replays; it misses things outside the workflow; the public timeline would be tied to Temporal.

## E. The Distributed Transaction Problem

### Q7.54 Temporal down
**Review:** good instinct.

**Recommended:** the outbox (Q7.57); the check stays as a reconciliation sweep.

### Q7.55 Record not saved
**Review:** Correct.

**Recommended:** plus: the workflow acts for an incident that doesn't exist, with nothing in the audit record. Never start the workflow before the record commits; the first step checks the record exists.

### Q7.56 One transaction isn't enough (filled in)
A transaction covers only PostgreSQL; Temporal is a separate system with its own storage; a call to it can't be rolled back with the database, and Temporal doesn't take part in a shared commit; a crash between the two leaves one side changed.

### Q7.57 – Q7.63 (answered but not recorded; filled in)
- **7.57:** transactional outbox: the outbox row in the same transaction as the incident.
- **7.58:** a dispatcher polls with `SELECT … FOR UPDATE SKIP LOCKED`, starts the workflow, marks delivered; retries with growing delays; after a limit flagged for a human.
- **7.59:** it tries again; the stable workflow ID makes Temporal answer "already started", treated as success.
- **7.60:** an idempotency key; the first answer saved and returned to any repeat.
- **7.61:** client-generated UUID per logical operation, reused on retries; stored with caller, request hash, response, expiry; unique per caller; enforced in the same transaction.
- **7.62:** `422`; never run; the original not overwritten.
- **7.63:** `incident-<incident ID>`; Temporal refuses a second running workflow with the same ID.

### Q7.64 Kafka (filled in)
Justified with very high volume, many independent consumers, long replay at their own pace, or several separate deployments sharing events. PostgreSQL + outbox is enough with modest volume, few consumers, one deployment and per-incident order: the v1 situation (A-9, D-67).
