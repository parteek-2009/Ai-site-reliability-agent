# Layer 7 — Data Architecture, APIs and Event Design: Questions

Source: `AI_SRE_Engineering_Worksheet_1.pdf`, Layer 7.

**Central question:** How is the incident lifecycle represented as data?

**Built from:** Artifacts 4 and 6 (Requirements Specification, System Architecture Document).

**Focus for this layer:** Every object the platform and the agent produce must have a defined structure, an owner and an identity. If it cannot be stored, referenced and replayed, it is not yet designed.

**Deliverable:** Artifact 7 — Data and Interface Specification (Entity relationship diagram · PostgreSQL schema · Pydantic contracts · API specification · Event schemas · Event sequencing rules · Outbox design · Idempotency rules · SSE timeline design).

---

## A. Data Modeling

**Q7.1** An incident arrives without a globally unique reference. How should the platform identify it across requests, workflows and services?

**Q7.2** The platform supports hundreds of applications and multiple environments. How should each incident be associated with its corresponding service and environment?

**Q7.3** An engineer collects a log, a metric and a distributed trace. How should each piece of collected information be represented as a reusable record?

**Q7.4** Evidence records need to be independently verified and traced back to their origin. Which attributes should every evidence record contain?

**Q7.5** An investigation generates four competing explanations for the same failure. How should the platform represent and distinguish these hypotheses?

**Q7.6** The agent selects one likely explanation after evaluating evidence. How should the resulting diagnosis be represented?

**Q7.7** A diagnosis explains the cause, but an action describes a proposed change. How should the platform distinguish these two objects?

**Q7.8** An agent proposes changing three lines of code. How should the resulting patch be represented and stored?

**Q7.9** An investigation produces multiple possible changes. How should each proposed operation be represented independently?

**Q7.10** A production action requires human authorization. What information should an approval record preserve?

**Q7.11** A production action is attempted several times because of network failures. How should each attempt be represented?

**Q7.12** An external system returns an execution response. How should the platform preserve the execution outcome?

**Q7.13** A repair needs to be evaluated against service health. How should the resulting verification record be represented?

**Q7.14** The model makes several calls during an investigation. Which information should be preserved for every model attempt?

**Q7.15** The platform needs to limit financial exposure before executing model calls. How should budget reservations be represented?

**Q7.16** Multiple components need to communicate changes in incident state. How should those changes be represented as events?

**Q7.17** An investigation produces large logs, reports and patch files. How should the platform reference and manage these artifacts?

## B. Database Design

**Q7.18** The incident lifecycle contains incidents, evidence, hypotheses, diagnoses, patches, approvals and execution attempts. Which of these should become independent PostgreSQL tables?

**Q7.19** A diagnosis belongs to an incident, but an incident may have multiple diagnoses. How should the database enforce this relationship?

**Q7.20** Two incoming requests accidentally attempt to create the same incident. Which database constraints could prevent duplicate records?

**Q7.21** Approval decisions and execution history must remain auditable. Which records should be immutable?

**Q7.22** An incident has hundreds of evidence records and several patch candidates. How should relationships between these records be represented?

**Q7.23** An engineer needs to inspect every previous approval decision. How should approval history be stored?

**Q7.24** Two workers attempt to update the same incident simultaneously. How should the database prevent inconsistent updates?

**Q7.25** An incident progresses through several states, and two components attempt to modify it concurrently. How should state versions be tracked?

**Q7.26** Some information is highly structured while other information varies between evidence types. Which fields should be normalized into columns, and which could be represented using JSONB?

**Q7.27** The application schema changes as new features are introduced. How should database migrations be managed without losing existing information?

## C. API Design

**Q7.28** An external monitoring system needs to submit an incident. Which endpoint and request contract should the platform expose?

**Q7.29** An engineer needs to inspect an existing incident. How should the API retrieve its current state?

**Q7.30** An engineer wants to reconstruct the complete investigation. How should the API expose its event timeline?

