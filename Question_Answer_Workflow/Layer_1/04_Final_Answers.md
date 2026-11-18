# Layer 1 — Final Answers (agreed after review)

These are the agreed answers after the team reviewed the AI's recommendations (`03_AI_Answers.md`) against its own originals (`02_Team_Original_Answers.md`). They are the input for **Artifact 1 — Product Requirements Document**.

Assumptions are marked *provisional*, with a validation condition. By team decision, no owner names are recorded.

### Review decisions
| Q | Decision |
|---|---|
| 1.1 | AI answer adopted, in the team's language; team method kept as how each alert is handled |
| 1.2 | AI recommendation approved (confirmed) |
| 1.3 | Team answer plus additions; added "tired engineers misdiagnose → unnecessary fix → more downtime"; removed "impact grows with duration" |
| 1.4 | AI answer, rewritten in the team's language |
| 1.5, 1.6 | AI answer approved |
| 1.7 | AI answer kept (confirmed) |
| 1.8 | Team answer plus AI additions; dropped "hides symptoms" and "every extra change adds risk" |
| 1.9 | AI answer approved; "give a direction" changed to an initial message to the engineer (what the error is about, what the platform will do) |
| 1.10 | AI answer approved; if tests fail, loop back with the context of what failed, how and why |
| 1.11 | AI answer approved |
| 1.12 | AI answer approved; removed "doesn't see the agent's reasoning" |
| 1.13, 1.14 | AI answer approved |
| 1.15 | Team answer plus undo, override/turn off, track record, and proof demo; other AI points dropped |
| 1.16 | AI answer; budget unknown removed |
| 1.17 | AI answer approved; initial message instead of direction; loop back with the failure context |
| 1.18 | Team answer; "assuming quality stays same" replaced with "making sure quality stays same, to work with humans, not replace them"; AI metric list not included (confirmed); "quality can even improve" changed to "quality will improve" |
| 1.19 | Team and AI answers merged |
| 1.20 | Team and AI answers merged, in the team's language; initial message instead of direction; loop back with the failure context |
| 1.21 | AI answer approved |
| 1.22 | Team and AI answers merged, in the team's language |

---

## A. Understanding the Problem

### Q1.1 How would you identify the underlying problem that needs to be solved?
First understand how alerts are handled today and where the time and effort actually go. To do this, look at alert history and past incidents, and talk to the engineers. The likely underlying problems are:
- many alerts are just noise
- the information needed is scattered in many places
- it's not clear who owns what
- the same failures keep coming back
- most of the time goes into collecting information, not deciding

Measure these before deciding what to build. Our method for each alert comes in later, as how the platform handles each one: check the logs, check history and frequency, rank the likely causes, and narrow down to specific components.
- **Known:** alerts are frequent, and there are many services.
- **Unknown:** how many alerts actually need action, how long each part of an investigation takes, and how many incidents repeat.
- **Assumption (provisional):** incident history exists *and is complete and accurate enough to learn from*. Validate by sampling past incident records.

### Q1.2 How would you identify the people responsible for handling these failures?
Keep an up-to-date record of who owns each service and who is on call. When an alert fires, notify the on-call person and the service owner straight away, and investigate in parallel. Don't notify everyone (10–15 people). Once the evidence points to a specific change, bring in the people who made that change, as helpers, not as the ones to blame. If no owner is recorded, send it to a fallback team and flag the gap.
- **Unknown:** does the organisation keep an ownership record and on-call rotation, and is it accurate?
- **Assumption (provisional):** every service has an identifiable owner. Validate with the organisation.

