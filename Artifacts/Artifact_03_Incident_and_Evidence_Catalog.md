# Artifact 3 — Incident and Evidence Catalog

### AI Site Reliability Agent · Layer 3 — SRE Fundamentals

> **How does an incident actually happen?**

| | |
|---|---|
| **Built from** | Artifact 1 — Product Requirements Document (`Artifacts/Artifact_01_Product_Requirements_Document.md`), Artifact 2 — Scope and Constraints Document (`Artifacts/Artifact_02_Scope_and_Constraints_Document.md`) |
| **Source answers** | `Question_Answer_Workflow/Layer_03/04_Final_Answers.md` |
| **Conversation log** | `Question_Answer_Workflow/Layer_03/05_Conversation_Log.md` |
| **Author** | Prateek |
| **Agent used** | Claude only (from my past experience, Claude has been better in a lot of things) |

---

## The three incidents

All three happen in the same application: the reference scenario's **Python web application**, an online shop. It has a checkout, a cart with discount codes, a database, and calls an outside payment provider. The times and numbers below are the modelled values for each incident.

| | Incident A — Configuration regression | Incident B — Code regression | Incident C — Insufficient evidence |
|---|---|---|---|
| **What happens** | Deployment **v1.8.0** changes the config value `PAYMENT_PROVIDER_URL`. The new value is missing its `https://` part, so every checkout raises an exception and returns **HTTP 500**. | Deployment **v1.9.0** changes the discount code. Orders **with a discount code** now raise an error and return **HTTP 500**; orders without one still work. | The application starts failing for about **25%** of requests across all pages, but the logs for that period are missing, there are no traces, and nothing changed recently. |
| **Starts** | 14:03, one minute after the deployment at 14:02 | 10:16, one minute after the deployment at 10:15 | 02:40, no deployment in the last 24 hours |
| **Who notices** | Monitoring | Monitoring | Monitoring at the load balancer, and users seeing blank pages |
| **Kind** | Partial outage on a critical path (checkout) | Partial outage on one feature (discounts) | Partial outage, cause unknown |

---

## 3.1 Initial alert

**Answers:** Q3.9, Q3.10, Q3.11, Q3.22, Q3.29

### When it becomes an incident
An incident is declared when **real users or money are being hurt, it needs action, and it won't fix itself**. It's decided by user impact, not by who caused it:
- **Users are affected.** Even a small number counts if it hits a critical path, like payments, or a whole group, like one region.
- **It doesn't fix itself soon**, and someone has to act on it.
- **Something we did caused it**, so it's in our control and our responsibility.
- **It's costing money.**
- **An outside service caused it, but users can't use the app.** It's still our incident: track it, reduce the damage, tell people.

### Naming what's happening
| Situation | Name | The question to ask |
|---|---|---|
| 100% of requests fail | Complete outage | — |
| Some requests fail (e.g. 40%) | **Partial outage** (degraded service) | **Which** 40%: all users some of the time or some users all of the time? One endpoint or all? One server copy or all? |
| It works but is slow (100 ms → 8 s, 80 times slower) | **Latency degradation** | All requests slow, or only some? At 8 s, timeouts make it behave like errors. |

**How urgent:** it depends on money and alternatives. If the broken or slow part drives revenue and users have no other way to do it in the app, so they have to go to another platform, it's urgent. In a payment app, checking the balance has alternatives; making a payment doesn't.

**How severe:** measured by impact:
- error rate and its trend
- how many users and requests are affected (not only the percentage)
- which endpoints
- how long it has lasted
- business numbers, like orders per minute

The monitoring sends the alert, with proper rules about when to send it.

