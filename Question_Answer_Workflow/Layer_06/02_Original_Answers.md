# Layer 6 — Original Answers (without AI)

Source: `Transcripts/Layer_06.md`.

These are my own answers, before any AI review. The wording is only cleaned up from the spoken transcript. No AI suggestions are added here.

Author: Parteek.

---

## A. Decompose the System

### Q6.1 — One function, a 10-minute investigation, the HTTP request times out
- The request is connected through the HTTP API and waits for the response, but the whole investigation takes 10 minutes, because it's the entire incident lifecycle: evidence and everything. The HTTP request has a time-out limit of some seconds or minutes, and everything is wrapped inside only one function, so it times out.
- The investigation has a lot of parts that do different, different things. So make different files for each part: one for fetching the incident, one for gathering evidence, one for testing, one for the sandbox, and so on.
- I don't have a lot of background in this. I thought the HTTP request means the API response that comes back.

### Q6.2 — What happens synchronously and what asynchronously
- The acknowledgement should be quick: a "got it, we got the incident". I thought this acknowledgement would be async.
- I asked Claude to answer the rest, since the earlier components and workflows already exist and it's only naming which operation goes where.

### Q6.3 — One API process receives requests, collects logs, calls models and executes patches
- Receiving requests is fine for the API.
- Collecting logs takes a lot of time, so the API shouldn't do it. The collection will be done by different things, by the models.
- The API can call models.
- Executing patches: no. Even if it can, the API should not be used for executing patches.
- The API is there to say "okay, do it" and pass the information on. It doesn't wait for the work to complete; it receives the result and gives it to the other part.

### Q6.4 — What the background processing component is responsible for
- It is responsible for doing the background stuff, the actual work. The API says "okay, do it", and the background processing component actually does it.
- That means doing the actual investigations, making the diagnosis, writing the fixes, executing tests and executing patches.

### Q6.5 — A separate deployable service for every module
- It's similar to the microservices question from an earlier layer.
- Say the modules are: receiving the incident, the investigation, finding the cause (the diagnosis), writing the fix, applying the fix, and testing it.
- If each one is a separate deployable service, one thing can fail in one component and the error shows up in a second component. So you check this one while the error actually came from that one.
- It's hard to manage. I'm not familiar with deployment, so I couldn't think of other problems.

### Q6.6 — Organising a growing codebase without distributed complexity
- For every operation, create a different Python file.
- Organise the code in folders: different folders contain different files.
- Then getting to a particular service or component is very easy.
- I don't know about distributed services.

### Q6.7 — Deploying quickly while keeping clear module boundaries
- The code is already split into different files, so the module boundaries are clear.
- It's the first version, so it will be easy to deploy as well.
- I don't know a lot about this.

### Q6.8 — API and background processing as separate processes in one codebase
- First, build a clear boundary between them. In a diagram: the API ones on the left, the background processing on the right, and in the middle the things they share commonly.
- Make a separate folder for the APIs, a separate folder for the background processing, and a separate folder for the shared ones.

## B. Component Identification

### Q6.9 — Receiving and validating the incoming incident
- It's receiving the incident, so name it **incident receiver**.

### Q6.10 — Managing persistent incident records
- It's the incident records. Something like **incident history**; I asked Claude for a better name.

### Q6.11 — Managing durable workflow progress
- After a crash it wants to resume from the part where it crashed. The information between steps is saved, so it should catch up that information, get all the context and resume the work it was doing.
- A name like "in-middle crashing reliability agent"; I asked Claude for a better name.

### Q6.12 — Owning model inference requests
- I think it's the MCP, or an API.

### Q6.13 — Retrieving relevant knowledge from runbooks
- Runbooks are what engineers did at that point of time.
- The technology will be RAG or something. The component is about retrieval, so name it **extractor**.

### Q6.14 — Coordinating evidence collection
- Simply name it **evidence collector**.

### Q6.15 — Generating diagnoses
- It takes the collected evidence and the history (the hidden states), compares the evidence and finds the probability.
- Name it **root cause finder**.

### Q6.16 — Independently reviewing a diagnosis
- The testing: sandbox testing from different, different angles, checking whether the error is really solved. Name it **full stack testing**.
- I wasn't sure; it may be the human in the loop.

### Q6.17 — Running AI-generated code against a test suite
- **Full stack tester.**

### Q6.18 — Managing approval
- No answer. I was confused how it differs from Q6.16.

### Q6.19 — Executing an approved action on an external system
- **Production executor**, or CI/CD.

### Q6.20 — Independently verifying recovery
- After it's applied, monitor it: **production monitoring**.