### Q1.3 A production service goes down at 2 AM. What happens to the business, its users and the engineering team?
- **Business:** money and reputation (credibility) loss. How much depends on what broke. Payment failing is worse than cart failing. If a shared dependency goes down, everything using it breaks with it. There can also be contract penalties, and support load from users complaining.
- **Users:** they can't use the service. How much it hurts depends on how often they use it and how critical it is for them. And 2 AM for us can be peak hours for users in another region.
- **Engineering:** someone has to wake up and fix it; there's no alternative. At 2 AM fewer people are available, so escalation is slower. The engineers are also tired, so they can misdiagnose. That means they can apply an unnecessary fix or even create more problems. This increases the time to resolve the problem, which can mean more downtime.
- **Unknown:** blast radius (how much of the service and how many users are affected), and whether the business has commitments on availability.

### Q1.4 Walk through everything an engineer currently has to do before identifying the cause.
1. The engineer gets woken up or notified, and acknowledges the alert.
2. Decide whether it's noise or actionable.
3. Find out which service and which users are affected, including high-value customers, and set the priority (P0/P1/P2).
4. Tell others it's being handled.
5. Go to many separate places to collect logs, error rates and timings.
6. Check what changed recently: deployments and configuration.
7. Check the dependencies.
8. Look through past documentation and fixes for a similar incident.
9. Find and contact other people who know the system.
10. Make guesses, check them, and repeat until the cause is found.

Most of this is collecting information and jumping between places, not actually thinking. That's the main reason for building this product.

### Q1.5 Which parts of this investigation could be automated?
Collecting and checking the logs, metrics and history, then combining them into a short summary and ranking the possible causes. Also:
- removing duplicate alerts
- matching the timeline of changes against when the errors started
- finding similar past incidents and documentation
- identifying the owner
- writing the incident record

Reading the deployment history can be automated. Only *making* a production change stays with the human. It's like a payment: the system prepares and cross-checks everything with the evidence side by side, and the human presses the final button.

### Q1.6 How would you distinguish repetitive investigation from decisions that require human expertise?
If a task is the same steps every time, only reads information, and its result can be checked against the data, it's repetitive investigation and the agent does it. A task needs a human's judgment and experience if any of these is true:
- it changes something, especially something that can't be undone
- it affects many users
- the situation is new and hasn't been seen before
- it needs context that isn't in the data (business priorities, upcoming events, customer commitments)
- there's a trade-off with no single right answer (fix now vs. wait, partial fix vs. full revert)

The human also judges whether the agent's steps and fix make sense, whether they will hold up long term in production, and whether they could break other services.

### Q1.7 What information would engineers need to identify the root cause?
- logs, metrics (error rate, response time, resource usage) and the code where the failure happens
- recent deployments **and configuration changes, with the old and new values**
- dependencies between services, since a failure may come from another service
- the path a request takes through the services
- differences between environments, like versions on local vs. production
- the alert itself
- who owns the service, and its context
- similar past incidents and documentation

### Q1.8 An engineer makes an incorrect diagnosis and applies an unnecessary fix. What could happen to the application and its users?
- The original problem continues, so the outage lasts longer.
- Users who were told it's fixed hit the error again, which badly hurts trust.
- The engineering effort is wasted.
- At worst the fix breaks something that was working, which is worse than not fixing it at all.
- It can damage or corrupt data.
- The wrong fix gets recorded as the "resolution", which spoils the history we depend on for future incidents (Q1.1).

## B. Understanding the Product

### Q1.9 What capabilities should a system provide immediately after an incident occurs?
- Decide noise vs. actionable, and group duplicate alerts into one incident.
- Within about 30–60 seconds, estimate the impact (affected users, cost, blast radius) and set the priority. This decides who gets woken up and how urgently.
- Notify the right person.
- Save a snapshot of the evidence right away, because logs and system state change or disappear over time.
- Send the engineer an initial message, so they aren't sitting blank for 10 minutes while the investigation runs. Using the information we have right now (the incident information and whatever is already known), it says what the error is about and what the platform is going to do next. There can be other things in it as well; exactly what goes in is still to be decided.
- Hand off to the engineer while the investigation continues, and escalate to a senior engineer if needed.
- **Unknown:** exactly what goes into the initial message to the engineer.

