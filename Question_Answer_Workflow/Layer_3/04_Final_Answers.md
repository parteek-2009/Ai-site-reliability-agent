# Layer 3 — Final Answers (agreed after review)

These are the agreed answers after I reviewed the AI's recommendations (`03_AI_Answers.md`) against my originals (`02_Original_Answers.md`). They are the input for **Artifact 3 — Incident and Evidence Catalog**.

No owner names are recorded.

### Review decisions
| Q | Decision |
|---|---|
| 3.1 | AI answer approved |
| 3.2–3.5 | My answer and the AI's merged |
| 3.6–3.8 | My answer and the AI's merged |
| 3.9 | My correct points and the AI's merged; my "outside service" and "small number of users" points dropped |
| 3.10–3.15 | My answer and the AI's merged; my incident record from 3.17 moved into 3.15 |
| 3.16 | My answer and the AI's merged; the "when to escalate" part removed |
| 3.17 | AI answer approved |
| 3.18 | AI answer approved; CPU, latency and load dropped |
| 3.19 | My answer and the AI's merged |
| 3.20 | My correct point and the AI's merged; "one error can have multiple causes" moved to 3.27 |
| 3.21 | My answer and the AI's merged |
| 3.22 | AI answer approved; load and CPU dropped |
| 3.23 | My answer and the AI's merged |
| 3.24 | AI answer approved |
| 3.25 | My answer and the AI's merged; big-job ranking dropped |
| 3.26–3.29 | My answer and the AI's merged |
| 3.30 | AI answer approved, with standard names kept |
| 3.31–3.35 | My answer and the AI's merged |
| 3.36 | My answer and the AI's merged; the wait limit is minutes, not days |
| 3.37 | My answer and the AI's merged |

---

## A. Software Systems

### Q3.1 A user opens an application, but nothing appears on the screen. Trace the journey of their request through the underlying software components.
The request makes a round trip, and a blank screen means it broke somewhere on the way:
1. **Device/browser:** the user opens the app.
2. **DNS:** the app's name is turned into a server address.
3. **Network:** the request travels over the internet.
4. **Load balancer:** spreads requests across several copies of the app.
5. **Web/app server:** runs the application code.
6. **Application code:** reads its config and does the work.
7. **Database / cache / other services:** where the app gets its data.
8. **Response back:** the same path in reverse.
9. **Browser renders:** draws the page using HTML, CSS and JavaScript.

A blank screen can come from any one of these, for example:
- DNS fails
- the server is down
- the app returns an error (like the HTTP 500 in the reference scenario)
- the front end crashes, so the page loads but draws nothing

### Q3.2 A web application receives thousands of simultaneous requests. Which responsibilities must the application components perform to process these requests?
The core responsibility is load handling:
- **Spread the load:** a load balancer sends requests across several copies of the app.
- **Handle many at once:** multiple workers or threads, so one slow request doesn't block the rest.
- **Check each request:** read it, validate it, and check who is asking.
- **Do the work:** run the business logic.
- **Share limited resources carefully:** a fixed pool of database connections, and caching for repeated data.
- **Protect itself:** timeouts, rate limits, and pushing heavy work into background jobs.
- **Record what happened:** logs and metrics for every request.
- **Return a response:** success or a clear error.

### Q3.3 A user sends an HTTP request, but the application returns an error. What happens between receiving the request and returning the response?
The request comes in, the information gets passed along a pipeline, and a response is returned:
1. **Receive:** the server accepts the request.
2. **Route:** pick the code that handles this URL.
3. **Middleware:** check login, read the body, and so on.
4. **Handler:** run the logic, read config, call the database or other services.
5. **Something fails:** an exception is raised.
6. **Error handler:** catches it and picks a status code. **4xx** means the client sent something wrong; **5xx** means the server failed.
7. **Log:** the error is written to the logs.
8. **Respond:** the error goes back to the user.

In the reference scenario, step 4 reads the changed config value, it's wrong, an exception is raised, and the user gets a **500**.

### Q3.4 An application needs to receive requests from external clients. What component should expose the communication interface?
The **API layer**, meaning the HTTP endpoints served by the web server. In bigger setups an **API gateway** or load balancer sits in front of it as the single public door. It handles things like security and rate limits, then passes requests inside.

