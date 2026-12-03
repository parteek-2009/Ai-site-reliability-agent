# Incident and Evidence Catalog

### AI Site Reliability Agent · Layer 3 — SRE Fundamentals

> **How does an incident actually happen?**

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

### When it becomes an incident
The monitoring sends the alert, with proper rules about when to send it.

An incident is declared when real users or money are being hurt, it needs action, and it won't fix itself. It's decided by user impact, not by who caused it.

| Test | Meaning | Data needed | Source |
|---|---|---|---|
| **It's not part of an open incident** | If it's a symptom of an incident already being handled, it's grouped into that incident instead of becoming a new one. | The incidents open right now, other alerts firing at the same time, which service depends on which | Monitoring alerts, dependencies, the platform's own incident records |
| **Users are affected** | Even a small number counts if it hits a critical path, like payments, or a whole group, like one region. | Error rate now compared to normal, how many requests are failing, which endpoints and which copies | Logs, metrics, traces; dashboards (what normal looks like) |
| **It's costing money** | Real orders or payments are being lost because of it. | Orders per minute (successful checkout requests) now compared to normal | Logs, metrics, traces |
| **It doesn't fix itself soon** | It's still happening and someone has to act on it. | The error rate over the last few minutes: is it still happening, and is it increasing, decreasing or staying constant | Logs, metrics, traces |
| **It's not known noise** | The noise history doesn't show this same alert, with the same pattern, being noise before. | How often this alert fired before, how many times it was noise, and the reason each time | Noise history |

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    A(["Alert arrives"]):::bad

    subgraph T1["It's not part of an open incident"]
        direction TB
        M1["Meaning: a symptom of an open<br/>incident is grouped into it"]:::step
        D1["Data: open incidents, other alerts<br/>at the same time, which service<br/>depends on which"]:::agent
        S1["Source: monitoring alerts,<br/>dependencies, the platform's<br/>own incident records"]:::check
        M1 --> D1 --> S1
    end

    subgraph T2["Users are affected"]
        direction TB
        M2["Meaning: even a small number<br/>counts on a critical path<br/>or a whole group"]:::step
        D2["Data: error rate vs normal,<br/>failing requests, which<br/>endpoints and copies"]:::agent
        S2["Source: logs, metrics, traces;<br/>dashboards"]:::check
        M2 --> D2 --> S2
    end

    subgraph T3["It's costing money"]
        direction TB
        M3["Meaning: real orders or<br/>payments are being lost"]:::step
        D3["Data: successful checkout<br/>requests per minute vs normal"]:::agent
        S3["Source: logs,<br/>metrics, traces"]:::check
        M3 --> D3 --> S3
    end

    subgraph T4["It doesn't fix itself soon"]
        direction TB
        M4["Meaning: still happening,<br/>someone has to act"]:::step
        D4["Data: error rate over the last<br/>few minutes: increasing,<br/>decreasing or constant"]:::agent
        S4["Source: logs,<br/>metrics, traces"]:::check
        M4 --> D4 --> S4
    end

    subgraph T5["It's not known noise"]
        direction TB
        M5["Meaning: not the same alert,<br/>same pattern, noise before"]:::step
        D5["Data: how often it fired,<br/>how many times noise,<br/>the reason each time"]:::agent
        S5["Source: noise history"]:::check
        M5 --> D5 --> S5
    end

    A --> T1
    A --> T2
    A --> T3
    A --> T4
    A --> T5

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style T1 fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
    style T2 fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
    style T3 fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
    style T4 fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
    style T5 fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
