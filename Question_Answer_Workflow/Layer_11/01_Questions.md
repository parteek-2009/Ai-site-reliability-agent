# Layer 11 — Safe Remediation: Questions

Source: `AI_SRE_Engineering_Worksheet_1.pdf`, Layer 11 (Patch Generation, Sandboxing, Approval and Execution).

**Central question:** How does a recommendation become a controlled, verified change?

**Built from:** Artifacts 5, 8 and 9 (Threat Model, Workflow Specification, Agent Design Specification).

**Focus for this layer:** The critical safety layer. Patch generation, sandboxing, testing, approval, dispatch and verification are separate engineering problems. No component may both propose and authorize a change.

**Deliverable:** Artifact 11 — Safe Remediation Specification (Patch schema · Diff and hashing strategy · Sandbox threat model · Resource isolation · Trusted test harness · Approval API · Authorization matrix · Immutable action schema · Dispatcher contract · Idempotency ledger · Reconciliation strategy · Verification predicates · Rollback strategy).

---

## A. Patch Generation

**Q11.1** The AI identifies a bug and needs to communicate a proposed source-code modification. How should that modification be represented?

**Q11.2** An AI-generated change modifies five lines of code, but engineers need to understand exactly what changed. How should the modification be displayed?

**Q11.3** The model generates a complete replacement file, making it difficult to review individual modifications. How could the platform represent changes as a structured diff?

**Q11.4** The model attempts to modify configuration files, application code and security policies simultaneously. How should editable file boundaries be defined?

**Q11.5** The agent generates a patch against the latest source code, but another engineer deploys a new version before execution. How should the original source revision be preserved?

**Q11.6** A patch modifies the test suite to make its own tests pass. How should the platform prevent modifications to trusted tests and security policies?

**Q11.7** Engineers need to understand why each line was modified. How should the rationale behind a patch be recorded?

**Q11.8** Two patches contain identical-looking changes but originate from different source revisions. How could a SHA-256 digest establish the identity of each patch?

**Q11.9** A patch passes testing, but the model subsequently generates a modified version. How should the platform detect that the approved artifact has changed?

**Q11.10** An incident has one diagnosis but several possible repair strategies. How should multiple patch candidates be associated with the same diagnosis?

**Q11.11** The agent generates 15 different patch candidates, creating excessive testing costs. How should candidate generation be bounded?

**Q11.12** Every proposed patch fails the trusted test suite. What should the platform do instead of attempting an unsafe production deployment?

## B. Sandbox Architecture

**Q11.13** An AI-generated patch contains malicious code. Why would executing it directly on the production application server create an unacceptable risk?

**Q11.14** The engineering team needs to execute untrusted code without exposing the underlying host. Which isolation mechanism could provide this boundary?

**Q11.15** A generated patch needs its own filesystem and process environment. How could containerization support this requirement?

**Q11.16** An untrusted process attempts to inspect or modify processes belonging to other applications. Which operating-system isolation mechanisms could prevent this?

**Q11.17** A generated process attempts to consume all available CPU and memory. How could the operating system enforce resource restrictions?

**Q11.18** An untrusted container needs isolation from the host network and filesystem. Which Linux namespace capabilities could support this?

**Q11.19** A generated process needs resource limits independent of other processes. How could control groups enforce these limits?

**Q11.20** A container runs with root privileges, giving generated code excessive permissions. How should execution privileges be restricted?

**Q11.21** An untrusted patch attempts to access the internet and download additional executable code. How should outbound network access be controlled?

**Q11.22** The sandbox needs configuration information to execute tests. Why should production credentials never be included in its environment?

**Q11.23** A generated process discovers the Docker host socket mounted inside its container. What level of host access could this expose?

**Q11.24** An agent generates a patch that consumes excessive CPU resources. How should CPU quotas be enforced?

**Q11.25** A malicious test process allocates memory continuously. How should memory consumption be restricted?

**Q11.26** A generated process creates thousands of child processes. How should process limits be enforced?

**Q11.27** A test suite generates several gigabytes of temporary files. How should disk usage be bounded?

**Q11.28** A generated process never terminates. How should execution timeouts be enforced?

**Q11.29** Every patch needs a clean environment that cannot inherit state from a previous test. How should ephemeral execution environments be created?

**Q11.30** A test completes, but its container remains running and consumes infrastructure resources. How should sandbox cleanup work?

**Q11.31** The organization relies exclusively on ordinary containers for executing hostile code. Which security limitations should be considered?

**Q11.32** The threat model requires stronger isolation than ordinary containers provide. Under which circumstances should microVMs, Firecracker or gVisor be evaluated?

**Q11.33** The model proposes a new sandbox configuration as part of its patch. Who should retain authority over sandbox creation and configuration?

**Q11.34** The generated patch attempts to modify the trusted sandbox launcher itself. How should the platform prevent this?

## C. Testing Architecture

**Q11.35** The engineering team needs to establish whether an individual function behaves correctly. Which testing approach should be used?

**Q11.36** A function works independently but fails when communicating with PostgreSQL. Which testing approach would expose this integration failure?

**Q11.37** A new patch fixes one issue but breaks previously working functionality. How should existing behavior be tested?

**Q11.38** The original production failure cannot be reproduced in the development environment. How could a dedicated test recreate the original failure?

**Q11.39** A patch appears to fix an error, but the original failure may never have been reproduced successfully. How would you establish a valid before-and-after comparison?

**Q11.40** The patch passes a newly generated test, but engineers need evidence that the original failure has actually been fixed. Which tests should be executed?

**Q11.41** A patch fixes the original failure but introduces a different application error. How should the platform detect this regression?

**Q11.42** The AI modifies both the application and its test suite. How should the trusted test suite remain independent of candidate code?

