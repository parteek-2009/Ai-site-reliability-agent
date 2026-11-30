# Layer 4 — Original Answers (without AI)

Source: `Transcripts/Layer_04.md`.

These are my own answers, before any AI review. The wording is only cleaned up from the spoken transcript. No AI suggestions are added here.

Author: Parteek.

---

## A. Functional Requirements

### Q4.1 — The sequence after an engineer submits an incident
- Earlier, the first thing was to check whether it's noise or not. But if an engineer submits it, we know it's a real incident.
- The first thing should be the priority: P0, P1 or P2.
- If it's urgent, we have little time and the platform is facing revenue loss. If the latest deployment time is very close to the incident, first check the rollback. If the error goes away, the problem was in the deployment. Get the platform to the safer version, the previous one, first. Then get the change from that deployment and fix it: collect the evidence, investigate, form the diagnosis.
- Even if the deployment is close, it might not be the cause. I don't know whether we should roll back to the previous version, or check the code change without rolling back.
- If the deployment was not the cause, or the deployment timeline is far from the incident, first collect the evidence: the quickest first, like logs, then the deployment history, then the past history.
- Investigation means collecting all the relevant information from the sources we have right now and saving everything.
- Then check whether the evidence is enough. First we find the cause, not the diagnosis, because the diagnosis comes after we find the cause.
- An incident can have multiple causes, like hidden states in probability language: mutually exclusive causes that can produce this error. We find them by checking the history.
- Then we check the evidence and apply Bayes' theorem, using past history to rank the causes by probability. I don't know whether we should apply it or not; I'll see whether Claude supports it.
- We don't collect all the evidence at once, because getting evidence is expensive. We use information theory: first check the evidence that gives the most uncertainty reduction (entropy reduction) per cost, the cheapest one that reduces the uncertainty the most. There are several ways to measure it, like KL divergence or JS divergence.
- We collect the evidence one by one, check it against the past history, and if a hidden state crosses a threshold (the threshold is decided later), we have found the cause.
- Then we find the fix in the best way, because our fix should not create other problems.
- Then we check it in our sandbox environment: did we fix the error, and did any other errors or vulnerabilities get introduced?
- If it passes, it goes to human approval with all the information, all the steps and the history.
- If it doesn't pass, it goes back to the diagnosis, not the investigation.
- If it turns out it wasn't the cause, we can check the second or third one, or get another piece of evidence to reduce the uncertainty more.

### Q4.2 — The same alert sent many times
- We can group the same alerts.
- When we consider an incident, an investigation is going on. If another alert comes, compare it with the alerts that started that investigation, and group it if it's the same alert.
- We can give each incident, or each investigation that's going on, an ID and compare against the IDs.

### Q4.3 — Mandatory information
The information that gives us at least a direction: the logs, the exact alert, the past history, and the exact message we got when the alert happened.

### Q4.4 — Collecting evidence from several external systems
Not answered.

### Q4.5 — Representing three possible causes
- Rank them. We get the evidence, compare it using Bayes, and get the probability of each cause. Then rank them from top to bottom: first root cause, second root cause, third root cause.
- For each root cause, give the reason why it has that probability, for example why exactly 37% or why X probability.
- Show which evidence is against it and which evidence supports it.
- Show which evidence has been checked or not.

### Q4.6 — Generating the diagnosis
- A diagnosis is the conclusion about what caused the incident, the way we get to the root cause. It's not the solution.
- First we get the direction from the alert and the information that's free and instant, like the alert type.
- Check the history: when this alert came before, what were the hidden states, the possible causes. There can also be a new cause, but we don't know yet whether it's new.
- Then we use information theory: pick the evidence with the most information gain per cost (per rupee or dollar), the most information for the cheapest cost.
- Compare it with the past: when this specific evidence was there, what was the probability of each hidden state, each root cause.

### Q4.7 — Two hypotheses with conflicting evidence
- First check the past history for the evidence we currently have, without spending a lot of time on it, and get the probabilities.
- If the threshold isn't crossed, get more evidence, spending a little more, because information isn't free.
- Compare means seeing which evidence supports which state, and how much more evidence supports a particular state.
- Edge cases can come, like a 50-50. We'll see it later; Claude will tell whether it should be considered.

