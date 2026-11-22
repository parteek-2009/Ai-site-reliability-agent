# Layer 3 — AI Answers (review, challenges and recommendations)

Reviewer: Claude (Anthropic).
Input: my original answers (`02_Original_Answers.md`), Artifact 1 (`Artifacts/Artifact_01_Product_Requirements_Document.md`) and Artifact 2 (`Artifacts/Artifact_02_Scope_and_Constraints_Document.md`).

For each question there is a review of the original answer, then a recommended answer.

This is the AI's first review, **before** my feedback. The agreed version is in `04_Final_Answers.md`.

**Layer focus kept in mind:** how software fails and how engineers investigate it. Several original answers drift into how the AI SRE would do it; those ideas are kept and placed where they fit, but the recommended answers describe the domain first.

---

## A. Software Systems

### Q3.1 The journey of a request
**Review:** Not answered, apart from a guess about the front end. That guess is one of the real causes.

**Recommended:** The request makes a round trip, and a blank screen means it broke somewhere on the way:
1. **Device/browser:** the user opens the app.
2. **DNS:** the app's name is turned into a server address.
3. **Network:** the request travels over the internet.
4. **Load balancer:** spreads requests across several copies of the app.
5. **Web/app server:** runs the application code.
6. **Application code:** reads its config and does the work.
7. **Database / cache / other services:** where the app gets its data.
8. **Response back:** the same path in reverse.
9. **Browser renders:** draws the page using HTML, CSS and JavaScript.

A blank screen can come from any one of these: DNS fails, the server is down, the app returns an error (like the HTTP 500), or a front-end script crashes, so the page loads but draws nothing.

### Q3.2 Thousands of simultaneous requests
**Review:** Load handling is the core. It needs breaking down.

**Recommended:**
- **Spread the load:** a load balancer sends requests across several copies of the app.
- **Handle many at once:** multiple workers or threads, so one slow request doesn't block the rest.
- **Check each request:** read it, validate it, and check who is asking (authentication).
- **Do the work:** run the business logic.
- **Share limited resources carefully:** a fixed pool of database connections, and caching for repeated data.
- **Protect itself:** timeouts, rate limits, and pushing heavy work into background jobs.
- **Record what happened:** logs and metrics for every request.
- **Return a response:** success or a clear error.

### Q3.3 Between the request and the response
**Review:** Right, it's a pipeline. The steps can be named.

**Recommended:**
1. **Receive:** the server accepts the request.
2. **Route:** pick the code that handles this URL.
3. **Middleware:** check login, read the body, and so on.
4. **Handler:** run the logic, read config, call the database or other services.
5. **Something fails:** an exception is raised.
6. **Error handler:** catches it and picks a status code. **4xx** means the client sent something wrong; **5xx** means the server failed.
7. **Log:** the error is written to the logs.
8. **Respond:** the error goes back to the user.

In the reference scenario, step 4 reads the changed config value, it's wrong, an exception is raised, and the user gets a **500**.

### Q3.4 Who exposes the communication interface
**Review:** "An API" is right.

**Recommended:** The **API layer**, meaning the HTTP endpoints served by the web server. In bigger setups an **API gateway** or load balancer sits in front of it as the single public door. It handles things like security and rate limits, then passes requests inside.

### Q3.5 Keeping customer information after a restart
**Review:** Correct.

**Recommended:** A **database**: persistent storage on disk that runs separately from the app. The app's own memory is wiped on every restart, so it can't hold anything that must survive. Add backups, so the data also survives the database itself failing.

### Q3.6 What happens when a new version is deployed
**Review:** Watching and rolling back is the end of the sequence. The steps before it are missing.

**Recommended:**
1. The code change is reviewed and merged.
2. **Build:** package the app.
3. **Automated tests.**
4. **Config:** set for the target environment.
5. **Deploy:** roll it out, often gradually (a few servers first, then all).
6. **Health checks:** new copies must report healthy before they get traffic.
7. **Shift traffic** to the new version.
8. **Record the deployment:** what, when, who, which version.
9. **Monitor** for a certain period.
10. **Roll back** if errors come.

### Q3.7 Configuration vs code
**Review:** The point that both code and config can do big or small damage is right. But the question asks **how to tell which one it was**.

**Recommended:**
- **Compare versions:** if the code version (the build) is the same before and after and only config changed, the change is config.
- **Diff the config:** see exactly which values changed.
- **Read the error:** check whether it names that config key, or the code that reads it.
- **Test in a sandbox:** run the same code with the old config. If the problem goes away, it was config. Run the new code with the old config. If the problem stays, it was code.

