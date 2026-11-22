# Layer 3 — SRE Fundamentals: Questions

Source: `AI_SRE_Engineering_Worksheet_1.pdf`, Layer 3.

**Central question:** How does an incident actually happen?

**Built from:** Artifacts 1 and 2 (Product Requirements Document, Scope and Constraints Document).

**Focus for this layer:** Understand the domain before designing the automation. Describe how software fails and how engineers investigate it; do not design the platform in this layer.

**Deliverable:** Artifact 3 — Incident and Evidence Catalog (Initial alert · Service context · Logs · Metrics · Traces · Deployment changes · Expected root cause · Supporting evidence · Contradicting evidence · Expected escalation behavior).

---

## A. Software Systems

**Q3.1** A user opens an application, but nothing appears on the screen. Trace the journey of their request through the underlying software components.

**Q3.2** A web application receives thousands of simultaneous requests. Which responsibilities must the application components perform to process these requests?

**Q3.3** A user sends an HTTP request, but the application returns an error. What happens between receiving the request and returning the response?

**Q3.4** An application needs to receive requests from external clients. What component should expose the communication interface?

**Q3.5** An application needs to persist customer information even after restarting. What component should manage that information?

**Q3.6** An engineer introduces a new version of an application. What sequence of operations takes place when that version is deployed?

**Q3.7** An application behaves differently after an environment variable changes, even though its source code remains identical. How would you distinguish the impact of configuration from the impact of application code?

**Q3.8** A deployment introduces a regression and causes previously working functionality to fail. How would you investigate and isolate the change responsible?

## B. Incident Management

**Q3.9** A production application suddenly stops responding to users. What conditions would cause the engineering team to declare and track this situation as an incident?

**Q3.10** The application is technically running, but 40% of requests are failing. How should the engineering team distinguish this from a complete outage?

**Q3.11** An application remains available, but its response time increases from 100 ms to 8 seconds. How should the engineering team characterize this situation?

**Q3.12** Engineers have collected logs, traces and deployment information but have not yet identified the underlying cause. What investigation process should they follow?

**Q3.13** Engineers identify the cause of an incident but still need to restore normal service. What actions could resolve the problem?

**Q3.14** A new deployment causes failures across the application. How could the engineering team return to a previously working version?

**Q3.15** An incident passes through several operational stages, from detection to closure. How would you define and track this lifecycle?

**Q3.16** An incident cannot be resolved by the first engineer who investigates it. How should responsibility move to another engineer or team?

## C. Observability

**Q3.17** Engineers need to understand what happened inside an application after an error occurred. What information should the application record about individual events?

**Q3.18** Management wants to know how many requests failed during the previous hour. What numerical measurements should the application expose?

**Q3.19** A request passes through five different services, and the final service returns an error. How could engineers reconstruct the journey of that request?

**Q3.20** Engineers have application logs but cannot determine how frequently a failure occurs. Why are logs alone insufficient?

**Q3.21** Users complain that the application is slow, but the engineering team has no measurement of response duration. Which metric should be collected?

**Q3.22** An application suddenly starts returning errors for 30% of requests. Which measurements would help establish the severity of the problem?

**Q3.23** A service becomes unavailable because its CPU is saturated. Which resource measurements would help identify this condition?

**Q3.24** An application starts crashing because it consumes increasing amounts of memory. Which measurements would help diagnose this behavior?

**Q3.25** A background processing system accumulates thousands of pending jobs. How would engineers measure and detect this accumulation?

**Q3.26** A failure begins immediately after a deployment. What deployment information should be available to correlate changes with incidents?

**Q3.27** A deployment happens at exactly the same time that error rates increase. Why is this insufficient by itself to prove that the deployment caused the incident?

## D. Operational Tooling

**Q3.28** An engineering team needs to collect numerical measurements from its applications and expose them for querying. Which responsibilities should its metrics collection system perform?

**Q3.29** Engineers want to visualize service health, error rates and resource consumption. Which capabilities should their monitoring dashboard provide?

**Q3.30** An organization operates multiple services and needs to reconstruct request journeys across them. Which instrumentation and telemetry standards would support this?

**Q3.31** The organization already uses an external error-tracking platform. How should the AI SRE platform consume information from it?

**Q3.32** The AI SRE platform needs information from several operational tools without directly depending on their internal implementations. How should this integration be designed?

## E. Practical Scenarios

> **Three incidents to model**
> - **Incident A — Configuration regression.** A deployment changes a configuration value and the application begins returning HTTP 500 errors.
> - **Incident B — Code regression.** A deployment introduces a defect in application code that causes previously working functionality to fail.
> - **Incident C — Insufficient evidence.** The application fails, but the available telemetry is incomplete and does not identify a cause.

**Q3.33** For each incident, which information should the platform collect before proposing a diagnosis?

**Q3.34** A hypothesis suggests that a recent deployment caused the incident. Which observations would strengthen this hypothesis?

**Q3.35** The deployment happened immediately before the incident, but the application logs show an unrelated database connection failure. Which observations would contradict the original hypothesis?

**Q3.36** The monitoring provider becomes unavailable during the investigation. How should the platform proceed?

**Q3.37** An investigation has exhausted its evidence sources but still cannot establish a root cause. Under which conditions should it stop and escalate?
