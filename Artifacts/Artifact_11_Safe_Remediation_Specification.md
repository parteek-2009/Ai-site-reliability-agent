# Artifact 11 — Safe Remediation Specification

### AI Site Reliability Agent · Layer 11 — Patch Generation, Sandboxing, Approval and Execution

> **How does a recommendation become a controlled, verified change?**

| | |
|---|---|
| **Built from** | Artifact 5 — Threat Model (`Artifacts/Artifact_05_Threat_Model.md`), Artifact 8 — Workflow Specification (`Artifacts/Artifact_08_Workflow_Specification.md`), Artifact 9 — Agent Design Specification (`Artifacts/Artifact_09_Agent_Design_Specification.md`) |
| **Source answers** | `Question_Answer_Workflow/Layer_11/04_Final_Answers.md` |
| **Conversation log** | `Question_Answer_Workflow/Layer_11/05_Conversation_Log.md` |
| **Author** | Parteek |
| **Agent used** | Claude only (from my past experience, Claude has been better in a lot of things) |

This is the safety layer. A fix goes through six separate steps, each owned by a separate component, and **no component both proposes and authorizes a change**:

| Step | Component | What it may do | What it may never do |
|---|---|---|---|
| ① Propose | The agent (model) | Write a patch on a copy, with a reason per change | Touch production, tests, policies or the sandbox |
| ② Isolate | The sandbox launcher (platform code) | Create, limit and destroy sandboxes | Take its configuration from the model |
| ③ Test | The trusted test harness (platform code) | Run the trusted tests and decide pass or fail from outside | Use tests written into the patch |
| ④ Approve | A human (owner or on-call) | Approve or reject one exact fingerprint | Override a policy; approve their own request |
| ⑤ Execute | The dispatcher (platform code) | Run one approved action through the pipeline | Use content sent in the request |
| ⑥ Verify | The verifier (platform code) | Decide verified, failed or inconclusive from live signals | Trust "the AI says fixed" |

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    A["① Agent proposes<br/>a patch on a copy"]:::agent --> B["Boundary check<br/>allowed paths only"]:::check
    B -- "fails" --> X["Rejected<br/>before testing"]:::bad
    B -- "passes" --> C["② Fresh sandbox<br/>from the base image"]:::step
    C --> D["③ Trusted tests<br/>verdict from outside"]:::check
    D -- "fails" --> R["Back to the agent<br/>max 2 revisions per fix"]:::agent
    R --> B
    D -- "passes" --> E["④ Human approves<br/>one fingerprint"]:::human
    E -- "rejects" --> R
    E -- "approves" --> F["⑤ Dispatcher<br/>re-checks, then runs"]:::step
    F --> G["⑥ Verifier<br/>live predicates"]:::check
    G -- "verified" --> H["Resolved<br/>then watch period"]:::good
    G -- "failed" --> Y["Rollback proposed<br/>its own approval"]:::bad

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

Users still come first: **restore** (rollback, config revert, feature flag off, restart) is separate from the patch and can be proposed on its own while the real fix is written (R-20).

**v1 and later versions are kept apart.** Sections 11.1 – 11.13 describe v1. Everything planned for later is in **Later versions** near the end, with the condition for each.

---

## 11.1 Patch schema

**Answers:** Q11.1, Q11.4, Q11.7, Q11.10 – Q11.12

### The patch record

A proposed change is a **patch record** (R-62, R-104). It's append-only (R-63): a changed patch is a new record.

| Field | What it holds |
|---|---|
| Patch ID | Its own ID |
| Diagnosis ID | The diagnosis it fixes; all candidates for one diagnosis share it |
| Rank and status | Its place among the candidates, and where it is (proposed, testing, passed, failed) |
| Base commit | The exact source version it was written against |
| Target | Service, environment and deployment target |
| Diff | The structured diff (11.2), stored in the artifact store; PostgreSQL keeps the link and hash (R-59) |
| Reason per hunk | Why each changed block was changed, linked to the diagnosis and evidence IDs (R-84) |
| Branch or pull request | Where the change lives in the source repository |
| Fingerprint | SHA-256 over the diff, base commit and target (11.2) |
| Revision of | The patch it revises, if any, and the revision number |

The agent works on a **copy**, never the original source. Only after testing does a patch become a pull request.

### Reasons

The harness around the agent makes it give a reason for every changed block. Code checks that **every hunk has a reason** and that the evidence IDs it cites exist; a patch without them goes back to the agent.

### Editable-file boundaries

A **boundary list** per service, set by the platform and never by the model, says which paths a patch may touch (R-105):

| Allowed | Never |
|---|---|
| Application code | Security policies |
| Configuration, where the diagnosis needs it | The trusted tests and test harness |
| | CI and pipeline files |
| | The sandbox launcher and sandbox files |
| | Secrets and access files (R-10) |

Code checks every path in the diff against the list **before testing**. A patch that touches a path that isn't allowed fails the policy check. A patch that touches the launcher, sandbox or harness files is also recorded as a **security event** and shown to the human (R-53).

### Candidates

