# Layer 11 — Final Answers (agreed after review)

These are the agreed answers after I reviewed the AI's recommendations (`03_AI_Answers.md`) against my originals (`02_Original_Answers.md`). They are the input for **Artifact 11 — Safe Remediation Specification**.

No owner names are recorded.

### Review decisions
| Q | Decision |
|---|---|
| 11.1, 11.2, 11.4 – 11.7, 11.9, 11.10, 11.13, 11.15, 11.17, 11.19 – 11.23, 11.25, 11.26, 11.28, 11.29, 11.31, 11.34 – 11.45, 11.47 – 11.56, 11.58, 11.62 – 11.67, 11.69, 11.70, 11.72, 11.74, 11.75, 11.77, 11.79 – 11.85, 11.87 – 11.91 | My answer and the AI's merged |
| 11.3 | My side-by-side view kept for showing it; a structured diff underneath |
| 11.8, 11.16, 11.18, 11.32, 11.76 | AI answer approved (not answered) |
| 11.11 | The cap stays at 2–3 candidates (R-31), not my 3–4 |
| 11.12 | My loop kept, with a cap: each unique fix gets at most 2 revisions after it fails |
| 11.14 | My copy without secrets kept; a local company machine isn't isolation, so a hardened disposable container on a separate sandbox host |
| 11.24 | A fixed CPU quota per run; my fix-size classification kept as a later idea |
| 11.27 | AI answer approved (I wasn't sure) |
| 11.30 | Deleted right after each test run, not when the human decides; the results are kept |
| 11.33 | The platform owns the sandbox configuration; the agent only requests from a fixed menu; my second-model idea dropped |
| 11.46 | Classified as "error: no result"; on my question, it starts again fresh |
| 11.57 | Policy re-checked by code, not a model; an approver can't override a policy; my "tell the human" kept |
| 11.59 | The approver's authority is re-checked at execution; an action already executed stays valid |
| 11.60 | A rejection wins; my "ask both for their reasons" kept; no model decides between humans |
| 11.61 | AI answer approved (I wasn't sure) |
| 11.68 | AI answer approved (my guess was right) |
| 11.71 | The key is made and recorded before the action, not after; my crash worry handled by reconciliation |
| 11.73 | Compare and stop on a version mismatch; applying to the saved version dropped |
| 11.78 | My "don't retry, don't assume" kept; "smooth means passed" dropped |
| 11.86 | My error-frequency sizing kept: 15 minutes as the minimum for Resolved, plus my 24–72 h watch before Closed |
| 11.92 | My answer and the AI's merged (the recording stopped here) |

---

## A. Patch Generation

### Q11.1 The AI identifies a bug and needs to communicate a proposed source-code modification. How should that modification be represented?
- The agent fixes the code while looking at it from different angles, and the change is then tested from different angles.
- The change itself is a **patch record** (R-62):
  - the **diff** (only the changed lines, not whole files)
  - the **base commit** it was written against
  - the branch or pull request
  - a **SHA-256 fingerprint** of the diff, base commit and target
  - the reason for each change
  - the diagnosis it fixes
- The diff is stored in the artifact store; PostgreSQL keeps the link and the hash (R-59).
- What the engineer is shown around it is the **review package** (R-33): the evidence found, the probability of the cause, the exact change, why it was made, and how the tests passed.

### Q11.2 An AI-generated change modifies five lines of code, but engineers need to understand exactly what changed. How should the modification be displayed?
- As a **unified diff**: the 5 changed lines with a few unchanged lines around them for context; removed lines marked `-`, added lines marked `+`.
- Each changed block has its reason beside it.
- Around it, the full story: the problem and the root cause, the change, why it fixes it and how it fixed it in the sandbox, the evidence, the history comparison and the tests from every angle (Q11.53). So the engineer sees exactly what changes and why the error won't come back.

### Q11.3 The model generates a complete replacement file, making it difficult to review individual modifications. How could the platform represent changes as a structured diff?
- **Shown** as a side-by-side view: before on one side, after on the other, the changes highlighted in colour, with why and how each was done.
- **Stored** as a **structured diff**: a list of **hunks**. A hunk is one changed block: the file, the line numbers, the removed lines and the added lines.
- If the model returns a whole replacement file, the platform computes the diff itself, in code, against the base commit.
- v1 has no dashboard (D-8): the CLI shows the unified diff, and the pull request shows the side-by-side view.

### Q11.4 The model attempts to modify configuration files, application code and security policies simultaneously. How should editable file boundaries be defined?
- The original source is never edited. The agent is read-only: it works on a copy, makes its changes there, they're tested in the sandbox, and only after testing does it become a pull request.
- A **boundary list**, checked by code, says which paths a patch may touch:
  - **Allowed:** application code, plus configuration where the diagnosis needs it.
  - **Never:** security policies, the trusted tests, CI and pipeline files, the sandbox launcher, secrets and access files (R-10).
- A patch that touches a path that isn't allowed fails the policy check before testing.
- The list is per service, set by the platform, never by the model.

### Q11.5 The agent generates a patch against the latest source code, but another engineer deploys a new version before execution. How should the original source revision be preserved?
- The patch always records its **base commit** (R-62). The investigation and everything done earlier are kept.
- Before execution, the executor compares production's current version with that base (R-34, R-76). If they differ, the approval is void:
  1. The patch is rebased onto the new version (re-applied on top of it).
  2. It's tested again in a fresh sandbox.
  3. It's approved again.
- Checking what the other engineer changed helps explain why. But it's always re-tested, because code can't safely decide that a change "isn't connected".

### Q11.6 A patch modifies the test suite to make its own tests pass. How should the platform prevent modifications to trusted tests and security policies?
- The tests are run by a deterministic layer, independently, with no agent reasoning, and the agent can't touch it.
- The **trusted tests** are the application's existing test suite plus the platform's own fixed checks. They're mounted into the sandbox **read-only**, from the base commit, not from the patch.
- A patch that changes any test or policy file fails the boundary check (Q11.4) and never reaches the run (R-10, R-31).
- A **new reproduction test** can be written by a model (Q11.42), but it's kept separate and labelled "new".

### Q11.7 Engineers need to understand why each line was modified. How should the rationale behind a patch be recorded?
- The harness around the agent makes it give a proper reason for every change, and the reason is saved.
- The patch's structured output has a **reason per hunk** that links to the diagnosis and the evidence IDs (R-84).
- Code checks that every hunk has a reason and that the evidence IDs exist.
- The record is append-only (R-63).

### Q11.8 Two patches contain identical-looking changes but originate from different source revisions. How could a SHA-256 digest establish the identity of each patch?
- A **SHA-256 digest** is a fingerprint: a fixed-length code calculated from content. Even a one-character change gives a completely different code.
- The fingerprint is calculated over **the diff plus the base commit plus the target** together.
- So two patches with the same-looking lines but different base commits get **different fingerprints**, and are different patches.
- The approval stores this fingerprint (R-48).

### Q11.9 A patch passes testing, but the model subsequently generates a modified version. How should the platform detect that the approved artifact has changed?
- Once the patch leaves for testing, the agent no longer has access to it. Only a deterministic pipeline brings failed tests back to the agent with context.
- The patch record is append-only (R-63). Any new version is a **new patch with a new fingerprint**.
- At every step (review, approval, execution), code recalculates the fingerprint and compares it with the stored one. A mismatch voids the approval and notifies the approver (R-48).

### Q11.10 An incident has one diagnosis but several possible repair strategies. How should multiple patch candidates be associated with the same diagnosis?
- One root cause can have several fixes, with runbooks and history as sources of ideas. Which is better can't be known without testing.
- Each candidate is its own patch record pointing to the **same diagnosis ID**, with a rank and a status.
- The most plausible is tested first; if it passes, it goes to the engineer with the other candidates logged.
- **My idea:** if the engineer rejects it with a reason, the reason picks the next candidate (R-76). The agent checks whether one of the other candidates matches that reason, tests it, and sends it if it passes. If a test fails, it goes back to the agent with the angle that failed.
- If the engineer's reason makes a test impossible to pass, that's R-75's exception: the engineer is told which test, why, and why the change is needed, and asked whether to approve anyway. The exception never covers reproduction, fixing the problem, or security.

### Q11.11 The agent generates 15 different patch candidates, creating excessive testing costs. How should candidate generation be bounded?
- A **hard cap enforced by code**: at most **2–3 candidates** per diagnosis (R-31); anything beyond is ignored. Provisional, measured on fixtures.
- Something around the agent makes it form the best fixes and rank them before testing: smallest change, past fixes for the same cause, and risk.
- The cost of testing is counted against the incident's budget (R-15).

### Q11.12 Every proposed patch fails the trusted test suite. What should the platform do instead of attempting an unsafe production deployment?
- The candidates are tried one by one. Each failure comes back to the agent with its context (R-4).
- The one closest to passing (easiest to fix) is revised and tested again; if it still fails, the others are tried.
- **The revision cap:** each unique fix gets **at most 2 revisions after it fails**. Provisional, measured on fixtures.
- The platform never deploys a patch that hasn't passed.
- Users still come first: **restore** (rollback, config revert, feature flag) is separate from the patch, and can be proposed on its own (R-20).
- When every candidate has used its revisions: hand off to the human with every candidate, every failure and the reasons, or go back to Investigating if the failures suggest the diagnosis was wrong.

---

## B. Sandbox Architecture

Simple words used in this part:
- **Host:** the real machine the sandbox runs on.
- **Container:** a sealed box on that host, with its own files and programs.
- **Kernel:** the core of the operating system. All containers on one host **share** the host's kernel.

### Q11.13 An AI-generated patch contains malicious code. Why would executing it directly on the production application server create an unacceptable risk?
- The possibilities are endless: it could shut down the whole application or the payment system, cause problems that are very hard to find, delete things, or leak information about the application and its architecture.
- Production holds real customer data, real credentials and real users. Malicious code there acts with production's own power, and there's no undo for leaked data.
- That's why generated code runs only in the sandbox (R-3, R-46, R-56).

### Q11.14 The engineering team needs to execute untrusted code without exposing the underlying host. Which isolation mechanism could provide this boundary?
- A very similar copy of the application with no secrets.
- It runs in a **hardened disposable container** on a **separate sandbox host** (D-64, R-54), not on a local company machine, which sits on the company network and holds other things:
  - no network
  - a non-administrator user
  - a read-only filesystem
  - fake credentials
  - destroyed after use
- For stronger isolation, gVisor or a micro-VM (Q11.32).

### Q11.15 A generated patch needs its own filesystem and process environment. How could containerization support this requirement?
- A container packs the environment so it behaves the same on any machine.
- For the sandbox, the important part is that **each container gets its own private view**:
  - its own files (from an image)
  - its own list of processes
  - its own network
  - its own users
- So the patch sees only its box. It starts from the same **image** every time (Q11.29), so it begins clean.

### Q11.16 An untrusted process attempts to inspect or modify processes belonging to other applications. Which operating-system isolation mechanisms could prevent this?
- **PID namespace:** the container sees only its own processes, so other applications' processes are invisible.
- **Non-root user:** it has no power over anything that isn't its own.
- **Dropped capabilities:** special powers (like reading another process's memory) are switched off.
- **seccomp:** a filter that blocks dangerous system calls (requests to the kernel).

### Q11.17 A generated process attempts to consume all available CPU and memory. How could the operating system enforce resource restrictions?
- **The limit value:** estimate the maximum a normal run should ever use, measured from normal test runs, plus a margin. Above that, it's trying to take everything.
- **The enforcement:** the kernel's **cgroups** (Q11.19) stop the container from going over, whatever the code does. The platform doesn't watch and react; the kernel simply doesn't allow it.

### Q11.18 An untrusted container needs isolation from the host network and filesystem. Which Linux namespace capabilities could support this?
**Namespaces** give a process its own private copy of something:
- **Network namespace:** its own network with no connection out (R-54).
- **Mount namespace:** its own filesystem; the host's files aren't visible.
- **PID** (processes), **user** (root inside the box is a nobody outside), **UTS** (its own machine name) and **IPC** (its own shared memory).

### Q11.19 A generated process needs resource limits independent of other processes. How could control groups enforce these limits?
- The limit is a maximum a normal run should never pass (Q11.17).
- **Control groups (cgroups)** put the container's processes in one group with its own limits:
  - **CPU** (a share of the cores)
  - **memory** (a hard cap; going over kills it)
  - **pids** (how many processes)
  - **disk input and output**
- Each sandbox has its own group, so one can't use up another's share.

### Q11.20 A container runs with root privileges, giving generated code excessive permissions. How should execution privileges be restricted?
- The container never runs as root, so it has no admin power. Sensitive files and folders it doesn't need are out of reach (R-54):
  - run as a **non-root user**
  - drop all capabilities
  - **no-new-privileges**, so it can't become root later
  - a read-only root filesystem
  - user namespaces, so even "root" inside is powerless outside
  - nothing sensitive mounted in at all

### Q11.21 An untrusted patch attempts to access the internet and download additional executable code. How should outbound network access be controlled?
- It never goes to the internet. Not just the browser: **all outbound network is blocked** (R-54). Code doesn't need a browser to download things; one line of code can do it.
- Everything the tests need (dependencies, packages) is **built into the image beforehand**, from approved sources.
- If a test really needs a service, it runs inside the sandbox, or through an allowlist (R-51).

### Q11.22 The sandbox needs configuration information to execute tests. Why should production credentials never be included in its environment?
- With real passwords and keys it could reach production and make changes or do bad things there, because there's no trust.
- The sandbox runs **untrusted code by design**, so anything inside it must be treated as stolen.
- It uses **fake values only** (R-49). Real secrets are injected only by the pipeline at deploy time.

### Q11.23 A generated process discovers the Docker host socket mounted inside its container. What level of host access could this expose?
- It could control and take over all the containers, and worse: **full control of the host**. With the Docker socket it can start a new container that mounts the host's whole disk, as root.
- So the socket is **never mounted** into a sandbox, and the launcher that does hold it stays outside (Q11.34).

### Q11.24 An agent generates a patch that consumes excessive CPU resources. How should CPU quotas be enforced?
- A **fixed CPU quota per sandbox run** through cgroups, for example a set number of cores, measured from normal runs.
- Priority changes **when** a patch gets tested (the queue), not how much CPU a single run may use.
- A heavier test that needs more is a known, reviewed setting, never decided by the patch.
- **My idea, for later:** classify incidents by fix size inside priority. The size isn't known at the start, and D-35 adds incident types only if data shows they behave differently, so it's a later idea.

### Q11.25 A malicious test process allocates memory continuously. How should memory consumption be restricted?
- A **hard memory cap** per run through cgroups, for example a fixed number of gigabytes, measured as in Q11.17.
- Going over kills the process, and the run is classified as **failed: resource limit**.
- No swap, so it can't spill onto disk.

### Q11.26 A generated process creates thousands of child processes. How should process limits be enforced?
- The value: the maximum a normal run needs, then a bit more.
- The **cgroup pids limit** enforces it. Creating thousands of processes on purpose is called a "fork bomb". Past the limit, new processes simply fail to start.

### Q11.27 A test suite generates several gigabytes of temporary files. How should disk usage be bounded?
- A **read-only root filesystem**.
- Writing only into a small **temporary area with a size limit** (a fixed size in memory or a limited disk volume). When it's full, writes fail.
- The area is deleted with the container.
- Test outputs worth keeping are copied out through the result channel (Q11.44).

### Q11.28 A generated process never terminates. How should execution timeouts be enforced?
Three layers, all enforced from outside the sandbox:
1. **Per test:** a timeout per test, measured from experiments as the slowest normal run plus a margin.
2. **Whole run:** 15 minutes (D-81), with a heartbeat every 60 s.
3. **Kill:** when time is up, the launcher stops the container, and kills it if it doesn't stop. The run is classified as **timed out**.

The clock lives outside the box, so the code inside can't stop it.

### Q11.29 Every patch needs a clean environment that cannot inherit state from a previous test. How should ephemeral execution environments be created?
- **My copy-of-copy idea is a base image** (often called a golden image): one masked copy of the application is made once, with sensitive things removed. For every test run, a **fresh container** is started from it and thrown away after. Copying the original every time would mean masking every time.
- The base image is **rebuilt when the application's version changes**, and labelled with the version it came from, so tests run against the right code.
- Nothing from a previous run is reused: no volumes, no cache.

### Q11.30 A test completes, but its container remains running and consumes infrastructure resources. How should sandbox cleanup work?
- The important information is copied out first (Q11.44), so nothing is lost by deleting.
- The container is deleted **right after each test run**, not when the human decides (R-54, R-36).
- A **cleanup sweep** removes any sandbox older than its time limit, in case a delete was missed after a crash.

### Q11.31 The organization relies exclusively on ordinary containers for executing hostile code. Which security limitations should be considered?
- The model must have no access to control, change or delete containers.
- The main limit: **containers share the host's kernel**. A bug in the kernel (a "container escape") lets hostile code get out to the host.
- Also:
  - a wrong setting, like root or the socket mounted, breaks the isolation
  - extra powers left switched on
  - side channels (one container learning about another through timing)
- So containers alone are the minimum, not the strongest option.

### Q11.32 The threat model requires stronger isolation than ordinary containers provide. Under which circumstances should microVMs, Firecracker or gVisor be evaluated?
- **gVisor:** a fake kernel between the container and the real kernel, so hostile code talks to gVisor, not the host.
- **Micro-VM (Firecracker):** a tiny virtual machine per run, with its own kernel. Stronger, a little slower to start.
- Evaluate them when:
  - the code is truly hostile (generated code is always untrusted)
  - the host also runs other things
  - several customers share one host
  - the data is sensitive
  - a compliance rule requires it
- D-64: a hardened container in v1, plus gVisor or a micro-VM where the host supports it.

### Q11.33 The model proposes a new sandbox configuration as part of its patch. Who should retain authority over sandbox creation and configuration?
- Not the human every time, and not the model: a model that sets up its own test box can set it up to pass its own code.
- **The platform** (deterministic code) owns sandbox creation and configuration, set by its owner and reviewed like code (R-10, R-60, D-56).
- The model may only **request** what its tests need from a fixed menu (for example, "start PostgreSQL"). The launcher checks each request against the menu and decides.

### Q11.34 The generated patch attempts to modify the trusted sandbox launcher itself. How should the platform prevent this?
- Once the sandbox is configured, nothing can modify it.
- The launcher **isn't reachable** from the patch: it runs outside the sandbox, in the platform's own code, and the patch only ever runs inside a box the launcher made.
- The boundary check (Q11.4) blocks any patch whose diff touches launcher or sandbox files before testing.
- Such an attempt is recorded as a **security event** and shown to the human (R-53), not quietly sent back for a retry.

---

## C. Testing Architecture

### Q11.35 The engineering team needs to establish whether an individual function behaves correctly. Which testing approach should be used?
- A **unit test**: the function on its own, isolated, with outside parts replaced by stand-ins (mocks or fakes).
- So a failure is the function's own fault, not an outside component's.

### Q11.36 A function works independently but fails when communicating with PostgreSQL. Which testing approach would expose this integration failure?
- An **integration test**: find what the function connects to and what depends on it, and test those together.
- It runs the function against a **real PostgreSQL** inside the sandbox (a throwaway database with fake data), not a stand-in. Only the real connection exposes problems in queries, types or the schema.

### Q11.37 A new patch fixes one issue but breaks previously working functionality. How should existing behavior be tested?
- **Regression testing:** the whole existing trusted test suite runs, unchanged, against the patched code (R-32, R-75), running the application through its normal paths with different values.
- A change affects whatever depends on it, so the dependencies are tested **first**, so the most likely breaks show up first. The full suite still runs.

### Q11.38 The original production failure cannot be reproduced in the development environment. How could a dedicated test recreate the original failure?
- A **reproduction test** is built from the incident's evidence: the failing request, the input, the configuration (for example Incident A's `PAYMENT_PROVIDER_URL` without `https://`). It recreates the same conditions in the sandbox.
- The old version and the patched version run with the incident's input: the old one should show the error, the new one shouldn't.
- The rule (R-32): **it must fail on the old version first**. If it doesn't, the failure wasn't reproduced.

### Q11.39 A patch appears to fix an error, but the original failure may never have been reproduced successfully. How would you establish a valid before-and-after comparison?
- **Before:** the reproduction test **fails on the base commit**, with the **same error** as the incident. Then the reproduction worked.
- **After:** the same test **passes** on the patched code, in the same environment. Then it's fixed.
- If "before" doesn't fail, the comparison is **invalid**. The fix isn't proven, and that's said plainly (R-75: reproduction is never covered by the exception).

### Q11.40 The patch passes a newly generated test, but engineers need evidence that the original failure has actually been fixed. Which tests should be executed?
- **Required** (any failure blocks review, R-32, R-75):
  - reproduction fails before and passes after
  - fixes the problem
  - nothing else breaks: the existing tests, from every angle
  - security
  - can be undone
  - configuration check
- **Advisory** (may fail with a warning): code quality, how easy it is to change later, and performance.
- A newly generated test alone proves nothing; it counts only together with the before/after rule.

### Q11.41 A patch fixes the original failure but introduces a different application error. How should the platform detect this regression?
- Find what depends on the changed function, and run the application like the real one does, from different angles and special cases.
- Three checks:
  1. The full regression suite (Q11.37).
  2. **Error comparison:** any error in the patched run that wasn't in the base run is a regression, even if all tests pass.
  3. After deployment, the verifier watches for new error types (Q11.87).

### Q11.42 The AI modifies both the application and its test suite. How should the trusted test suite remain independent of candidate code?
1. **The trusted suite is never written by any model.** It's the existing suite from the base commit, mounted read-only, and test-file changes in the patch are rejected (Q11.6).
2. **My idea, for the new reproduction test:** a separate test-writer skill that doesn't have the fixing AI's reasoning writes it. It never sees the patch or its reasoning, only the incident's evidence, and it must fail on the old version first (Q11.39).

Whether that skill uses an open-source model is the D-90 experiment.

### Q11.43 The generated patch attempts to modify the test harness to bypass a failing assertion. Which security boundary should prevent this?
- The tests are deterministic, and the test writer has no access to the environment.
- The boundary is **between the candidate code and the test harness**:
  - The harness (the runner, the trusted tests, the rules for pass and fail) lives **outside** the sandbox or is mounted read-only.
  - The pass/fail verdict is decided by platform code **from outside** (R-52), never by anything inside the box.
  - A patch that touches harness files fails the boundary check (Q11.4).

### Q11.44 A sandbox finishes executing a patch. Which artifacts should it return to the platform?
The sandbox returns **results only, never code** (R-54). The patched code already exists as the patch record, and anything else coming out of the box is untrusted. It returns:
- the test report (each test with pass, fail, error or skipped, and the reason)
- exit codes and timings
- resource use
- logs and test outputs, stored in the artifact store with a hash (R-59)
- the patch fingerprint and base commit it ran
- the environment details (image version)

### Q11.45 Two different patches produce different test results. How should test results be associated with the exact patch that was executed?
- Each test run gets its own **run ID**, saved in the database with the **patch fingerprint**, the base commit and the image version, so a result always points to exactly what ran.
- **Candidates run one at a time** (my choice): only one is chosen in the end, so sequential is the default and saves money. Running them in parallel could later help a P0 that needs speed, as an option.

### Q11.46 A sandbox process crashes before returning its results. How should the platform classify this execution?
- Classified as **"error: no result"**: neither pass nor fail, and never pass.
  - If the crash came from the infrastructure (the host or the launcher), it gets **one more try** (D-81).
  - If the patch caused it, it counts as **failed**.
- **On my question:** it **starts again, fresh**, never continues from saved progress. A half-run box may be in a broken state, and the rule is a clean start every time (Q11.29).

### Q11.47 A test suite runs indefinitely because of a deadlock. How should the platform handle execution timeouts?
- A maximum per test plus a margin, measured by running the test many times (for example 100) and taking the longest.
- Things that could deadlock are removed where possible, and timeouts are there anyway.
- A test that hits its timeout is marked **timed out**, which counts as a failure for that test. The run continues with the other tests unless the whole-run limit (D-81) is reached.

### Q11.48 Some tests pass, but critical integration tests cannot execute because a dependency is unavailable. How should the platform represent an inconclusive result?
- Never "passed". The run's result is **inconclusive**, with each unrun test marked **skipped: dependency unavailable**.
- An inconclusive **required** test blocks review, just like a failure (R-75). It may be retried when the dependency is back.
- Otherwise the human sees which test, which dependency, the reason, and what a person could do to run it again.

---

## D. Human Approval Architecture

### Q11.49 An AI system can generate and execute its own production repair. Why would allowing the same system to authorize its own action create a security problem?
- It trusts its own reasoning, so it will always say yes. Like someone who wrote an essay can't find its mistakes, but a second reader finds many.
- A human has practical experience that catches things the AI can't.
- If the model is ever manipulated (for example, by injected text in a log), self-approval would let the attacker approve their own change.
- So who proposes and who approves are separate (R-2, R-48).

### Q11.50 An engineer claims to be the person approving a patch. How should the platform establish their identity?
- Logged in through the organisation's **single sign-on**, plus a **second factor** at the moment of approval (R-48).
- An authenticator app or security key is better than an SMS code, because SMS can be redirected.
- Everything is logged: who, how they were verified and when, but never the password or the code (R-53).

### Q11.51 An authenticated engineer attempts to approve an action for a service they do not control. How should the platform enforce authorization?
- Each login has defined authorities, and nothing beyond them.
- Being **authenticated** (who you are) isn't **authorization** (what you may do). At the moment of approval, code checks that this person is the **owner or on-call for this exact service** (R-48, A-28), and denies by default (D-74).

### Q11.52 Different users need different permissions to operate, approve and administer the platform. How should these roles be separated?
- Each person gets set authorities, like a paid subscription unlocking different things from a free one.
- The roles (D-74): viewer, engineer, approver, operator, admin, and a monitoring service account.
- **The admin has no approval rights just by being admin**, so no single role can both set the rules and approve changes.
- The roles come from single-sign-on groups (A-37).

### Q11.53 An approver receives a notification saying that the AI wants to fix an incident. What exact information should the approver review before making a decision?
The whole journey, as the **review package** (R-33), in order:
1. The incident and its impact.
2. The diagnosis with its probability, the evidence links and the history used.
3. The exact diff.
4. The test results and how the tests ran (required and advisory, with any exception).
5. The target (service, environment, version).
6. Risk and what could go wrong.
7. **How to undo it** (R-6).
8. The patch fingerprint.
9. When the approval expires.

### Q11.54 An engineer approves a patch, but the model changes it one second later. How should approval be cryptographically or logically bound to the original patch digest?
- The model has no access to the patch after it leaves for the sandbox; deterministic pipelines take over.
- The approval stores the **fingerprint**: the diff, base commit and target hashed together (R-48).
- Before execution, the executor recalculates it from the stored patch. Any difference **voids** the approval and notifies the approver.

### Q11.55 An approved action is associated with several different application environments. How should the approval identify the exact target?
- Which copy of the application the error came in is saved and tied to the incident and the approval.
- The **target is part of the fingerprint**: the service, the environment (for example production in one region) and the deployment target.
- One approval covers **one target**. Another environment needs its own approval, and the executor refuses any target not in the approval.

### Q11.56 An engineer approves a patch against an old version of the application. How should the approval be bound to the source revision?
- The version is saved when the incident comes, and tied to the approval: the **base commit is in the fingerprint**.
- Before execution, the executor checks that production is still on that version (R-34, R-76). If it isn't, the approval is void and the patch goes back to rebase and re-test (Q11.5).

### Q11.57 An administrator changes the security policy after an approval has been issued. How should the original policy version be preserved and validated?
- Policies are **versioned files**, and the approval records the **policy version** it was checked against.
- Before execution, if the policy has changed, the patch is **re-checked by the same deterministic policy checks** (not by a model, R-45) against the new version:
  - If it still passes, it can go ahead, with the change recorded.
  - If it fails, the approval is void, and it goes back for a new fix, testing and approval.
- The human is told either way.
- An approver can't override a policy violation: the policy belongs to the admin, and the approver only approves changes within it.

### Q11.58 An approval request remains pending indefinitely. How should the platform enforce approval expiry?
Already decided by priority (D-48, R-76):
- **Timers:** P0 reminds at 5 min, escalates at 10 min, expires at 1 h; P1 15 min / 30 min / 4 h; P2 2 h / 4 h / 24 h.
- **On expiry:** an expired row is added, evidence and production are re-checked, and it asks one level higher. Escalated when nobody is left.
- **After approval:** it must be used within 30 min.

### Q11.59 An engineer approves a patch but subsequently loses their production permissions. Should the previous approval remain valid, and how should this be decided?
- The approval **isn't used** if the approver's authority is gone before execution. Losing permissions often means a reason to distrust (they left, or their account was compromised).
- The executor **re-checks the approver's authority at the moment of use** (R-76). If it's gone, the approval is void and a new one is requested from someone who has the authority.
- A mechanism keeps access up to date: the roles come live from single-sign-on groups (A-37), so the check reads the current state.
- An action **already executed** stays valid as history, because they had the authority at that time.

### Q11.60 Two approvers submit conflicting decisions for the same action. How should the platform resolve this conflict?
- A simple deterministic rule: **a rejection wins.** The safe side always wins in production, and the action doesn't execute. No model decides between two humans (R-2).
- Both decisions and both reasons are recorded and shown to both people. They can talk, look for a way that satisfies both, and submit a new decision.
- Whether high-risk changes **need** two approvers is still open (D-24).

### Q11.61 An API accepts an approval request containing replacement patch content. How could this allow an attacker to substitute the approved action?
- If the approve request can carry patch content, an attacker (or a bug) can **send their own code along with a real approval**, and the platform would execute code nobody reviewed.
- So the approve endpoint accepts **only the action ID and the decision** (`POST /v1/actions/{id}/approve`, D-72).
- The content is always loaded from the platform's own stored record, by its fingerprint (Q11.68).

### Q11.62 An engineer rejects a patch but the workflow continues toward execution. How should rejection become an enforced state transition?
- A rejection moves the action to **rejected**, a **final state** with no allowed move to executing (R-74's allowed-moves table, checked by code).
- The pipelines are deterministic and the agent has no access to the approval, so it can't continue; the executor also refuses anything not in **approved**.
- The incident loops back to Fix testing or Investigating by the rejection's reason (R-76).

### Q11.63 An approver wants to withdraw an approval before execution begins. How should approval revocation work?
- The platform checks they have the authority, and logs the real reason.
- Revoking is a **new record**; the approval isn't deleted (R-63).
- The action returns to awaiting approval, and the executor checks for a revocation right before running.
- Once execution has **started**, it's a cancellation instead (R-80): the human chooses to stop, go back, or go forward then back.

### Q11.64 An auditor needs to establish who approved a production change and when. Which information should be recorded?
In the append-only, hash-chained record (R-53):
- **Approval:** who, which account and role, how they were verified, when, the reason, the fingerprint (patch, base commit, target), the policy version, and the review package they saw.
- **Execution:** who or what executed, the idempotency key, the pipeline run ID, the result.

---

## E. Trusted Dispatcher

The **dispatcher** (also called the executor) is the only component allowed to write to production.

### Q11.65 The AI generates a tool call that directly modifies production infrastructure. How should the platform prevent model-generated tool calls from executing without authorization?
- A deterministic layer checks whether the tool exists for this agent and whether the agent has authority for it; if not, it's rejected (R-82).
- The model's tool list **has no write tools at all**. Write tools belong only to the executor, which runs only with a valid approval and a matching fingerprint (R-52, R-60). So a model "calling" production has nothing to call.

### Q11.66 Different components have different levels of authority over production resources. How could a capability-based permission model restrict each component?
- **Least privilege:** each component gets only the tools it actually needs. Extra tools can do damage and are a waste. Everything exists because it solves a problem, so a tool with no need shouldn't even exist there.
- A **capability** is a specific, limited permission: for example "deploy version X of service Y once", not "admin on production".
- Capabilities are short-lived and scoped to the incident (R-17, R-49, R-52).

### Q11.67 The AI needs to execute a repair, but should only be able to invoke a limited set of predefined operations. How should a narrow allowlisted execution interface be designed?
- A **fixed set of action types** (R-46), each connected to its tools, for example:
  - roll back to a version
  - revert a configuration value
  - turn a feature flag off
  - restart a service
  - deploy an approved pull request through the pipeline
- The allowlist isn't given to the agent; it's given to the deterministic layer, which checks the component, the tool and the operation (simple rules in code, in their own file).
- Each action type has typed parameters, checked by code. There's no free-form command anywhere.

### Q11.68 A dispatcher receives an action request containing patch information from the model. Why should it reload the original immutable action from trusted storage instead of trusting the supplied arguments?
- What arrives in the request may be untrusted and harmful: it could have been changed along the way, by the model, a bug or an attacker.
- So the dispatcher takes **only the action ID**. It loads the action and patch from the platform's own append-only record, recalculates the fingerprint, and checks it matches the approval.
- The request's own content is never used (the same reason as Q11.61).

### Q11.69 An action was approved several minutes ago, but the target environment has changed. Which conditions must be revalidated immediately before execution?
The checks right before execution (R-76):
- the approval exists and isn't revoked or expired (within 30 min)
- the approver still has authority
- the fingerprint matches
- production is still on the base version and the target is the same
- the policy version is unchanged
- the incident is still active
- the idempotency key hasn't been used

Any failure stops it. When the environment has changed, the patch is tested again in a sandbox that matches the new environment, and if it passes, it goes to the human again before execution.

### Q11.70 Multiple operations target the same service and source revision. How should each operation receive a stable identity?
- Each action (one particular change at one particular time) gets its own fixed **action ID** when it's created, linked to the incident.
- Its **idempotency key** is derived from the action ID plus the attempt, so it's stable: a retry of the same attempt always carries the **same key**.

### Q11.71 A worker retries an action after a network failure. How could a stable action ID prevent duplicate external writes?
- Each action has its own ID, formed by a deterministic rule. If the ID has already been processed, the action isn't done again.
- The key is made and **recorded before** the action, and **sent to the target with it** (R-50). The target remembers keys it has processed. A retry carries the same key, so the target recognises it and doesn't do it twice.
- A crash mid-action is a real worry. It's handled by **reconciliation** (Q11.76): the platform asks the target what happened to that key.

### Q11.72 An external deployment system receives the same action twice. How could the target maintain an action-key ledger to identify previously processed requests?
- The same information forms the same key, by rule.
- The ledger lives **on the target's side** (the deployment pipeline): a table of keys it has seen, with each key's result. When a request arrives, it checks the key:
  - **new:** run it and record it
  - **already done:** return the saved result, run nothing
  - **in progress:** say so
- The platform's own record (R-50) is the second half. A-38 assumes the pipeline can do this.

### Q11.73 A patch was generated against revision A, but the application is now at revision B. How should the dispatcher prevent the change from being applied to an unexpected version?
- The version is saved when the incident comes (the patch's base, A).
- At execution the dispatcher **compares** production's current version with A. Production can't be put back on A just to apply the patch, so if production is on B, it **stops**: the approval is void, and the patch is rebased onto B, re-tested and re-approved (R-34, Q11.5).
- Where the pipeline supports it, the deploy request also says "only if the current version is A", so the target itself refuses a mismatch.

### Q11.74 A production write succeeds, but the dispatcher loses its response. How should the platform establish whether the write occurred?
- If the write happened, the application is on the new version, so the version is checked.
- **Reconciliation** (R-77) asks the target:
  1. the pipeline, by the idempotency key or run ID
  2. the deployed version on the target
  3. the target's own state
- The answer settles it: done, not started, or failed.

### Q11.75 A dispatcher reports a timeout, but the external system may have completed the operation. Why should a timeout not automatically be interpreted as failure?
- A timeout only means it didn't finish in time from the platform's side. It might have completed at 9.5 seconds of a 10-second timeout, with a glitch delaying the answer.
- A timeout means **"no answer"**, not "no action". Treating it as failure and retrying could deploy twice, or roll back something that actually worked.
- So a timeout makes the outcome **unknown**, and unknown goes to reconciliation (R-77).

### Q11.76 An external action has an uncertain outcome. Which reconciliation mechanism should establish its actual effect?
A **reconciliation activity** (R-77): ask the target by the idempotency key or run ID, read the deployed version, check the target's state. Then:
- **done:** continue to verification
- **not started:** retry with the **same key**
- **failed:** ask for rollback approval
- **still unknown:** wait for the human; never guess

### Q11.77 An organization wants to guarantee that every production write executes exactly once, even when network responses are lost. Why might this guarantee be impossible without cooperation from the target system?
- The guarantee needs the target's side too; without it, outside things (like an engineer stopping a deploy) can break it.
- When a response is lost, the platform can't tell "it ran" from "it didn't". Retrying risks twice; not retrying risks never. Only the **target** knows what it actually did.
- So true exactly-once needs the target to remember keys (Q11.72). The platform's own best is **at-least-once plus idempotency keys plus reconciliation** (D-82).

### Q11.78 A previous execution has an unknown outcome. Under which circumstances should automatic retries be prohibited?
- Don't retry and don't assume it failed.
- Automatic retries are **prohibited whenever the outcome is unknown**, and also:
  - when the target can't check keys
  - when the action isn't safe to repeat
  - when the approval is expired or void
  - when production changed since
- A retry is allowed only after reconciliation confirms **not started**, and then with the same key (R-77). For production actions, retries are never automatic anyway (D-81).
- Things looking smooth isn't proof that it passed: only reconciliation and the verifier decide (R-5).

---

## F. Independent Verification

### Q11.79 The dispatcher reports that an action executed successfully, but users are still experiencing errors. Why is an execution success response insufficient to establish service recovery?
- "Success" means the change was applied, not that it worked. The sandbox and production are very similar but not exactly the same, so a fix can work in one and not the other.
- Execution success answers "did the deploy run?". Recovery answers "are users OK?". Only the **verifier** answers the second, on the live service (R-5).

### Q11.80 The AI reports that the application is healthy after a repair. How could a separate verification component independently establish this claim?
- It checks that the original error stops, that no new errors come from the fix, and that it stays fine over time.
- The verifier is **separate deterministic code** (R-52) that reads the live signals itself: the alert's own signals, synthetic requests and new alerts (R-35).
- It ignores the AI's claim completely: "the AI says fixed" counts for nothing (R-5).

### Q11.81 An application has several service health requirements. Which measurable recovery conditions should the verifier evaluate?
**Recovery predicates** (a predicate is a yes/no check with a number):
- the original error's rate is back under its threshold (the error doesn't come back)
- the overall error rate is under its threshold (no other error comes from the fix)
- latency (p95) is within its normal range (latency doesn't increase)
- the synthetic requests succeed
- no new alert is linked to the change
- resource use (memory, CPU) is normal (no metric is violated)

Each predicate is marked **required** or **advisory**.

### Q11.82 The platform needs to determine whether users can successfully access the application. Which health checks should be performed?
From the outside in, so nothing is broken in production and the dependencies are OK:
- **Synthetic requests** that act like a user on the real paths (for example the checkout and payment flow for Incidents A and B) (R-35).
- The service's own **health endpoints** (`/livez`, `/readyz`).
- **Dependency checks** (database, payment provider).

Real user error rates from the monitoring are the final word.

### Q11.83 A patch was intended to resolve an HTTP 500 error. How could the verifier reproduce the original failure condition?
- The before/after reproduction in the same environment happens in the **sandbox** (Q11.38).
- In **production**, the verifier doesn't break anything to test. It sends a **safe synthetic request** of the **same kind** that was failing (the same endpoint and input pattern, with test data), and checks it no longer returns 500.

### Q11.84 The application returns HTTP 200 once after the patch is applied, but continues failing intermittently. How should post-repair error rates be evaluated?
- One success proves nothing.
- The verifier counts how often the error comes in a time window: the **error rate over the window**, compared with the rate **before the incident** (the baseline), and checks whether each error comes from the fix or something else.
- The rate must stay under the threshold **in every part of the window**. The window is split into parts (R-62), so a bad stretch isn't hidden by an average.

### Q11.85 A repair reduces the error rate but increases request latency significantly. How should recovery verification account for both conditions?
- Latency is compared before and after, checking whether the fix causes it and whether it's temporary or stays.
- Both are **required predicates**, evaluated together: errors under the threshold **and** latency within range.
- A fix that trades errors for slowness hasn't **verified**. It's shown to the human as partly recovered, with both numbers.
- A short rise right after a deployment is allowed, but only for a set part of the window.

### Q11.86 The application passes one health check immediately after repair but fails again two minutes later. How should the verifier establish a sufficiently long observation window?
The window is sized from **how often the error came**: look back from when the errors began, see how often the error came, and watch long enough that it would surely have shown again if it weren't fixed. Two phases:
1. **Verification window:** at least D-49's 15 minutes, made longer when the error was rare. This decides **Resolved**.
2. **Watch period:** a longer period, 24–72 hours, before **Closed**. If the error comes back, the incident reopens.

### Q11.87 A repair appears successful, but an unrelated application regression emerges shortly afterward. How should the platform monitor for new failures?
- A **baseline comparison across all error types**: every type of error is counted over a timeline before the update, and the same after.
- If the others stay the same or drop a little, fine. Any error type that's **new**, or rises significantly, is a red flag: it's **linked to the change** by its timing and the service, and raised (R-35).
- Whether it's "unrelated" is for the investigation to decide, not assumed.

### Q11.88 A repair has been applied, but telemetry is insufficient to establish whether it worked. How should the verifier distinguish verified, failed and inconclusive outcomes?
The three outcomes are decided by code (R-5):
- **Verified:** every required predicate was measured and passed.
- **Failed:** any required predicate was measured and failed.
- **Inconclusive:** any required predicate **couldn't be measured**.

The metrics (latency, memory) are used as supporting signals, which help when watched long enough. But they **never turn inconclusive into verified** by themselves; missing data is never read as "fine". Inconclusive goes to the human (R-22).

### Q11.89 A repair fails verification. What should happen next, and under which conditions should the incident be escalated?
It can fail in several ways: the error keeps coming, new errors come from the fix, or latency, cost or memory rises. Then:
1. **Rollback is proposed first**, with its own approval (Q11.90), not done automatically (R-80), because the patch is now evidence of being faulty. With a P0 and users still failing, that rollback approval is urgent.
2. All the context of why it failed is gathered and saved.
3. The human is notified, and it's fed back to the investigation (maybe another repair works).
4. **Escalate** when no other repair passes in the sandbox and no other diagnosis makes sense: everything is handed to the human (R-23).

### Q11.90 A rollback could restore service, but it would itself modify production state. Why should rollback require an independently authorized action?
- Every production action needs a human. The human may know something the AI doesn't (a coincidence, or a reason the rollback isn't needed), or may accept the errors as unimportant.
- A rollback is a production write like any other: it can fail, break data, or undo other people's changes deployed since.
- So it's a **new action with its own approval** (R-80, R-9). To keep it quick, the rollback plan is **prepared before the original deploy** (R-6), so approving it is one fast decision.

### Q11.91 An engineer needs to reverse a previous repair. How should the rollback operation be represented and linked to the original action?
- Every repair has its own ID. The rollback is its **own action record**, with its own ID, approval and idempotency key, and a link **"reverses: <original action ID>"**, connected to the incident.
- The original is never edited (R-63). Whether the repair worked and whether it's in production is shown through its status and the link.
- The target version is the original's base commit.

### Q11.92 The service appears healthy, but one required recovery predicate remains unsatisfied. Which conditions must be fulfilled before the incident can be marked resolved?
- "Appears healthy" doesn't mean it's fine, or that it can't fail later.
- **Required means required:** Resolved needs **every** required predicate measured and passed, over the whole window (R-5).
- With one unsatisfied, the incident stays in **Verifying**, as failed or inconclusive. Only the human decides what happens next, and that decision is recorded.
- Advisory predicates may fail with a warning.
