# Layer 4 — Functional and Non-Functional Requirements: Questions

Source: `AI_SRE_Engineering_Worksheet_1.pdf`, Layer 4.

**Central question:** What must the system do, and how well must it do it?

**Built from:** Artifacts 1, 2 and 3 (Product Requirements Document, Scope and Constraints Document, Incident and Evidence Catalog).

**Focus for this layer:** Distinguish what the system does from how well it must do it. Every requirement must be measurable; a requirement that cannot be tested is not yet a requirement.

**Deliverable:** Artifact 4 — Requirements Specification (Requirement ID · Description · Priority · Measurement · Acceptance criterion · Validation method · Related milestone).

---

## A. Functional Requirements

**Q4.1** An engineer submits an incident to the platform. What sequence of operations should happen after submission?

**Q4.2** Monitoring systems send the same alert multiple times. How should the platform prevent duplicate investigations?

**Q4.3** An investigation is created without sufficient context to identify the affected application. Which information should be mandatory?

**Q4.4** An investigation needs information from several external systems. How should the evidence collection process work?

**Q4.5** The agent identifies three possible causes for an incident. How should these competing hypotheses be represented?

**Q4.6** The system has collected evidence and needs to determine the most likely root cause. How should diagnoses be generated?

**Q4.7** Two hypotheses have conflicting supporting evidence. How should the system evaluate and compare them?

**Q4.8** The AI cannot confidently identify a root cause. How should the system represent an inconclusive diagnosis?

**Q4.9** A diagnosis indicates that a code change is required. How should the system convert the diagnosis into a proposed patch?

**Q4.10** A patch has been generated, but its correctness is unknown. How should the platform test it?

**Q4.11** A patch passes automated tests but could affect production. How should a human review and authorize it?

**Q4.12** A patch has been approved. How should the platform execute the authorized operation?

**Q4.13** A repair has been applied, but the service may still be unhealthy. How should the platform verify recovery?

**Q4.14** An engineer wants to stop an ongoing investigation. How should cancellation work?

**Q4.15** An engineer needs to understand every action taken during an incident. How should the platform expose its timeline?

## B. Non-Functional Requirements

**Q4.16** The incident intake service becomes unavailable occasionally. What reliability target should it meet?

**Q4.17** A worker crashes halfway through an investigation. How should the system recover without losing progress?

**Q4.18** PostgreSQL becomes unavailable while several incidents are active. What should happen to the ongoing investigations?

**Q4.19** Monitoring detects an incident, but the platform takes several minutes to acknowledge it. How should acknowledgement latency be measured and bounded?

**Q4.20** An investigation continues consuming resources indefinitely. What maximum execution duration should be enforced?

**Q4.21** An incident triggers hundreds of model calls and unexpectedly increases the cloud bill. What expenditure limits should be enforced?

**Q4.22** Several incidents arrive simultaneously. How should the system manage concurrent investigations?

**Q4.23** Application logs contain customer information and credentials. How should the platform protect sensitive information?

**Q4.24** The database is corrupted and the team needs to restore operations. What recovery guarantees should be established?

**Q4.25** A complete platform failure occurs. How long can the organization tolerate the platform remaining unavailable?

**Q4.26** Engineers cannot determine why investigations are slow. Which performance measurements should the platform expose?

**Q4.27** An external dependency becomes degraded but is not completely unavailable. How should the platform respond?

## C. Quantifying Requirements

For every question in this part, propose a value, explain the rationale, and mark every unmeasured value as provisional.

**Q4.28** An engineer submits an incident and expects an immediate response. What should the API intake p95 latency target be?

**Q4.29** The incident is accepted, but its processing event takes too long to become available to workers. What should the event publication p95 target be?

**Q4.30** A model provider occasionally takes several minutes to return a response. What maximum model-call duration should be allowed?

**Q4.31** A model returns malformed output several times for the same incident. How many model attempts should the platform permit?

**Q4.32** An approval request remains unanswered for several days. How long should an approval remain valid?

**Q4.33** An investigation generates excessive input and output tokens. How should cumulative token limits be established?

**Q4.34** The system receives more incidents than its workers can handle. What maximum concurrent investigation count should be enforced?