### The alert for each incident
| | Incident A | Incident B | Incident C |
|---|---|---|---|
| **Alert** | "HTTP 5xx error rate above 5% for 2 minutes" | "Error rate on `/cart/discount` above 5% for 2 minutes" | "Load balancer 502 rate above 5% for 2 minutes" |
| **Fired at** | 14:05 | 10:18 | 02:42 |
| **Error rate** | `/checkout`: 0.2% → **100%**; whole app: about 18% | `/cart/discount`: 0% → about **70%** of discount requests (rollout still in progress); whole app: about 4% | About **25%** of all requests, across every endpoint |
| **Latency** | Normal (it fails fast) | Normal | Rising on the requests that do succeed |
| **Business impact** | Orders per minute drop to **zero** | Discounted orders drop; others continue | Unclear: some page loads fail everywhere |
| **Severity** | High: the main revenue path is fully down, and users have no alternative | Medium: one feature broken; users can still buy without a code | High until the scope is known: all pages are affected |
| **Declared an incident?** | Yes | Yes | Yes |

---

## 3.2 Service context

**Answers:** Q3.1, Q3.2, Q3.3, Q3.4, Q3.5, Q3.31, Q3.32

### How a request travels

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    U["User's<br/>browser"]:::step --> DNS["DNS"]:::step
    DNS --> NET["Network"]:::step
    NET --> LB["Load balancer"]:::step
    LB --> APP["App server<br/>API layer"]:::step
    APP --> CODE["Application code<br/>reads config"]:::step
    CODE --> DB[("Database")]:::step
    CODE --> PAY["Payment provider<br/>outside service"]:::step
    CODE -. "response back" .-> U

    A["Incident A<br/>fails here: wrong config value"]:::bad -.- CODE
    B["Incident B<br/>fails here: defect in changed code"]:::bad -.- CODE
    C["Incident C<br/>somewhere between load balancer<br/>and app: unknown"]:::check -.- LB

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
```

- **The round trip:** browser, DNS, network, load balancer, app server, application code, database or other services, then back, and the browser draws the page. A blank screen can come from any hop: DNS failing, the server down, the app returning an error, or the front end crashing.
- **Handling thousands of requests at once:**
  - the load balancer spreads them across copies
  - many workers handle them in parallel
  - each request is checked
  - a fixed pool of database connections is shared
  - caching, timeouts and rate limits protect the app
  - heavy work goes to background jobs
  - every request is logged and measured
- **Inside one request:** receive, route, middleware, handler (reads config, calls the database or other services), and if something fails, an exception goes to the error handler. It picks **4xx** (the client sent something wrong) or **5xx** (the server failed), logs it and responds.
- **The API layer** (HTTP endpoints, maybe behind an API gateway) receives outside requests. The **database** keeps customer information across restarts, with backups.

### Where the evidence comes from
The organisation's tools hold the evidence. Each one is reached through a **connector** that talks to the tool's public API, **read-only**, and translates what it gives into one common format: alert, log, metric, trace, deployment, error event. The platform only needs the result each tool produces, never its internals; changing a tool means changing only its connector. An external error-tracking platform is read the same way: notifications (webhooks) for new errors with no delay, and the API for the details, reusing its own grouping.

### Context for each incident
| | Incident A | Incident B | Incident C |
|---|---|---|---|
| **Service** | Web application, `/checkout` | Web application, `/cart/discount` | Web application, all endpoints |
| **Owner** | Service owner and on-call, from the ownership record | Service owner and on-call, from the ownership record | Service owner and on-call, from the ownership record |
| **Critical path?** | Yes, payment | Partly: buying still works without a code | Yes, everything is affected |
| **Dependencies involved** | Config, payment provider | Discount code, database | Unknown |
| **Running copies** | 4, all on v1.8.0 | 4: 3 on v1.9.0, 1 still on v1.8.2 (gradual rollout) | 4, all on v1.9.1 since the previous day |

---

## 3.3 Logs

**Answers:** Q3.17, Q3.20, Q3.31

A log entry records one event with the **5 W's and 1 H**, in a **structured** format (fields, not free text), with no passwords, secrets or personal data:

| W/H | Field |
|---|---|
| When | Timestamp |
| What | Event message, severity level |
| Where | Service, version, server, function |
| Who | Request ID / trace ID, user ID (masked) |
| Why | Error type, stack trace |
| How | Endpoint, inputs, config version, duration |

Logs show what failed and where, but they **can't tell how often**: they are single events, not counts; they rarely record every successful request; and they are often sampled or dropped under load. Frequency comes from metrics (3.4).

| | Incident A | Incident B | Incident C |
|---|---|---|---|
| **What the logs show** | `ERROR` on every `/checkout` request: invalid URL in `PAYMENT_PROVIDER_URL`, version v1.8.0 | `ERROR` `TypeError` in the discount function, only on requests with a discount code, only from v1.9.0 copies | **Nothing from 02:30 to 03:05.** The log shipping stopped, so the app's own logs for the window are missing. |
| **Error tracker** | One new error group, first seen 14:03, release v1.8.0 | One new error group, first seen 10:16, release v1.9.0 | No new error group (errors weren't reported) |
| **What it tells us** | The error names the changed config key | The stack trace points to the function changed in v1.9.0 | A gap, not a clue |

---

## 3.4 Metrics

**Answers:** Q3.18, Q3.21, Q3.22, Q3.23, Q3.24, Q3.25, Q3.28, Q3.29

The numbers the application exposes, and what each one answers:

| Measurement | What it answers |
|---|---|
| **Total request count, failed request count** (by status code and endpoint), **error rate** = failed ÷ total | How many failed in the last hour, out of how many |
| **Latency** as a distribution (p50, p95, p99), server side per endpoint and user side (click to response) | Is it slow, and for whom? An average hides the users waiting 8 seconds. |
| **CPU utilisation** per copy and how often it touches 100%, **saturation** (work waiting for the CPU), **throttling**, time of day | Is the CPU the bottleneck? |
| **Memory per process over time**, the memory limit, restarts and **out-of-memory kills**, garbage collection | Is memory leaking? |
| **Queue depth**, **age of the oldest job**, jobs in vs jobs finished per minute, workers, failed and retried jobs, compared to a normal range (the highest normal number plus a bit) | Are background jobs piling up? |
| **Business numbers:** orders and payments per minute | How bad is it for the business? |

**The metrics system** collects accurately on a fixed interval, labels every number (service, endpoint, server, status code), stores it over time, answers queries over time windows, alerts on thresholds, and stays up during the incident it's supposed to show.

**The monitoring dashboard** shows each service's four key signals:
- traffic
- errors
- latency
- saturation

It also has a time range with comparison to normal, drill-down (service, then endpoint, then server copy), deployment markers on the graphs, and links to logs and traces.

| | Incident A | Incident B | Incident C |
|---|---|---|---|
| **Traffic** | Normal | Normal | Normal at the load balancer |
| **Errors** | `/checkout` 5xx jumps at 14:03 | `/cart/discount` 5xx jumps at 10:16, only from the 3 new copies | Load balancer 502s jump at 02:40; **app-level metrics have a gap** |
| **Latency** | Normal | Normal | Rising on successful requests (load balancer view only) |
| **Resources** | CPU and memory normal | CPU and memory normal | **Unknown**: host metrics aren't collected for this app |
| **Business** | Orders per minute → 0 | Discounted orders → near 0 | Unclear |

---

## 3.5 Traces

**Answers:** Q3.19, Q3.30

A request is followed across services with **distributed tracing**:
- The first service gives the request a unique **trace ID**, and every service passes it on in the request headers.
- Each service records a **span**: service, operation, start and end, success or error, and which span called it.
- Spans with the same trace ID show the whole journey: which service was slow, and exactly where it failed.
- Logs carrying the trace ID join in too.

The standards make every service record this **in the same shape**:
- **OpenTelemetry:** one open format for traces, metrics and logs, with no lock-in to one vendor.
- **W3C Trace Context:** the header that carries the trace ID.
- **Instrumentation:** automatic, plus manual for important steps.

Every service must take part; one that doesn't pass the trace ID along breaks the chain.

| | Incident A | Incident B | Incident C |
|---|---|---|---|
| **What the traces show** | Request → checkout handler → **fails at the payment call before it leaves the app**. No span to the payment provider, so the provider was never reached. | Request → discount handler → discount function → **error inside the app**. The database call is never made. | **No traces**: tracing isn't switched on for this path, and the load balancer's view stops at "502". |
| **What it tells us** | The problem is inside the app, at the point where it uses the payment URL | The problem is inside the discount function | The journey can't be rebuilt |

---

## 3.6 Deployment changes

**Answers:** Q3.6, Q3.7, Q3.14, Q3.26

### How a new version goes out

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    subgraph ROW1["Before it goes live"]
        direction LR
        M["Reviewed<br/>and merged"]:::step --> BU["Build"]:::step --> T["Automated<br/>tests"]:::step --> CF["Config for<br/>the environment"]:::step
    end
    subgraph ROW2["Going live"]
        direction LR
        D["Deploy<br/>often gradually"]:::step --> H["Health<br/>checks"]:::step --> TR["Shift<br/>traffic"]:::step --> R["Record the<br/>deployment"]:::step
    end
    ROW1 --> ROW2
    ROW2 --> W{"Works smoothly?<br/>Monitor for a period"}:::check
    W -- "Yes" --> OK(["Stays"]):::good
    W -- "Error comes" --> RB["Roll back<br/>with approval"]:::human

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    style ROW1 fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
    style ROW2 fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
```