**Q11.43** The generated patch attempts to modify the test harness to bypass a failing assertion. Which security boundary should prevent this?

**Q11.44** A sandbox finishes executing a patch. Which artifacts should it return to the platform?

**Q11.45** Two different patches produce different test results. How should test results be associated with the exact patch that was executed?

**Q11.46** A sandbox process crashes before returning its results. How should the platform classify this execution?

**Q11.47** A test suite runs indefinitely because of a deadlock. How should the platform handle execution timeouts?

**Q11.48** Some tests pass, but critical integration tests cannot execute because a dependency is unavailable. How should the platform represent an inconclusive result?

## D. Human Approval Architecture

**Q11.49** An AI system can generate and execute its own production repair. Why would allowing the same system to authorize its own action create a security problem?

**Q11.50** An engineer claims to be the person approving a patch. How should the platform establish their identity?

**Q11.51** An authenticated engineer attempts to approve an action for a service they do not control. How should the platform enforce authorization?

**Q11.52** Different users need different permissions to operate, approve and administer the platform. How should these roles be separated?

**Q11.53** An approver receives a notification saying that the AI wants to fix an incident. What exact information should the approver review before making a decision?

**Q11.54** An engineer approves a patch, but the model changes it one second later. How should approval be cryptographically or logically bound to the original patch digest?

**Q11.55** An approved action is associated with several different application environments. How should the approval identify the exact target?

**Q11.56** An engineer approves a patch against an old version of the application. How should the approval be bound to the source revision?

**Q11.57** An administrator changes the security policy after an approval has been issued. How should the original policy version be preserved and validated?

**Q11.58** An approval request remains pending indefinitely. How should the platform enforce approval expiry?

**Q11.59** An engineer approves a patch but subsequently loses their production permissions. Should the previous approval remain valid, and how should this be decided?

**Q11.60** Two approvers submit conflicting decisions for the same action. How should the platform resolve this conflict?

**Q11.61** An API accepts an approval request containing replacement patch content. How could this allow an attacker to substitute the approved action?

**Q11.62** An engineer rejects a patch but the workflow continues toward execution. How should rejection become an enforced state transition?

**Q11.63** An approver wants to withdraw an approval before execution begins. How should approval revocation work?

**Q11.64** An auditor needs to establish who approved a production change and when. Which information should be recorded?

## E. Trusted Dispatcher

**Q11.65** The AI generates a tool call that directly modifies production infrastructure. How should the platform prevent model-generated tool calls from executing without authorization?

**Q11.66** Different components have different levels of authority over production resources. How could a capability-based permission model restrict each component?

**Q11.67** The AI needs to execute a repair, but should only be able to invoke a limited set of predefined operations. How should a narrow allowlisted execution interface be designed?

**Q11.68** A dispatcher receives an action request containing patch information from the model. Why should it reload the original immutable action from trusted storage instead of trusting the supplied arguments?

**Q11.69** An action was approved several minutes ago, but the target environment has changed. Which conditions must be revalidated immediately before execution?

**Q11.70** Multiple operations target the same service and source revision. How should each operation receive a stable identity?

**Q11.71** A worker retries an action after a network failure. How could a stable action ID prevent duplicate external writes?

**Q11.72** An external deployment system receives the same action twice. How could the target maintain an action-key ledger to identify previously processed requests?

**Q11.73** A patch was generated against revision A, but the application is now at revision B. How should the dispatcher prevent the change from being applied to an unexpected version?

**Q11.74** A production write succeeds, but the dispatcher loses its response. How should the platform establish whether the write occurred?

**Q11.75** A dispatcher reports a timeout, but the external system may have completed the operation. Why should a timeout not automatically be interpreted as failure?

**Q11.76** An external action has an uncertain outcome. Which reconciliation mechanism should establish its actual effect?

**Q11.77** An organization wants to guarantee that every production write executes exactly once, even when network responses are lost. Why might this guarantee be impossible without cooperation from the target system?

**Q11.78** A previous execution has an unknown outcome. Under which circumstances should automatic retries be prohibited?

## F. Independent Verification

**Q11.79** The dispatcher reports that an action executed successfully, but users are still experiencing errors. Why is an execution success response insufficient to establish service recovery?

**Q11.80** The AI reports that the application is healthy after a repair. How could a separate verification component independently establish this claim?

**Q11.81** An application has several service health requirements. Which measurable recovery conditions should the verifier evaluate?

**Q11.82** The platform needs to determine whether users can successfully access the application. Which health checks should be performed?

**Q11.83** A patch was intended to resolve an HTTP 500 error. How could the verifier reproduce the original failure condition?

**Q11.84** The application returns HTTP 200 once after the patch is applied, but continues failing intermittently. How should post-repair error rates be evaluated?

**Q11.85** A repair reduces the error rate but increases request latency significantly. How should recovery verification account for both conditions?

**Q11.86** The application passes one health check immediately after repair but fails again two minutes later. How should the verifier establish a sufficiently long observation window?

**Q11.87** A repair appears successful, but an unrelated application regression emerges shortly afterward. How should the platform monitor for new failures?

**Q11.88** A repair has been applied, but telemetry is insufficient to establish whether it worked. How should the verifier distinguish verified, failed and inconclusive outcomes?

**Q11.89** A repair fails verification. What should happen next, and under which conditions should the incident be escalated?

**Q11.90** A rollback could restore service, but it would itself modify production state. Why should rollback require an independently authorized action?

**Q11.91** An engineer needs to reverse a previous repair. How should the rollback operation be represented and linked to the original action?

**Q11.92** The service appears healthy, but one required recovery predicate remains unsatisfied. Which conditions must be fulfilled before the incident can be marked resolved?