- One root cause can have several fixes, with runbooks and history as sources of ideas. Which is better can't be known without testing.
- At most **2–3 candidates** per diagnosis, enforced by code; anything beyond is ignored (R-31, R-106).
- They're ranked before testing: smallest change, past fixes for the same cause, risk. The most plausible is tested first, and candidates run **one at a time** (11.5).
- Testing costs count against the incident's budget (R-15).
- If the engineer rejects a passed candidate with a reason, **the reason picks the next candidate** (R-76): the one that matches it is tested and sent if it passes.
- If the engineer's reason makes a test impossible to pass, R-75's exception applies: the engineer is told which test, why, and why the change is needed, and asked whether to approve anyway. The exception never covers reproduction, fixing the problem, or security.

### When patches fail

1. Each failure goes back to the agent with its context: what failed, how and why (R-4).
2. The candidate closest to passing is revised first; if it still fails, the others are tried.
3. **Revision cap:** each unique fix gets **at most 2 revisions after it fails** (D-95, provisional).
4. When every candidate has used its revisions: hand off to the human with every candidate, every failure and the reasons, or go back to Investigating if the failures suggest the diagnosis was wrong.

The platform never deploys a patch that hasn't passed.

---

## 11.2 Diff and hashing strategy

**Answers:** Q11.2, Q11.3, Q11.5, Q11.8, Q11.9

### Stored as hunks, shown two ways

- **Stored** as a **structured diff**: a list of **hunks**. A hunk is one changed block: the file, the line numbers, the removed lines and the added lines.
- If the model returns a whole replacement file, the platform computes the diff itself, in code, against the base commit. The model's own diff is never trusted.
- **Shown** as:
  - a **unified diff** in the CLI (v1 has no dashboard, D-8): the changed lines with a few unchanged lines around them, removed lines marked `-`, added lines marked `+`, each block with its reason beside it
  - a **side-by-side view** in the pull request: before on one side, after on the other, changes highlighted

### The fingerprint

A **SHA-256 digest** is a fingerprint: a fixed-length code calculated from content. A one-character change gives a completely different code.

The patch fingerprint is calculated over **the diff + the base commit + the target** together. So two patches with the same-looking lines but different base commits, or different targets, are different patches.

| When | What code does |
|---|---|
| The patch is created | Calculates and stores the fingerprint |
| Every test run | Records the fingerprint it ran (11.5) |
| Review and approval | Shows it; the approval stores it (R-48) |
| Right before execution | Recalculates it from the stored patch and compares |

A mismatch at any step voids the approval and notifies the approver. Once a patch leaves for testing, the agent has no access to it; only a deterministic pipeline brings failures back to the agent.

### When production moves on

The patch keeps its **base commit**. If another engineer deploys a new version before execution, the dispatcher sees the mismatch (11.9) and the approval is void:
1. The patch is rebased onto the new version.
2. It's tested again in a fresh sandbox.
3. It's approved again.

The investigation and everything done earlier are kept. Checking what the other engineer changed helps explain why, but the patch is always re-tested: code can't safely decide that a change "isn't connected".

---

## 11.3 Sandbox threat model

**Answers:** Q11.13, Q11.14, Q11.21 – Q11.23, Q11.31 – Q11.34

### Why never on production

Generated code is **untrusted by design** (D-56). Run on a production server, malicious or broken code acts with production's own power: it could shut down the application or the payment system, delete things, cause problems that are very hard to find, or leak customer data, credentials and the architecture. There's no undo for leaked data. So generated code runs **only in the sandbox** (R-3, R-46, R-56).

### Threats and controls

| Threat | Control |
|---|---|
| The code reads or uses production credentials | Fake values only (R-49); real secrets are injected only by the pipeline at deploy time. Anything inside the sandbox is treated as stolen |
| The code downloads more code or sends data out | **All outbound network blocked** (R-54); dependencies are built into the image beforehand from approved sources; a needed service runs inside the sandbox or through an allowlist (R-51) |
| The code finds the Docker socket | **Never mounted.** With it, the code could start a container that mounts the host's whole disk as root: full control of the host |
| The code escapes the container through a kernel bug | Containers share the host's kernel, so a hardened container is the minimum; gVisor or a micro-VM where the host supports it (D-64) |
| A wrong setting breaks the isolation (root, socket, extra powers) | The configuration is platform code, reviewed like code; the model never sets it |
| One sandbox learns about another (side channels) | A separate sandbox host that runs nothing else |
| The model sets up its own test box to pass | The platform owns the sandbox; the model only requests from a fixed menu |
| The patch edits the launcher | The launcher runs outside, in the platform's own code; the boundary check blocks launcher files; the attempt is a security event |
| The model controls, changes or deletes containers | The model has no container tools at all (R-82) |

### Where it runs

A very similar copy of the application with no secrets, in a **hardened disposable container** on a **separate sandbox host** (R-54, D-64). Not on a developer's or company machine: that sits on the company network and holds other things.

### Stronger isolation

| Option | What it is | Trade-off |
|---|---|---|
| Hardened container | A container with every control in 11.4 | Shares the host's kernel |
| **gVisor** | A fake kernel between the container and the real kernel, so the code talks to gVisor, not the host | Some system calls are slower |
| **Micro-VM** (Firecracker) | A tiny virtual machine per run, with its own kernel | Strongest; a little slower to start |

