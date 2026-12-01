# Layer 1 — Final Answers (agreed after review)

These are the agreed answers after I reviewed the AI's recommendations (`03_AI_Answers.md`) against my originals (`02_Original_Answers.md`). They are the input for **Artifact 1 — Product Requirements Document**.

Assumptions are marked *provisional*, with a validation condition. By my decision, no owner names are recorded.

### Review decisions
| Q | Decision |
|---|---|
| 1.1 | AI answer adopted, in my language; my method kept as how each alert is handled |
| 1.2 | AI recommendation approved (confirmed) |
| 1.3 | My answer plus additions; added "tired engineers misdiagnose → unnecessary fix → more downtime"; removed "impact grows with duration" |
| 1.4 | AI answer, rewritten in my language |
| 1.5, 1.6 | AI answer approved |
| 1.7 | AI answer kept (confirmed) |
| 1.8 | My answer plus AI additions; dropped "hides symptoms" and "every extra change adds risk" |
| 1.9 | AI answer approved; "give a direction" changed to an initial message to the engineer (what the error is about, what the platform will do) |
| 1.10 | AI answer approved; if tests fail, loop back with the context of what failed, how and why |
| 1.11 | AI answer approved |
| 1.12 | AI answer approved; removed "doesn't see the agent's reasoning" |
| 1.13, 1.14 | AI answer approved |
| 1.15 | My answer plus undo, override/turn off, track record, and proof demo; other AI points dropped |
| 1.16 | AI answer; budget unknown removed |
| 1.17 | AI answer approved; initial message instead of direction; loop back with the failure context |
| 1.18 | My answer; "assuming quality stays same" replaced with "making sure quality stays same, to work with humans, not replace them"; AI metric list not included (confirmed); "quality can even improve" changed to "quality will improve" |
| 1.19 | My and AI answers merged |
| 1.20 | My and AI answers merged, in my language; initial message instead of direction; loop back with the failure context |
| 1.21 | AI answer approved |
| 1.22 | My and AI answers merged, in my language |

### Changes after reviewing Artifact 1 (2026-12-01)
| Q | Change |
|---|---|
| 1.1 | "Not clear who owns what" reworded: if it's not clear who should handle an alert, people wait for someone else or several jump in at once |
| 1.2 | People who made the change and the fallback team removed; assumed the ownership record exists and is accurate (new assumption) |
| 1.3 | Business row expanded (shared dependency, contract penalties explained, e-commerce example); e-commerce example added for users |
| 1.4 | Replaced with my 13 steps of what the engineer does today, with the shortcut at step 6 and asking for help in steps 6–9 |
| 1.8 | Removed "spoils the history" |
| 1.9 | Check for an open incident first; noise uses the dashboard and noise history and is logged with the reason; no 30–60 s; the initial message comes from the alert alone, before investigation, and its content is no longer open |
| 1.10 | Replaced with the general workflow: test the cause, reduce the damage with approval, then use the history, write and test the proper fix |
| 1.11 | A senior engineer approves when only they have the authority |
| 1.12 | If not recovered or can't tell, stop and hand it to the on-call engineer to undo and escalate |
| 1.15 | Added "Why it works" |
| 1.16 | New MVP list; the "biggest pain point" assumption removed |
| 1.17, 1.20 | Replaced with the new general workflow and its reference-scenario version |
| 1.22 | Four points became three: "recovery checks fail" and "outside what the system may handle" removed; the third point is a new kind of failure |
| 1.4 (second pass) | Replaced with my new 14 steps: safe immediate mitigation at step 6 replaces the "recent change looks guilty" shortcut; severity is High/Mid/Low (exact levels decided later) |
| 1.9 (second pass) | Real / noise / existing incident from the alert and dashboards; severity High/Mid/Low, mainly by customer/business impact |
| 1.10, 1.17, 1.20 (second pass) | Replaced with my new 14-step general platform sequence and its reference scenario: safe immediate mitigation with approval at step 6, hypothesis tested in a safe copy, mitigate later only if not already recovered, independent check, close with the full record |
| 1.16 (second pass) | "runbooks" replaced by traces and documentation |
| 1.4, 1.10, 1.17, 1.20 (third pass) | Steps 7 and 8 swapped: check previous/similar incidents first, then investigate |
| 1.10 (third pass) | Step 13: "if not, or if it can't tell, hand it to the on-call" removed |