If an error comes right after the deployment, roll back quickly; if the error goes away, the update had the problem. Even if no error comes straight away, monitor for a certain period.

### What every deployment record holds
- **What:** the version (commit), the code diff, the **config changes** (old → new values)
- **When:** start and finish time (a gradual rollout can take 30 minutes)
- **Where:** service, environment, which server copies so far
- **Who:** who or what triggered it
- **How:** the rollout method and whether it succeeded
- **Previous version:** what to roll back to

Config and feature-flag changes made **outside** deployments are recorded too.

### Config or code?
Both can do big or small damage: one wrong line of code can bring the whole app down, and a config value can turn off the whole app or cause only a little error. So the size of the damage doesn't say which one it was. To tell them apart:
- compare the code versions (same build means only config changed)
- diff the config
- read whether the error names the config key
- test in a sandbox: the same code with the old config, and the new code with the old config

### Going back
To return to a previously working version:
- redeploy the previous version (its package is kept)
- or switch traffic back to the old copies if they're still running
- and revert the config if it changed

The new changes stay in version control. **Database changes may not undo cleanly**, so a rollback is checked, not assumed.

| | Incident A | Incident B | Incident C |
|---|---|---|---|
| **Latest deployment** | v1.8.0 at 14:02, all at once | v1.9.0 at 10:15, gradual (3 of 4 copies by 10:20) | v1.9.1, the previous day at 16:30 |
| **Code diff** | **None**: same build as v1.7.3 | Discount module: the function that applies discount codes | Small text change, unrelated |
| **Config diff** | `PAYMENT_PROVIDER_URL`: old value `https://…` → new value without `https://` | None | None |
| **Other changes in the window** | None recorded | None recorded | None recorded in the last 24 hours |
| **Previous version** | v1.7.3 (config only) | v1.8.2 | — |
| **Database changes** | None | None | None |