v1 uses a hardened container, plus gVisor or a micro-VM where the host supports it (D-64). The stronger options are evaluated when the host also runs other things, several customers share one host, the data is sensitive, or a compliance rule requires it.

### Who owns the sandbox

**The platform** (deterministic code) owns sandbox creation and configuration, set by its owner and reviewed like code (R-10, R-60, D-56, R-109). Not the model, and not the human every time.

The model may only **request** what its tests need from a **fixed menu** (for example, "start PostgreSQL"). The launcher checks each request against the menu and decides. Once a sandbox is configured, nothing changes it.

---

## 11.4 Resource isolation

**Answers:** Q11.15 – Q11.20, Q11.24 – Q11.30

Simple words used here:
- **Host:** the real machine the sandbox runs on.
- **Container:** a sealed box on that host, with its own files and programs.
- **Kernel:** the core of the operating system, shared by all containers on one host.

### Its own private view

Each container gets its own private view, through **namespaces**:

| Namespace | What the container gets |
|---|---|
| Mount | Its own filesystem, from the image; the host's files aren't visible |
| PID | Only its own processes; other applications' processes are invisible |
| Network | Its own network, with no connection out |
| User | Its own users; root inside the box is a nobody outside |
| UTS | Its own machine name |
| IPC | Its own shared memory |

### Privileges