```

The exact rule for which answers make an alert an incident or noise will be set later. That rule will also say what to do when some data is missing. Data can go missing during an incident, for example when logs stop arriving (Incident C), and the platform must still decide. Calling a real incident noise is the costliest mistake: users keep getting hurt and nobody is told.

### Naming what's happening
Once an alert is declared an incident, the platform first finds which situation it is, then answers the questions. The answers decide the severity: High, Mid or Low.

| Situation | Name | How it's recognised | Questions to ask | Data needed | Source |
|---|---|---|---|---|---|
| 100% of requests fail | **Complete outage** | Error rate about 100%: no request succeeds | One service or several? If several, is it a shared dependency (like the database) that they all use? | Failed vs total requests for each service; which service depends on which | Logs, metrics, traces; dependencies |
| Some requests fail (e.g. 40%) | **Partial outage** (degraded service) | Error rate above normal, but below 100% | **Which** 40%: all users some of the time, or some users all of the time? One endpoint or all? One server copy or all? One region or all? | Failed vs total requests, split by endpoint, server copy and region; the error rate before the problem (normal) | Logs, metrics, traces; dashboards (what normal looks like) |
| It works but is slow (100 ms → 8 s, 80 times slower) | **Latency degradation** | Error rate near normal, but response time well above normal | How much slower than normal? All requests slow, or only some? At 8 s, timeouts make it behave like errors: are requests starting to fail? | Response time per endpoint (p50, p95, p99) now and before; timed-out requests | Logs, metrics, traces; dashboards (what normal looks like) |

Questions asked for every situation:

| Question | Data needed | Source |
|---|---|---|
| **Error rate:** is it increasing, decreasing or staying constant? | The error rate over the last few minutes | Logs, metrics, traces |
| **How many** requests are affected (not only the percentage)? | The number of failing requests | Logs, metrics, traces |
| **Which endpoints**, and is it a critical path, like checkout or payment? | Failures split by endpoint; which endpoints are critical | Logs, metrics, traces; service importance |
| **How long** has it lasted: from when it started (not when the alert fired) until now? | The time the error rate first went above normal | Logs, metrics, traces; dashboards (what normal looks like) |
| **Business numbers:** orders per minute compared to normal | Successful checkout requests per minute now and before | Logs, metrics, traces |
| **How important is the service**, for example payment more than cart? | The importance recorded for each service | Service importance |

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    I(["Incident declared"]):::bad

    subgraph S1["Complete outage: 100% of requests fail"]
        direction TB
        R1["Recognised: error rate<br/>about 100%"]:::step
        Q1["Questions: one service or several?<br/>shared dependency?"]:::step
        D1["Data: failed vs total requests<br/>per service; which service<br/>depends on which"]:::agent
        C1["Source: logs, metrics, traces;<br/>dependencies"]:::check
        R1 --> Q1 --> D1 --> C1
    end

    subgraph S2["Partial outage: some requests fail"]
        direction TB
        R2["Recognised: error rate above<br/>normal, below 100%"]:::step
        Q2["Questions: which users, which<br/>endpoint, which copy, which region?"]:::step
        D2["Data: failed vs total requests split<br/>by endpoint, copy and region;<br/>normal error rate"]:::agent
        C2["Source: logs, metrics, traces;<br/>dashboards"]:::check
        R2 --> Q2 --> D2 --> C2
    end

    subgraph S3["Latency degradation: works but slow"]
        direction TB
        R3["Recognised: error rate near normal,<br/>response time well above normal"]:::step
        Q3["Questions: how much slower?<br/>all or some? timeouts failing?"]:::step
        D3["Data: response time p50, p95, p99<br/>now and before; timed-out requests"]:::agent
        C3["Source: logs, metrics, traces;<br/>dashboards"]:::check
        R3 --> Q3 --> D3 --> C3
    end

    subgraph SH["Questions asked for every situation"]
        direction TB
        H1["Error rate: increasing, decreasing<br/>or constant? · logs, metrics, traces"]:::step
        H2["How many requests?<br/>· logs, metrics, traces"]:::step
        H3["Which endpoints, critical path?<br/>· logs, metrics, traces; service importance"]:::step
        H4["How long since it started?<br/>· logs, metrics, traces; dashboards"]:::step
        H5["Business numbers: orders per minute<br/>vs normal · logs, metrics, traces"]:::step
        H6["How important is the service?<br/>· service importance"]:::step
        H1 --> H2 --> H3 --> H4 --> H5 --> H6
    end

    SEV(["Severity: High / Mid / Low"]):::good

    I --> S1
    I --> S2
    I --> S3
    S1 --> SH
    S2 --> SH
    S3 --> SH
    SH --> SEV

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style S1 fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
    style S2 fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
    style S3 fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
    style SH fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
```

The exact rule for which answers mean High, Mid or Low will be set later. That rule will also say what to do when some data is missing. Without the data, the platform can't measure the real damage, and setting the severity too low means the incident gets less attention than it needs.

### The alert for each incident
The tables below run the three incidents (the reference scenario and its variations) through the two general tables above: first deciding whether the alert is an incident, then setting how severe it is. The alerts, times and numbers are modelled values.

Assumption: the exact rules aren't set yet. Here we assume that a rule exists which decides whether an alert is an incident, and a rule exists which sets the severity. Both rules also cover the cases where some data is missing, or where the severity can't be determined. So the answers below ("Declared an incident?" and "Severity") are expected values. They can change once the exact rules are set, for all three incidents. The data that's missing is listed in each table, and is handled when the investigation reaches it.

#### Is it an incident?