### Q3.8 Isolating the change that caused a regression
**Review:** The sandbox rollback test is good; real engineers do it, and it proves the deployment is the cause fast. On the doubt about fixing or rolling back: **restore first, fix later.** Rolling back production still needs human approval (Artifact 1).

**Recommended:** To isolate the exact change inside a deployment:
1. List everything the deployment changed (code diff and config diff).
2. Match the error to the changes: the stack trace or the config key it mentions.
3. If it's still unclear, undo the changes one at a time in the sandbox, or split them in halves, until the failure disappears.
4. Confirm by reproducing it: put that one change back and the failure returns.

## B. Incident Management

### Q3.9 When it becomes an incident
**Review:** Keep: users affected, it doesn't fix itself, we caused it, it costs money. Two challenges:
1. **Outside services:** if users can't use our app, it's still **our incident**, even when an outside service caused it. We still track it, reduce the damage and tell people.
2. **A small number of users** can still be an incident if it hits a critical path, like payments, or a whole group, like one region.

**Recommended:** Declare an incident when **real users or money are being hurt, it needs action, and it won't fix itself.** Decide based on user impact, not on who caused it.

### Q3.10 40% failing vs a complete outage
**Review:** Correct.

**Recommended:** This is a **partial outage** (degraded service). Find out **which 40%**:
- All users some of the time, or some users all of the time?
- One endpoint or all of them? For example, only checkout failing.
- One server copy or all of them? If 2 of 5 copies are broken, about 40% of requests fail.

The answer usually points straight at the cause.

### Q3.11 100 ms to 8 seconds
**Review:** The revenue-and-alternatives rule is excellent; keep it as the priority rule. Fix: it's **80 times** slower (8000 ÷ 100), not 800.

**Recommended:** Name it **latency degradation**: the service is up but degraded. At 8 seconds many users and other services give up (timeouts), so in practice it starts to behave like errors. Check whether all requests are slow or only some; the typical (median) time and the slowest 1% tell different stories.

### Q3.12 The investigation process
**Review:** The process is right: direction, then ranked causes, one by one. "Further investigation" means **turning evidence into a proven cause**.

**Recommended:**
1. **Build a timeline:** when it started and what happened just before (deploys, config changes, traffic spikes).
2. **Narrow the scope:** which service, endpoint, server copy or users.
3. **What changed?** Most incidents follow a change.
4. **Form hypotheses** and rank them, with direction from history.
5. **Test each hypothesis against evidence:** what supports it and what contradicts it. One strong contradiction kills a hypothesis.
6. **Confirm:** reproduce it in a sandbox, or show that undoing the cause removes the problem.

Writing the fix comes after this. If nothing in history matches, treat it as a **new kind of failure**, which brings in a human (Artifact 1).

### Q3.13 Restoring normal service
**Review:** Correct. The key idea is **restore first (mitigate), fix properly later (resolve).**

**Recommended:** Ways to restore:
- **Roll back** the deployment, or only the config value (Incident A).
- **Turn off a feature flag**, if the new code sits behind one.
- **Restart** stuck copies.
- **Add capacity** if it's overload.
- **Switch to a backup or another region.**

Then write the real fix, test it in the safe copy, deploy, and monitor. Every production action needs approval (Artifact 1).

### Q3.14 Returning to a previously working version
**Review:** Yes, roll back.

**Recommended:**
- **Redeploy the previous version:** its package is kept, so this is fast.
- **Switch traffic back:** if the old version is still running alongside (blue/green), just point traffic back to it.
- **Revert the config** too, if config changed.

The changes are kept in version control, so nothing is lost. **Database changes** may not undo cleanly: if the new version changed the data structure, rolling back the code alone can break things. A rollback must be checked, not assumed.

### Q3.15 The incident lifecycle
**Review:** Merged with Artifact 1's full chain, and the stages are named. The 5 W's + 1 H incident log is kept as is.

**Recommended:**

| # | Stage | What happens |
|---|---|---|
| ① | Detected | The alert arrives |
| ② | Triaged | Noise or actionable, grouped, priority set |
| ③ | Notified | Owner and on-call told; initial message to the engineer |
| ④ | Investigating | Evidence snapshot, timeline, hypotheses |
| ⑤ | Diagnosed | Cause supported by evidence |
| ⑥ | Fix testing | Tested in the safe copy; if it fails, loop back with the failure context |
| ⑦ | Awaiting approval | The human sees everything cleanly with evidence |
| ⑧ | Mitigating | The approved change is applied |
| ⑨ | Verifying | Recovery checked on the live service |
| ⑩ | Resolved | Users are fine |
| ⑪ | Closed | The record is complete and the learnings are saved |

Any stage can also go to **Escalated / Handed off**. Each incident stores its **current stage** plus a **history of every stage change** (from, to, when, why). It matches Artifact 1's never-edited record.