---

## A. Understanding the Problem

### Q1.1 How would you identify the underlying problem that needs to be solved?
First understand how alerts are handled today and where the time and effort actually go. To do this, look at alert history and past incidents, and talk to the engineers. The likely underlying problems are:
- many alerts are just noise
- the information needed is scattered in many places
- if it's not clear who should handle an alert, people either wait for someone else to act or several jump in at once
- the same failures keep coming back
- most of the time goes into collecting information, not deciding

Measure these before deciding what to build. My method for each alert comes in later, as how the platform handles each one: check the logs, check history and frequency, rank the likely causes, and narrow down to specific components.
- **Known:** alerts are frequent, and there are many services.
- **Unknown:** how many alerts actually need action, how long each part of an investigation takes, and how many incidents repeat.
- **Assumption (provisional):** incident history exists *and is complete and accurate enough to learn from*. Validate by sampling past incident records.

### Q1.2 How would you identify the people responsible for handling these failures?
Keep an up-to-date record of who owns each service and who is on call. When an alert fires, notify the on-call person and the service owner straight away, and investigate in parallel. Don't notify everyone (10–15 people). For now, we assume this record exists and is accurate.
- **Unknown:** does the organisation keep an ownership record and on-call rotation, and is it accurate?
- **Assumption (provisional):** every service has an identifiable owner. Validate with the organisation.
- **Assumption (provisional):** the organisation keeps an up-to-date ownership record and on-call rotation for every service. Validate by checking the record against real services and teams.

### Q1.3 A production service goes down at 2 AM. What happens to the business, its users and the engineering team?
- **Business:** money and reputation (credibility) loss. How much depends on what broke. Payment failing is worse than cart failing. If a shared dependency goes down, every service using it breaks at once, so the loss is much bigger. There can also be contract penalties (money paid back to customers when the company breaks its promise of how long the service stays up), and support load from users complaining. On an e-commerce platform: if payment fails, customers can't buy and will go to another platform to buy that same thing, so the company loses sales directly and may users in future prefer that platform more just due to one purchase because they got good experience or if they like something from platform so its about that thing as well so long term thing is also getting compromised. If only the cart fails, people can still browse and come back later because we can assure them that come back after this time or suggest them an alternative method like direct buy without adding to cart if it supports, so the loss is there but it is smaller. If the shared database goes down, search, cart and payment all stop together and no one can buy anything. Customers flood support with complaints, and sellers on the platform can ask for penalties if the contract promised them a set uptime.
- **Users:** they can't use the service. How much it hurts depends on how often they use it and how critical it is for them. And 2 AM for us can be peak hours for users in another region. On an e-commerce platform: a user can't place an order, or gets charged but the order doesn't show. During a big sale this hurts more, because users may lose the deal and buy from another site instead. If our 2 AM is daytime for users in another country, they are shopping right then and hit the error.
- **Engineering:** someone has to wake up and fix it; there's no alternative. At 2 AM fewer people are available, so escalation is slower. The engineers are also tired, so they can misdiagnose. That means they can apply an unnecessary fix or even create more problems. This increases the time to resolve the problem, which can mean more downtime.
- **Unknown:** blast radius (how much of the service and how many users are affected), and whether the business has commitments on availability.

### Q1.4 Walk through everything an engineer currently has to do before identifying the cause.
1. Wake up → Acknowledge the alert.
2. Quickly check the alert and dashboards → Is it real, noise, or already part of an existing incident?
3. Assess the impact and severity → High/Mid/Low, based mainly on customer/business impact.
4. Inform the team / escalate if necessary.
5. Check recent changes → deployments, configuration, feature flags, infrastructure, dependencies, etc.
6. Look for a safe immediate mitigation.
   - If a safe mitigation is obvious → apply it and check whether the impact decreases.
   - If no safe mitigation is available → continue investigating.