| | Incident A | Incident B | Incident C |
|---|---|---|---|
| **Alert** | "HTTP 5xx error rate above 5% for 2 minutes" | "Error rate on `/cart/discount` above 5% for 2 minutes" | "Load balancer 502 rate above 5% for 2 minutes" |
| **Fired at** | 14:05 | 10:18 | 02:42 |
| **It's not part of an open incident** | No open incident | No open incident | No open incident |
| **Users are affected** | Yes: `/checkout` 0.2% → **100%** failing; whole app about 18% | Yes: `/cart/discount` 0% → about **70%** failing | Yes: about **25%** of all requests failing, normal is near 0% |
| **It's costing money** | Yes: orders per minute drop to **zero** | Yes: discounted orders drop; others continue | Unclear: app metrics are missing from 02:30 |
| **It doesn't fix itself soon** | Yes: still happening | Yes: still happening | Yes: still happening |
| **It's not known noise** | Never noise before | Never noise before | Never noise before |
| **Data missing** | None | None | App logs and app metrics from 02:30 (only the load balancer's view is left), so "It's costing money" can't be answered |
| **Declared an incident?** | Yes | Yes | Yes |

#### How severe?

| | Incident A | Incident B | Incident C |
|---|---|---|---|
| **Situation** | Complete outage of `/checkout`; for the whole app, a partial outage | Partial outage of `/cart/discount` | Partial outage **and** latency degradation |
| **Questions for the situation** | 1. One service or several?<br>2. If several, is it a shared dependency? | 1. Which 70%: all users some of the time, or some users all of the time?<br>2. One endpoint or all?<br>3. One server copy or all?<br>4. One region or all? | 1. Which 25%: all users some of the time, or some users all of the time?<br>2. One endpoint or all?<br>3. One server copy or all?<br>4. How much slower than normal?<br>5. Are requests starting to fail from timeouts? |
| **Answers** | 1. One: only `/checkout`<br>2. No: the rest of the app works | 1. Some users all of the time: only orders with a discount code<br>2. One: `/cart/discount`<br>3. Only the 3 new copies (v1.9.0), not the old one<br>4. All regions | 1. All users some of the time<br>2. All endpoints<br>3. Unknown: app data is missing<br>4. Slower on the requests that succeed (load balancer view only)<br>5. Can't tell: app data is missing |
| **Error rate: increasing, decreasing or staying constant?** | Staying constant | Increasing: the rollout reaches more copies (3 of 4 by 10:20) | Staying constant |
| **How many requests are affected?** | Every checkout request | Every discount request on the 3 new copies | About 1 in 4 requests |
| **Which endpoints, and is it a critical path?** | `/checkout`; yes, payment | `/cart/discount`; no, users can still buy without a code | All endpoints; yes, everything is affected |
| **How long has it lasted?** | Since 14:03 | Since 10:16 | Since 02:40 |
| **Business numbers** | Orders per minute at **zero**: every order lost | Discounted orders near zero; other orders normal | Unknown: app metrics are missing |
| **How important is the service?** | Highest: payment | Lower: discounts | Highest: the whole app |
| **Data missing** | The money lost (only the orders lost are known) | The money lost (only the orders lost are known) | App logs and app metrics from 02:30, host metrics and traces, so which copies, timeouts and business numbers are unknown |
| **Severity** | **High:** critical path fully down, every order lost | **Mid:** one feature broken, other orders still go through | **High until the scope is known:** all pages affected |

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TB
    subgraph EA["Incident A"]
        direction TB
        A1(["Alert: HTTP 5xx error rate<br/>above 5% for 2 minutes"]):::bad
        A2["Tests: no open incident, users affected,<br/>orders at zero, still happening,<br/>never noise before"]:::check
        A3["Incident declared"]:::agent
        A4["Situation: complete outage<br/>of /checkout"]:::step
        A5["Answers: only /checkout, not shared,<br/>staying constant, every checkout,<br/>critical path, payment"]:::step
        A6(["High"]):::bad
        A1 --> A2 --> A3 --> A4 --> A5 --> A6
    end

    subgraph EB["Incident B"]
        direction TB
        B1(["Alert: error rate on /cart/discount<br/>above 5% for 2 minutes"]):::bad
        B2["Tests: no open incident, users affected,<br/>discounted orders drop, still happening,<br/>never noise before"]:::check
        B3["Incident declared"]:::agent
        B4["Situation: partial outage<br/>of /cart/discount"]:::step
        B5["Answers: only orders with a code,<br/>only the 3 new copies, increasing,<br/>not critical path, discounts"]:::step
        B6(["Mid"]):::check
        B1 --> B2 --> B3 --> B4 --> B5 --> B6
    end

    subgraph EC["Incident C"]
        direction TB
        C1(["Alert: load balancer 502 rate<br/>above 5% for 2 minutes"]):::bad
        C2["Tests: no open incident, users affected,<br/>money unclear, still happening,<br/>never noise before"]:::check
        C3["Incident declared"]:::agent
        C4["Situation: partial outage<br/>and latency degradation"]:::step
        C5["Answers: all endpoints, copies unknown,<br/>staying constant, 1 in 4 requests,<br/>app data missing"]:::step
        C6(["High until the<br/>scope is known"]):::bad
        C1 --> C2 --> C3 --> C4 --> C5 --> C6
    end

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style EA fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
    style EB fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
    style EC fill:transparent,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:4 4
```

---

## 3.2 Service context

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
  - each request is checked (is the user allowed, is the input valid)
  - a fixed pool of database connections is shared
  - caching, timeouts and rate limits protect the app
  - heavy work goes to background jobs
  - every request is logged and measured
- **Inside one request:** receive, route, middleware, handler (reads config, calls the database or other services), and if something fails, an exception goes to the error handler. It picks **4xx** (the client sent something wrong) or **5xx** (the server failed), logs it and responds.
- **The API layer** (HTTP endpoints, maybe behind an API gateway) receives outside requests. The **database** keeps customer information across restarts, with backups.

### Where the evidence comes from
The organisation's tools hold the evidence. Each one is reached through a connector, which is part of the fetch layer: it talks to the tool's public API, read-only, picks only the data needed for the incident, and makes a copy. The cleaning layer then removes any prohibited sensitive information, and only the cleaned copy reaches the AI agent. The connector also translates what each tool gives into one common format (alert, log, metric, trace, deployment, error event, and so on for the other sources). The platform only needs the result each tool produces, never its internals; changing a tool means changing only its connector.

If the organisation uses an external error-tracking platform, it's read as part of logs, metrics, traces, through the same fetch and cleaning layers: its notifications (webhooks) for new errors arrive with no delay, and its API gives the details, reusing its own grouping of errors.

---

## 3.3 Logs

The organisation's application should write a log entry for each event, so the platform can read what happened. A log entry records one event with the 5 W's and 1 H, in a structured format (fields, not free text), with no passwords, secrets or personal data. If any still appear, the cleaning layer removes them before the AI agent sees the log.

| W/H | Field |
|---|---|
| When | Timestamp |
| What | Event message, log level (ERROR, WARNING, INFO), status code |
| Where | Service, version, environment, server, function |
| Who | Request ID |
| Why | Error type, stack trace |
| How | Endpoint, duration |

Logs show what failed and where, but they **can't tell how often**: they are single events, not counts; they rarely record every successful request; and they are often sampled (only some lines are kept) or dropped under load. Frequency comes from metrics (3.4).

| | Incident A | Incident B | Incident C |
|---|---|---|---|
| **What the logs show** | `ERROR` on every `/checkout` request: invalid URL in `PAYMENT_PROVIDER_URL`, version v1.8.0 | `ERROR` `TypeError` in the discount function, only on `/cart/discount` requests, only from v1.9.0 copies | **Nothing from 02:30 to 03:05.** The log shipping stopped, so the app's own logs for the window are missing. |
| **What it tells us** | The error names the config key `PAYMENT_PROVIDER_URL` | The stack trace points to the discount function, only in v1.9.0 | A gap, not a clue |

---

## 3.4 Metrics

The numbers the organisation's application should expose, and what each one answers:

| Measurement | What it answers |
|---|---|
| **Total request count, failed request count** (by status code, endpoint, server copy and region), **error rate** = failed ÷ total | How many failed, out of how many, and where |
| **Latency** as a distribution (p50, p95, p99), server side per endpoint, and **timed-out requests** | Is it slow, and for whom? An average hides the users waiting 8 seconds. |
| **CPU utilisation** per copy and how often it touches 100%, **saturation** (work waiting for the CPU), **throttling**, time of day | Is the CPU the bottleneck? |
| **Memory per process over time**, the memory limit, restarts and **out-of-memory kills**, garbage collection | Is memory leaking? |

Errors by version come from combining failed requests by server copy with the deployment history (which version runs on which copy). Orders per minute are counted as successful requests to the checkout endpoint per minute.

**The organisation's metrics system** collects accurately on a fixed interval, labels every number (service, endpoint, server, region, status code), stores it over time, answers queries over time windows, alerts on thresholds, and stays up during the incident it's supposed to show.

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
| U3-7 | How the money lost is calculated (average order value). | |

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
| A3-6 | A rule exists which decides whether an alert is an incident or noise, and which severity it gets, including when some data is missing or the severity can't be determined. | Provisional | The exact rules are set, and the three incidents are checked against them. |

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