---

## 3.7 Expected root cause

**Answers:** Q3.7, Q3.8, Q3.12, Q3.13, Q3.33

### How engineers get from evidence to a cause

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    A(["Alert"]):::step --> DIR["Take a direction from the alert<br/>don't search the whole codebase"]:::step
    DIR --> TL["Timeline: what happened<br/>just before"]:::step
    TL --> SC["Narrow the scope: which service,<br/>endpoint, copy, users"]:::step
    SC --> CH["What changed?"]:::step
    CH --> HY["Hypotheses from history,<br/>ranked by probability"]:::step
    HY --> TEST{"Most probable one:<br/>evidence supports it,<br/>nothing contradicts it?"}:::check
    TEST -- "No" --> NEXT{"Another<br/>hypothesis left?"}:::check
    NEXT -- "Yes, the next one" --> TEST
    NEXT -- "No" --> ESC["Escalate<br/>no guessing"]:::human
    TEST -- "Yes" --> CONF["Confirm: reproduce in the sandbox,<br/>or undoing it removes the problem"]:::step
    CONF --> CAUSE(["Cause found"]):::good
    CAUSE --> RESTORE["Restore first, fix properly later"]:::step

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

- There can be more than one cause. If nothing in history matches, it's a **new kind of failure**, which brings in a human.
- **Isolating the change inside a deployment:**
  1. timeline first (a strong signal, not proof)
  2. a quick rollback test in the sandbox
  3. list the code and config diff
  4. match the error to the changes
  5. undo the changes one at a time, or in halves, in the sandbox until the failure goes
  6. confirm by putting the one change back
