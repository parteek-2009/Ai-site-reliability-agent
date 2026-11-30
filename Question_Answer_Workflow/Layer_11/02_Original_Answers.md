# Layer 11 — Original Answers (without AI)

Source: `Transcripts/Layer_11.md`.

These are my own answers, before any AI review. The wording is only cleaned up from the spoken transcript. No AI suggestions are added here. From Q11.66 onwards Wispr Flow wrote my English out in Gurmukhi letters; those answers are read back into English here.

Author: Parteek.

**Not answered:** Q11.8, Q11.16, Q11.18, Q11.32 and Q11.76 (I didn't know). Q11.27 and Q11.61 I wasn't sure about. Q11.68 I didn't fully understand and took a guess. Q11.92 is cut short because the recording stopped. In Part B I said I don't know containers or Linux well.

---


## A. Patch Generation

### Q11.1 The AI identifies a bug and needs to communicate a proposed source-code modification. How should that modification be represented?
Things are built around the LLM so it fixes the code while looking from different angles. Then the change is tested from different angles. What's shown to the engineer: the evidence found, the probability of the cause, the exact change, why it was made, and how the tests passed.

### Q11.2 An AI-generated change modifies five lines of code, but engineers need to understand exactly what changed. How should the modification be displayed?
Explain the problem and the root cause, then the change, why it fixes it and how it fixed it in the sandbox. Then the evidence, the history comparison and the tests from every angle, so the engineer sees exactly what changes and why the error won't come back.

### Q11.3 The model generates a complete replacement file, making it difficult to review individual modifications. How could the platform represent changes as a structured diff?
Split the screen: before on one side, after on the other, with the changes highlighted in colour, plus why and how each was done.

### Q11.4 The model attempts to modify configuration files, application code and security policies simultaneously. How should editable file boundaries be defined?
The original source is never edited. The agent is read-only, so it works on a copy (a snapshot), makes its changes there, runs them in the sandbox, and only after testing does it become a pull request.

### Q11.5 The agent generates a patch against the latest source code, but another engineer deploys a new version before execution. How should the original source revision be preserved?
The investigation doesn't change, but testing probably has to happen again. Or check what exactly the other engineer changed, and if it's connected to our change, test again. Keep the investigation and what was done earlier.

### Q11.6 A patch modifies the test suite to make its own tests pass. How should the platform prevent modifications to trusted tests and security policies?
The tests are run by a deterministic layer, independently, with no agent reasoning, and the agent can't even touch it. Whether the tests are predefined or made by a model I'll decide later.

### Q11.7 Engineers need to understand why each line was modified. How should the rationale behind a patch be recorded?
The harness around the agent makes it have a proper reason for every line it changes, and give that reason after the change. The reason is saved.

### Q11.8 Two patches contain identical-looking changes but originate from different source revisions. How could a SHA-256 digest establish the identity of each patch?
Didn't know.

### Q11.9 A patch passes testing, but the model subsequently generates a modified version. How should the platform detect that the approved artifact has changed?
Once it passes testing, the agent no longer has access to that patch. Only a deterministic data pipeline brings failed tests back to the agent with context. The agent can't touch the patch directly.

### Q11.10 An incident has one diagnosis but several possible repair strategies. How should multiple patch candidates be associated with the same diagnosis?
One root cause can have several fixes, using runbooks and history for ideas. You can't know which is better without testing. So pick the most plausible, test it, and if it passes send it to the engineer with the other candidates logged. **My idea:** if the engineer rejects it with a reason, the agent checks whether one of the other candidates matches that reason, tests it, and sends it if it passes. If a test fails, it goes back to the agent with the angle that failed. If the engineer's reason makes a test impossible to pass, the platform tells the engineer which part can't be fixed, and asks whether to approve anyway.

### Q11.11 The agent generates 15 different patch candidates, creating excessive testing costs. How should candidate generation be bounded?
Ideally 3–4 best ones. Something built around the agent makes it form the best fixes and pick the top 3–4 before testing.

### Q11.12 Every proposed patch fails the trusted test suite. What should the platform do instead of attempting an unsafe production deployment?
Try the candidates one by one. Each failure comes back with its context. Then pick the one closest to passing (easiest to fix), modify it, and test again. If that fails, try the others.


## B. Sandbox Architecture

### Q11.13 An AI-generated patch contains malicious code. Why would executing it directly on the production application server create an unacceptable risk?
Endless possibilities. It could shut down the whole application or the payment system, cause problems very hard to find, delete things, or leak information about the application and architecture.

### Q11.14 The engineering team needs to execute untrusted code without exposing the underlying host. Which isolation mechanism could provide this boundary?
A very similar copy of the application with no secrets, running on its own machine, maybe localhost (a company computer), not on a server.

### Q11.15 A generated patch needs its own filesystem and process environment. How could containerization support this requirement?
A container packs the environment so it behaves the same on any machine, including the real server. I don't know Docker well.

### Q11.16 An untrusted process attempts to inspect or modify processes belonging to other applications. Which operating-system isolation mechanisms could prevent this?
Didn't know.

### Q11.17 A generated process attempts to consume all available CPU and memory. How could the operating system enforce resource restrictions?
Estimate the maximum a normal run should ever use. Above that, it's trying to take everything, so enforce that limit.

### Q11.18 An untrusted container needs isolation from the host network and filesystem. Which Linux namespace capabilities could support this?
Didn't know.

### Q11.19 A generated process needs resource limits independent of other processes. How could control groups enforce these limits?
The same idea: a maximum it should never pass when running normally.

### Q11.20 A container runs with root privileges, giving generated code excessive permissions. How should execution privileges be restricted?
Make sure the container doesn't run with root, so it has no admin power. Even if it did, sensitive files and folders the agent doesn't need are restricted.

### Q11.21 An untrusted patch attempts to access the internet and download additional executable code. How should outbound network access be controlled?
It shouldn't go to the internet. Block the browser and don't give it browser access unless it really needs it.

### Q11.22 The sandbox needs configuration information to execute tests. Why should production credentials never be included in its environment?
With real passwords and keys it could reach production and make changes or do bad things there, because there's no trust.

### Q11.23 A generated process discovers the Docker host socket mounted inside its container. What level of host access could this expose?
It could control and take over all the containers.

### Q11.24 An agent generates a patch that consumes excessive CPU resources. How should CPU quotas be enforced?
It depends on the priority, or on the size of the fix. **My question:** should incidents also be classified by fix size inside priority, even though the size isn't known at first?

### Q11.25 A malicious test process allocates memory continuously. How should memory consumption be restricted?
It depends on the incident's size (how many lines change), maybe classified by fix size, or found from the hidden states.

### Q11.26 A generated process creates thousands of child processes. How should process limits be enforced?
Find the maximum a normal run needs, then a bit more.

### Q11.27 A test suite generates several gigabytes of temporary files. How should disk usage be bounded?
Not sure. Maybe by incident size, priority or how much we allow.

### Q11.28 A generated process never terminates. How should execution timeouts be enforced?
From experiments, or a number known in advance; bigger processes get bigger timeouts. You asked me to recommend something logical.

### Q11.29 Every patch needs a clean environment that cannot inherit state from a previous test. How should ephemeral execution environments be created?
Make one masked copy of the application once: the "first copy", with sensitive things removed. For every patch, make a copy of that first copy and do the experiments on it. When another incident comes, copy the first copy again. Copying the original every time would mean masking every time.

### Q11.30 A test completes, but its container remains running and consumes infrastructure resources. How should sandbox cleanup work?
When it's no longer needed (for example the human rejects), delete the container and the copy, but keep the important information in a separate file first.

### Q11.31 The organization relies exclusively on ordinary containers for executing hostile code. Which security limitations should be considered?
The model must have no access to control, change or delete containers.

### Q11.32 The threat model requires stronger isolation than ordinary containers provide. Under which circumstances should microVMs, Firecracker or gVisor be evaluated?
Didn't know.

### Q11.33 The model proposes a new sandbox configuration as part of its patch. Who should retain authority over sandbox creation and configuration?
Not the human every time. The agent defines the sandbox settings before testing, but has no control during testing, because it could make a sandbox that passes its own code. Or a separate open-source model, which doesn't see the agent's reasoning, builds the sandbox from some inputs.

### Q11.34 The generated patch attempts to modify the trusted sandbox launcher itself. How should the platform prevent this?
Once the sandbox is configured, no modification by any means. If the patch tries it, send it back to the model to fix.


## C. Testing Architecture

### Q11.35 The engineering team needs to establish whether an individual function behaves correctly. Which testing approach should be used?
Test the function on its own, isolated, so a failure is the function's own fault, not an outside component's.

### Q11.36 A function works independently but fails when communicating with PostgreSQL. Which testing approach would expose this integration failure?
Integration testing: find what the function connects to and what depends on it, and test those together.

### Q11.37 A new patch fixes one issue but breaks previously working functionality. How should existing behavior be tested?
A change affects whatever depends on it. Test the dependencies, and run the application through all its normal paths with different values.

### Q11.38 The original production failure cannot be reproduced in the development environment. How could a dedicated test recreate the original failure?
Run the old version and the patched version side by side with the incident's input. The old one should show the error; the new one shouldn't.

### Q11.39 A patch appears to fix an error, but the original failure may never have been reproduced successfully. How would you establish a valid before-and-after comparison?
The same side-by-side: run the failing thing on the old version, and if it gives the same error the reproduction worked; then run it on the new version, and if it's gone, it's fixed.

### Q11.40 The patch passes a newly generated test, but engineers need evidence that the original failure has actually been fixed. Which tests should be executed?
The before-and-after reproduction, then a check that nothing else breaks from every angle, then security, then how easy it is for engineers to change later, then code quality.

### Q11.41 A patch fixes the original failure but introduces a different application error. How should the platform detect this regression?
Find what depends on the changed function, run the application like the real one does, from different angles and special cases, and see if anything breaks.

### Q11.42 The AI modifies both the application and its test suite. How should the trusted test suite remain independent of candidate code?
A different model (open-source), which doesn't have the fixing AI's reasoning, writes the tests with the context of what changed.

### Q11.43 The generated patch attempts to modify the test harness to bypass a failing assertion. Which security boundary should prevent this?
The tests are deterministic and the test-writing model has no access to the environment, so it can't change anything.

### Q11.44 A sandbox finishes executing a patch. Which artifacts should it return to the platform?
The new version of the copy with the changes; nothing else, because the next step is testing.

### Q11.45 Two different patches produce different test results. How should test results be associated with the exact patch that was executed?
Link each patch to its test result with an ID and save it in the database. **My question:** could the 4–5 candidates run in parallel? I decided no: only one is chosen in the end, so sequential is better.

### Q11.46 A sandbox process crashes before returning its results. How should the platform classify this execution?
A crashed execution. **My question:** can it continue from saved progress, or start again?

### Q11.47 A test suite runs indefinitely because of a deadlock. How should the platform handle execution timeouts?
A maximum per test plus a bit, decided by judgment, by asking LLMs, or by running it 100 times and taking the longest. Remove the things that could deadlock, and have timeouts anyway.

### Q11.48 Some tests pass, but critical integration tests cannot execute because a dependency is unavailable. How should the platform represent an inconclusive result?
Never say passed. Show which test, which dependency, the reason, and what a person could do to run it again. Maybe ask an LLM for alternatives.


## D. Human Approval Architecture

### Q11.49 An AI system can generate and execute its own production repair. Why would allowing the same system to authorize its own action create a security problem?
It trusts its own reasoning, so it will always say yes. Like someone who wrote an essay can't find its mistakes, but a second reader finds many. Also, a human has practical experience that catches things the AI can't.

### Q11.50 An engineer claims to be the person approving a patch. How should the platform establish their identity?
They must be logged in, then a password only they know, or a code sent to their phone, and everything logged.

### Q11.51 An authenticated engineer attempts to approve an action for a service they do not control. How should the platform enforce authorization?
Each login has defined authorities, and nothing beyond them. If the platform sees the person lacks authority, it doesn't accept it.

### Q11.52 Different users need different permissions to operate, approve and administer the platform. How should these roles be separated?
For example 10 engineers: some operate, some approve, one administers, each with set authorities. Like how Claude separates someone with a paid subscription from someone without.

### Q11.53 An approver receives a notification saying that the AI wants to fix an incident. What exact information should the approver review before making a decision?
The whole journey, the story: what evidence was found, which history, the exact code changed, the test results and how the tests ran, and the things that could go wrong.

### Q11.54 An engineer approves a patch, but the model changes it one second later. How should approval be cryptographically or logically bound to the original patch digest?
The model has no access to the patch after it leaves for the sandbox, because deterministic pipelines take over. If it could happen anyway, tie the approval to the hash, and reject any change after.

### Q11.55 An approved action is associated with several different application environments. How should the approval identify the exact target?
Save which copy of the app the error came in, tie that number or hash to the incident and the approval.

### Q11.56 An engineer approves a patch against an old version of the application. How should the approval be bound to the source revision?
Save the version when the incident comes, give it an ID, and tie that ID to the approval.

### Q11.57 An administrator changes the security policy after an approval has been issued. How should the original policy version be preserved and validated?
Check whether the change violates the new policy, by asking a model through an API. Tell the human, who can say "it's fine" and let it go to production, or say no, so it goes back for a new fix, testing and approval.

### Q11.58 An approval request remains pending indefinitely. How should the platform enforce approval expiry?
Already decided, by priority in the earlier artifacts.

### Q11.59 An engineer approves a patch but subsequently loses their production permissions. Should the previous approval remain valid, and how should this be decided?
It stays valid, because they had the authority at that time. Later requests just won't go to them. We need to assume a mechanism, or a person, that keeps access up to date.

### Q11.60 Two approvers submit conflicting decisions for the same action. How should the platform resolve this conflict?
Ask both for their reasons, look for a third way that satisfies both, show the consequences of each decision, maybe use a very strong model to recommend. Keep the stakeholders happy. Decide later.

### Q11.61 An API accepts an approval request containing replacement patch content. How could this allow an attacker to substitute the approved action?
Not sure.

### Q11.62 An engineer rejects a patch but the workflow continues toward execution. How should rejection become an enforced state transition?
A rejection loops back to diagnosis or investigation. The data pipelines are deterministic and the agent has no access to the approval, so it can't continue.

### Q11.63 An approver wants to withdraw an approval before execution begins. How should approval revocation work?
Check they have the authority, log the real reason, and return it to awaiting approval.

### Q11.64 An auditor needs to establish who approved a production change and when. Which information should be recorded?
Who approved, which account, the time, the reason and which patch. Already being recorded.


## E. Trusted Dispatcher

### Q11.65 The AI generates a tool call that directly modifies production infrastructure. How should the platform prevent model-generated tool calls from executing without authorization?
A deterministic layer checks whether the tool exists for this agent, and whether the agent has authority for that reason; if not, reject.

### Q11.66 Different components have different levels of authority over production resources. How could a capability-based permission model restrict each component?
Give each component only the tools it actually needs. Extra tools can do damage and are a waste. Everything in the world exists because it solves a problem, so a tool with no need shouldn't even exist there.

### Q11.67 The AI needs to execute a repair, but should only be able to invoke a limited set of predefined operations. How should a narrow allowlisted execution interface be designed?
A fixed list of actions, each connected to its tools. The allowlist is given not to the agent but to the deterministic layer, which checks the component, the tool and the operation. Simple if-else in Python, maybe its own file.

### Q11.68 A dispatcher receives an action request containing patch information from the model. Why should it reload the original immutable action from trusted storage instead of trusting the supplied arguments?
Didn't fully understand. Guess: what the AI sent may be untrusted, and could be harmful.

### Q11.69 An action was approved several minutes ago, but the target environment has changed. Which conditions must be revalidated immediately before execution?
The environment changed, so build a sandbox that mimics the new environment, test the patch again, and if it passes send it to the human again before execution.

### Q11.70 Multiple operations target the same service and source revision. How should each operation receive a stable identity?
Each action, meaning each particular change at a particular time, gets its own fixed ID, linked to the incident.

### Q11.71 A worker retries an action after a network failure. How could a stable action ID prevent duplicate external writes?
Each action has its own ID. A deterministic rule forms the ID, and if the ID already exists the action isn't done again. The ID is made only **after** the action completes, because a crash mid-action would leave an ID for an incomplete action.

### Q11.72 An external deployment system receives the same action twice. How could the target maintain an action-key ledger to identify previously processed requests?
The same information forms the same ID by rule, and a deterministic layer checks it against all IDs in that incident.

### Q11.73 A patch was generated against revision A, but the application is now at revision B. How should the dispatcher prevent the change from being applied to an unexpected version?
Save the version when the incident comes, and at execution give the executor exactly that saved version to apply to.

### Q11.74 A production write succeeds, but the dispatcher loses its response. How should the platform establish whether the write occurred?
If the write happened, the application will be on the new version, so check the version.

### Q11.75 A dispatcher reports a timeout, but the external system may have completed the operation. Why should a timeout not automatically be interpreted as failure?
A timeout only means it didn't finish in time from our side. It might have completed at 9.5 seconds of a 10-second timeout, with a glitch delaying the answer.

### Q11.76 An external action has an uncertain outcome. Which reconciliation mechanism should establish its actual effect?
Didn't know.

### Q11.77 An organization wants to guarantee that every production write executes exactly once, even when network responses are lost. Why might this guarantee be impossible without cooperation from the target system?
The guarantee needs the target's side too. Without their guarantee, external things (like an engineer stopping it) can break it.

### Q11.78 A previous execution has an unknown outcome. Under which circumstances should automatic retries be prohibited?
Don't retry and don't assume it failed; wait. If things go smoothly, it passed; if the error comes back, try again.


## F. Independent Verification

### Q11.79 The dispatcher reports that an action executed successfully, but users are still experiencing errors. Why is an execution success response insufficient to establish service recovery?
"Success" means the change was applied, not that it worked. The sandbox and production are very similar but not exactly the same, so a fix can work in one and not the other.

### Q11.80 The AI reports that the application is healthy after a repair. How could a separate verification component independently establish this claim?
It checks that the original error stops, that no new errors come from the fix, and that it stays fine over time.

### Q11.81 An application has several service health requirements. Which measurable recovery conditions should the verifier evaluate?
The original error doesn't come back, no other error comes from the fix, latency doesn't increase, and no metric is violated.

### Q11.82 The platform needs to determine whether users can successfully access the application. Which health checks should be performed?
The same: no breakage in production, and the dependencies OK.

### Q11.83 A patch was intended to resolve an HTTP 500 error. How could the verifier reproduce the original failure condition?
Set up the same situation before and after the fix in the same environment, and cause the 500 the same way it came before.

### Q11.84 The application returns HTTP 200 once after the patch is applied, but continues failing intermittently. How should post-repair error rates be evaluated?
Count how often the error comes in a time window, compare before and after, and check whether each error comes from the fix or something else.

### Q11.85 A repair reduces the error rate but increases request latency significantly. How should recovery verification account for both conditions?
Compare latency before and after, check whether it's caused by the fix, and whether it's temporary or stays. Both metrics are evaluated together.

### Q11.86 The application passes one health check immediately after repair but fails again two minutes later. How should the verifier establish a sufficiently long observation window?
It depends on how often the error came. Start from the moment the errors began, look back over a period (22–48 or 72 hours), see how often the error came, and watch the same length of window after the fix.

### Q11.87 A repair appears successful, but an unrelated application regression emerges shortly afterward. How should the platform monitor for new failures?
Take a timeline before the update and count every type of error, then count the same after. If the others stay the same or drop a little, fine. If one rises significantly, that's a red flag.

### Q11.88 A repair has been applied, but telemetry is insufficient to establish whether it worked. How should the verifier distinguish verified, failed and inconclusive outcomes?
Use the metrics, because many errors show up there (latency, memory). They aren't strong evidence alone, but watched long enough they help.

### Q11.89 A repair fails verification. What should happen next, and under which conditions should the incident be escalated?
It can fail in several ways: the error keeps coming, new errors come from the fix, or latency, cost or memory rises. Then:
1. Roll back first, because the patch is now evidence of being faulty.
2. Gather all the context of why it failed.
3. Save it, notify the human, and feed it back to the investigation (maybe another repair works).
4. Escalate when no other repair works in the sandbox and no other diagnosis makes sense: hand everything to the human with "I did everything I could".

### Q11.90 A rollback could restore service, but it would itself modify production state. Why should rollback require an independently authorized action?
The human should still decide, because every production action needs a human. The human may know something the AI doesn't (a coincidence, or a reason the rollback isn't needed), or may accept the errors as unimportant.

### Q11.91 An engineer needs to reverse a previous repair. How should the rollback operation be represented and linked to the original action?
Every repair has its own ID. A column records whether the repair worked and whether it's currently in production. The row links to the incident and to that repair, by connecting the IDs.

### Q11.92 The service appears healthy, but one required recovery predicate remains unsatisfied. Which conditions must be fulfilled before the incident can be marked resolved?
It depends on how important that check is. "Appears healthy" doesn't mean it's fine or that it can't fail later. If the check is very important it can't be missed. (The recording stopped here.)