7. Check previous/similar incidents for clues.
8. Investigate using logs, metrics, traces, dashboards, documentation, and dependencies.
9. Form a hypothesis → test it → confirm/reject it → repeat.
10. Once enough is understood, mitigate/recover the service if it hasn't already been recovered before because it can only be mitigated by knowing the cause first.
11. Determine the permanent fix → develop it → test it in a non-production environment.
12. Deploy the fix to production using the appropriate change/release process.
13. Monitor production → verify that the problem is actually gone and the service is stable.
14. Resolve/close the incident → document the important timeline, cause, actions, and follow-up items.

**Throughout steps 5–10:** ask for help/escalate when stuck, when another team's service is involved, or when the incident is too large for one person.
**If additional alerts arrive:** first determine whether they're symptoms of the same incident; if so, handle them as part of the existing incident rather than starting a separate investigation.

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

## B. Understanding the Product

### Q1.9 What capabilities should a system provide immediately after an incident occurs?
- Check if the alert is from an incident already open. If yes, group it into that incident and don't start again.
- Check the alert and dashboards (and the history of noise for that alert): real or noise? If it's noise, log it with the reason, notify the team and stop.
- As soon as it's real, save a snapshot of the evidence as it is, because logs and system state change or disappear over time.
- Quickly estimate the impact (affected users, cost, blast radius) using the dashboard and how important the service is, and set the severity (High/Mid/Low), based mainly on customer/business impact. This decides who gets woken up and how urgently.
- Notify the team and wake up the on-call engineer with an initial message, so they aren't sitting blank for 10 minutes while the investigation runs. Using only what the alert shows, before any investigation, it says what the error is about and what the platform is going to do next.
- Hand off to the engineer while the investigation continues, and escalate to a senior engineer if needed.

### Q1.10 What additional capabilities would be required to move from explanation to remediation?
The general workflow, from the alert to the close:
1. Alert received.
2. Check the alert and dashboards → is it real, noise, or already part of an existing incident?
   - Part of an existing incident → group it into that incident.
   - Noise → log it with the reason, notify the team, stop.
   - Real → snapshot the evidence (logs, metrics, settings, recent deployments, saved as they are).
3. Assess the impact and severity → High/Mid/Low, based mainly on customer/business impact.
4. Inform the team → wake up the on-call and send the initial message (what the error is about and what the platform will do). Escalate if necessary.
5. Check recent changes → deployments, configuration, feature flags, infrastructure, dependencies.
6. Look for a safe immediate mitigation.
   - If a safe mitigation is obvious → human approves → apply it → check whether the impact decreases.
   - If not → continue investigating.
7. Check previous/similar incidents for clues.
8. Investigate using logs, metrics, traces, dashboards, documentation and dependencies.
9. Form a hypothesis → test it in a safe copy → confirm/reject it → repeat.
10. Once the cause is known, mitigate/recover the service if it hasn't already been recovered → human approves → apply → check.
11. Determine the permanent fix → write it → test it in a safe copy → repeat until the tests pass.
12. Human approves the exact change (seeing everything the platform did, with reasoning and sources) → apply it to production.
13. Independent check on production → is the problem actually gone and the service stable?
14. Close the incident with the full record: timeline, cause, actions and follow-up items. The record is kept from step 1, not written at the end.

**Throughout steps 5–10:** hand off to a human when the evidence isn't enough, when another team's service is involved, or when it's a new kind of failure.
**If additional alerts arrive:** handled in step 2. They're grouped into the existing incident.

### Q1.11 Who should be responsible for authorizing that action?
A human who currently has authority over that specific service: the service or code owner (like a code review approval), or the on-call person acting for them when the owner isn't available, for example at 2 AM. When only a senior engineer has the authority for that change, the approval goes to them. The system can never approve its own action, and an approval covers only the exact change that was reviewed.
- **Unknown:** the organisation's existing rules for approving changes, and whether high-risk changes need two approvers.