### Q3.5 An application needs to persist customer information even after restarting. What component should manage that information?
The **database**. When customer information is received, it's saved straight into the database, which is persistent storage on disk that runs separately from the app. The app's own memory is wiped on every restart, so it can't hold anything that must survive. Backups keep the data safe even if the database itself fails.

### Q3.6 An engineer introduces a new version of an application. What sequence of operations takes place when that version is deployed?
1. The code change is reviewed and merged.
2. **Build:** package the app.
3. **Automated tests.**
4. **Config:** set for the target environment.
5. **Deploy:** roll it out, often gradually (a few servers first, then all).
6. **Health checks:** new copies must report healthy before they get traffic.
7. **Shift traffic** to the new version.
8. **Record the deployment:** what, when, who, which version.
9. **Check that everything works smoothly.** If an error comes right after the deployment, quickly roll back. If the error goes away after the rollback, the update had the problem.
10. **Monitor for a certain period**, even if no error comes straight away. If anything happens in that period, investigate it.

### Q3.7 An application behaves differently after an environment variable changes, even though its source code remains identical. How would you distinguish the impact of configuration from the impact of application code?
Both can do big or small damage. One wrong line of code, even a syntax error, can bring the whole app down. A config value can be small or large: changing a large setting can turn off the whole app, while a small one may only cause a little error. So the size of the damage doesn't tell you which one it was. To tell them apart:
- **Compare versions:** if the code version (the build) is the same before and after and only config changed, the change is config.
- **Diff the config:** see exactly which values changed.
- **Read the error:** check whether it names that config key, or the code that reads it.
- **Test in a sandbox:** run the same code with the old config. If the problem goes away, it was config. Run the new code with the old config. If the problem stays, it was code.

### Q3.8 A deployment introduces a regression and causes previously working functionality to fail. How would you investigate and isolate the change responsible?
1. **Check the timeline first.** If the error comes very soon after the deployment, that's a strong signal, but it's not enough to conclude. More evidence is needed from the sources.
2. **Quickly test the rollback in the sandbox.** If the error goes away, the deployment is confirmed as the cause very early.
3. **Restore first, fix later.** Roll back the original application (with human approval) so users are fine again.
4. **Isolate the exact change:**
   - list everything the deployment changed (code diff and config diff)
   - match the error to the changes (the stack trace or the config key it mentions)
   - if it's still unclear, undo the changes one at a time in the sandbox, or split them in halves, until the failure disappears
   - confirm by putting that one change back: the failure returns
5. Find what was wrong, write the fix, test it, and deploy again.

---

## B. Incident Management

### Q3.9 A production application suddenly stops responding to users. What conditions would cause the engineering team to declare and track this situation as an incident?
- **Users are affected:** a problem in the site or software affects many users. Even a small number of users counts if it hits a critical path, like payments, or a whole group, like one region.
- **It doesn't fix itself soon**, and someone has to act on it.
- **Something we did caused it**, so it's in our control and our responsibility.
- **It's costing money.**
- **An outside service caused it, but users can't use our app.** It's still our incident. We can't fix their service, but we still track it, reduce the damage (switch to a backup, show a clear message) and tell people.

Simple rule: declare an incident when **real users or money are being hurt, it needs action, and it won't fix itself.** Decide based on user impact, not on who caused it.

### Q3.10 The application is technically running, but 40% of requests are failing. How should the engineering team distinguish this from a complete outage?
A complete outage means 100% of requests fail. At 40%, the application is responding, but not every time. It hasn't completely shut off, so this is a **partial outage** (degraded service). To understand it, find out **which 40%**:
- **All users some of the time, or some users all of the time?**
- **One endpoint or all of them?** For example, only checkout failing.
- **One server copy or all of them?** If 2 of 5 copies are broken, about 40% of requests fail.

The answer usually points straight at the cause.

### Q3.11 An application remains available, but its response time increases from 100 ms to 8 seconds. How should the engineering team characterize this situation?
It's **latency degradation**: the service is up but degraded. It's a big jump, **80 times** slower. At 8 seconds many users and other services give up (timeouts), so in practice it starts to behave like errors. Also check whether **all** requests are slow or only some; the typical time and the slowest 1% tell different stories.

How urgent it is depends on money and alternatives:
- **Not urgent:** the slow part rarely gets opened, doesn't drive much revenue, and users have another way to do the same thing in the app.
- **Urgent:** it drives revenue and users have no alternative in the app, so they have to go to another platform.

Example: in a payment app, checking the balance has alternatives, but making a payment doesn't.

