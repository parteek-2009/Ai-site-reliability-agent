# Layer 13 — Implementation Planning and Delivery: Questions

Source: `AI_SRE_Engineering_Worksheet_1.pdf`, Layer 13 (Implementation Planning and Delivery).

**Central question:** How do we build it?

**Built from:** Artifacts 1 to 12.

**Focus for this layer:** By this point the team holds a complete architecture. Convert everything discovered into an executable engineering plan. Every milestone must end in an observable, demonstrable outcome.

**Deliverable:** Artifact 13 — Complete Implementation Plan (Repository structure · Dependency graph · Technology versions to verify · Milestones M0-M5 · Task breakdown · File ownership · Testing commands · Acceptance criteria · Manual demos · Deliverables · Risks and unresolved dependencies · Human approval gates).

---

## A. Repository Design

**Q13.1** The engineering team needs to organize its growing Python codebase. How should the repository's package structure be designed?

**Q13.2** The API, workflow engine and agent share several data structures. Where should common contracts live?

**Q13.3** The API needs to communicate with the workflow engine. Which modules should own this integration?

**Q13.4** Multiple model providers require separate implementations. Where should their adapters live?

**Q13.5** The agent contains several reusable capabilities. How should skills be organized inside the repository?

**Q13.6** The retrieval engine needs ingestion, indexing and search capabilities. Where should this functionality be placed?

**Q13.7** The sandbox requires separate security and execution logic. How should it be isolated from ordinary application modules?

**Q13.8** The platform needs independent recovery verification. Where should verification logic live?

**Q13.9** The evaluation system needs datasets, test cases and scoring logic. How should these be organized?

**Q13.10** The initial milestone does not require every planned module. Which modules should be included in M0, and which should be deferred?

**Q13.11** The platform contains configuration values, API keys and production credentials. How should these be separated?

**Q13.12** Engineers need to modify prompts without losing historical versions. How should prompts be versioned?

**Q13.13** Different developers use different dependency versions locally. How should dependency locking ensure reproducible environments?

## B. Development Toolchain

**Q13.14** Developers need a consistent mechanism to install and manage Python dependencies. Which dependency management approach should the project adopt?

**Q13.15** Two developers install the same dependencies but receive different versions. How could a lockfile prevent this inconsistency?

**Q13.16** Developers need PostgreSQL, Temporal and other supporting services running locally. How should the development environment orchestrate them?

**Q13.17** A new engineer joins the team and needs to run the entire platform without manually configuring every dependency. Which services should the local development environment contain?

**Q13.18** Code changes are frequently merged without checking formatting, types or tests. How should the CI pipeline validate each change?

**Q13.19** Python code contains inconsistent formatting and common linting errors. Which static analysis tool should be introduced?

**Q13.20** The platform contains several modules with unclear input and output types. How could static type checking detect incorrect assumptions?

**Q13.21** The team needs to verify application behavior automatically. Which testing framework should be used?

**Q13.22** Unit tests need to run without paying for external model calls, while some integration tests require real providers. How should offline tests and paid integration tests be separated?

**Q13.23** A developer accidentally runs an integration test using production credentials. How should the development and testing environments prevent this?

## C. Testing Strategy

**Q13.24** A Python function processes an incident but produces incorrect output for certain inputs. Which tests should isolate this behavior?

**Q13.25** The API writes an incident to PostgreSQL, but the record contains incorrect relationships. Which database integration tests should validate this?

**Q13.26** A Temporal workflow needs to wait for approval and resume after a signal. How should workflow behavior be tested?

**Q13.27** The model adapter works with mocked responses but fails when communicating with the real provider. Which integration tests are required?

**Q13.28** The sandbox needs to execute code against an actual disposable service. How should this environment be tested?

**Q13.29** The agent can be manipulated using malicious log content. Which security tests should validate its boundaries?

**Q13.30** Some behaviors cannot be fully verified through automated tests. Which manual demonstrations should be required before release?

**Q13.31** The monitoring provider sends the same incident multiple times. How should duplicate intake be tested?

**Q13.32** A Temporal worker crashes halfway through an investigation. How should workflow recovery be tested?

**Q13.33** An approval request is replayed after a previous decision has already been recorded. How should the system prevent duplicate authorization?

**Q13.34** An engineer modifies a patch after approval. How should the test suite verify that execution is blocked?

**Q13.35** A production write succeeds, but the dispatcher crashes before receiving its response. How should this failure scenario be tested?

**Q13.36** The database is restored from a backup containing active investigations. How should recovery and reconciliation be tested?

**Q13.37** Every milestone must demonstrate tangible progress. What evidence should be required before considering a milestone complete?

## D. Milestone Design

**Q13.38** The team wants to build the platform before introducing any AI model. Which minimum capabilities would demonstrate that the core system works?

**Q13.39** The first milestone needs a demonstrable result rather than just a collection of completed tasks. What observable end-to-end outcome should it produce?

**Q13.40** The initial workflow operates with deterministic responses, but stakeholders now want real AI-generated diagnoses. At which milestone should actual model providers be introduced?

**Q13.41** The platform can collect incident information but cannot make decisions about what to investigate next. At which milestone should agent capabilities be introduced?

**Q13.42** The agent can investigate incidents but does not have access to internal runbooks. At which milestone should retrieval capabilities be introduced?

**Q13.43** The platform generates proposed patches, but currently has no isolated execution environment. At which milestone should the sandbox be introduced?

**Q13.44** The sandbox can successfully test patches, but production actions still lack authorization controls. At which milestone should human approval be introduced?

**Q13.45** Approved actions can be represented and validated, but the platform cannot modify the target application. At which milestone should actual write execution be introduced?

**Q13.46** The platform works in a development environment, but its own failures are not monitored. At which milestone should production operational monitoring be introduced?

**Q13.47** The organization wants to establish whether future model improvements are genuinely useful. At which milestone should the baseline evaluation suite be frozen?

**Q13.48** The team has several experimental improvements that are not essential for the initial product. Which improvements should be moved into optional experimentation rather than blocking the core implementation?

## E. Project Management

**Q13.49** The implementation contains several dependent milestones. How should dependencies between milestones be represented?

**Q13.50** Some engineers can work on database schemas while others develop model adapters. How should parallel development opportunities be identified?

**Q13.51** The team wants to begin coding, but critical architecture decisions remain unresolved. Which decisions must be finalized before implementation starts?

**Q13.52** The platform depends on external model providers, but their availability and capabilities have not been confirmed. How should these unresolved dependencies be tracked?

**Q13.53** Some implementation decisions affect production security and data integrity. Which decisions should require explicit human review?

**Q13.54** Engineers mark tasks as completed, but stakeholders cannot establish whether the milestone actually works. How should milestone completion criteria be defined?

**Q13.55** Management wants to see tangible progress after each milestone. Which demonstrations should be prepared for stakeholders?

**Q13.56** The team completes the entire implementation, but another engineering team needs to understand the decisions and limitations. What should the final implementation report contain?

**Q13.57** Engineers discover that a proposed implementation requires changing a previously approved architectural boundary. At which point should they stop and request architectural approval?

**Q13.58** The platform passes most tests but still has an unresolved authorization bypass. Which failures should prevent the system from being released?
