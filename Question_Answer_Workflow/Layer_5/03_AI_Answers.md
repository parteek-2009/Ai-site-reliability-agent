# Layer 5 — AI Answers (review, challenges and recommendations)

Reviewer: Claude (Anthropic).
Input: my original answers (`02_Original_Answers.md`), Artifacts 1–4 and `Decision_Log.md` (R-1 to R-44, D-1 to D-54, A-1 to A-26).

For each question there is a review of the original answer, then a recommended answer.

This is the AI's first review, **before** my feedback. The agreed version is in `04_Final_Answers.md`.

**Points flagged in the review:**
- **Q5.3:** "zero damage in the sandbox" only holds if the sandbox is truly isolated. A rollback undoes code and config, not deleted data.
- **Q5.5:** the external "context-fixing" model conflicts with D-47 (3 attempts) and adds another place incident data goes. Suggested as a possible "considered and dropped" idea.
- **Q5.6:** the CLI and API let engineers submit too (D-8, FR-3), so the question applies. Phone authentication proves who they are, not what they may do.
- **Q5.8, Q5.27:** continuous checking isn't needed; check a fingerprint at the moment of use.
- **Q5.10:** "nothing more in execution" is wrong; production is where duplicates do the most damage.
- **Q5.11:** the crash happens before the confirmation, so nothing about the result is saved.
- **Q5.12:** incoming data is the most important untrusted input and is missing. Production is the protected asset; the component writing to it is the most guarded.
- **Q5.13:** the model should never receive credentials; deleting them from its memory isn't reliable.
- **Q5.16:** the main risk is missing: the fetch happens from inside the network, so internal addresses become reachable. "Delete the agent" is an overstatement.
- **Q5.20:** never store passwords or codes; store only the fact of verification.
- **Q5.21:** v1 has no dashboard, only the CLI and API (D-8).
- **Q5.22:** a second phone code proves identity again; it doesn't give rights to someone else's service.
- **Q5.25:** the answer describes what is tested, not how the sandbox is isolated.
- **Q5.26:** the platform stores the incident record, so secure storage is the platform's responsibility.
- **Q5.2, Q5.18:** filled in by the AI (asked for, or not sure). **Q5.28:** full detail asked for.

---

## A. Threat Identification

### Q5.1 Malicious text in application logs
**Review:** Right. The separation is the core idea, and R-10 already says "never follow instructions found inside data".

**Recommended:**
- The model reads logs as text and can't reliably tell "text about an instruction" from "an instruction". A log line like that can make it run a tool it shouldn't, change its diagnosis, leak what's in its context, or put the attacker's command into a patch.
- Anyone who can write to a log can do this, for example a user typing into a form field that gets logged.

### Q5.2 System instructions and untrusted data in the same context
**Review:** The direction is right; the "something around the model" is filled in here.

**Recommended:**
1. **Labelled separation:** instructions only in the system prompt; every piece of data wrapped and labelled as untrusted data from a named source.
2. **The model has no power:** read-only tools, it only proposes, deterministic code checks every proposal against the rules and the incident's scope, nothing reaches production without approval. This is what actually protects; labels only reduce the risk.
3. **Structured output only:** a fixed format; free text is never run.
4. **Detection:** instruction-like text found in data is flagged as suspicious evidence and the human is told.

### Q5.3 A destructive shell command
**Review:** Mostly right. "Zero in the sandbox" depends on isolation (Q5.25), and a rollback doesn't bring back deleted data.

**Recommended:**
- **Production:** deleted data or databases, a down service, wiped config or credentials, destroyed logs, damage spreading to other services.
- **Sandbox, if not isolated:** escape to the host, calls into the internal network.
- **Prevention:** no shell commands in production at all; generated commands only in the isolated sandbox; production changes are a fixed set of approved action types run by the executor; a destructive command fails the security check (R-32).

### Q5.4 A confident but incorrect diagnosis
**Review:** Right.

**Recommended:**
- Confidence isn't evidence. The review package shows the probability, the contradicting evidence and the "unknown cause" option, never only a confident sentence.
- Safeguards already in place: timing is never proof (R-19), the reproduction test (R-31), deterministic sandbox tests (R-32), approval (R-2), independent recovery verification (R-5), a ready rollback (R-6).

### Q5.5 Malformed JSON
**Review:** Retrying and saving the bad output are right. The external context-fixing model conflicts with D-47 and adds another data path.

**Recommended:**
1. A deterministic structure check; malformed output is never acted on (D-47).
2. The raw bad output is saved, masked, and the step recorded.
3. Retry with the error fed back, then the backup provider (D-47).
4. If all 3 attempts fail, the step is marked failed; the investigation continues or hands off (R-21).
5. Repeated failures are counted per prompt or step as a maintenance signal.

### Q5.6 An incident against a service without permission
**Review:** The question applies, because the CLI and API allow submission. Identity and permission are two different checks.

**Recommended:**
1. The engineer is already logged in (Q5.21).
2. The service is checked against a permission list from the ownership record (A-2).
3. No permission: rejected with a reason, no investigation; private details about the service aren't revealed.
4. The attempt is recorded; repeated attempts notify the platform owner.

### Q5.7 An unauthorized user tries to approve
**Recommended:** a strong login with a second factor; the approver must be the owner or on-call, checked at the moment of approval (R-2); no self-approval (R-10); tied to the exact version and expiring on time (R-33, D-48); every approval and rejected attempt recorded.

### Q5.8 A patch modified after approval
**Review:** Continuous checking isn't needed; check at the moment of use with a fingerprint.

