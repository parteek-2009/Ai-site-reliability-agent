# Layer 8 — Distributed Workflows and State Machines: Questions

Source: `AI_SRE_Engineering_Worksheet_1.pdf`, Layer 8.

**Central question:** How does long-running work survive failure?

**Built from:** Artifacts 6 and 7 (System Architecture Document, Data and Interface Specification).

**Focus for this layer:** Establish why ordinary application code is insufficient for long-running, failure-prone processes before designing the workflow. Every state and transition must be explicit.

**Deliverable:** Artifact 8 — Workflow Specification (Temporal workflow definition · Activity inventory · State machine diagram · State transition table · Retry and timeout policies · Approval wait design · Cancellation behavior · Replay strategy · Reconciliation strategy · Failure scenarios).

---

## A. Workflow Fundamentals

**Q8.1** An incident investigation requires several operations that must happen in a particular order. How would you represent and coordinate this sequence?

**Q8.2** A normal Python function executes from beginning to end inside a process. How would its behavior need to change to support operations that continue independently of that process?

**Q8.3** Incident investigations can take several minutes or hours. What problems arise when the entire investigation is tied to one HTTP request?

**Q8.4** A worker crashes halfway through an investigation. What happens to its local variables and in-memory execution state?

**Q8.5** The platform restarts after a deployment, but several investigations are still active. Which information must survive the restart?

**Q8.6** An investigation needs to continue from its last completed step after a crash. Which execution guarantees would make this possible?

**Q8.7** Engineers need to understand which operations were completed before a worker crashed. How should execution history be preserved?

**Q8.8** A workflow restarts after a failure and must reconstruct its previous progress. How could historical execution records be used to reproduce that progress?

**Q8.9** The workflow engine re-executes workflow code to reconstruct state. Which restrictions must be imposed on workflow code to ensure repeatable behavior?

**Q8.10** Workflow code needs to coordinate operations, while external operations need to communicate with databases and model providers. How should these responsibilities be separated?

**Q8.11** An external model call succeeds, but the workflow process crashes before recording the result. How should the external operation be retried and reconciled?

## B. Temporal

**Q8.12** The engineering team currently manages long-running tasks using background threads and custom database flags. These tasks frequently lose progress after crashes. Which durable execution system could replace this approach?

**Q8.13** Several investigations need to survive worker restarts and resume from their previous state. How should the platform preserve workflow progress?

**Q8.14** A workflow exists in the system, but no process is available to execute its next operation. Which component should poll for and execute pending work?

**Q8.15** Multiple workflows need to be distributed across different worker processes. How should work be routed to the appropriate workers?

**Q8.16** A workflow needs to call an external API or database. Which execution unit should perform this operation?

**Q8.17** A model provider becomes unavailable temporarily. How should the platform retry a failed external operation?

**Q8.18** A model request takes too long and blocks workflow progress. Which time limits should be enforced around external operations?

**Q8.19** An investigation needs to pause until an engineer approves a patch. How can an external human decision resume the suspended workflow?

**Q8.20** An approval request remains unanswered for 24 hours. How could the workflow wait without occupying a Python process?

**Q8.21** An approval expires while the workflow is waiting. What should happen to the workflow?

**Q8.22** An engineer requests cancellation while the workflow is running. How should the workflow respond?

**Q8.23** A new version of the workflow code is deployed while existing investigations are still running. How should the system preserve compatibility with their previous execution histories?

**Q8.24** Temporal stores detailed internal execution history, while the product needs an auditable business timeline. How should these two representations remain separate?

## C. State Machine Design

**Q8.25** An incident can be received, investigated, diagnosed, repaired and resolved. Which states should the incident be allowed to occupy?

**Q8.26** An incident arrives for the first time and has not yet been investigated. Which initial state should represent this condition?

**Q8.27** An investigation has collected evidence, but no root cause has been validated. What conditions should be satisfied before moving it from investigating to diagnosed?

**Q8.28** A generated patch passes some tests but fails others. Under which conditions should it be allowed to move from testing to review?

**Q8.29** An action is awaiting human authorization. Which conditions must be satisfied before it can transition into applying?

**Q8.30** An approver rejects a proposed action. Which state should the action enter, and what should happen to the workflow?

**Q8.31** An approval request remains unanswered beyond its expiry time. How should the action and incident state change?

**Q8.32** An application crashes while a production operation is being executed. How should the platform represent the incomplete execution?

**Q8.33** The dispatcher times out, but the external system may already have applied the change. How should this uncertain outcome be represented?

**Q8.34** The platform cannot determine whether an external operation succeeded. Which reconciliation process should establish the actual state?

**Q8.35** A repair is successfully applied, but independent verification detects continuing failures. How should the incident transition?

**Q8.36** An engineer cancels an investigation before any external changes have occurred. Which state transitions should be permitted?

**Q8.37** An engineer requests cancellation after a production write has started. How should the system handle cancellation without pretending that the external operation has been reversed?

**Q8.38** Two workers attempt to transition an incident into incompatible states. How should invalid transitions be prevented?

**Q8.39** Several systems maintain information about incident progress. Which system should own the canonical business state?

## D. Distributed Systems Failures

**Q8.40** A workflow retries an operation after a worker crash, and the operation may be delivered more than once. What delivery guarantee does this represent?

**Q8.41** An application discards an operation if it cannot confirm delivery, even if that means the operation may never execute. What delivery guarantee does this represent?

**Q8.42** An external API may successfully execute a write even when the caller receives a timeout. Why is guaranteeing exactly-once execution of arbitrary external side effects difficult?

**Q8.43** An incident triggers an API retry, a workflow retry and an SDK retry simultaneously. How could these independent retries multiply the number of requests?

**Q8.44** Three components independently retry the same failing model request. How should retry ownership be centralized?

**Q8.45** A remote operation times out, but the external process may still be running. How should the system handle the uncertain execution?

**Q8.46** PostgreSQL becomes unavailable while a workflow is collecting evidence. Which operations can safely continue, and which must stop?

**Q8.47** Temporal becomes unavailable while the API is receiving new incidents. How should the platform preserve incoming work?

**Q8.48** A production write has an unknown outcome after a timeout. How should the platform establish the external state before deciding whether another operation is safe?