### Q4.8 — Inconclusive diagnosis
- First give the human everything it did, every step, as the two parts with the 5 W's and 1 H.
- Tell which evidence it brought, how much time it took, which evidence is missing, why it couldn't conclude, and whether the evidence is clear or not.
- Whether all the evidence was used, which evidence was missing, what it observed, and what the history says.
- Everything it has done, in the most organised and easiest way to read.

### Q4.9 — Diagnosis to a proposed patch
- We have the problem, and now we form the solution.
- Check the history: if the case is similar and the patch is similar, how was it done before?
- Or make two or three different ways of fixing it, the best ways, and pick the one that is most efficient, fixes the error and doesn't cause other problems.
- Without testing, we can't figure out which of the three or four is the one.

### Q4.10 — Testing a patch
- First, does it solve the problem: does it stop the alert, does it stop the error?
- Second, a quality test: what problems could it produce in the future? For example a code design problem that could later become a bottleneck if we change something.
- It doesn't break something, and the same with dependencies: it doesn't break the things that depend on it.
- Whether it could cost us a lot later, and how difficult it would be if we want to make changes.
- These checks are done after the fixing. I don't know whether they're done by the model or are deterministic.
- We have to test from different angles.

### Q4.11 — Human review and authorization
- The human looks at the steps of the AI, exactly what the AI did. We give everything: every thought and every step.
- With experience, the human should be able to tell if a step is wrong, and that something could cause problems in the future and how.
- The human has the whole roadmap of what the AI did. If, using their experience, they can tell it's correct, they authorize it.

### Q4.12 — Executing the approved change
- It passed all the automated tests, the human reviewed it, and it passed my tests and any more tests from different angles.
- Then the change is applied and deployed.
- Then we monitor it for a period of time: is it causing another problem, or is the alert not fixed in production? The sandbox and production will be different.
- So we have to design our sandbox to be as close to production as possible.
- After monitoring for a certain period, we consider the operation successful.

### Q4.13 — Verifying recovery
- After it goes to production, monitor it from various angles.
- Is it causing a different problem? Is it sending another alert that could be related?
- If new alerts are coming, are they linked with the proposed change or not?

### Q4.14 — Cancelling an investigation
- Why would someone stop it? Either the human already found what was wrong and can fix it really quickly before the AI, or the AI is doing something wrong.
- It should have saved what it has done. Everything gets saved side by side.
- If it's doing safe things and stopping won't break anything, save everything, and give everything to the human if the human asks for it.
- Save where it stopped and the context, so if we want to continue later we can feed that context back and it continues from the point where it stopped.

### Q4.15 — Showing the timeline
Every major or minor decision and every step it takes is saved in the timeline, and the timeline is exposed.

## B. Non-Functional Requirements

### Q4.16 — Intake reliability target
- We should have a quick backup. We shouldn't have only one intake service, so it quickly backs up to another intake service.
- If it's down only for a couple of seconds, we can wait.
- If applying the backup is more expensive than waiting, we wait.
- Notify the human as well that this happened.

### Q4.17 — A worker crashes halfway through
- At every step and every decision, the step and the 5 W's and 1 H are saved continuously, in parallel, in a database or another independent place.
- Then the system never loses progress. When another worker comes and picks it up, it has the context.
- We can also make a context file where the context gets added continuously as new information arrives.
- So the new worker gets everything, doesn't lose progress and catches up from that point.

### Q4.18 — PostgreSQL becomes unavailable
- It should continue. There should be two databases where we save our information and our investigation steps: PostgreSQL and another one.
- If PostgreSQL is unavailable, it's also being saved in the other one, so logging continues there. When PostgreSQL is back, a checking step adds anything that's in the second database but not in PostgreSQL.
- For evidence collection and other steps: the steps that don't need PostgreSQL, and don't depend on steps that need it, continue.
- If it's short, like 1–2 minutes, we wait. If it's longer, alert the human.
- When we reach the point where we're doing nothing but waiting, and a human catching up would be faster, hand off everything to the human.

### Q4.19 — Acknowledgement latency
- Measured from the time monitoring detects the incident to the time the platform starts its first step or acknowledges it.
- Bounded with a hard limit. We find the things that can happen normally, without human intervention, and that increase the latency. We do those things intentionally and calculate the maximum latency in those situations.
- If it's increasing only by milliseconds or seconds, extend it a bit and set that as the bound.
- If it reaches something like 10 minutes, call out the human.