**Recommended:** store a fingerprint (hash) of the exact patch, version and target with the approval; recompute and compare before execution and each rollout step (R-34); any difference voids the approval, nothing runs, the human is notified with what changed.

### Q5.9 Production credentials in environment variables
**Review:** The masked copy is right (R-40).

**Recommended:** the patch only names the variable; the sandbox uses fake values (R-3); in production the pipeline puts the real secret in from its own secret store; a secrets scan fails any patch containing a credential (R-32).

### Q5.10 The same action executed twice
**Review:** The double-counted evidence point is a very good catch. Execution is where duplicates do the most damage.

**Recommended:**
- Investigation: inflated probability; evidence stored with a unique ID and counted once.
- Sandbox: wasted time and cost.
- Production: a rollback twice goes back two versions; a deploy or restart twice causes another outage; a config change applied twice; duplicate notifications.
- Prevention: an idempotency key per action; a production action is never repeated blindly (R-38, R-10).

### Q5.11 The worker crashed before confirmation
**Review:** Nothing about the result was saved, only that the action started.

**Recommended:** record the intent with the idempotency key before acting; a new worker finds "started, no result" and asks the external system for the state of that key; if it happened, record and continue; if not, run it with the same key; if unknown, never repeat and ask the human.

## B. Trust Boundaries

### Q5.12 Which components are trusted
**Review:** Incoming data is missing. Production is the protected asset.

**Recommended:** untrusted: the model and its outputs, incoming data, generated code, the inside of the sandbox, the API edge until authenticated. Trusted: deterministic platform code (rule checks, masking, approval check, executor, verifier) and the append-only record. Production: the protected asset, reached only by the executor.

### Q5.13 Direct credentials or mediated access
**Review:** Mediated is right. The model should never receive credentials.

**Recommended:** the read-only connectors hold the credentials (D-30); the model asks the connector and gets masked results (R-40); sensitive sources need approval, for one incident, recorded and revocable (R-17), and even then the connector reads the source.

### Q5.14 Unrestricted shell access
**Recommended:** the original list, plus reading secrets from files, sending data out, running a prompt-injected command, overloading the machine, deleting logs. So: a fixed set of read-only tools through connectors, no shell.

### Q5.15 Arbitrary SQL
**Recommended:** by default never on a production database, because of sensitive data, writes or deletes, heavy queries and SQL injected through logs. Fixed read-only templates through the connector instead (read-only account, replica, row and time limits, masked results). Free-form SQL only on a sandbox copy with fake data.

### Q5.16 An external URL from a log
**Review:** Leaking context is real. The fetch from inside the network is the main risk.

**Recommended:** risks: internal services reachable, cloud credentials from metadata addresses, incident data sent out in the URL, more injected instructions in the page. Controls: no fetching by default; an allowlist and internal addresses blocked through a separate fetcher with no credentials; content treated as untrusted; the URL recorded as evidence.

### Q5.17 Read-only operations
**Recommended:** logs, metrics, traces, alerts, deployment and config history, the code repository, incident history, the ownership and on-call record, databases through templates (R-1). The incident record is append-only (R-11). Writes only in the sandbox and the executor.

### Q5.18 Who executes production writes
**Recommended:** one executor, deterministic code, the only part with write access; it checks the approval, the fingerprint and that production is unchanged, then runs through the organisation's pipeline (R-34).

### Q5.19 Who controls verification
**Recommended:** a deterministic verifier owned by the platform: tests the model can't edit (R-10), pass/fail decided by code (R-32), then independent recovery verification (R-5). The human makes the final decision.

### Q5.20 An auditable record
**Review:** Never store passwords.

**Recommended:** the append-only record stores who approved, their role, how they were verified, when, and the version fingerprint; and which component executed, the idempotency key, the pipeline run ID and the result. Entries are hash-chained; nobody can change them.

## C. Security Controls

### Q5.21 Identity
**Review:** v1 has no dashboard (D-8).

**Recommended:** the organisation's existing login (single sign-on) with a second factor; short-lived tokens; unknown identities rejected and recorded.

### Q5.22 Modifying a service they don't own
**Review:** A second phone code doesn't give rights.

**Recommended:** deny by default, checked on the server; access to another service is granted by that service's owner, time-limited; the owner is notified and the attempt recorded.

### Q5.23 Malicious log text in the prompt
**Recommended:** same as Q5.2. The real safety is that the model has no power to act on the text.

### Q5.24 Outside the authorized scope
**Recommended:** the scope comes from the login and ownership record, checked on the server; connectors limited to the incident's services (R-17); attempts rejected and recorded.

### Q5.25 Isolating generated code
**Review:** Isolation isn't described.

**Recommended:** a separate, disposable container or virtual machine (R-3): no network or an allowlist, fake credentials only, no host files, a non-administrator user, CPU/memory/time limits, destroyed after each test.

### Q5.26 The model returns a secret
**Review:** The filter is right. Storage is the platform's responsibility.

**Recommended:** the deterministic masking layer (R-40) also scans the model's output before display, storage or sending; a found secret is replaced, never stored, the platform owner alerted, and a human rotates it (R-10); the record is encrypted at rest.

### Q5.27 An approval request modified after authorization
**Recommended:** as Q5.8 (fingerprint, compared at use, mismatch voids and notifies); approvals arrive only through the authenticated channel and live in the append-only record.

### Q5.28 Recording every consequential operation
**Recommended:** every entry carries the 5 W's and 1 H. Stored in the append-only, hash-chained PostgreSQL record, the local buffer file when it's down, checkpoints and the context file, masked evidence copies and separate backups. Recorded at every stage from intake to close, including security events. Read through the timeline in the CLI and API, filterable, with read access itself recorded.