- **Restoring service:** roll back the deployment or only the config, turn off a feature flag, restart stuck copies, add capacity, or switch to a backup. Then write the fix, test it in the safe copy, deploy again and monitor. Every production action needs human approval.

### What's collected before a diagnosis
All three need logs, metrics, the deployment history, past incident history, and the other sources. Then causes are ranked by probability.

| | Incident A | Incident B | Incident C |
|---|---|---|---|
| **Collected** | Alert, config diff, logs naming the key, error rate before and after, traces, similar past config incidents, owner | Alert, code diff, stack trace, error rate on the endpoint, traces, similar past code incidents, owner | Whatever exists, plus **a list of exactly what's missing** |
| **Expected root cause** | The config value `PAYMENT_PROVIDER_URL` set without `https://` in v1.8.0 | A defect in the discount function changed in v1.9.0: it fails on orders that carry a discount code | **Can't be established** from the available evidence |
| **Confidence** | High | High | None: no hypothesis is supported |
| **How it's restored** | Roll back the config value to the old one (with approval), then fix the value and deploy again | Roll back to v1.8.2 (with approval), then fix the function, test it in the safe copy, and deploy again | No change proposed |

---

## 3.8 Supporting evidence

**Answers:** Q3.27, Q3.34

A deployment at the same time as the errors is **a strong signal, but not proof**:
- busy systems deploy many times a day
- other things may change at the same time (traffic spike, outside service, scheduled job)
- the deploy may touch something unrelated
- one error can have multiple causes

**Timing is a hint, not proof.** These observations strengthen a deployment hypothesis:
- **A very short time** between the deployment and the error (1–2 minutes).
- **History:** this same incident usually came from deployments in the past.
- **Linkage:** the deployment's changes link to the error.
- **Only the new version fails** during a gradual rollout.
- **It was normal before** the deploy.
- **No other changes** in that window.
- **Undoing it fixes it:** a rollback in the sandbox removes the error. This is the strongest of all.

| | Incident A | Incident B | Incident C |
|---|---|---|---|
| **Short time** | Yes: 1 minute | Yes: 1 minute | No: no deployment in 24 hours |
| **Linkage** | Yes: the error names `PAYMENT_PROVIDER_URL`, the key in the config diff | Yes: the stack trace is in the function changed in the code diff | — |
| **Only the new version fails** | All copies changed at once, so this can't be checked | Yes: the 3 new copies fail, the 1 old copy is fine | — |
| **Normal before** | Yes: 0.2% before 14:02 | Yes: 0% before 10:15 | Yes, at the load balancer |
| **No other changes** | Yes | Yes | Yes |
| **Sandbox** | Same build with the **old** config works; with the new config it fails | v1.8.2 works; v1.9.0 fails on an order with a discount code | Nothing to test |
| **History** | Past config incidents with the same pattern | Past code regressions after deployments | No similar incident |
| **Overall** | Strongly supported | Strongly supported | Nothing supported |