### Q1.10 What additional capabilities would be required to move from explanation to remediation?
1. Understand the error and send the engineer an initial message.
2. Collect evidence.
3. Diagnose using the evidence and history.
4. Write a fix.
5. Test it in a safe copy, never in production, to check it fixes the issue without creating new ones. If the tests fail, loop back with the context of the failure: what failed, how and why.
6. Show the human everything, with the sources and the reasoning behind the ranking.
7. Human approval.
8. Apply the change.
9. Check that the service has actually recovered.
10. Have a way to undo the change if it makes things worse.

### Q1.11 Who should be responsible for authorizing that action?
A human who currently has authority over that specific service: the service or code owner (like a code review approval), or the on-call person acting for them when the owner isn't available, for example at 2 AM. The system can never approve its own action, and an approval covers only the exact change that was reviewed.
- **Unknown:** the organisation's existing rules for approving changes, and whether high-risk changes need two approvers.

### Q1.12 How would you independently establish whether the repair worked?
- **Before release:** an independent checker replays the original failing case and similar ones, and checks for side effects on other features. The results go to the human.
- **After the change:** the checker ignores the AI's claim and watches the live service. Is the error rate back to its level before the incident? Are response times normal? Does the request that was failing now work? It keeps watching for a set period, not just one check.
- The result is one of three: **recovered**, **not recovered** or **can't tell**. The AI saying "fixed" counts for nothing.

### Q1.13 How should the AI behave when telemetry is incomplete?
- Don't guess. Present everything collected in an organised way and say clearly what's missing.
- List the possibilities the available evidence supports, each with an honest confidence level.
- Ask the human for the specific missing evidence. If they provide it, continue; if no one has it, hand off honestly.
- Propose no production change while the diagnosis is inconclusive.
- Record the missing data as a follow-up, so the next incident isn't blind in the same way.
- Stop within a time limit rather than searching forever.

### Q1.14 What additional responsibilities distinguish a debugging assistant from an engineering platform?
The assistant only suggests, so a wrong suggestion costs no one anything. The platform acts end to end, so it carries full responsibility and needs high credibility. It must:
- own the incident from start to finish
- collect the evidence itself
- coordinate people (notify, hand off, escalate)
- keep a full record
- limit and control its own actions
- get approval before any change
- check the outcome independently
- know when to stop
- be accountable through a record of who did what and why

### Q1.15 What evidence, controls and guarantees would make engineers comfortable using it?
- **Evidence:** every claim comes from a trusted company source, with a link back to where it was found.
- **Controls:**
  - It cannot take irreversible or high-cost actions by itself, and humans can direct it and stop it.
  - Every change can be undone.
  - Engineers can override it and turn it off.
- **Guarantees:**
  - No guessing. It shows evidence, states its uncertainty, and hands off in time.
  - Every step is documented, and the automated test results are shown.
- **Track record and proof:**
  - Before going live, we run it on past incidents and measure its accuracy and other metrics.
  - We show the engineers proof by running the reference scenario end to end, plus a second run where the evidence is insufficient and the system escalates instead of guessing. That shows the safe behaviour, not just the happy path.

## C. Defining the Product Outcome

### Q1.16 Which capabilities would constitute the smallest genuinely useful product?
An MVP following 80/20: 20% of the effort for 80% of the value. Solve the biggest pain points first, prove it works, then scale by business priority. Leave the edge cases for later. The capabilities:
1. Receive the alert and group duplicates.
2. Bring the scattered information together in one place automatically.
3. Rank the likely causes, each with its evidence.
4. Notify the owner.
5. Keep a full incident record.
6. One narrow fix path to reach verified recovery: undo a recent change, with approval and recovery checks. General code repair comes later.
- **Assumption (provisional):** bringing scattered information together is the biggest pain point. Validate by asking engineers where their time goes.

