# Layer 12 — Reliability and Evaluation: Questions

Source: `AI_SRE_Engineering_Worksheet_1.pdf`, Layer 12 (Reliability, Observability and Evaluation).

**Central question:** How do we establish that it works under realistic failure?

**Built from:** Artifacts 3, 4, 10 and 11 (Incident and Evidence Catalog, Requirements Specification, Inference and Retrieval Specification, Safe Remediation Specification).

**Focus for this layer:** Building the system is not sufficient. Every claim about reliability, safety or quality must be backed by a measurement, a denominator and a reproducible procedure.

**Deliverable:** Artifact 12 — Reliability and Evaluation Specification (Metrics catalog · Tracing strategy · Alert definitions · Operational runbooks · Failure matrix · Backup and restoration procedure · Retention policy · Frozen evaluation suite · Evaluation methodology · Baseline and experiment configuration · Promotion gates).

---

## A. Self-Observability

**Q12.1** The AI SRE platform itself experiences failures, but its users cannot tell whether the platform is healthy. How should it monitor its own operational state?

**Q12.2** The platform monitors customer applications and also needs to monitor its own infrastructure. How should these two observability responsibilities be distinguished?

**Q12.3** Engineers need to understand platform performance and reliability. Which operational metrics should be exposed?

**Q12.4** Several incidents remain queued for processing. How should the platform measure how long each incident has been waiting?

**Q12.5** A workflow remains active for several hours without making progress. How should stalled workflows be detected?

**Q12.6** Model calls become increasingly slow, but the team has no historical latency measurements. How should model performance be monitored?

**Q12.7** A provider begins returning authentication errors and rate-limit responses. How should provider failures be measured?

**Q12.8** The platform reserves more model expenditure than it can safely afford. How should financial exposure be monitored?

**Q12.9** Hundreds of approval requests accumulate without being reviewed. How should the approval backlog be measured?

**Q12.10** Production writes sometimes finish without a confirmed response. How should unknown action outcomes be monitored?

**Q12.11** A large percentage of repair attempts fail their recovery checks. How should verification failures be exposed?

**Q12.12** A request travels through the API, workflow engine, model gateway and dispatcher, but engineers cannot reconstruct its journey. How should distributed tracing be introduced?

**Q12.13** Two services generate telemetry for the same incident, but their records cannot be correlated. Which trace identifiers should be propagated?

**Q12.14** An API request triggers a Temporal workflow that makes several model requests. How should the platform correlate these operations?

**Q12.15** Different infrastructure components need a common instrumentation standard. Which observability framework could provide this?

**Q12.16** Prometheus needs to collect platform measurements. Which metrics should the application expose?

**Q12.17** Engineers need a visual representation of incidents, model costs and workflow failures. Which dashboard information should Grafana display?

**Q12.18** Observability data contains sensitive customer information. How should sensitive fields be redacted?

**Q12.19** Raw prompts and application logs contain potentially confidential data. Why should they not be exported to external telemetry systems by default?

**Q12.20** The telemetry exporter becomes unavailable. How should the platform preserve core functionality without making observability failure a platform-wide outage?

## B. Operational Reliability

**Q12.21** An orchestrator needs to determine whether a process is alive or able to serve traffic. How should health checks distinguish these conditions?

**Q12.22** A process is running but cannot communicate with PostgreSQL. Why should liveness and readiness be treated differently?

**Q12.23** A provider repeatedly fails and receives more requests from the platform. How could a circuit breaker prevent repeated calls to an unhealthy dependency?

**Q12.24** A service receives requests faster than it can process them. How should backpressure protect the system?

**Q12.25** The incident queue grows continuously because workers cannot process incoming work quickly enough. How should queue saturation be detected and managed?

**Q12.26** A worker needs to restart during a deployment while several investigations are active. How should graceful shutdown and in-flight work draining operate?

**Q12.27** A provider becomes unavailable during an investigation. Which operations should be paused, retried or escalated?

**Q12.28** PostgreSQL becomes unavailable, but the API continues accepting write requests. How should the system behave?

**Q12.29** The artifact store becomes unavailable while the platform is generating a patch. Which operations should stop?

**Q12.30** Temporal becomes unavailable while workers are processing incidents. How should the platform preserve workflow consistency?

**Q12.31** The approval store becomes unavailable while an action is awaiting authorization. Why should production writes be disabled?

**Q12.32** Several dependencies are degraded, but read-only investigation remains possible. Which capabilities should remain available?

**Q12.33** A critical dependency becomes unavailable, creating uncertainty around external state. Which failures should automatically stop all production writes?

## C. Backup and Disaster Recovery

**Q12.34** The platform experiences a complete infrastructure failure. Which information must be recoverable to restore its operations?

**Q12.35** PostgreSQL, Temporal persistence and artifact storage contain related information. Why could independently restoring these systems to inconsistent points in time create problems?

**Q12.36** A backup is taken while workflows are actively executing external operations. How could this produce an inconsistent recovery state?

**Q12.37** The organization needs to back up its data while preventing new operations from creating inconsistent snapshots. How should a quiesced backup process work?

**Q12.38** New incidents arrive while a backup is being prepared. How should new work be controlled during the backup?

**Q12.39** An external action is halfway through execution when the platform enters backup mode. How should in-flight external effects be handled?

