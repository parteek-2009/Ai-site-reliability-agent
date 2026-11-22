# Layer 6 — System Architecture: Questions

Source: `AI_SRE_Engineering_Worksheet_1.pdf`, Layer 6.

**Central question:** What components do we need?

**Built from:** Artifacts 4 and 5 (Requirements Specification, Threat Model).

**Focus for this layer:** Derive the architecture from responsibilities. Parts A and B must be complete before any technology is named in Part C.

**Deliverable:** Artifact 6 — System Architecture Document (Context diagram · Container/process diagram · Component diagram · Technology selection · Architecture Decision Records (ADRs) · Component ownership · Trust boundaries · Alternatives and trade-offs).

---

## A. Decompose the System

**Q6.1** The team implements the entire incident lifecycle inside one Python function. An investigation takes 10 minutes, and the HTTP request times out. How should responsibilities be separated to avoid keeping the request open?

**Q6.2** The API needs to acknowledge an incident immediately, but investigation requires several minutes. Which operations should happen synchronously and which should happen asynchronously?

**Q6.3** The API process currently receives requests, collects logs, calls models and executes patches. How would you separate its responsibilities?

**Q6.4** Several investigations need to run independently while the API continues accepting new requests. What should a background processing component be responsible for?

**Q6.5** The team proposes creating a separate deployable service for every module. What operational problems could this introduce?

**Q6.6** A growing application contains many unrelated responsibilities inside a single codebase. How could the code be organized without introducing distributed service complexity?

**Q6.7** A small engineering team wants to deploy its initial platform quickly while retaining clear module boundaries. Which architectural approach would support this?

**Q6.8** The API and background processing systems need different runtime behavior, but share domain logic and database contracts. How could they run as separate processes while sharing one codebase?

## B. Component Identification

*Identify every major component. Name each by its responsibility, not by a product.*

**Q6.9** An external monitoring system detects an incident. Which component should receive and validate the incoming incident?

**Q6.10** The platform needs to preserve incident information across restarts. Which component should manage persistent incident records?

**Q6.11** An investigation needs to resume after a worker crashes. Which component should manage durable workflow progress?

**Q6.12** The agent needs to communicate with multiple AI providers. Which component should own model inference requests?

**Q6.13** Engineers have internal runbooks that the AI needs during investigations. Which component should retrieve relevant knowledge?

**Q6.14** The platform needs to collect logs and metrics from customer applications. Which component should coordinate evidence collection?

**Q6.15** The agent has collected evidence and needs to identify possible causes. Which component should generate diagnoses?

**Q6.16** A diagnosis needs independent review before becoming an actionable recommendation. Which component should evaluate it?

**Q6.17** AI-generated code needs to be executed against a test suite. Which component should own this operation?

**Q6.18** A production repair requires human authorization. Which component should manage approval?

**Q6.19** An approved action needs to modify an external system. Which component should execute that operation?

**Q6.20** A repair has been applied, but its effectiveness is unknown. Which component should independently verify recovery?

**Q6.21** Large logs, diffs and test outputs exceed the practical size of database records. Where should these artifacts be stored?

**Q6.22** Engineers need to understand whether the AI SRE platform itself is healthy. Which component should collect and expose platform telemetry?

## C. Technology Selection

*Answer this part only after Parts A and B are complete. Select each technology against a responsibility you have already identified.*

**Q6.23** The platform needs to expose HTTP endpoints and validate incoming requests. Which Python framework would satisfy these requirements?

**Q6.24** The system stores structured incident records and transactional state. Which database technology should be evaluated?

**Q6.25** Multiple engineers modify database schemas over time. How should schema changes be tracked and applied safely?

**Q6.26** Investigations can take several minutes or hours, and must survive process crashes. Which workflow technology supports this requirement?

**Q6.27** The platform needs to communicate with multiple model providers. Which providers should be supported initially?

**Q6.28** Different providers expose different request and response formats. How should the platform hide these differences?

**Q6.29** The agent needs access to internal runbooks. Which retrieval strategy would be appropriate for the first implementation?

**Q6.30** AI-generated code needs to be executed in an isolated environment. Which execution isolation approach should be used?

**Q6.31** The platform needs to expose metrics and dashboards. Which observability technologies should be considered?

**Q6.32** Engineers need to run the entire system locally without deploying every component independently. How should the development environment be assembled?

**Q6.33** The team is considering additional technologies that introduce operational overhead. Which technologies should be avoided initially, and what evidence would justify introducing them later?

### Candidate stack

*Evaluate the candidate stack below against your answers above. For each row, accept, reject or replace the candidate and record the decision as an Architecture Decision Record.*

| Responsibility | Candidate | Decision (record as an ADR) |
|---|---|---|
| Backend API | FastAPI | Accept / Reject / Replace |
| Validation | Pydantic | Accept / Reject / Replace |
| Database | PostgreSQL | Accept / Reject / Replace |
| ORM | SQLAlchemy | Accept / Reject / Replace |
| Migrations | Alembic | Accept / Reject / Replace |
| Workflow engine | Temporal | Accept / Reject / Replace |
| Model providers | Claude and Tinker | Accept / Reject / Replace |
| Retrieval | BM25 | Accept / Reject / Replace |
| Execution | Restricted sandbox | Accept / Reject / Replace |
| Metrics | Prometheus | Accept / Reject / Replace |
| Dashboard | Grafana | Accept / Reject / Replace |
| Tracing | OpenTelemetry | Accept / Reject / Replace |
| Development environment | Docker Compose | Accept / Reject / Replace |
| Dependency management | uv | Accept / Reject / Replace |

## D. Architecture Views

**Q6.34** A new engineer joins the project and cannot understand how the platform's major components communicate. How would you represent the complete architecture visually?

**Q6.35** The API, PostgreSQL and Temporal each have different responsibilities. How would you represent their communication and dependencies in an architecture diagram?

**Q6.36** The agent needs to communicate with a model gateway, which communicates with multiple model providers. How would you represent this relationship?

**Q6.37** The sandbox must never directly authorize production actions. How would you represent the relationship between sandbox, approval service and trusted dispatcher?

**Q6.38** The architecture contains logical modules and independently deployed processes. How would you distinguish them visually and explain their deployment boundaries?

**Q6.39** Some components process untrusted code or hold production credentials. How would you identify which components need separate security boundaries?