### Q3.12 Engineers have collected logs, traces and deployment information but have not yet identified the underlying cause. What investigation process should they follow?
Investigation means turning evidence into a proven cause:
1. **Take a direction from the alert.** Don't search the whole codebase.
2. **Build a timeline:** when it started and what happened just before (deploys, config changes, traffic spikes).
3. **Narrow the scope:** which service, endpoint, server copy or users. Where does it fail, and where doesn't it?
4. **What changed?** Most incidents follow a change.
5. **Form hypotheses:** compare the available evidence with history to find the possible causes, and rank them by how likely they are.
6. **Check the most probable one first:** go to that service, code or component. If the cause isn't there, do the same for the second, then the third. There can be more than one cause.
7. **Test each hypothesis against evidence:** look for what supports it and what contradicts it. One strong contradiction rules a hypothesis out.
8. **Confirm:** reproduce it in a sandbox, or show that undoing the cause removes the problem.

If nothing in history matches, it's a **new kind of failure**, which brings in a human. Writing the fix comes after this.

### Q3.13 Engineers identify the cause of an incident but still need to restore normal service. What actions could resolve the problem?
It depends on the cause. The key idea is **restore first, fix properly later**. Ways to restore:
- **Roll back** the deployment to the previous version, or roll back only the config value.
- **Turn off a feature flag**, if the new code sits behind one.
- **Restart** stuck copies.
- **Add capacity** if it's overload.
- **Switch to a backup or another region.**

Then take the new deployment's changes, write the fix, test it in the safe copy, and deploy again. Monitor for a certain period to check that the same error, or another one caused by the change, doesn't come back. Every production action needs human approval.

### Q3.14 A new deployment causes failures across the application. How could the engineering team return to a previously working version?
**Roll back:**
- **Redeploy the previous version:** its package is kept, so this is fast.
- **Switch traffic back:** if the old version is still running alongside, just point traffic back to it.
- **Revert the config** too, if config changed.

The new deployment's changes are saved in version control, so nothing is lost. After the rollback:
1. write the fix for those changes
2. test it in the sandbox
3. deploy again
4. monitor

Watch out for **database changes**: they may not undo cleanly. If the new version changed the data structure, rolling back the code alone can break things. So a rollback must be checked, not assumed.

### Q3.15 An incident passes through several operational stages, from detection to closure. How would you define and track this lifecycle?
| # | Stage | What happens |
|---|---|---|
| ① | **Detected** | The alert arrives |
| ② | **Triaged** | Noise or actionable, grouped (many alerts from one cause), priority set |
| ③ | **Notified** | Owner and on-call told; initial message to the engineer |
| ④ | **Investigating** | Evidence snapshot, timeline, hypotheses |
| ⑤ | **Diagnosed** | Cause supported by evidence |
| ⑥ | **Fix testing** | Tested in the safe copy; if it fails, loop back with the failure context |
| ⑦ | **Awaiting approval** | The human sees everything cleanly with evidence |
| ⑧ | **Mitigating** | The approved change is applied |
| ⑨ | **Verifying** | Recovery checked on the live service |
| ⑩ | **Resolved** | Users are fine |
| ⑪ | **Closed** | The record is complete and the learnings are saved |

Any stage can also go to **Escalated / Handed off**.

**Tracking:**
- Each incident has an incident log (an incident folder in the database) with two parts:
  - **About the error:** what happened, why and how.
  - **About the steps taken:** every step, with the **5 W's and 1 H** for each: what was done, why, when, who and how. Other engineers can use it later.
- Each incident stores its **current stage**, plus a **history of every stage change** (from, to, when, why), so the data of previous stages is never lost.

### Q3.16 An incident cannot be resolved by the first engineer who investigates it. How should responsibility move to another engineer or team?
- The first engineer passes on **all of their data**: every step they did, how they did it, what didn't work, and **why they stopped**, from the 5 W's and 1 H record. Then the next engineer doesn't repeat the same steps or waste time, and can spot anything that went wrong.
- **Current state:** what's still broken, which hypotheses are ruled out, and which are still open.
- **Explicit acceptance:** responsibility moves only when the next person **confirms they've taken it**. Until then, the first engineer still owns it, so the incident never sits with nobody.

---

## C. Observability

### Q3.17 Engineers need to understand what happened inside an application after an error occurred. What information should the application record about individual events?
The 5 W's and 1 H map onto what a good log entry holds:

| W/H | Field in the log |
|---|---|
| **When** | Timestamp |
| **What** | Event message, severity level (info / warning / error) |
| **Where** | Service name, version, server, function |
| **Who** | Request ID / trace ID, user or customer ID (masked) |
| **Why** | Error type, stack trace |
| **How** | Context: endpoint, inputs, config version, duration |

Write logs in a **structured** format (fields, not free text) so they can be searched. Never log passwords, secrets or personal data.

### Q3.18 Management wants to know how many requests failed during the previous hour. What numerical measurements should the application expose?
- **Total request count:** a counter that only goes up.
- **Failed request count:** split by status code (500, 503…) and endpoint.
- **Error rate** = failed ÷ total. This gives the "out of how many".

With counters stored over time, "how many failed in the last hour" becomes a simple query.

### Q3.19 A request passes through five different services, and the final service returns an error. How could engineers reconstruct the journey of that request?
For each service and each step, record the information for that request: what happened, when, how and why. To join those records together, use **distributed tracing**:
- The first service gives the request a unique **trace ID**.
- Every service passes that ID to the next one (in the request headers).
- Each service records a **span**: service name, operation, start and end time, success or error, and which span called it.

Put all spans with the same trace ID together and engineers can easily reconstruct the journey: which service was slow, and exactly where it failed. Logs that carry the same trace ID can be joined too.

### Q3.20 Engineers have application logs but cannot determine how frequently a failure occurs. Why are logs alone insufficient?
Logs show what failed and where, with limited information about each error. They're weak for frequency because:
- **Logs are single events, not counts.** You'd have to count millions of lines.
- **No total:** logs rarely record every successful request, so you can't get "out of how many".
- **Gaps:** logs are often sampled, dropped or rotated away under load, so the count is wrong exactly when it matters.

That's why **metrics** exist: counters and rates over time.

### Q3.21 Users complain that the application is slow, but the engineering team has no measurement of response duration. Which metric should be collected?
**Latency (request duration)**: how quickly the response comes. Collect it in two places:
- **User side:** the time between clicking something and the response appearing. For example, in a payment app, clicking and the window appearing. This includes network and page drawing.
- **Server side:** how long the app takes to handle each request, per endpoint.

Store it as a **distribution, not an average**:
- the typical request (p50)
- the slow ones (p95)
- the worst 1% (p99)

An average hides the users who wait 8 seconds.

### Q3.22 An application suddenly starts returning errors for 30% of requests. Which measurements would help establish the severity of the problem?
Severity means impact on users and the business:
- **Error rate and its trend:** stable at 30% or climbing?
- **How many users and requests are affected**, not only the percentage. 30% at night is very different from 30% at peak.
- **Which endpoints:** 30% of payments is far worse than 30% of profile pictures.
- **Duration:** how long it has been happening.
- **Business numbers:** orders or payments per minute dropping.

### Q3.23 A service becomes unavailable because its CPU is saturated. Which resource measurements would help identify this condition?
- **CPU utilisation %** per server copy, not only the average across all of them, and **how often it touches 100%**.
- **Saturation:** CPU can't go past 100%, but the load can. Measure how much work is waiting in line for the CPU (the run queue or load average).
- **Throttling:** if the app has a CPU limit, how often it's being held back.
- **Which time of the day it happens.**
- **Effects:** latency rising, timeouts, requests piling up.
- **Memory and disk:** to rule them out.

### Q3.24 An application starts crashing because it consumes increasing amounts of memory. Which measurements would help diagnose this behavior?
- **Memory used per process over time:** a line that keeps climbing and never drops is the classic sign of a **memory leak**.
- **The memory limit**, and how close usage gets to it.
- **Crash and restart count**, especially **out-of-memory kills** (the system killing the process).
- **Garbage collection activity:** the runtime working harder and harder to free memory.
- **Correlation:** did it start after a deployment, or does it follow traffic?

### Q3.25 A background processing system accumulates thousands of pending jobs. How would engineers measure and detect this accumulation?
First find what a normal amount of pending jobs is. Take the highest number from normal times (no incident) and increase it a bit. If pending jobs pass that number, raise an alert. Measure:
- **Queue depth:** the number of pending jobs.
- **Age of the oldest job:** often the better alert. 1,000 jobs might be fine, but a job waiting for 2 hours is not.
- **Jobs coming in vs jobs finishing per minute:** if more come in than finish, the queue only grows.
- **Workers:** how many are running, and whether they're busy or stuck.
- **Failed and retried jobs:** failures that keep retrying can flood the queue.