### Q3.16 Moving responsibility to another engineer
**Review:** The hand-off note is the heart of it. Add three things.

**Recommended:**
- **Current state:** what's still broken, which hypotheses are ruled out, which are still open.
- **Explicit acceptance:** responsibility moves only when the next person confirms they've taken it. Until then, the first engineer still owns it.
- **When to escalate:** a time limit is hit, the problem needs different skills (for example a database expert), or severity rises.

## C. Observability

### Q3.17 What to record about individual events
**Review:** The 5 W's + 1 H maps directly onto a good log entry. The two-part incident record (error part + steps part) is a great idea, but it describes the incident record, not what the application logs, so it fits under Q3.15.

**Recommended:**

| W/H | Field in the log |
|---|---|
| When | Timestamp |
| What | Event message, severity level (info / warning / error) |
| Where | Service name, version, server, function |
| Who | Request ID / trace ID, user or customer ID (masked) |
| Why | Error type, stack trace |
| How | Context: endpoint, inputs, config version, duration |

Write logs in a **structured** format so they can be searched. Never log passwords, secrets or personal data.

### Q3.18 How many requests failed in the last hour
**Review:** CPU and latency are useful for other questions but don't answer this one.

**Recommended:**
- **Total request count:** a counter that only goes up.
- **Failed request count:** split by status code and endpoint.
- **Error rate** = failed ÷ total.

With counters stored over time, "how many failed in the last hour" becomes a simple query.

### Q3.19 Reconstructing the journey across five services
**Review:** Right; the missing piece is how to join the records together.

**Recommended:** **Distributed tracing.** The first service gives the request a unique **trace ID**; every service passes it to the next one in the request headers; each service records a **span** (service, operation, start and end time, success or error, which span called it). Put all spans with the same trace ID together and you see the full journey. Logs carrying the same trace ID can be joined too.

### Q3.20 Why logs alone aren't enough
**Review:** The original answer is about finding the cause. The question is about **frequency**. "One error can have multiple causes" fits Q3.27.

**Recommended:**
- **Logs are single events, not counts.**
- **No total:** logs rarely record every successful request, so there's no "out of how many".
- **Gaps:** logs are often sampled, dropped or rotated away under load.

That's why metrics exist: counters and rates over time.

### Q3.21 Measuring response duration
**Review:** Correct: latency.

**Recommended:** Collect **request duration** on the server side (per endpoint) and on the user side (click to window appearing). Store it as a **distribution, not an average**: p50, p95, p99. An average hides the users who wait 8 seconds.

### Q3.22 Severity of 30% errors
**Review:** Severity means impact on users and the business. Load and CPU help find the cause, not the severity.

**Recommended:**
- Error rate and its trend.
- How many users and requests are affected, not only the percentage.
- Which endpoints: 30% of payments is far worse than 30% of profile pictures.
- Duration.
- Business numbers: orders or payments per minute dropping.

### Q3.23 CPU saturation
**Review:** Keep "how often it hits 100%", "time of day" and "load beyond 100%". That last one has a name: **saturation**.

**Recommended:**
- **CPU utilisation %** per server copy, not only the average.
- **Saturation:** the run queue or load average.
- **Throttling:** if the app has a CPU limit, how often it's held back.
- **Effects:** latency rising, timeouts, requests piling up.
- **Memory and disk:** to rule them out.

### Q3.24 Memory growing until crash
**Review:** Not answered.

**Recommended:**
- Memory used per process over time; a line that keeps climbing and never drops is a **memory leak**.
- The memory limit, and how close usage gets to it.
- Crash and restart count, especially **out-of-memory kills**.
- Garbage collection activity.
- Correlation with deployments or traffic.

### Q3.25 Thousands of pending jobs
**Review:** "Normal range plus a bit more" is exactly how thresholds are set. Ranking big jobs first is about scheduling, not detection.

**Recommended:**
- **Queue depth:** the number of pending jobs.
- **Age of the oldest job:** often the better alert.
- **Jobs coming in vs jobs finishing per minute.**
- **Workers:** how many are running, busy or stuck.
- **Failed and retried jobs.**

### Q3.26 Deployment information to correlate
**Review:** Good base; extend it with the 5 W's + 1 H.

**Recommended:**
- **What:** the version (commit), the code diff and the config changes.
- **When:** start and finish time.
- **Where:** which service, environment and server copies.
- **Who:** who or what triggered it.
- **How:** the rollout method and whether it succeeded.
- **Previous version:** what to roll back to.

Also keep **config and feature-flag changes made outside deployments**.

### Q3.27 Why timing alone isn't proof
**Review:** Not answered directly; Q3.8 already says timing can't prove it alone.