---

## 3.9 Contradicting evidence

**Answers:** Q3.27, Q3.35

These observations would contradict a deployment hypothesis:
- **History:** incidents like this came from something else in the past.
- **No linkage:** the changes don't link to the error.
- **The errors started before the deploy.**
- **Services that weren't deployed fail too**, with the same errors.
- **A dependency itself shows the problem:** for example, the database is down or out of connections.
- **The old version fails too:** a rollback in the sandbox doesn't help.
- **The deployment didn't touch anything related.**

**Check that an "unrelated" failure really is unrelated.** A deployment can **cause** a database connection failure: for example, if the config change was the database address or the connection pool size. So look at the config diff before ruling the deployment out.

| | Incident A | Incident B | Incident C |
|---|---|---|---|
| **What was checked** | Errors before 14:02? Is the payment provider down? Do other systems calling the provider fail? Does the old config fail too in the sandbox? | Errors on the old copy? Errors on orders without a code? Database errors? Errors before 10:15? | Is the deployment the cause? |
| **Found** | None of these: the provider's status is normal, and no other caller fails | None of these | **Yes:** no deployment or config change in 24 hours, so a deployment cause is contradicted |
| **What it would have meant** | If the provider were down, the cause would be the outside service, still our incident (3.1) | If old copies failed too, the cause would be something shared, like the database | — |
| **Overall** | No contradiction found | No contradiction found | The only hypothesis checked is ruled out; nothing replaces it |

---

## 3.10 Expected escalation behavior

**Answers:** Q3.15, Q3.16, Q3.36, Q3.37

### The incident lifecycle

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    S1["① Detected<br/>the alert arrives"]:::step --> S2["② Triaged<br/>noise or actionable, grouped, priority"]:::step
    S2 --> S3["③ Notified<br/>owner and on-call, initial message"]:::human
    S3 --> S4["④ Investigating<br/>evidence snapshot, timeline, hypotheses"]:::agent
    S4 --> S5["⑤ Diagnosed<br/>cause supported by evidence"]:::agent
    S5 --> S6{"⑥ Fix testing<br/>in the safe copy"}:::check
    S6 -- "fails: loop back<br/>with the failure context" --> S4
    S6 -- "passes" --> S7["⑦ Awaiting approval<br/>everything cleanly with evidence"]:::human
    S7 --> S8["⑧ Mitigating<br/>the approved change is applied"]:::step
    S8 --> S9{"⑨ Verifying<br/>recovery on the live service"}:::check
    S9 -- "recovered" --> S10["⑩ Resolved<br/>users are fine"]:::good
    S10 --> S11["⑪ Closed<br/>record complete, learnings saved"]:::good
    S9 -- "not recovered" --> S4
    S4 -. "evidence not enough,<br/>time limit hit" .-> X["Escalated / Handed off"]:::bad
    S9 -. "can't tell" .-> X

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

**Tracking:** each incident has an incident log with two parts:
- **about the error:** what happened, why and how
- **about the steps taken:** every step with the **5 W's and 1 H**: what was done, why, when, who and how

It stores the **current stage** and a **history of every stage change** (from, to, when, why), so the data of previous stages is never lost.

### Handing it to another engineer
- The first engineer passes on **all of their data**: every step, how it was done, what didn't work, and **why they stopped**. Then the next engineer doesn't repeat the same steps.
- The **current state**: what's still broken, which hypotheses are ruled out, which are still open.
- **Explicit acceptance:** responsibility moves only when the next person confirms they've taken it. The incident never sits with nobody.