### Q3.26 A failure begins immediately after a deployment. What deployment information should be available to correlate changes with incidents?
The deployment history, with the 5 W's and 1 H for every deployment:
- **What:** the version (commit), the code diff and the **config changes**.
- **When:** the timeline, meaning start and finish time. A gradual rollout can take 30 minutes.
- **Where:** which service, which environment, which server copies (all, or only some so far).
- **Who:** who or what triggered it.
- **How:** the rollout method (all at once or gradual) and whether it succeeded.
- **Previous version:** what to roll back to.

Also keep **config and feature-flag changes made outside deployments**, because those cause incidents too.

### Q3.27 A deployment happens at exactly the same time that error rates increase. Why is this insufficient by itself to prove that the deployment caused the incident?
The timing is a strong signal, but you can't conclude from it alone, because **happening at the same time is not causing**:
- **Coincidence:** busy systems deploy many times a day, so some deploy will always be close to any failure.
- **Other things changed at the same time:** a traffic spike, an outside service failing, a scheduled job, another change.
- **It may touch something unrelated:** the deploy went to service X but errors are in service Y.
- **One error can have multiple causes.**

To prove it, the errors must point to the changed code or config, and undoing the change must fix it. Timing is a hint, not proof.

---

## D. Operational Tooling

### Q3.28 An engineering team needs to collect numerical measurements from its applications and expose them for querying. Which responsibilities should its metrics collection system perform?
- **Collect accurately**, from every app, on a regular timeline (a fixed interval).
- **Collect enough metrics** to see whether the platform is behaving normally.
- **Label** each number: which service, endpoint, server and status code.
- **Store** it over time, for a set period.
- **Query:** "error rate per endpoint over the last hour", including adding up, averaging and rates over time windows.
- **Alert** when a number crosses a threshold.
- **Stay reliable and fast**, even with a huge number of series. It must not fall over during the incident it's supposed to show.

### Q3.29 Engineers want to visualize service health, error rates and resource consumption. Which capabilities should their monitoring dashboard provide?
- **An overview per service:** the four key signals:
  - traffic
  - errors
  - latency
  - saturation
- **Show an error with enough information**, like links from a graph to its logs and traces.
- **Alerts:** when something is off, like error rates going too high, with proper rules about when to send the alert.
- **A time range picker**, plus comparison with normal (last week, the same hour).
- **Drill down:** service, then endpoint, then server copy.
- **Deployment markers on the graphs:** a deploy line visible right where errors jump.
- **Integration with the AI SRE:** read-only access to the same data.

### Q3.30 An organization operates multiple services and needs to reconstruct request journeys across them. Which instrumentation and telemetry standards would support this?
Every service should record the W's and H for each step, and the standards make every service record it **in the same shape**, so the pieces join up:
- **OpenTelemetry:** the open standard, with libraries for most languages, for producing traces, metrics and logs in one common format. It works with many backends, so there's no lock-in to one vendor.
- **W3C Trace Context:** the standard header that carries the trace ID from service to service.
- **Instrumentation:** automatic (the library records incoming and outgoing calls on its own) plus manual (engineers add spans for important steps).

**Every service must take part.** One service that doesn't pass the trace ID along breaks the chain.

### Q3.31 The organization already uses an external error-tracking platform. How should the AI SRE platform consume information from it?
Integrate with it through its **API, read-only**:
- **No delay:** subscribe to its notifications (webhooks), so new errors come instantly and noise filtering can start straight away. Use the API to pull the details.
- **What to take:**
  - the error group
  - how many times it happened
  - the timeline (first and last seen)
  - the stack trace
  - the **release version** (links straight to the deployment)
  - affected users
  - a link back
- **Reuse its grouping:** it already groups duplicate errors, so don't redo that work.
- **The integration shouldn't fail the investigation:** if the platform is down or slow, continue with the other sources and record the gap.

### Q3.32 The AI SRE platform needs information from several operational tools without directly depending on their internal implementations. How should this integration be designed?
The AI SRE only needs the result each tool produces, never its code or internals. So use **connectors (adapters)**:
- Each tool gets one connector that talks to its public API and **translates** its data into **one common internal format**: alert, log, metric, trace, deployment, error event.
- The rest of the platform only knows the common format, never the tool.
- To change a tool, change only its connector (only the brand changes).
- Every connector is read-only, has timeouts, and fails safely without breaking the others.