**Recommended:** Happening at the same time is not causing:
- **Coincidence:** busy systems deploy many times a day.
- **Other things changed at the same time:** traffic spike, outside service, scheduled job, another change.
- **It may touch something unrelated:** the deploy went to service X, errors are in service Y.

To prove it, the errors must point to the changed code or config, and undoing the change must fix it. Timing is a hint, not proof (Artifact 1).

## D. Operational Tooling

### Q3.28 The metrics collection system's responsibilities
**Review:** Keep all three original points.

**Recommended:** Collect at a regular interval, accurately; label each number; store it over time with retention; query it (rates and sums over time windows); alert on thresholds; stay reliable and fast even with a huge number of series.

### Q3.29 The monitoring dashboard's capabilities
**Review:** Keep alerts with proper rules, enough information, and integration (read-only, Artifact 2).

**Recommended:** An overview per service with the four key signals (traffic, errors, latency, saturation); a time range picker and comparison with normal; drill down from service to endpoint to server copy; deployment markers on the graphs; links from graphs to logs and traces.

### Q3.30 Instrumentation and telemetry standards
**Review:** The idea (record the W's and H for every step) is already in the original answer; the standards make every service record it in the same shape.

**Recommended:**
- **OpenTelemetry:** the open standard for producing traces, metrics and logs in one common format; no lock-in to one vendor.
- **W3C Trace Context:** the standard header that carries the trace ID from service to service.
- **Instrumentation:** automatic plus manual.

Every service must take part; one service that doesn't pass the trace ID along breaks the chain.

### Q3.31 Consuming from an external error-tracking platform
**Review:** Yes, through its API, read-only (Artifact 2).

**Recommended:**
- **Push for speed:** subscribe to its notifications (webhooks); use the API to pull details.
- **What to take:** error group, count, first and last seen, stack trace, release version, affected users, a link back.
- **Reuse its grouping.**
- **If it's down or slow:** continue with the other sources and record the gap.

### Q3.32 Integrating without depending on internals
**Review:** Exactly: connectors.

**Recommended:** Each tool gets one connector that talks to its public API and translates its data into **one common internal format** (alert, log, metric, trace, deployment, error event). The rest of the platform only knows the common format. To change a tool, change only its connector (Artifact 2: only the brand changes). Every connector is read-only, has timeouts, and fails safely.

## E. Practical Scenarios

### Q3.33 What to collect before a diagnosis
**Review:** The list is the base for all three. The probability ranking comes right after collecting.

**Recommended:**

| | Incident A | Incident B | Incident C |
|---|---|---|---|
| Alert | 500s, error rate, start time | Failing feature/endpoint, start time | Whatever alert exists |
| Deployment | Config diff, old → new | Code diff | Recent changes, if recorded |
| Logs | Errors naming the config key | Stack trace pointing to changed code | Partial, or missing |
| Metrics | Error rate before and after | Error rate for the endpoint | Partial |
| Traces | Where in the request it fails | Which call fails | Missing |
| History | Similar config incidents | Similar code incidents | Similar symptoms |
| Plus | Owner and context | Owner and context | A list of exactly what's missing |

For C, the most important output is recognising that the evidence isn't enough. Don't guess.

### Q3.34 What strengthens the deployment hypothesis
**Review:** All three are right.

**Recommended:** Add: only the new version fails; it was normal before; no other changes in the window; undoing it fixes it (a sandbox rollback, the strongest of all).

### Q3.35 What contradicts it
**Review:** Keep history and linkage. Check that the failure is really "unrelated": a deployment can **cause** a database connection failure (for example, if the config change was the database address or pool size).

**Recommended:** The database errors started before the deploy; services that weren't deployed also fail; the database itself shows the problem; the old version fails too; the deployment didn't touch anything database-related.

### Q3.36 The monitoring provider goes down
**Review:** The flow is right. The wait limit must be minutes, not days, tied to the investigation time limit and priority (Artifact 2).

**Recommended:** Use other sources and mark conclusions as lower confidence; tell the humans monitoring is down; recovery can't be confirmed without monitoring, so the result is "can't tell", never "recovered" (Artifact 1).

### Q3.37 When to stop and escalate
**Review:** Keep it all; the "human can pause and come back with the information" idea is good.

**Recommended:**
1. All sources checked and no cause is supported by enough evidence.
2. Two or more causes are equally likely.
3. Strong contradicting evidence that can't be explained.
4. Crucial information is missing and the human can't give it soon.
5. The time limit or budget limit is hit.
6. High severity with ongoing user impact: escalate early, in parallel.

On escalation, propose no change, record the gap, and hand off with both parts of the record (Artifact 1).