### Q6.21 — Where large logs, diffs and test outputs are stored
- PostgreSQL, I think.

### Q6.22 — Collecting and exposing platform telemetry
- We had different timelines for different classifications and components (ideal, healthy, late) so we can see whether the AI is healthy, and the latency. I asked Claude to confirm we still have this.
- Name it **AI SRE health checker**.

## C. Technology Selection

### Q6.23 — HTTP framework
- FastAPI, I think.

### Q6.24 — Database
- PostgreSQL. There could be another one.

### Q6.25 — Tracking and applying schema changes safely
- Track them in Git, and apply them safely by testing.

### Q6.26 — Workflow technology
- Temporal. I'll study it.

### Q6.27 — Model providers
- It depends on where the company is hosting. In v1 we use external models, so use Anthropic.
- (In the candidate stack:) bigger tasks go to Claude and smaller tasks to Tinker's open-source models, because they're way cheaper. I was first thinking of Claude and OpenAI.

### Q6.28 — Hiding provider differences
- Build something around each model, because they behave differently: something around Claude and something around OpenAI, so they both come to one particular behaviour.
- Not making OpenAI behave like Anthropic.

### Q6.29 — Retrieval strategy
- Simple RAG would be enough, or a vector database.

### Q6.30 — Execution isolation
- A sandbox. I don't know a lot about this one.

### Q6.31 — Observability technologies
- Grafana; I've heard it's a monitoring tool.

### Q6.32 — Local development environment
- In Docker containers. I don't know about Docker.

### Q6.33 — Technologies to avoid at first
- Avoid the technologies not needed in v1: Kubernetes or something complex.
- Simple technologies are worth it for v1.

### Candidate stack
| Responsibility | Candidate | My view |
|---|---|---|
| Backend API | FastAPI | Accept |
| Validation | Pydantic | Accept, if it's better (I don't know it) |
| Database | PostgreSQL | Accept |
| ORM | SQLAlchemy | Don't know |
| Migrations | Alembic | Don't know |
| Workflow engine | Temporal | Accept, it allows complex workflows |
| Model providers | Claude and Tinker | Bigger tasks to Claude, smaller tasks to Tinker's open-source models (cheaper) |
| Retrieval | BM25 | Don't know |
| Execution | Restricted sandbox | Accept |
| Metrics | Prometheus | Don't know |
| Dashboard | Grafana | Accept |
| Tracing | OpenTelemetry | Don't know |
| Development environment | Docker Compose | Accept |
| Dependency management | uv | Accept |

## D. Architecture Views

### Q6.34 — Showing the complete architecture
- Not only one diagram, but several, from top to bottom.
- At the top a very, very high-level diagram: receive the request, evidence, fix, test, human.
- Below it a more detailed version of it, and below that more detailed ones, down to very detailed diagrams at the end.
- Every component has a short box on why it's there.
- A new engineer starts from the very top and goes to the bottom, understanding why each and every component was introduced. Like storytelling.

### Q6.35 — API, PostgreSQL and Temporal in a diagram
- Temporal is the workflow, the orchestration, so the arrows are Temporal; it's connected to every single thing.
- PostgreSQL is the database, for saving information.
- The API is for giving requests, so draw it as a little bigger dot at the pointer of the arrow.

### Q6.36 — Agent, model gateway and providers
- The agent sends one request to the model gateway (I think it's called MCP). The gateway takes the request and goes to the model asked for.
- Drawing: the agent, an arrow to another box (the gateway), and several boxes for the models.

### Q6.37 — Sandbox, approval service and trusted dispatcher
- The sandbox is an isolated environment very close to production, but separate from it, used for testing.
- Draw the sandbox, then the approval service. If the tests pass, it goes to the approval service. If not, it goes back to the diagnosis or the code with the context of why it failed.
- The trusted dispatcher dispatches the new version after approval. If the approval is no, it goes back to the investigation or the execution part depending on the reason. If yes, it goes to the trusted dispatcher.

### Q6.38 — Logical modules vs independently deployed processes
- The logical modules are the modules we get from the company; they just contain information. The deployed processes are running and extract the information from them.
- Make them different shapes: logical modules as circles, deployed processes a little bigger, as squares. Write a short note on top of what each does.
- The deployed processes should not touch the deployment boundaries.

### Q6.39 — Which components need separate security boundaries
- The components with security vulnerabilities. Untrusted logs go through the filter we already have before the agent uses them.
- The ones the agent could damage. The agent itself needs security boundaries: read-only modes and things like that.
