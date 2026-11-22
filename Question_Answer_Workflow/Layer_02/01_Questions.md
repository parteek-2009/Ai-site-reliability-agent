# Layer 2 — Scope and Constraints: Questions

Source: `AI_SRE_Engineering_Worksheet_1.pdf`, Layer 2.

**Central question:** What are we allowed to build?

**Built from:** Artifact 1 (Product Requirements Document).

**Focus for this layer:** Architecture starts with constraints, not technology selection. Establish boundaries, budgets and assumptions before choosing any tool.

**Deliverable:** Artifact 2 — Scope and Constraints Document (Supported environments · Supported application types · Deployment boundaries · Budget constraints · Provider assumptions · Explicit non-goals · Unresolved dependencies).

---

## A. Environment

**Q2.1** An organization wants to deploy the platform across several engineering teams. Should the initial system serve one engineering organization or multiple independent organizations?

**Q2.2** The organization's applications use different programming languages. Which languages should the initial platform support?

**Q2.3** Some applications run on cloud infrastructure while others operate on private infrastructure. Which deployment environments should the platform support?

**Q2.4** The organization already uses monitoring platforms. How should the new platform integrate with these existing systems?

**Q2.5** The investigation requires logs, metrics and traces, but the platform currently has no access to them. Which data access permissions and integrations must be established?

**Q2.6** An engineer needs to understand whether a failure was caused by a recent deployment. How could the platform access deployment history and source repositories?

**Q2.7** Real production incidents contain sensitive information and are difficult to reproduce. Should the initial implementation use real incidents or sanitized synthetic fixtures?

## B. Scope

**Q2.8** Stakeholders expect a sophisticated dashboard, but the engineering team has limited time. Could the first version operate using only a CLI and HTTP API?

**Q2.9** The team is considering deploying the application on Kubernetes even though the initial workload is small. What operational problem would Kubernetes solve, and is that problem present yet?

**Q2.10** Engineers propose splitting every component into an independent microservice. What problems would this introduce, and does the initial workload justify them?

**Q2.11** The initial implementation requires an AI model, but the team is considering training its own model. What capabilities would justify developing a custom model?

**Q2.12** The team wants to operate its own GPU infrastructure. What workload, cost or control requirements would justify this investment?

**Q2.13** Several organizations may eventually use the platform. Which technical and security requirements would multi-tenant operation introduce?

**Q2.14** The AI can generate a repair but the team is not ready to let it modify production. How could execution be restricted to a disposable environment?

## C. Constraints

**Q2.15** The organization has a limited initial infrastructure budget. How should infrastructure spending be bounded?

**Q2.16** Every incident requires several model calls. How would you establish an acceptable model expenditure per incident?

**Q2.17** The organization experiences sudden traffic spikes and multiple services can fail simultaneously. How many concurrent incidents should the system support?

**Q2.18** Some investigations require several minutes to collect evidence and evaluate hypotheses. How long should an investigation be allowed to run?

**Q2.19** The model provider becomes unavailable during an incident. How should the platform behave?

**Q2.20** Several architectural requirements have not yet been validated. How would you distinguish fixed requirements from assumptions?

## D. Decisions and Assumptions

**Q2.21** The team records a decision to use PostgreSQL, but this choice is based on an unverified assumption about data volume. How would you distinguish this architectural decision from the assumption behind it?

**Q2.22** An assumption about model availability turns out to be false after implementation. Which assumptions could invalidate the architecture if they change?

**Q2.23** Multiple engineering decisions remain unresolved. How would you record these decisions, their rationale, their owners and the conditions required to validate them?