---

## E. Practical Scenarios

### Q3.33 For each incident, which information should the platform collect before proposing a diagnosis?
All three incidents need logs, metrics, the deployment history (what changed in the latest deployment), past incident history (how frequent the error is and its usual causes), and other sources. Per incident:

| | Incident A: config regression | Incident B: code regression | Incident C: insufficient evidence |
|---|---|---|---|
| Alert | 500s, error rate, start time | Failing feature/endpoint, start time | Whatever alert exists |
| Deployment | **Config diff**: which value changed, old → new | **Code diff**: which files/functions changed | Recent changes, if any are recorded |
| Logs | Errors naming the config key | Stack trace pointing to changed code | Partial, or missing |
| Metrics | Error rate before and after the deploy | Error rate for the affected endpoint | Partial |
| Traces | Where in the request it fails | Which call fails | Missing |
| History | Similar past config incidents | Similar past code incidents | Similar symptoms |
| **Plus** | Service owner and context | Service owner and context | **A list of exactly what's missing** |

Once enough evidence is collected, work out the **probability** of each cause, choose the most likely, and diagnose it. Then check whether the fix solved the problem.

For Incident C, the most important output is recognising that the evidence isn't enough: **don't guess**.

### Q3.34 A hypothesis suggests that a recent deployment caused the incident. Which observations would strengthen this hypothesis?
- **A very short time** between the deployment and the error (1–2 minutes).
- **History:** in the past, this same incident usually came from deployments.
- **Linkage:** the deployment's changes link to the error (the stack trace or config key matches what changed).
- **Only the new version fails:** during a gradual rollout, the new copies error and the old copies are fine.
- **It was normal before:** the error rate was flat before the deploy.
- **No other changes in that window.**
- **Undoing it fixes it:** a rollback in the sandbox removes the error. This is the strongest of all.

### Q3.35 The deployment happened immediately before the incident, but the application logs show an unrelated database connection failure. Which observations would contradict the original hypothesis?
- **History:** in the past, incidents like this were caused by something other than deployments.
- **No linkage:** the deployment's changes don't link to the error.
- **The database errors started before the deploy.**
- **Services that weren't deployed also fail** with the same database errors.
- **The database itself shows the problem:** it's down, out of connections, or under maintenance.
- **The old version fails too:** a rollback in the sandbox doesn't help.
- **The deployment didn't touch anything database-related.**

Check that the failure is really "unrelated" first. A deployment can **cause** a database connection failure, for example if the config change was the database address or the connection pool size. So look at the config diff before accepting it.

### Q3.36 The monitoring provider becomes unavailable during the investigation. How should the platform proceed?
- **Continue with what's already saved:** the information fetched from monitoring was saved in the evidence snapshot.
- **Use other sources:** logs read directly, the error tracker, health checks. Mark conclusions as **lower confidence** because monitoring is missing.
- **If information that only monitoring can give is needed later**, first retry, then wait if the wait is short.
- **The wait limit is minutes, not days.** It's tied to the investigation time limit and the priority. A P0 can't wait.
- **If the wait is longer, hand off everything to the human:** all collected information, the history, and both parts of the incident record (the error part and the steps part, with the 5 W's and 1 H).
- **Tell the humans monitoring is down.** That's a problem in itself.
- **Recovery can't be confirmed without monitoring.** The result is "can't tell", never "recovered".

### Q3.37 An investigation has exhausted its evidence sources but still cannot establish a root cause. Under which conditions should it stop and escalate?
Stop and escalate when:
1. **All sources are checked** and no cause is supported by enough evidence.
2. **Two or more causes are equally likely** and nothing separates them.
3. **There's strong contradicting evidence** that can't be explained.
4. **Crucial information is missing.** Ask the human first: they can provide it, or pause the investigation, find it, and then give it to the AI SRE. If they don't have it either, hand off.
5. **The time limit or budget limit is hit**, even after a lot of evidence checking.
6. **Severity is high with ongoing user impact.** Escalate **early**, in parallel; don't wait to run out of sources.

On escalation, propose **no change**, record the gap, and hand off everything to the human: all the steps, **why it stopped**, and everything collected, with both parts of the incident record.
