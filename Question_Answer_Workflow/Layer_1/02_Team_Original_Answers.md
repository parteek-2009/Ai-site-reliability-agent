# Layer 1 — Team Original Answers (without AI)

Source: team call transcript, `Transcripts/Layer_1.md`.

These are the team's own answers from the discussion. The wording is only cleaned up from the spoken call, and technology/vendor names are removed to follow the Layer 1 rule. No AI suggestions are added here.

Participants: Prateek, Rohan, Shreyansh, Adarsh.

---

## A. Understanding the Problem

### Q1.1 — Identifying the underlying problem
When an alert comes in, first look at the logs of the affected service. Then check the history: has this happened before, how often, and how was it fixed (documentation, past fixes)? Use how often each past cause showed up to rank the likely causes. This gives a direction without searching everything. Consider the dependencies and narrow down to specific components, not the whole codebase. If the issue is new, reduce the uncertainty by asking questions, then escalate to on-call.
- Logs and history were treated as **knowns**. Whether they are complete was raised as a possible assumption and then dropped.

### Q1.2 — Identifying the people responsible
Every service or component has someone who built or manages it, but ownership works differently in different places: on-call engineers in big companies, feature owners in smaller teams, and sometimes a testing team that signs off before a deployment. To narrow it down, look at which changes went into the latest deployment and who made them. That cuts the list from the whole team to two or three people. A deployment isn't automatically the cause; it has to be investigated. Don't notify everyone (10–15 people). More than one team can share a failure. Rohan: notify the repository lead and the on-call person.
- **Disagreement:** some said notify the owner or on-call first and then investigate; others said work bottom-up: find the issue first, then the person.
- **Unknown:** how the team and ownership are distributed.

### Q1.3 — A service goes down at 2 AM
- **Business:** money and reputation (credibility) loss. How bad it is depends on what broke. Payment failing is worse than cart failing. If a shared dependency goes down, the failure cascades to everything that uses it.
- **Users:** they can't use the service. How much it matters depends on how often they use it and how critical it is for them. They might browse now and buy later. And 2 AM for us can be active hours for users in another region or timezone.
- **Engineering:** someone has to get up and fix it; there's no alternative (stress).

### Q1.4 — Everything an engineer does before identifying the cause
First decide whether the alert is real or noise (actionable). Then set a priority (P0/P1/P2) based on who and how many are affected, including high-value stakeholders. Then start looking at the logs.

### Q1.5 — What could be automated
Collecting and checking logs, metrics and history, combining them into a short summary, and ranking possible causes. Decisions stay with humans, especially anything risky or irreversible, such as making a production change or judging the fix. Payment analogy: the system prepares and cross-checks everything with the evidence side by side, and the human only presses the final button.

### Q1.6 — Repetitive investigation vs. human judgment
The agent does the investigation and proposes a fix. A human looks at every step and uses experience to judge whether it's sensible: whether it will cause problems later, whether it will hold up in production, and whether it could break other services.

### Q1.7 — Information needed to find the root cause
Logs, metrics, the code where the failure happens, and dependencies between services, since a failure may come from another service. Also differences between environments, such as versions differing between local and production.

### Q1.8 — Incorrect diagnosis and unnecessary fix
The original problem continues, so the outage lasts longer. Users who were told it's fixed hit the same error again, which badly hurts trust. The engineering effort is wasted. At worst the fix breaks something that was working, which is worse than not fixing at all.

## B. Understanding the Product

### Q1.9 — Capabilities right after an incident
Decide whether it's noise or a real incident; small ones are just logged and notified. For a real incident, do a quick triage (about 30–60 seconds): affected users, cost, blast radius and priority. Then give the engineer a direction: two or three likely places to check first, recent deployments and changes, and logs. Timing close to a deployment is a hint, not proof. Hand off to the engineer while the investigation continues, and escalate to a senior engineer if needed.
- **Debate:** an engineer cares about where to look, not about impact.

### Q1.10 — From explanation to remediation
Understand the error, then give a direction, then collect evidence along that direction. Diagnose using the history, then write a fix. Test that it fixes the issue without creating new ones. Show the human the evidence, the sources and the reasoning behind the ranking. The human approves, and then deployment happens.

### Q1.11 — Who authorizes a production action
A human who is responsible for that service, code or product, similar to a code review approval. On-call was deliberately left out for now.

### Q1.12 — Independently checking whether the repair worked
Use an independent checker that has no access to the agent's reasoning. It replays the original failing case and similar ones to see whether the error still happens, and tests for side effects on other features. The results go to the human before deployment. There may be a testing team for this.

### Q1.13 — Incomplete telemetry
Don't guess. Present everything that was collected in an organised way, and say clearly what's missing. Ask the human for that specific evidence, and continue if they provide it. Offer possibilities, clearly labelled as possibilities, and hand off honestly.

### Q1.14 — Assistant vs. platform
The assistant only suggests, so it carries less responsibility. The platform acts end to end, so it carries full responsibility and needs high credibility. (The team treated this as obvious.)

### Q1.15 — Evidence, controls and guarantees for trust
- **Evidence:** comes from trusted company sources, with a location or link for each item.
- **Controls:** no production push and no irreversible or high-cost actions. The engineer controls what the agent may do.
- **Guarantees:** no guessing, reasoning documented, automated tests run with the results shown, uncertainties stated, and a timely hand-off. Give the engineers context.

## C. Defining the Product Outcome

### Q1.16 — Smallest genuinely useful product
An MVP following the 80/20 principle (idea credited to Venkat): solve the biggest pain points first, such as gathering scattered information. Prove the capability, then scale by business priority. Leave edge cases for later.

### Q1.17 — End-to-end demonstration
Incident → triage and priority → direction → investigation → identify the responsible people → fix → test. If the tests pass, show the human the evidence, the fix and the test steps, and the human approves or rejects. If the tests fail, loop back to the investigation. Main path only, no edge cases.

### Q1.18 — Measurable outcomes
Convert everything into money: time, cost and revenue. Compare the total human-only cost (time, money, resources) against the AI-plus-human cost, assuming the fix quality stays equal to humans (for example, 5 days down to 2). Quality also improves, because engineers spend their energy on judgment. Speak to management in money terms.

### Q1.19 — Prohibited actions
Risky, irreversible, high-cost actions that need human review. (The team said this was already answered in earlier questions.)

## D. The Reference Scenario

### Q1.20 — Complete sequence from alert to recovery
The same general workflow. HTTP 500 means an internal server error (possible causes: a mismatched or missing endpoint, a type mismatch, the server breaking). The sequence:
1. The alert comes in.
2. Bucket it as noise vs. act.
3. Give the engineer a direction and hand off.
4. Investigate.
5. Find the cause and diagnose.
6. Fix.
7. Test.
8. If good, show the human everything cleanly, with evidence. If bad, loop back.

### Q1.21 — Preserving information
Keep an organised record of every piece of information: what was found, where (location or link), when, and why the agent acted. This can be reused for diagnosis and prevents hallucination. Rohan: the system should keep state and update it on every operation, like a memory layer.

### Q1.22 — Exact points for human involvement
Before deployment, or any irreversible production change. Why: AI carries no accountability, and humans own the credibility and the consequences. The human gets the full traceable path, can approve or reject, and can give instructions.