- Runs as a **non-root user**.
- **All capabilities dropped** (special powers, like reading another process's memory).
- **no-new-privileges**, so it can't become root later.
- **seccomp**: a filter that blocks dangerous system calls (requests to the kernel).
- A **read-only root filesystem**.
- Nothing sensitive mounted in at all.

### Limits

Each limit value is the maximum a normal run should ever use, **measured from normal test runs, plus a margin** (D-96). The kernel's **cgroups** enforce it: the container simply can't go over, whatever the code does. Each sandbox has its own group, so one can't use another's share.

| Resource | Limit | When it's hit |
|---|---|---|
| CPU | A fixed quota per run (a set number of cores) | The process is slowed, not stopped |
| Memory | A hard cap; no swap | The process is killed; **failed: resource limit** |
| Processes | A pids limit (stops a "fork bomb": thousands of processes on purpose) | New processes fail to start |
| Disk | A small temporary area with a size limit; the rest is read-only | Writes fail |
| Disk input and output | A share per group | Slowed |

Priority changes **when** a patch gets tested (its place in the queue), not how much a single run may use. A heavier test suite that needs more is a known, reviewed setting, never decided by the patch.

### Time

Three layers, all enforced from **outside** the sandbox, so the code inside can't stop the clock:
1. **Per test:** the slowest normal run plus a margin, measured by running the test many times (for example 100) and taking the longest.
2. **Whole run:** 15 minutes, with a heartbeat every 60 s (D-81).
3. **Kill:** when time is up, the launcher stops the container, and kills it if it doesn't stop. The run is **timed out**.

### Clean every time

- **The base image** (my copy-of-copy idea): one masked copy of the application is prepared once, with sensitive things removed. Every test run starts a **fresh container** from it. Copying the original each time would mean masking each time (R-108).
- The base image is **rebuilt when the application's version changes**, and labelled with the version it came from.
- Nothing from a previous run is reused: no volumes, no cache.
- A crashed run **starts again, fresh**, never from saved progress.

### Cleanup

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    A["Base image<br/>masked, per version"]:::step --> B["Fresh container<br/>for one run"]:::step
    B --> C["Tests run<br/>inside the limits"]:::check
    C --> D["Results copied out<br/>never code"]:::good
    D --> E["Container deleted<br/>right away"]:::bad
    F["Cleanup sweep<br/>removes anything too old"]:::check -.-> E

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

- The results are copied out first (11.5), so nothing is lost by deleting.
- The container and its temporary area are deleted **right after each test run**, not when the human decides (R-54, R-36).
- A **cleanup sweep** removes any sandbox older than its time limit, in case a delete was missed after a crash.

---

## 11.5 Trusted test harness

**Answers:** Q11.6, Q11.35 – Q11.48

### What's trusted

- The **trusted tests** are the application's existing test suite plus the platform's own fixed checks. **No model writes them.**
- They're mounted into the sandbox **read-only**, from the base commit, never from the patch.
- The harness (the runner, the trusted tests, the pass and fail rules) lives **outside** the sandbox or is mounted read-only. The verdict is decided by platform code **from outside** (R-52), never by anything inside the box.
- A patch that changes any test, policy or harness file fails the boundary check (11.1) and never reaches the run (R-10, R-31).

### The tests

| Test | What it proves |
|---|---|
| **Unit** | One function on its own, with outside parts replaced by stand-ins (mocks or fakes), so a failure is the function's own fault |
| **Integration** | The function with what it connects to, against a **real PostgreSQL** inside the sandbox (a throwaway database with fake data); only a real connection exposes query, type and schema problems |
| **Regression** | The whole existing suite, unchanged, against the patched code; dependencies of the changed code run **first**, so the likely breaks show up first; the full suite still runs |
| **Reproduction** | Recreates the incident from its evidence (the failing request, the input, the configuration; for example Incident A's `PAYMENT_PROVIDER_URL` without `https://`) |

### The before-and-after rule

- **Before:** the reproduction test **fails on the base commit**, with the **same error** as the incident.
- **After:** the same test **passes** on the patched code, in the same environment.
- If "before" doesn't fail, the failure wasn't reproduced and the comparison is **invalid**. The fix isn't proven, and that's said plainly (R-32, R-75).

### Who writes the reproduction test

A **separate test-writer skill** (my idea) writes the new reproduction test (R-110). It doesn't have the fixing AI's reasoning: it never sees the patch, only the incident's evidence. The test is kept separate and labelled "new", and it must fail on the old version first. A newly written test alone proves nothing; it counts only with the before-and-after rule. Whether this skill uses an open-source model is the D-90 experiment.

### Required and advisory

| Required (any failure blocks review) | Advisory (may fail with a warning) |
|---|---|
| Reproduction: fails before, passes after | Code quality |
| Fixes the problem | How easy it is to change later |
| Nothing else breaks: the existing tests | Performance |
| Security | |
| Can be undone | |
| Configuration check | |

Plus an **error comparison**: any error in the patched run that wasn't in the base run is a regression, even if every test passes.

### Outcomes

| Outcome | Meaning | Counts as |
|---|---|---|
| Pass | Ran and passed | Pass |
| Fail | Ran and failed | Fail |
| Timed out | Hit its own timeout | Fail for that test; the run continues unless the whole-run limit is reached |
| Skipped: dependency unavailable | Couldn't run | **Inconclusive** |
| Error: no result | The sandbox crashed before returning results | Neither; never pass |

- **Inconclusive** is never "passed". An inconclusive required test blocks review like a failure (R-75). It may be retried when the dependency is back; otherwise the human sees which test, which dependency, the reason, and what a person could do to run it.
- **Error: no result:** if the infrastructure (host or launcher) caused it, it gets **one more try**, fresh (D-81). If the patch caused it, it counts as **failed**.

### What comes out of the sandbox

**Results only, never code** (R-54, R-111). The patched code already exists as the patch record; anything else coming out of the box is untrusted.

| Returned | Stored |
|---|---|
| The test report (each test, its outcome and reason) | PostgreSQL |
| Exit codes and timings | PostgreSQL |
| Resource use | PostgreSQL |
| Logs and test outputs | The artifact store, with a hash (R-59) |
| The patch fingerprint and base commit it ran | PostgreSQL |
| The environment (image version) | PostgreSQL |

Every run gets its own **run ID**, stored with the fingerprint, base commit and image version, so a result always points to exactly what ran. Candidates run **one at a time**: only one is chosen in the end, and it saves money.

---

## 11.6 Approval API

**Answers:** Q11.53, Q11.54, Q11.57, Q11.58, Q11.61 – Q11.63

### The review package

The approver sees the whole journey (R-33), in this order:
1. The incident and its impact.
2. The diagnosis, its probability, the evidence links and the history used.
3. The exact diff, with the reason per block.
4. The test results and how they ran (required and advisory, with any exception).
5. The target (service, environment, version).
6. Risk and what could go wrong.
7. **How to undo it** (R-6).
8. The patch fingerprint.
9. When the approval expires.

### Endpoints

| Endpoint | Accepts | Never accepts |
|---|---|---|
| `POST /v1/actions/{id}/approve` (D-72) | The action ID and the decision, with a reason | Patch content, a target, or any arguments |
| `POST /v1/actions/{id}/reject` (D-72) | The action ID and the reason | — |
| Revoke (on the same action) | The action ID and the reason | — |

If an approve request could carry patch content, an attacker (or a bug) could send their own code along with a real approval, and the platform would run code nobody reviewed. So the content is always loaded from the platform's own stored record, by its fingerprint.

### What an approval binds

| Bound to | Why |
|---|---|
| The patch fingerprint (diff, base commit, target) | Any change after approval voids it (R-48) |
| The **policy version** it was checked against | A later policy change is detected (R-112) |
| The approver and how they were verified | The authority is re-checked at use (11.7) |
| The time | It must be used within 30 min (D-48) |

The model has no access to the patch after it leaves for the sandbox; deterministic pipelines take over.

### Policy changes

Policies are **versioned files**. Before execution, if the policy has changed since the approval, the patch is **re-checked by the same deterministic policy checks** against the new version (never by a model, R-45):
- still passes: it can go ahead, with the change recorded
- fails: the approval is void, and it goes back for a new fix, testing and approval

The human is told either way. An approver **can't override** a policy violation: the policy belongs to the admin, and the approver only approves changes within it.

### Expiry

Already decided by priority (D-48, R-76):

| Priority | Remind | Escalate | Expires |
|---|---|---|---|
| P0 | 5 min | 10 min | 1 h |
| P1 | 15 min | 30 min | 4 h |
| P2 | 2 h | 4 h | 24 h |

On expiry an expired row is added, evidence and production are re-checked, and it asks one level higher; escalated when nobody is left. After approval, it must be used within 30 min.

### Rejection and revocation

- A **rejection** moves the action to **rejected**, a final state with no allowed move to executing (R-74's allowed-moves table, checked by code). The executor also refuses anything not in **approved**. The incident goes back to Fix testing or Investigating by the rejection's reason (R-76).
- A **revocation** (before execution) is checked for authority, logged with the reason, and is a **new record**; the approval isn't deleted (R-63). The action returns to awaiting approval, and the executor checks for a revocation right before running.
- Once execution has **started**, it's a cancellation instead (R-80): the human chooses to stop, go back, or go forward then back.

---

## 11.7 Authorization matrix

**Answers:** Q11.49 – Q11.52, Q11.55, Q11.56, Q11.59, Q11.60, Q11.64

### Why the proposer never approves

It trusts its own reasoning, so it will always say yes, like the writer of an essay who can't find its mistakes while a second reader finds many. A human has practical experience the AI doesn't. And if the model is ever manipulated (for example by injected text in a log), self-approval would let the attacker approve their own change (R-2, R-48).

### Identity and authority

- **Identity:** login through the organisation's **single sign-on**, plus a **second factor** at the moment of approval (R-48). An authenticator app or security key is better than an SMS code, which can be redirected.
- **Authority:** being authenticated (who you are) isn't authorization (what you may do). At the moment of approval, code checks that this person is the **owner or on-call for this exact service** (R-48, A-28), and denies by default (D-74).

### The matrix

Roles from D-74 and Artifact 7, mapped from single-sign-on groups (A-37), checked per service:

| Role | Read incidents | Patches and artifacts | Approve or reject a change | Pause, resume, cancel | Run production actions | Platform settings and policies |
|---|---|---|---|---|---|---|
| Viewer | Own services | No | No | No | No | No |
| Engineer | Own services | Yes | No | No | No | No |
| Approver (owner or on-call for that service, at that moment) | Own services | Yes | **Only for that service**; never the requester | No | No | No |
| Operator | Own services | — | No | Yes | No | No |
| Admin | — | — | **No, not by being admin** | No | No | Yes |
| Monitoring service account | No | No | No | No | No | No (`POST /v1/incidents` only) |
| The agent (model) | — | Proposes patches | **Never** | Never | **Never** | **Never** |
| The dispatcher | — | Reads the approved patch | Never | Never | **Only approved actions** | Never |

No single role can both set the rules and approve changes.

### One approval, one target, one version

- The **target is part of the fingerprint**: the service, the environment (for example production in one region) and the deployment target. One approval covers **one target**; another environment needs its own approval.
- The **base commit is part of the fingerprint**. If production is no longer on it, the approval is void and the patch goes back to rebase and re-test (11.2).

### Authority at the moment of use

The dispatcher **re-checks the approver's authority right before execution** (R-76, R-113). Losing permissions often means a reason to distrust (they left, or their account was compromised), so if the authority is gone, the approval is void and a new one is requested. The check reads the live single-sign-on groups (A-37). An action **already executed** stays valid as history.

### Conflicting approvers

**A rejection wins.** The safe side always wins in production, and the action doesn't execute. No model decides between two humans (R-2). Both decisions and both reasons are recorded and shown to both people, who can talk and submit a new decision. Whether high-risk changes **need** two approvers is still open (D-24).

### The audit record

Append-only and hash-chained (R-53):

| Record | Fields |
|---|---|
| Approval | Who, which account and role, how they were verified, when, the reason, the fingerprint (patch, base commit, target), the policy version, the review package they saw |
| Execution | Who or what executed, the idempotency key, the pipeline run ID, the result |

Passwords and codes are never stored.

---

## 11.8 Immutable action schema

**Answers:** Q11.65 – Q11.67, Q11.70

### No write tools for the model

The model's tool list **has no write tools at all**. A deterministic layer checks every tool call: does this tool exist for this component, and does it have authority for it? If not, it's rejected (R-82). Write tools belong only to the dispatcher, which runs only with a valid approval and a matching fingerprint (R-52, R-60). A model "calling" production has nothing to call.

### Capabilities

**Least privilege:** each component gets only the tools it actually needs. Every tool exists to solve a problem; a tool with no need shouldn't even exist there. A **capability** is a specific, limited permission, for example "deploy version X of service Y once", not "admin on production". Capabilities are short-lived and scoped to the incident (R-17, R-49, R-52).

### The fixed set of action types

The allowlist isn't given to the agent; it's given to the deterministic layer, which checks the component, the tool and the operation (simple rules in code, in their own file). Each action type has **typed parameters**, checked by code. There's no free-form command anywhere (R-46).

| Action type | Parameters |
|---|---|
| Roll back to a version | Service, environment, target version |
| Revert a configuration value | Service, environment, key, value to restore |
| Turn a feature flag off | Service, environment, flag |
| Restart a service | Service, environment |
| Deploy an approved pull request | Service, environment, pull request, patch fingerprint |

### The action record

Append-only (R-63); only its status moves, through R-74's action states.

| Field | What it holds |
|---|---|
| Action ID | Its own fixed ID, given when it's created |
| Incident ID | The incident it belongs to |
| Type and parameters | From the fixed set above |
| Patch ID and fingerprint | For a deploy |
| Target | Service, environment, deployment target |
| Expected current version | The base commit production must be on |
| Policy version | The version it was checked against |
| Approval ID | The approval it runs under |
| Idempotency key | Action ID + attempt (11.10) |
| Reverses | For a rollback, the action it reverses (11.13) |
| Status | Proposed, testing, passed, failed, awaiting approval, approved, rejected, expired, executing, done, execution failed, unknown (R-74) |

Each action is one particular change at one particular time. Several actions on the same service and version each have their own ID.

---

## 11.9 Dispatcher contract

**Answers:** Q11.68, Q11.69, Q11.73

The **dispatcher** (also called the executor) is the only component allowed to write to production (R-52).

### What it accepts

**Only the action ID.** Anything else in a request could have been changed along the way, by the model, a bug or an attacker. The dispatcher loads the action and patch from the platform's own append-only record, recalculates the fingerprint, and checks it matches the approval. The request's own content is never used (R-114).

### The checks right before execution

All of these are checked immediately before running (R-76):

| Check | Fails when |
|---|---|
| The approval exists | Missing, revoked, expired, or older than 30 min |
| The approver still has authority | Their role or service ownership is gone |
| The fingerprint matches | The stored patch doesn't hash to the approved fingerprint |
| Production is on the base version | Production's current version isn't the patch's base commit |
| The target is the same | The target isn't the approved one |
| The policy version is unchanged | Changed, and the re-check (11.6) fails |
| The incident is still active | Resolved, cancelled or handed off |
| The idempotency key hasn't been used | Already used |

Any failure stops it. When the environment has changed, the patch is tested again in a sandbox that matches the new environment, and if it passes, it goes to the human again.

### A different version in production

Production can't be put back on the old version just to apply the patch. So the dispatcher **compares** production's current version with the patch's base. If they differ, it **stops**: the approval is void, and the patch is rebased, re-tested and re-approved (R-34). Where the pipeline supports it, the deploy request also says "only if the current version is A", so the target itself refuses a mismatch (A-47).

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    A["Action ID only"]:::step --> B["Load action and patch<br/>from trusted storage"]:::step
    B --> C{"All 8 checks<br/>pass?"}:::check
    C -- "no" --> X["Stop<br/>re-test and re-approve"]:::bad
    C -- "yes" --> D["Record the key<br/>before the write"]:::step
    D --> E["Run through the pipeline<br/>with the key"]:::step
    E --> F{"Answer?"}:::check
    F -- "done" --> G["Verifier"]:::good
    F -- "timeout or crash" --> H["Unknown<br/>reconciliation"]:::human

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

---

## 11.10 Idempotency ledger

**Answers:** Q11.71, Q11.72, Q11.77

### The key

- Each action's **idempotency key** is derived from the action ID plus the attempt, by a fixed rule, so it's stable: a retry of the same attempt always carries the **same key** (R-115).
- The key is made and **recorded before** the action, and **sent to the target with it** (R-50). It's never made after the action completes: if the crash came before the key existed, a retry would have no way to know the first attempt happened.
- A crash in the middle of an action is handled by **reconciliation** (11.11): the platform asks the target what happened to that key.

### Two halves

| Half | Where | What it does |
|---|---|---|
| The platform's ledger | PostgreSQL (R-50) | Records each key, the attempt and its outcome before and after the write |
| The target's ledger | The deployment pipeline (A-38) | Keeps the keys it has seen with each key's result |

When a request arrives at the target, it checks the key:

| Key | What the target does |
|---|---|
| New | Runs it and records it |
| Already done | Returns the saved result; runs nothing |
| In progress | Says so; runs nothing |

### Why exactly-once needs the target

When a response is lost, the platform can't tell "it ran" from "it didn't". Retrying risks running twice; not retrying risks never running. Only the **target** knows what it actually did, and outside things (like an engineer stopping a deploy) can happen there. So true exactly-once needs the target to remember keys. The platform's own best is **at-least-once plus idempotency keys plus reconciliation** (D-82).

---

## 11.11 Reconciliation strategy

**Answers:** Q11.74 – Q11.76, Q11.78

### A timeout isn't a failure

A timeout only means no answer came in time. The action might have completed at 9.5 seconds of a 10-second timeout, with a glitch delaying the answer. Treating it as failure and retrying could deploy twice, or roll back something that worked. So a timeout, a crash or a lost response makes the outcome **unknown** (R-116).

### The reconciliation activity

It asks the target (R-77):
1. the pipeline, by the idempotency key or run ID
2. the deployed version on the target (if the write happened, the application is on the new version)
3. the target's own state

| Answer | Next |
|---|---|
| Done | Continue to verification |
| Not started | Retry with the **same key** |
| Failed | Ask for rollback approval |
| Still unknown | Wait for the human; never guess |

### When automatic retries are prohibited

- Whenever the outcome is **unknown**.
- When the target can't check keys.
- When the action isn't safe to repeat.
- When the approval is expired or void.
- When production changed since.

A retry is allowed only after reconciliation confirms **not started**, and then with the same key. For production actions, retries are never automatic anyway (D-81). Things looking smooth isn't proof that it worked: only reconciliation and the verifier decide (R-5).

---

## 11.12 Verification predicates

**Answers:** Q11.79 – Q11.88, Q11.92

### Execution success isn't recovery

"Success" from the dispatcher means the change was applied, not that it worked. The sandbox and production are very similar but not exactly the same. Execution success answers "did the deploy run?"; recovery answers "are users OK?". Only the **verifier** answers the second, on the live service (R-5).

The verifier is **separate deterministic code** (R-52). It reads the live signals itself (the alert's own signals, synthetic requests, new alerts, R-35) and ignores the AI's claim completely.

### The predicates

A **predicate** is a yes/no check with a number. Each is **required** or **advisory** (R-117).

| Predicate | Checks | Type |
|---|---|---|
| Original error | Its rate is back under its threshold, compared with the baseline before the incident | Required |
| Overall errors | The overall error rate is under its threshold; no new errors from the fix | Required |
| Latency | p95 latency is within its normal range | Required |
| Synthetic requests | Safe requests that act like a user on the real paths succeed (for example the checkout and payment flow for Incidents A and B) | Required |
| New alerts | No new alert linked to the change | Required |
| Health endpoints | `/livez` and `/readyz` | Required |
| Dependencies | The database and payment provider respond | Required |
| Resource use | Memory and CPU are normal | Advisory |

Real user error rates from the monitoring are the final word.

### How they're measured

- **One success proves nothing.** The verifier measures the **error rate over the window**, compared with the rate before the incident (the baseline).
- The window is **split into parts** (R-62), and each rate must stay under its threshold **in every part**, so a bad stretch isn't hidden by an average.
- **Errors and latency together:** a fix that trades errors for slowness hasn't verified. It's shown to the human as partly recovered, with both numbers. A short latency rise right after a deployment is allowed, but only for a set part of the window.
- **Reproducing the failure in production:** the verifier never breaks anything to test. It sends a **safe synthetic request** of the same kind that was failing (the same endpoint and input pattern, with test data) and checks it no longer returns the error. The full before-and-after reproduction already happened in the sandbox (11.5).
- **New failures:** every type of error is counted over a timeline before the update and the same after. Any error type that's **new**, or rises significantly, is linked to the change by its timing and the service, and raised (R-35). Whether it's "unrelated" is for the investigation to decide, not assumed.

### Outcomes

Decided by code:

| Outcome | When |
|---|---|
| **Verified** | Every required predicate was measured and passed, over the whole window |
| **Failed** | Any required predicate was measured and failed |
| **Inconclusive** | Any required predicate couldn't be measured |

Supporting metrics help when watched long enough, but they **never turn inconclusive into verified** by themselves; missing data is never read as "fine". Inconclusive goes to the human (R-22).

**Required means required:** an incident that appears healthy but has one required predicate unsatisfied stays in **Verifying**, as failed or inconclusive. Only the human decides what happens next, and that decision is recorded. Advisory predicates may fail with a warning.

### Two windows

The window is sized from **how often the error came**: look back from when the errors began, see how often it came, and watch long enough that it would surely have shown again if it weren't fixed (R-118).

| Phase | Length | Decides |
|---|---|---|
| **Verification window** | At least 15 minutes (D-49), longer when the error was rare | **Resolved** |
| **Watch period** | Longer: 24–72 hours (D-97) | **Closed**; if the error comes back, the incident reopens |

---

## 11.13 Rollback strategy

**Answers:** Q11.89 – Q11.91

### When verification fails

It can fail in several ways: the error keeps coming, new errors come from the fix, or latency, cost or memory rises. Then (R-119):
1. **Rollback is proposed first**, with its own approval, because the patch is now evidence of being faulty. With a P0 and users still failing, that approval is urgent.
2. All the context of why it failed is gathered and saved.
3. The human is notified, and it's fed back to the investigation: another candidate or another diagnosis may work.
4. **Escalate** when no other repair passes in the sandbox and no other diagnosis makes sense: everything is handed to the human (R-23).

### Why rollback has its own approval

A rollback is a production write like any other: it can fail, break data, or undo other people's changes deployed since. The human may also know something the AI doesn't (a coincidence, or a reason the rollback isn't needed), or may accept the errors as unimportant. So it's a **new action with its own approval** (R-80, R-9), never automatic.

To keep it quick, the rollback plan is **prepared before the original deploy** (R-6) and is part of the review package, so approving it is one fast decision.

### How it's recorded

- The rollback is its **own action record** (11.8), with its own ID, approval and idempotency key, and a link **"reverses: <original action ID>"**, connected to the incident.
- The original is never edited (R-63). Whether the repair worked and whether it's in production is shown through its status and the link.
- The rollback's target version is the original's base commit.
- It goes through the same dispatcher checks (11.9), reconciliation (11.11) and verification (11.12).

---

## Later versions (not v1)

Nothing here is part of v1. Each item is recorded so it isn't lost, with the condition that would bring it in.

| Item | What it would be | Brought in when |
|---|---|---|
| **Fix-size classes** (Q11.24, Q11.25) | Classifying incidents by the size of their fix inside each priority, with sandbox limits and timeouts per class | Data shows fixes of different sizes behave differently (D-35, D-98); the size isn't known at the start, so it needs a way to estimate it |
| **Parallel candidate testing** (Q11.45) | Testing 2–3 candidates at the same time instead of one at a time | A P0 needs the speed and the cost is accepted (D-99) |

---

## Open unknowns

| # | Unknown | Why it matters |
|---|---|---|
| U1 | The revision cap's value (2 per unique fix after it fails) | Provisional, measured on fixtures (D-95). |
| U2 | The sandbox limit values (CPU, memory, processes, temporary disk, per-test timeouts) | Measured from normal test runs (D-96). |
| U3 | The watch period's length (24–72 h) | Set from how often the error came (D-97). |
| U4 | The boundary list for each service | Set by the platform's owner per service (D-100). |
| U5 | Whether high-risk changes need two approvers | Depends on the organisation's change rules (D-24). |
| U6 | Whether the pipeline keeps a key ledger and supports "only if the current version is A" | A-38, A-47. |

## Assumptions

All provisional.

| # | Assumption | Validated when |
|---|---|---|
| A1 | The application's existing test suite catches most regressions (A-46). | Fixtures with known breaking changes: the suite fails on them. |
| A2 | The pipeline can refuse a deploy when the current version isn't the expected one, or the version can be read right before the deploy (A-47). | The pipeline's API is checked with a test deploy. |
| A3 | The incident's evidence is enough to write a reproduction test for most incidents (A-48). | The reference incidents A, B and C each get a reproduction test that fails on the old version. |
| A4 | The application can be built into a masked base image that runs its tests with no network and no real secrets (A-49). | The base image is built and the full suite runs in the sandbox. |

---

## Consistency with Artifacts 5, 8 and 9

It stays consistent with the artifacts it's built from:
- **Artifact 5:** generated code is untrusted and runs only in the restricted sandbox (R-54, D-64, D-56); approvals use a second factor, owner or on-call, and a fingerprint (R-48); secrets never reach the sandbox (R-49); exactly-once is approximated with idempotency keys (R-50); the audit record is append-only and hash-chained (R-53); one executor, one verifier (R-52).
- **Artifact 8:** the incident stages and action states (R-74, D-28); the approval timers (D-48) and the checks before applying (R-76); unknown outcomes reconciled (R-77); cancellation during a production write (R-80); delivery guarantees (D-82); activity limits, including the 15-minute sandbox run (D-81).
- **Artifact 9:** the agent only proposes, through the tool registry's classes, with no write tools (R-82); evidence IDs in every reason (R-84); 2–3 candidates (R-31); the testing-to-review rules and exception (R-75).

Explicit decisions where they touch:
- **The verification window (D-49)** stays as the 15-minute minimum for Resolved; it's longer for rare errors, and a watch period is added before Closed (R-118, D-97).
- **Patch revisions** gain their own cap, like D-85 for diagnoses: at most 2 per unique fix after it fails (D-95).
- **The checks before applying (R-76)** gain the policy version (R-112) and the approver's live authority (R-113).
- **Sandbox cleanup (R-54)** is right after each test run, with a cleanup sweep (R-108).
- **Approver conflicts:** a rejection wins (R-113); whether two approvers are required stays open (D-24).

---

## Where Claude and I disagreed

Only Claude was used (no ChatGPT), so this records where **my original answer and Claude's answer differed**, and how I resolved it.

| Q | My original view | Claude's view | My resolution |
|---|---|---|---|
| 11.11 | 3–4 candidates | 2–3, as R-31 says | Took Claude's: 2–3, provisional |
| 11.12 | Keep revising the closest candidate, then try the others | The loop needs a cap | Both: my loop, with at most 2 revisions for each unique fix after it fails |
| 11.14 | A copy without secrets on its own machine, maybe a company computer | A local machine isn't isolation; a hardened container on a separate sandbox host (R-54, D-64) | Both: my copy without secrets, on a separate sandbox host |
| 11.30 | Delete the container when it's no longer needed, for example after the human rejects | Delete right after each test run; the results are kept (R-54) | Took Claude's |
| 11.33 | The agent defines the sandbox settings before testing, or a separate open-source model builds the sandbox | The platform owns it; the model only requests from a fixed menu (R-10, R-60, D-56) | Took Claude's; my second-model idea dropped |
| 11.42 | A different model, without the fixing AI's reasoning, writes the tests | The trusted suite is never written by a model; the separate writer only writes the new reproduction test | Both |
| 11.57 | A model checks the new policy; the human can let it go anyway | Re-checked by code (R-45); an approver can't override a policy | Took Claude's; kept telling the human |
| 11.59 | The approval stays valid, because they had the authority at the time | Authority is re-checked at execution (R-76) | Took Claude's; an action already executed stays valid |
| 11.60 | Ask both for reasons, look for a third way, maybe a strong model recommends | A rejection wins; no model decides between humans (R-2) | Both: rejection wins, and both reasons are shared |
| 11.71 | The ID is made only after the action completes | The key is recorded before the action (R-50); a crash is handled by reconciliation | Took Claude's |
| 11.73 | Give the executor the saved version to apply to | Production can't go back to the old version; compare and stop | Took Claude's |
| 11.78 | If things go smoothly, it passed | Only reconciliation and the verifier decide (R-5, R-77) | Took Claude's; kept "don't retry, don't assume" |
| 11.86 | Watch the same length as the look-back period, 24–72 h | 15 min minimum for Resolved (D-49) | Both: 15 min for Resolved, plus my 24–72 h watch before Closed |
| 11.89 | Roll back first | Rollback is proposed with its own approval (R-80) | Took Claude's; urgent for a P0 |

---

**Reviewed by:** Parteek
**Date:** 2026-11-24
