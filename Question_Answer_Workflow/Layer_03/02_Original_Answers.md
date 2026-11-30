# Layer 3 — Original Answers (without AI)

Source: `Transcripts/Layer_03.md`.

These are my own answers, before any AI review. The wording is only cleaned up from the spoken transcript. No AI suggestions are added here.

Author: Parteek.

---

## A. Software Systems

### Q3.1 — The journey of a request
I don't know about this one. I'm not a software engineer. The underlying components could be something like the front end not appearing when you open it.

### Q3.2 — Thousands of simultaneous requests
Load handling, or something like that. I don't know a lot about this one.

### Q3.3 — Between the request and the response
An HTTP request means requesting something, and returning means returning it. In between, the information passes: the request comes in, we know we have to pass this information, that information gets passed to the response pipeline or something, and then the response is returned.

### Q3.4 — Who exposes the communication interface
An API or something. I don't have much idea about this one.

### Q3.5 — Keeping customer information after a restart
The database. When we receive the customer information, we save it directly into the database.

### Q3.6 — What happens when a new version is deployed
First of all, after the deployment we check that everything is working smoothly or not. If an error comes immediately after deploying, we quickly roll back. If the error is fixed after the rollback, it means the update had the problem. If the error doesn't come straight away, we still monitor it for a certain period of time, and if anything happens in that period, we investigate.

### Q3.7 — Configuration vs code
Configuration is a setting. If even one single line of code gets disrupted, even a syntax error, the whole application can fall, at least in most cases. A configuration value can be small or large. If a large setting gets changed, it can turn off the whole app as well, but it can also be as small as a little error.

### Q3.8 — Isolating the change that caused a regression
- First I check the timeline. If the error comes very early after the deployment, it's a strong signal that the deployment introduced the error. But we won't just conclude that from it. We need more evidence, so we investigate through our sources, and then we test it.
- An idea: if it happened even just one minute after the deployment, can't we quickly roll back in the sandbox itself, without any investigation, and test the rollback? If the rollback works, maybe we found the cause very early.
- I don't know whether, after a deployment, we have to keep that deployment and fix it, or roll it back.
- Maybe: quickly check the rollback of the deployment in the sandbox first. When we find the cause, roll back our original application, check what was wrong in the deployment, test, and then do the deployment again.

## B. Incident Management

### Q3.9 — When it becomes an incident
- How many users are affected. If the problem is in the site or the software, it affects all the users. If it's affecting a very small number of users, it's probably the users' problem, or an edge case some users faced.
- If the problem is in our site, it's obviously an incident.
- If it doesn't get fixed soon by itself and we have to act on it, it's an incident.
- If we did something that caused this situation, it's in our control and our responsibility, so we declare it an incident.
- If it's something we can't control, like an outside service, we can't handle it.
- If it's costing money.

### Q3.10 — 40% failing vs a complete outage
A complete outage means 100% of requests are failing. If 40% of requests are failing, the application is responding, but not every time. So it's not a complete outage that completely shut off the site. The application is responding, but not every time.

### Q3.11 — 100 ms to 8 seconds
- It's a latency increase, a lot of latency. It's a big, big jump, so it's serious and very urgent.
- Describe it as a latency increase and classify it as urgent, but it depends.
- If it's costing a lot of money in that response time, it's urgent.
- If the slow part is a component that rarely gets opened, doesn't drive a lot of revenue, and users can do the same thing in an alternative way in the application itself, it's not urgent.
- If it drives revenue and users have no alternative way in that application, they have no choice: they have to go to another platform to do the same task. Then it's urgent.
- Example: in a payment app, there are alternative ways to check how much balance we have. But if a user needs to make a payment and it's not working, they don't have an alternative way in that application, so they have to go to another application.

### Q3.12 — The investigation process
- First of all, get some direction from the alert itself, from the monitoring platform. We don't search the whole codebase first. We need a direction for what the causes can be.
- Compare the available evidence to the history and find the possible causes.
- See which is the most probable one, go to that service, code or component, and investigate it. If the problem is not there, do the same for the second one, and the same for the third one.
- There can be multiple causes, for example two problems, so we have to check them.
- There can be some linkage, like linkage between microservices.
- It may be a new cause that isn't in the history; we find that out from testing whether it works or not.
- Claude, tell me what "further investigation" actually means: what are we investigating? After the investigation, do we find the cause, go to that component or check the code, then write the fix and test it?