### When to stop and escalate
1. **All sources are checked** and no cause is supported by enough evidence.
2. **Two or more causes are equally likely** and nothing separates them.
3. **Strong contradicting evidence** that can't be explained.
4. **Crucial information is missing.** Ask the human first: they can provide it, or pause the investigation, find it and give it to the AI SRE. If they don't have it either, hand off.
5. **The time limit or budget limit is hit.**
6. **High severity with ongoing user impact.** Escalate early, in parallel.

On escalation: **no change is proposed**, the gap is recorded, and everything is handed off: all the steps, **why it stopped**, and both parts of the incident record.

### If the monitoring provider goes down

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    DOWN(["Monitoring provider<br/>unavailable"]):::bad --> TELL["Tell the humans<br/>monitoring is down"]:::human
    TELL --> SAVED["Continue with the saved<br/>evidence snapshot"]:::step
    SAVED --> OTHER["Use other sources: logs directly,<br/>error tracker, health checks<br/>lower confidence"]:::step
    OTHER --> NEED{"Need something only<br/>monitoring can give?"}:::check
    NEED -- "No" --> GO(["Keep investigating"]):::good
    NEED -- "Yes" --> RETRY["Retry, then wait<br/>minutes, not days"]:::step
    RETRY --> BACK{"Back within the limit<br/>set by time and priority?"}:::check
    BACK -- "Yes" --> GO
    BACK -- "No" --> HAND["Hand off everything:<br/>evidence, history,<br/>both parts of the record"]:::human

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

Without monitoring, recovery can't be confirmed: the result is **"can't tell"**, never "recovered".

### Expected behaviour for each incident
| | Incident A | Incident B | Incident C |
|---|---|---|---|
| **Escalate the diagnosis?** | No: the cause is strongly supported | No: the cause is strongly supported | **Yes:** conditions 1, 4 and 6 |
| **Where the human comes in** | ⑦ Awaiting approval: the owner or on-call approves rolling back the config value | ⑦ Awaiting approval: the owner or on-call approves rolling back to v1.8.2 | Straight away: hand off at ④ Investigating |
| **What the human gets** | The evidence (3.3–3.9) cleanly, with the exact change to approve | The evidence (3.3–3.9) cleanly, with the exact change to approve | Everything collected, **the list of what's missing** (the app logs from 02:30 to 03:05, host metrics, traces, restart history), the deployment hypothesis ruled out, and why it stopped |
| **Proposed change** | Config rollback only | Version rollback only | **None** |
| **After the change** | ⑨ Verifying: `/checkout` errors back to normal, orders per minute recover | ⑨ Verifying: discount requests succeed, errors back to 0% | The human can pause the investigation, find the missing data and give it back |
| **If monitoring went down mid-incident** | Continue on the saved snapshot; recovery is "can't tell" until it's back | Same | Already handed off |

---

## Open unknowns

No owner names are recorded.

| # | Unknown | Source |
|---|---|---|
| U1 | Which telemetry the organisation actually has: structured logs, traces, latency distributions, host metrics | Q3.17, Q3.19, Q3.21 |
| U2 | What normal looks like for each metric (error rate, latency, queue depth), to set the thresholds | Q3.25, Q3.28 |
| U3 | Whether the organisation's deployments are gradual or all at once | Q3.6, Q3.34 |
| U4 | Whether feature flags exist | Q3.13 |
| U5 | Whether the organisation uses an error-tracking platform, and which | Q3.31 |
| U6 | The exact wait limit when monitoring is down (follows the investigation time limit) | Q3.36 |

---

## Assumptions

All assumptions are **provisional** until validated. No owner names are recorded.