### Q4.20 — Maximum execution duration
- It depends on the incident. First classify the incidents into different types.
- For each type, find the minimum time a human takes to fix it, without the AI SRE.
- Divide that by half, or by 0.8, and set it as the hard limit.
- Ultimately the platform should be much faster than humans.

### Q4.21 — Expenditure limits
- It depends on the incident. We can't just take the biggest incident and set the model calls for it, because incidents are small too.
- Classify the incidents, and for each class set a maximum limit: bigger incidents get bigger limits, smaller incidents get limited model calls.
- We have to do experiments to find the maximum and minimum of every case.
- First run it without limits, and when we have a lot of data, find out what hard limit to set.

### Q4.22 — Several incidents at once
- If the inference service on our GPUs is set up efficiently, there's a number of incidents we can handle in parallel. For example 50, not a hard limit.
- Beyond that, a queue mechanism. Incidents in the queue are ranked, and high-priority ones go first.

### Q4.23 — Protecting sensitive information
- A filter. When an incident occurs, a system prepares a copy of the application logs and removes everything sensitive, before the investigation sees anything.
- It's a separate deterministic layer, not the agent itself. The agent only looks at the safe copy.
- We retain the original information in the company's database, so we don't deal with deletion or privacy concerns.

### Q4.24 — Database corrupted
- We can classify the data, for example into the most important data.
- At least we can recover the most important things. We can guarantee that the most important things, like the steps and the reasoning, can be restored.

### Q4.25 — How long a platform failure can be tolerated
- It depends on the timeline. For an e-commerce platform during a festival, they definitely need the platform: if anything happens to the service, it has to work again quickly.
- It also depends on the time of day. There's a time each day when there are a lot of users, and then alerts must be fixed very quickly.
- We try our best that the platform doesn't fail at those times.
- I can't give a hard limit.

### Q4.26 — Performance measurements
- For every incident class, we can have an ideal timeline.
- For example, incidents classified as big, small and medium (just an example; it could be more).
- In each class, each step (investigation, execution, testing and so on) gets a time classification: early, ideal or late. It's different for each step and for each class.
- The values come from data when we run it in a particular organisation.
- If investigations or executions are frequently late and not reaching the ideal, something is definitely wrong with the AI SRE. This helps with maintenance.

### Q4.27 — A degraded dependency
- It should retry. It shouldn't try once and report a failure.
- Each component has its own timeout or retry limit, specifically for it, not one for everything, because we know its nature. It might answer on the third or fourth try, before reaching its maximum.
- Record how many tries it took.
- Notify the human that something is going on: "I fetched it, but I had to try this many times."

## C. Quantifying Requirements

### Q4.28 — API intake p95 latency
- 5 to 10 seconds, a range, not a hard value.
- Rationale: with the evidence it currently has, it should immediately give a direction, the 4 or 5 possible hidden states. That's the response.

### Q4.29 — Event publication p95
- Very small. Ideally milliseconds, but keep 1 second, 2 seconds maximum.
- It's provisional; everything is provisional and has to be tested in different conditions.

### Q4.30 — Maximum model-call duration
- For each incident class, the investigation has different model calls. A different step can take longer.
- So model calls can be classified too: big model calls and small model calls, in investigation and in execution.
- Set the maximum duration per class.
- I won't give an exact number now. Even if Claude gives a number, we'll test it later.

### Q4.31 — Model attempts for malformed output
- If the output stays malformed even after restarting, it should stop.
- It shouldn't repeat the same thing, because it has the context of earlier attempts.
- We can try different prompts.
- The output depends on the input, so we can classify by output too.
- 3 attempts. I don't have a strong reason for it.

### Q4.32 — How long an approval stays valid
- It depends on severity. We have the diagnosis, it passed the tests, and we're waiting for approval.
- Notify according to how severe the incident is. If it's very severe and urgent and nobody replies within some minutes, escalate to a higher level.
- If it's less severe, we can wait hours, maybe a day, so the cost doesn't grow.
- I can't give an exact number.

### Q4.33 — Cumulative token limits
- It depends on the type of investigation and the investigation stage, since different things happen at each stage.
- Set an input and output token limit for each.
- For the maximum, take the worst case and extend it a bit.

### Q4.34 — Maximum concurrent investigations
- 50, as I said before.
- But it depends on how high the peaks are and how big the organisation is.