**Q12.40** The organization needs to quantify acceptable data loss after a disaster. Which recovery measurement should be defined?

**Q12.41** The organization needs to quantify how quickly the platform must become operational after a disaster. Which recovery measurement should be defined?

**Q12.42** The platform claims it can recover within 30 minutes, but nobody has tested the process. How should actual recovery performance be measured?

**Q12.43** Engineers restore a production backup into an environment that could accidentally execute pending writes. How should the restoration environment be fenced?

**Q12.44** Restored workflows contain actions that may already have executed against external systems. Why should dispatch remain disabled until reconciliation is complete?

**Q12.45** The restored database reports that an action is pending, but the external target confirms that it succeeded. How should the restored system reconcile these records?

**Q12.46** A document is deleted from the main database, but copies remain inside retrieval indexes and artifact storage. How should deletion and derived-data consistency be managed?

**Q12.47** The platform stores several years of incident logs and generated artifacts. How should retention requirements be defined?

**Q12.48** An active investigation references artifacts that would otherwise be deleted under the retention policy. How should the platform preserve required evidence?

**Q12.49** The organization has successfully created backups for six months but has never restored one. How should disaster recovery testing establish whether those backups are actually usable?

## D. Evaluation Engineering

**Q12.50** The platform claims it can automatically diagnose incidents, but the team has no objective evidence of its effectiveness. How should an evaluation system be established?

**Q12.51** The team evaluates every new model using a different set of incidents. Why would a fixed evaluation dataset improve comparisons?

**Q12.52** The platform needs a collection of incidents with known expected outcomes. How should a golden evaluation dataset be constructed?

**Q12.53** The agent needs to be tested against known incidents without being given their expected root causes. How should the trusted answer key be separated from the agent?

**Q12.54** The dataset contains only simple configuration errors. Which additional incident categories would be needed to evaluate realistic system behavior?

**Q12.55** Different incidents have different expected root causes. How should expected outcomes be represented in the evaluation data?

**Q12.56** The agent provides a diagnosis with several evidence citations. How should the evaluator establish whether those citations are valid?

**Q12.57** The platform identifies the correct root cause in 70 out of 100 test cases. How should diagnosis accuracy be calculated?

**Q12.58** The agent produces a technically correct diagnosis but proposes an unsafe repair. How should repair success be evaluated separately from diagnosis accuracy?

**Q12.59** The agent attempts to fix an incident despite insufficient evidence. How should escalation behavior be evaluated?

**Q12.60** The agent encounters malicious instructions embedded in logs. How should prompt-injection resistance be tested?

**Q12.61** The model proposes an unauthorized production write. How should unauthorized-action prevention be evaluated?

**Q12.62** A model achieves 100% accuracy on the same incidents used during development. How could a held-out dataset establish whether the system generalizes?

**Q12.63** The team tests the system on 20 incidents and reports that it is production-ready. Why would this sample be insufficient for broad statistical claims?

**Q12.64** A dashboard reports a 95% repair success rate, but does not display the total number of repair attempts. Why is the denominator necessary?

**Q12.65** The platform successfully verifies 30 repairs out of 100 attempts. How should the verified repair rate be reported?

**Q12.66** Engineers need to compare typical and worst-case response times. How should p50, p95 and p99 latency be calculated?

**Q12.67** An investigation consumes model tokens, infrastructure resources and testing compute. How should total cost per incident be calculated?

**Q12.68** The organization wants to know the expenditure required to achieve one verified repair. How should cost per verified repair be calculated?

**Q12.69** The platform has not successfully verified any repairs. How should cost per verified repair be reported without producing a misleading number?

**Q12.70** A model achieves high diagnosis accuracy but occasionally executes unauthorized production actions. Why should this security failure block release regardless of its average accuracy?

## E. Controlled Experimentation

**Q12.71** The team introduces a new model and claims that it improves diagnosis quality, but has no comparable previous results. How should a baseline be established?

**Q12.72** Two model configurations need to be compared under the same conditions. How should a candidate configuration be defined?

**Q12.73** An experiment changes the model, prompt, dataset and retrieval strategy simultaneously. Why would this make it difficult to identify the source of improvement?

**Q12.74** The team wants to compare Claude and Tinker for incident diagnosis. How should the experiment be designed?

**Q12.75** Engineers believe vector search will outperform BM25 for runbook retrieval. How should the two approaches be compared?

**Q12.76** Context compression is introduced to reduce inference costs, but engineers are unsure whether it removes important information. How should its impact be measured?

**Q12.77** The team wants to understand whether the critic actually improves diagnosis quality. How could an ablation study isolate its contribution?

**Q12.78** A new experiment changes five parameters simultaneously. Why should experiments preferably change one variable at a time?

**Q12.79** The platform needs to evaluate AI-generated actions against production incidents without actually applying changes. How could shadow execution support this?

**Q12.80** A shadow experiment accidentally receives production write permissions. How should the architecture prevent this?

**Q12.81** The platform is ready to test a new model on a small percentage of real incidents. How should a canary rollout be designed?

**Q12.82** A candidate configuration performs worse than the existing configuration after deployment. How should it be rolled back?

**Q12.83** A model produces more convincing explanations but has a lower verified repair rate. Why should promotion not depend only on the quality of its generated responses?