| # | Assumption | Status | Validated when |
|---|---|---|---|
| A1 | The application writes structured logs with a request ID or trace ID. (Q3.17) | Provisional | Sample logs from the reference application are checked. |
| A2 | Deployment records include the config diff with old and new values. (Q3.26) | Provisional | Access to the deployment and config history is set up. |
| A3 | The monitoring exposes request counts, error counts and latency per endpoint. (Q3.18, Q3.21) | Provisional | The monitoring's available metrics are listed. |
| A4 | Past incident records include the confirmed cause, so history can rank causes. (Q3.12, Q3.34) | Provisional | Past incident records are sampled and checked. |
| A5 | A sandbox can run any mix of old and new code and config. (Q3.7, Q3.8) | Provisional | A sandbox copy of the reference application runs both combinations. |

---

## Consistency with Artifacts 1 and 2

Artifact 3 stays consistent with Artifact 1:
- the **lifecycle** (3.10) is the full chain from Artifact 1, with names
- the human comes in at the **four points**
- **no guessing** (Incident C)
- **timing is a hint, not proof** (3.8)
- every production change needs **approval**
- recovery is **verified** (recovered / not recovered / can't tell)
- the incident record is **never edited**, and now has two parts

It stays consistent with Artifact 2:
- everything is read **read-only**
- tools are reached through **connectors**, where only the brand changes
- the investigation's **time limit** sets the wait when monitoring is down
- the **budget limit** is a reason to stop

Three explicit decisions where they touch:
- **The monitoring dashboard (3.4)** is the organisation's own monitoring dashboard, not my platform's. Artifact 2's "no dashboard in v1" is about my platform and still holds.
- **Five services (3.5)** describes how the organisation's applications can be built. Artifact 2's "one program, no microservices in v1" is about my platform and still holds.
- **Naming OpenTelemetry and W3C Trace Context (3.5)** names open standards, because the question asks for them. It doesn't choose a tool; tools are still chosen in a later layer (Artifact 2).

---

## Where Claude and I disagreed

Only Claude was used (no ChatGPT), so this records where **my original answer and Claude's answer differed**, and how I resolved it.

| Q | My original view | Claude's view | My resolution |
|---|---|---|---|
| 3.1, 3.4 | Not sure | The full request journey; the API layer, maybe behind a gateway | Took Claude's |
| 3.6 | Check it works smoothly, roll back on error, monitor for a period | Build, test, health checks and recording come first | Merged both |
| 3.7 | Code and config can both do big or small damage | The question asks how to tell them apart | Merged both |
| 3.8 | Not sure whether to fix the deployment or roll it back | Restore first, fix later; narrow down to the exact change | Merged both, kept my sandbox rollback test |
| 3.9 | A small number of users is a user problem; an outside service is something we can't handle | Small numbers can still matter; an outside cause is still our incident | Took Claude's on both; kept my other points |
| 3.11 | 800 times slower | 80 times | Took Claude's; kept my revenue-and-alternatives rule |
| 3.16 | Pass on all the data and why I stopped | Add current state, explicit acceptance and when to escalate | Took current state and explicit acceptance; left out when to escalate |
| 3.17 | A two-part record of the error and the steps | That's the incident record; this question is about logs | Took Claude's; my two-part record moved to 3.15 |
| 3.18 | Request count, CPU, latency, load | Only the counts and the error rate answer this | Took Claude's |
| 3.20 | Need history, codebase and deployments to find the cause | The question is about frequency | Took Claude's; kept "logs show what failed and where" |
| 3.22 | Latency, load, CPU | Severity means impact | Took Claude's |
| 3.25 | Normal range plus a bit; big jobs ranked first | Ranking is scheduling, not detection | Kept my threshold, dropped the ranking |
| 3.30 | Claude should answer | OpenTelemetry and W3C Trace Context | Took Claude's |
| 3.35 | History and linkage | The "unrelated" failure may be caused by the config | Merged both |
| 3.36 | Hand off if monitoring is down for days | Minutes, tied to the time limit and priority | Took Claude's on the wait limit; kept my flow |

---

**Reviewed by:** Prateek
**Date:** 2026-11-19