### Q1.12 How would you independently establish whether the repair worked?
- **Before release:** an independent checker replays the original failing case and similar ones, and checks for side effects on other features. The results go to the human.
- **After the change:** the checker ignores the AI's claim and watches the live service. Is the error rate back to its level before the incident? Are response times normal? Does the request that was failing now work? It keeps watching for a set period, not just one check.
- The result is one of three: **recovered**, **not recovered** or **can't tell**. The AI saying "fixed" counts for nothing.
- If it's not recovered or can't tell, the platform stops and hands it to the on-call engineer to undo the change and escalate, without trying again by itself.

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
- **Why it works:**
  - It follows how things really happen. The platform goes through the same steps an engineer already goes through.
  - Nothing new to learn. Engineers are already familiar with the workflow, so it doesn't change how they work.
  - It brings the scattered information together, which is the part that takes the most time today.
  - It does it the way the engineer actually does it: check what changed, look at the logs, look at the history, test the guess.
  - Quality isn't compromised, because engineers are there to look at each step and judge it.
  - It doesn't get tired at 2 AM, so steps aren't skipped or rushed when the engineer is half asleep.
  - It does the same steps every time, whoever is on call and however busy the night is.
  - Every step comes with its sources, so the engineer can check where each piece of information came from instead of just trusting it.
  - The engineer starts from a summary, not from zero, and spends their energy on judgment instead of collecting.
  - Nothing changes in production without a human saying yes, whether it's reducing the damage or applying the fix.
  - It uses the history every time. Past causes and fixes are checked on every incident, so repeat failures get solved faster.
  - Noise is recorded with the reason, so the team can later fix the alerts that keep being noise.

## C. Defining the Product Outcome

### Q1.16 Which capabilities would constitute the smallest genuinely useful product?
An MVP following 80/20: 20% of the effort for 80% of the value. Solve the biggest pain points first, prove it works, then scale by business priority. Leave the edge cases for later. The capabilities:
1. Sort the alert first: noise vs. actionable, and group duplicates.
2. Find the evidence from scattered information: recent changes, logs, metrics, traces, documentation and past incidents, brought together in one place.
3. Find the cause from that evidence, and test that it's really the cause.
4. Write a small fix and test it properly in a safe copy. In the MVP, the fix is only undoing a recent change or putting back an old setting. Replay the failing case and check that nothing else breaks.
5. Get it into production, only after human approval.
6. Monitor it. Check it's working, then keep watching for a set time.
7. Record and log everything: what was done, why it was done, and who or what did it, the same way an engineer writes it down.
8. Inform people at different stages, when needed: at the start (the initial message), when approval is needed, when it hands off, and when it's closed.
9. Hand off honestly when the evidence isn't enough. Don't guess; pass it to a human with what was found.

Later (not in the MVP): edge cases and general code repair.

### Q1.17 Design a demonstration that begins with an incident and ends with a verified recovery.
Use the reference scenario: alert → real, noise, or existing incident → snapshot the evidence → impact and severity → notify the team, wake up the on-call, send the initial message → check recent changes → safe immediate mitigation: human approves the rollback, errors stop → check previous incidents → investigate → form a hypothesis and test it in a safe copy → confirmed → write the permanent fix and test it in a safe copy → human approves the exact change → deploy to production → independent check → close the incident with the full record.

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
1. Alert received: the web application is returning HTTP 500 errors.
2. Real, noise, or existing incident? The dashboard shows the errors are real and continuing, and it's not part of an open incident. → Snapshot the evidence: logs, error rate, configuration values, last deployment.
3. Impact and severity: many requests are failing on the main application users depend on → severity set (for example Mid).
4. Notify the team, wake up the on-call, send the initial message.
5. Recent changes: a new version was deployed just before the errors started, and it changed one configuration value.
6. Safe immediate mitigation: the change clearly matches the error → human approves → roll back to the previous version → the errors stop.
7. Previous incidents: check for similar configuration mistakes before.
8. Investigate: the logs link the errors to the changed configuration value.
9. Hypothesis: the new configuration value is wrong → test it in a safe copy: the new value fails and the old value works → confirmed.
10. Mitigate: already done by the rollback in step 6, so skipped.
11. Permanent fix: put the correct value into the new version → test it in a safe copy → the failing request works and nothing else breaks.
12. Human approves the exact change → the fixed new version is deployed to production.
13. Independent check: error rate and response times are back to normal, with no new errors.
14. Close the incident with the full record.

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
3. **When it's a new kind of failure.**

**Why:** AI carries no accountability; humans own the credibility and the consequences. At each of these points the action is hard to undo or the system's knowledge runs out. At each point the human gets the full traceable path of evidence, can approve or reject, and can give instructions back to the system.