### Q3.13 — Restoring normal service
It depends on the cause. If the cause is a recent deployment, we can quickly roll back. First, roll back the deployment to the previous version, so it starts working perfectly. Then take the new deployment's changes and write the fixes for what was wrong there. When the fix is written and tested, so the error shouldn't come next time, deploy it again. After deploying, monitor it for a particular amount of time to see whether the same error, another error caused by it, or anything wrong comes.

### Q3.14 — Returning to a previously working version
I think it's a rollback. I don't have a background in DevOps, but there should be a rollback. First we save the changes we made for the new deployment, then we do the rollback. Then we write the fix for those changes, test it in the sandbox or something like that, and monitor again. The same thing I said before.

### Q3.15 — The incident lifecycle
- **Stages:** detection, then checking whether it's noise or not, then grouping (if multiple alerts come from one cause), then starting the investigation, writing the fix, testing it, and human approval. If something doesn't pass, we know from the previous stages what we have to do. (Claude should also check the previous artifacts, because I'm not saying the complete lifecycle we defined before.)
- **Names:** Claude, give the stages good names.
- **Tracking:** we can have an incident log, like an incident folder in the database. In it we track our incidents, with the different stages, and in each stage we define each and every step. For each step we write what we did, why we did it, when we did it, who did it and how we did it: the five W's and one H. We save this for each incident and every single step in detail, for other engineers in the future if they want it.
- **Track by status:** keep the current state the incident is in. Ideally it should also have the data of the previous states.

### Q3.16 — Moving responsibility to another engineer
First, the engineer says that they can't solve it. Then they give all the steps they did, what didn't work, how they did it: every single thing they did. That's the information we save (what, why, how, every single thing) in the notebook. The engineer who was investigating should have that information so they can pass it to another engineer, and the other engineer doesn't repeat the same mistake or waste their time doing the same thing. If something they did was wrong, the next engineer can check it. Also the why: why they stopped, and every single thing about it.

## C. Observability

### Q3.17 — What to record about individual events
The five W's and one H: what happened, why it happened, how it happened, when it happened, every single thing. An incident can have two parts:
- **About the error:** what happened, why and how, with the five W's and one H. This is the information about the error and the alert.
- **About what the AI SRE did:** our steps for that error, and why we did them, with the five W's and one H for every single thing we did.

So for one incident there are two parts.

### Q3.18 — How many requests failed in the last hour
First, that number: how many requests. Then the measurements can be CPU usage, latency, and load, if there's some numerical representation of load. That error notebook can count these metrics as well.

### Q3.19 — Reconstructing the journey across five services
Most of the time the request going through the application will be deterministic. The AI SRE will show the journey. First of all, what happened in each service, how it happened, when it happened, the things I said before. For each service and each step, we keep this log, this information, for that request. After seeing that, engineers can easily reconstruct the journey of that request: how, what, when and why it happened.

### Q3.20 — Why logs alone aren't enough
Logs just show what failed and where, with very limited information about the error. We need a lot of things besides the logs: where it happened, how frequently it happened, the history, the codebase, the deployment history and other things, to determine what actually happened and what the cause is. One error can be caused by multiple causes. We have the error, but not enough information to track down a particular cause.

### Q3.21 — Measuring response duration
Latency: the latency of returning the response. The time between clicking and the response coming. Let's say I'm using a payment app and I click on something, and a window should appear. The time it takes to appear after I click should be collected.

### Q3.22 — Severity of 30% errors
It means there are some requests it can't handle, so the load can be a lot. How much load and how many requests. Latency, first of all, and load. Let's say our app can handle 1,000 users and there are 800 users now, but it's still failing. Maybe the load that was divided across 1,000 users got concentrated somewhere. I'm only guessing here, since I have no background in this. Also CPU, usage and all of those things.

### Q3.23 — CPU saturation
- CPU usage, and maybe the memory of that CPU, disk.
- Latency of one request.
- How much the CPU is getting used, and how frequently it touches 100%.
- It has a limit of 100%, but the load can go even beyond 100%, so it can't fulfil everything. How frequently that happens.
- Which time of the day it happens.

### Q3.24 — Memory growing until crash
Not answered.

### Q3.25 — Thousands of pending jobs
First, we need to know how much accumulation of background jobs is normal. If it passes that normal range, we can detect the accumulation. In normal times, when there was no incident, calculate the highest number, then increase that number by a bit more. If the pending jobs pass that number, we detect the accumulation and get the alert that something is wrong. Engineers measure it by number. Some jobs will be big and some small; the big ones could be first in the queue, ranked.

### Q3.26 — Deployment information to correlate
Deployment history, what changed, and the timeline. I don't know a lot about deployment, so Claude can extend it and I'll learn from that.

### Q3.27 — Why timing alone isn't proof
Not answered directly here.

## D. Operational Tooling

### Q3.28 — The metrics collection system's responsibilities
Collecting, obviously. It should collect the metrics accurately, first of all. It should have a timeline for collecting. And there should be enough metrics.

### Q3.29 — The monitoring dashboard's capabilities
- If there's an error or incident, it should show it with enough information, like the logs.
- It should be able to get integrated with our AI SRE, and we make sure it happens.
- Enough metrics should be collected.
- If something is off, like the error rates going too high, it should give us the alert.
- It should have proper information about when to send the alert.

### Q3.30 — Instrumentation and telemetry standards
I can't get anything into my mind for this. I feel like I've already answered it: it should record all the W's and H. Claude should answer this one.

### Q3.31 — Consuming from an external error-tracking platform
Basically we need to integrate it, through an API or something. If an error occurs, know what information it can give about the error, and the AI SRE extracts that information, with the timeline and everything. It should not fail. The integration should be such that when an error occurs, the evidence, the filtering and the noise check happen very soon. It shouldn't delay a lot.

### Q3.32 — Integrating without depending on internals
The AI SRE needs the information that each platform produces. We don't need to get into its code. We just need the result, and enough information. We won't go into the internals. It will just be a connector-type thing.

## E. Practical Scenarios

### Q3.33 — What to collect before a diagnosis
- Logs and metrics, and the deployment history: what changed in the latest deployment, and its history.
- The past history of the incidents: how frequent the error is, and its usual causes.
- Other sources as well.
- Then the probability: once enough evidence is collected, find the probability of each cause, choose the most likely cause, and do the diagnosis on that cause. Then see whether it fixed the problem or not.

### Q3.34 — What strengthens the deployment hypothesis
1. The timeline: the deployment happens and the error comes immediately, after 1 or 2 minutes. A very short timeline strengthens the hypothesis.
2. History: in the past, this particular incident usually came from deployments, when engineers did the diagnosis.
3. Linkage: when we look at the deployment's changes, those changes link to the error.

### Q3.35 — What contradicts it
The same things as before. Check the history: when that incident happened in the past, what was the cause? If the cause was not the deployment but another thing, then the deployment may not be the cause. And the linkage, the same way.

### Q3.36 — The monitoring provider goes down
- During the investigation, the monitoring provider already gave us the information we need, and we should be able to save that information. So we have it, and we continue.
- If more information is needed that only the monitoring provider gives, and it comes later, we first retry, and if the wait is short, we wait.
- First we see what "unavailable" means. If it's unavailable for a long time, like 2, 3 or 4 days, and the information is crucial for the diagnosis and the test, we hand off everything to the human: all the information we collected, the history, and both notebooks (the alert one and our steps one, with the five W's and one H).
- This only applies when the needed information comes from the monitoring provider later, and we can't collect it before.

### Q3.37 — When to stop and escalate
- If our platform worked the way we wanted, but after all the evidence it still can't find the root cause.
- If there are no more evidence sources and there's crucial information we can't find, ask the human.
- The human can say whether they can provide it shortly, or they can pause the investigation, find that crucial piece of information, and give it to the AI SRE.
- If the human doesn't have the information either, hand off everything to the human: all the steps, why it stopped, and all the information collected.
- There's also a time limit for the investigation. If it gets very late, even after a lot of evidence checking, and the time limit is hit, it should stop and escalate, with all the reasons.