**Q7.31** An engineer needs to review an AI-generated patch. How should the API expose the corresponding artifact safely?

**Q7.32** An engineer wants to authorize a proposed production action. Which API operation should accept the approval?

**Q7.33** An engineer determines that a proposed patch is unsafe. How should the API record the rejection?

**Q7.34** An operator needs to stop an ongoing investigation. How should cancellation be requested?

**Q7.35** An orchestrator needs to determine whether the API process is running. Which endpoint should expose this information?

**Q7.36** A deployment system needs to determine whether the API is ready to accept traffic. How should readiness be exposed?

**Q7.37** The observability stack needs access to application metrics. Which endpoint should expose them?

**Q7.38** An API request fails because the user lacks permission. How should the platform communicate this failure consistently?

**Q7.39** Different user types need different access rights. How should authentication and authorization be incorporated into API design?

**Q7.40** External integrations depend on API contracts that may evolve over time. How should the platform support versioning?

**Q7.41** An engineer requests a patch artifact, but its internal filesystem path is exposed in the response. How should artifact access be abstracted?

## D. Event Architecture

**Q7.42** An incident passes through 20 operations, but the dashboard only shows its current status. How could engineers reconstruct the entire history of the investigation?

**Q7.43** Multiple components need to react when an incident changes state. How could the architecture support event-driven communication?

**Q7.44** Several independent systems need to exchange events with consistent metadata. Which standard could provide a common event envelope?

**Q7.45** An event is generated by the workflow engine, but downstream consumers cannot identify its source or destination. Which common fields should every event contain?

**Q7.46** Two events have identical payloads but represent different occurrences. How should each event be uniquely identified?

**Q7.47** Events arrive in a different order from the order in which operations occurred. How should sequencing be handled?

**Q7.48** Several incidents progress simultaneously. Should events be globally ordered or ordered independently within each incident?

**Q7.49** A consumer receives the same event multiple times. How should it prevent duplicate processing?

**Q7.50** A consumer receives an event before receiving an earlier event. How should it detect and handle out-of-order delivery?

**Q7.51** A dashboard disconnects while receiving an incident timeline. How should it resume receiving updates without losing events?

**Q7.52** An engineer needs to receive real-time incident updates without repeatedly polling the API. Which streaming mechanism could support this?

**Q7.53** The Temporal workflow engine maintains its own execution history. Why would exposing that internal history directly as the public incident timeline create architectural coupling?

## E. The Distributed Transaction Problem

**Q7.54** PostgreSQL successfully creates an incident, but Temporal becomes unavailable before the corresponding workflow starts. How can the platform prevent the incident from remaining permanently unprocessed?

**Q7.55** Temporal successfully starts a workflow, but PostgreSQL fails to save the corresponding incident record. How could this create inconsistent application state?

**Q7.56** Two independent systems need to commit related changes. Why would an ordinary PostgreSQL transaction be insufficient to guarantee atomicity across both systems?

**Q7.57** The API needs to save an incident and reliably arrange for a background workflow to start, even if the process crashes between these operations. Which transactional messaging pattern could solve this?

**Q7.58** A durable event has been stored but has not yet been delivered to Temporal. How should a background dispatcher discover and process pending events?

**Q7.59** The dispatcher starts a Temporal workflow successfully but crashes before marking the event as delivered. What should happen when the dispatcher restarts?

**Q7.60** An API request is repeated because the client never received the original response. How could the system ensure that repeating the same operation does not produce duplicate effects?

**Q7.61** Multiple requests need to be recognized as attempts to perform the same logical operation. How should an idempotency key be generated, stored and enforced?

**Q7.62** A client reuses an existing idempotency key but sends a completely different payload. How should the API respond?

**Q7.63** The dispatcher retries workflow creation after losing the previous response. How could a stable workflow identifier prevent duplicate workflow creation?

**Q7.64** The team proposes Kafka to solve event delivery, but the initial platform has modest event volume. Under what workload or architectural conditions would Kafka become justified, and when would PostgreSQL plus an outbox be sufficient?
