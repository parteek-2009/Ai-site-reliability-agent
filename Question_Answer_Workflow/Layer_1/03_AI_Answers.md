# Layer 1 — AI Answers (review, challenges and recommendations)

Reviewer: Claude (Anthropic).
Input: the team's original answers (`02_Team_Original_Answers.md`).

For each question there is a review of the team's answer, then a recommended answer, with knowns, unknowns and assumptions where they change the answer. Assumptions are marked *provisional*. Owners are TBD until the team assigns them.

This is the AI's first review, **before** the team's feedback. The agreed version is in `04_Final_Answers.md`.

---

## A. Understanding the Problem

### Q1.1
**Review:** The team's answer explains how to find the cause of *one* alert. The question asks about the *underlying problem the organisation has*, which is the product problem. Reframe it, and keep the team's method as one of the inputs.

**Recommended:** Study how alerts are handled today and find where the time and effort go, using alert history, past incident records and interviews with engineers. The likely underlying problems:
- many alerts are noise
- the information needed is scattered
- ownership is unclear
- the same failures come back
- most time goes to collecting information rather than deciding

Measure these before deciding what to build. The team's logs-plus-history method is how the platform would later handle each alert.
- **Known:** alerts are frequent; several services exist.
- **Unknown:** what share of alerts need action; how long each investigation phase takes; how many incidents repeat.
- **Assumption (provisional):** incident history exists *and is complete and accurate enough to learn from*. That it exists is a fact; its quality is an assumption. Owner: TBD. Validate by sampling past incident records.

### Q1.2
**Review:** The answer mixes up **who is responsible for responding** and **who made the change**. Ownership should be known *before* any investigation. The people who made the change are helpers, not owners; treating them as owners turns the process into blame.

**Recommended:** Keep an up-to-date record of who owns each service and who is on call. When an alert fires, notify the on-call responder and the service owner straight away, and investigate in parallel. This settles the team's disagreement. Once evidence points to a specific change, bring in the people who made it. If no owner is recorded, send it to a fallback team and flag the gap.
- **Unknown:** does the organisation keep an ownership record and on-call rotation, and is it accurate?
- **Assumption (provisional):** every service has an identifiable owner. Owner: TBD. Validate with the organisation.

### Q1.3
**Review:** Good. Additions:
- At 2 AM fewer people are available, so escalation is slower.
- Tired engineers are more likely to misdiagnose (links to Q1.8).
- Impact grows with duration, so time to detect and recover drives the cost.
- There can be contractual penalties, and support load from complaining users.

**Unknown:** blast radius, and whether the business has commitments on availability.

### Q1.4
**Review:** Correct, but it's the shortened version. This question is meant to expose all the manual work.

**Recommended:**
1. Get woken up or notified.
2. Acknowledge the alert.
3. Decide whether it's real.
4. Work out which service and which users are affected, and set the severity.
5. Tell others it's being handled.
6. Open several separate tools to collect logs, error rates and timings.
7. Check what changed recently: releases and configuration.
8. Check dependencies.
9. Search for a runbook or a similar past incident.
10. Find and contact other people who know the system.
11. Form guesses and test them.
12. Repeat until the cause is found.

Most of this is collecting information and switching between sources, not reasoning. That's the main argument for the product.

### Q1.5
**Review:** Agreed, and the payment analogy is good. Correction: *reading* the deployment history should be automated; only *making* a production change stays human.

**Additions to automate:**
- removing duplicate alerts
- lining up the timeline of changes against when the errors started
- finding similar past incidents and runbooks
- identifying the owner
- writing the incident record

### Q1.6
**Review:** The answer says *who* checks, but the question asks for a *rule* to tell the two apart.

**Recommended:** A task is repetitive investigation if it's the same steps every time, only reads information, and its result can be checked against the data. A task needs human judgment if any of these is true:
- it changes something, especially something hard to undo
- it affects many users
- it's a new situation
- it needs context that isn't in the data (business priorities, upcoming events, customer commitments)
- it involves a trade-off with no single right answer

### Q1.7
**Review:** Gap: **configuration changes**. The reference scenario is a configuration change, so it must be listed explicitly, with the old and new values. Config can change without a code release.

**Recommended:**
- the alert itself
- error logs
- error rate, response time and resource usage over time
- the path a request takes through the services
- recent releases *and* configuration changes, with old and new values
- the code involved
- dependency health
- environment differences
- service ownership and context
- similar past incidents and runbooks

### Q1.8
**Review:** Good. Drop the unsupported figures ("5–7 hours / 5–7 days"). Additions:
- A wrong fix can hide symptoms.
- It can damage or corrupt data.
- It gets recorded as the "resolution", which spoils the history that Q1.1 depends on.
- Every extra change during an incident adds risk.

## B. Understanding the Product

### Q1.9
**Review:** Both sides of the debate are right. Impact decides who gets woken up and how urgently; the direction helps whoever responds. Keep both. Additions:
- Group duplicate alerts into one incident.
- Save a snapshot of the evidence right away, because logs and system state change or disappear.
- Label the first hints as leads, not conclusions.

### Q1.10
**Review:** Good chain. Missing at the end:
- **verifying recovery** after the change is applied
- **a way to undo the change** if it makes things worse

"Test" should mean testing in a safe copy, never in production. The full chain: explain → investigate → diagnose → propose → test safely → approve → apply → verify → undo if needed.