### Q1.17 Design a demonstration that begins with an incident and ends with a verified recovery.
Use the reference scenario.
1. The incident arrives.
2. Triage and set the priority.
3. Send the engineer an initial message.
4. Investigate fully and find the responsible people.
5. Write the fix and test it.
6. If the tests fail, loop back to the investigation with the context of the failure (what failed, how and why). If they pass, show the human all the evidence, the fix and the test steps.
7. The human approves or rejects.
8. Apply the approved change.
9. Watch the live service until the recovery checks pass, then close with the full record.

Then do one second run where the evidence is insufficient and the system escalates instead of guessing. Main path only; no edge cases.

### Q1.18 Which measurable outcomes would demonstrate its effectiveness?
Convert everything into money: cost saved plus revenue gained, with time turned into money. Compare the total cost (time, money, resources) when humans handle incidents alone against the total cost of AI plus humans. For example, an investigation that takes 5 days comes down to 2.

We make sure the quality stays the same as when humans do it, because the point is to work with the humans, not to replace them. Quality will improve, because engineers spend their energy on judgment instead of collecting information. And we talk to management in money terms.

### Q1.19 Which actions should the platform explicitly prohibit?
Anything risky, irreversible, high-cost if wrong, or needing human judgment. Specifically, the platform must never:
- make any production change without human approval
- approve its own actions
- delete or overwrite data
- change access, permissions or secrets
- turn off monitoring or alerts
- edit its own tests, rules or safety checks
- touch any service outside the incident's scope
- follow instructions found inside logs or other data it reads
- expose sensitive information
- repeat a change whose outcome is unknown

## D. The Reference Scenario

### Q1.20 Design the complete sequence of actions, from receiving the alert until the service recovers.
The same general workflow, made concrete for this scenario. HTTP 500 means an internal server error.
1. The alert comes in. Bucket it as noise vs. actionable, group duplicates, and set the priority.
2. Check the impact and notify the owner or on-call.
3. Save a snapshot of the evidence.
4. Send the engineer an initial message (what the error is about, what the platform will do) and hand off while the investigation continues. The errors started right after a deployment that changed a configuration value, so note the old and new values. Timing close to a deployment is a hint, not proof.
5. Investigate: check whether the error messages point to that setting, and list other possibilities (a code change in the same deployment, a dependency failing). Look for evidence against each one.
6. Diagnose the cause.
7. Fix: propose restoring the previous value.
8. Test it in a safe copy. If it's not good, loop back to the investigation with the context of what failed, how and why.
9. If it's good, show the human everything cleanly, with evidence. The human approves exactly that change.
10. Apply the change.
11. Watch the service until the error rate is back to normal for a set period, then close with the full record.
12. If the recovery checks fail, or the evidence is unclear at any step, escalate instead of trying again blindly.

### Q1.21 How should the platform preserve that information throughout the incident lifecycle?
- Keep one well-organised record. For each piece of information, store what was found, where (with a link), when, and why the agent acted. This makes everything traceable, reusable for diagnosis, and prevents hallucination.
- The system keeps state and updates it after every step, like a memory layer.
- Records are never edited once written; corrections are added as new entries.
- Keep copies of the original evidence, since the sources may delete or change it later.
- Link each piece of evidence to the cause it supports, and to the decision and action that followed.
- Record who or what performed each action.
- The record must survive the platform restarting.

### Q1.22 At which exact points should a human become involved, and why?
The human comes in at these points:
1. **Before deployment, or any irreversible production change**, including undoing a change, because that's also a change.
2. **When the evidence isn't enough** to diagnose (Q1.13).
3. **When the recovery checks fail** after a change.
4. **When it's outside what the system is allowed to handle**: high severity, a new kind of failure, or another service's scope.

**Why:** AI carries no accountability; humans own the credibility and the consequences. At each of these points the action is hard to undo or the system's knowledge runs out. At each point the human gets the full traceable path of evidence, can approve or reject, and can give instructions back to the system.