### Q1.11
**Review:** Mostly agree, with two challenges.
1. **Disagree with excluding on-call.** At 2 AM the owner may not be available. The approver should be whoever currently has authority over that service: the owner, or on-call acting for them.
2. The system can never approve its own action, and an approval covers only the exact change that was reviewed.

**Unknown:** the organisation's existing change-approval rules, and whether high-risk changes need two approvers.

### Q1.12
**Review:** The team's answer describes testing *before release*. The scenario is *after* the change, with production still failing. Both checks are needed. Recovery can only be proven by watching the real service.

**Recommended:** After the change, an independent checker that ignores the AI's claim watches the live service:
- Has the error rate returned to its level before the incident?
- Are response times normal?
- Does the request that was failing now work?

It keeps watching for a set period, not just one check. The result is **recovered**, **not recovered** or **can't tell**. The AI saying "fixed" counts for nothing.

### Q1.13
**Review:** Agreed. Additions:
- Give each possibility an honest confidence level.
- Propose no production change while the diagnosis is inconclusive.
- Record the missing data as a follow-up.
- Stop within a time limit.

### Q1.14
**Review:** Needs a real answer, because every question must be covered.

**Recommended:** Once it acts, the platform must:
- own the incident from start to finish
- collect evidence itself
- coordinate people (notify, hand off, escalate)
- keep a full record
- limit and control its own actions
- get approval before changes
- check the outcome independently
- know when to stop
- be accountable through a record of who did what and why

An assistant is wrong at no cost to anyone; a platform that acts must make its mistakes containable.

### Q1.15
**Review:** Good. No one can *guarantee* the model never guesses. What can be enforced is that any claim without cited evidence is rejected.

**Additions:**
- **Track record:** measured accuracy on past incidents before going live.
- **Earning trust gradually:** start read-only, then propose changes, then make changes with approval.
- **Every change can be undone.**
- **Engineers can override it and turn it off.**

## C. Defining the Product Outcome

### Q1.16
**Review:** The principle is right, but the answer doesn't name the capabilities.

**Recommended:**
1. Receive the alert and group duplicates.
2. Gather evidence from the relevant sources into one place automatically.
3. Produce ranked likely causes, each with its evidence.
4. Notify the owner.
5. Keep a full incident record.

To reach verified recovery, add one narrow fix path: undoing a recent change, with approval and recovery checks. General code repair comes later.
- **Assumption (provisional):** collecting scattered information is the biggest pain point. Owner: TBD. Validate by asking engineers where their time goes.
- **Unknown:** the actual budget size.

### Q1.17
**Review:** The flow stops at approval, but the question says it must end with **verified recovery**. Add the last steps: apply the approved change, then watch the live service until the recovery checks pass, then close with a full record. Use the reference scenario as the demo, and show a second run where the evidence is insufficient and the system escalates instead of guessing.

### Q1.18
**Review:** The money framing is right for management. Challenges:
1. "Assuming quality stays the same" has to be measured, not assumed.
2. A baseline must be measured before the platform is introduced.

**Recommended metrics:**
- time to acknowledge
- time to find the cause
- time to recover
- share of correct diagnoses
- share of fixes that pass the recovery checks
- engineer hours per incident
- cost per incident
- how often incidents repeat
- unsafe or unauthorised actions (must be zero)
- whether engineers actually use it

Report each metric with how many incidents it was measured on.

### Q1.19
**Review:** The worksheet asks for an explicit list, so a category isn't enough.

**Recommended prohibitions:**
- any production change without approval
- approving its own actions
- deleting or overwriting data
- changing access, permissions or secrets
- turning off monitoring or alerts
- editing its own tests, rules or safety checks
- acting outside the incident's scope
- following instructions found inside logs or other data
- exposing sensitive information
- repeating a change whose outcome is unknown

## D. The Reference Scenario

### Q1.20
**Review:** Right, but generic. Make it concrete for the scenario.

**Recommended:**
1. Receive the alert and group duplicates.
2. Measure impact and notify the owner or on-call.
3. Save a snapshot of the evidence.
4. Find that the errors started right after a release that changed a configuration value, and record the old and new values.
5. Check the error messages for references to that setting.
6. List alternative explanations: a code change in the same release, a dependency failure.
7. Look for evidence against each one.
8. Diagnose.
9. Propose restoring the previous value.
10. Test it in a safe copy.
11. Get human approval for exactly that change.
12. Apply it.
13. Watch until the error rate is back to normal for a set period.
14. Close with the full record.
15. If the recovery checks fail, or the evidence is unclear at any step, escalate instead of trying again blindly.

### Q1.21
**Review:** Good. Additions:
- Records are never edited once written; corrections are added as new entries.
- Keep copies of the original evidence.
- Link evidence to the cause it supports, and to the decision and action that followed.
- Record who or what performed each action.
- The record must survive the platform restarting.

### Q1.22
**Review:** "Before deployment" is the main point, but the question asks for *exact points*. There are four:
1. Before any production change, including a revert or rollback.
2. When the evidence is insufficient to diagnose.
3. When the recovery checks fail after a change.
4. When the situation is outside what the system is allowed to handle (high severity, a new type of failure, another service's scope).

**Why:** these are the points where an action is hard to undo or the system's knowledge runs out, and a person is accountable there.

---

## Overall review
The answers are strong on safety and on keeping humans responsible for decisions. The repeated gaps were:
- naming concrete items where the question asks for a list (Q1.14, Q1.16, Q1.19)
- verifying recovery *after* the change (Q1.10, Q1.12, Q1.17)
- configuration changes as evidence (Q1.7, Q1.20)
