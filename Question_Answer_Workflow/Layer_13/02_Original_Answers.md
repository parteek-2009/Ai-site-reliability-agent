# Layer 13 — Original Answers (without AI)

Source: `Transcripts/Layer_13.md`.

These are my own answers, before any AI review. The wording is only cleaned up from the spoken transcript. No AI suggestions are added here.

Author: Prateek.

**Not answered (I didn't know):** Q13.13 (only a guess), Q13.14, Q13.19, Q13.21, Q13.30 and Q13.47. I wasn't sure about Q13.10, Q13.11, Q13.16, Q13.22, Q13.25, Q13.27, Q13.28, Q13.40 and Q13.46.

---


## A. Repository Design

### Q13.1 The engineering team needs to organize its growing Python codebase. How should the repository's package structure be designed?
For every component of the high-level architecture there's one folder: investigation, diagnosis, writing the fix, sandbox, testing and so on. I first wasn't sure whether the high-level architecture is clear. Inside each folder there are multiple files, each doing one particular job of that component, and some of them depend on each other.

### Q13.2 The API, workflow engine and agent share several data structures. Where should common contracts live?
A separate folder for the common contracts. The API, the workflow engine and the agent will each be in their own folders, and they get access to the contracts folder from there, I think by giving its location, or something like direct access.

### Q13.3 The API needs to communicate with the workflow engine. Which modules should own this integration?
One dedicated Python file (not a folder), made specially for the API, in which it can directly talk to Temporal.

### Q13.4 Multiple model providers require separate implementations. Where should their adapters live?
Each adapter in its own Python file. A request comes in, and let's assume we have to send it to all of the models. The adapter's work is to convert the request into the format each model accepts. So the adapter is different from both sides and communicates with both: it's connected to the information coming in, which it converts, and it's connected to the models.

### Q13.5 The agent contains several reusable capabilities. How should skills be organized inside the repository?
For each purpose, the skills sit in their own part. For example, a skill that belongs to evidence sits in the investigation folder. I don't think we should keep the skills in one place, but in their own folders, and the same for other things.

### Q13.6 The retrieval engine needs ingestion, indexing and search capabilities. Where should this functionality be placed?
It depends on where retrieval is. I think retrieval is in the investigation or diagnosis part, so there we can have a separate folder or code file, which clearly says what work it does.

### Q13.7 The sandbox requires separate security and execution logic. How should it be isolated from ordinary application modules?
In the folder made for the sandbox, which explicitly says what its work is.

### Q13.8 The platform needs independent recovery verification. Where should verification logic live?
In the real application code itself, or in the production environment, because the whole purpose is to monitor whether a particular feature is working well or not. It should be in the safest place where it can actually monitor.

### Q13.9 The evaluation system needs datasets, test cases and scoring logic. How should these be organized?
First of all, we won't do a full-fledged evaluation at first. For each purpose of evaluation we make a different folder, with different files according to the need: for example one folder for investigation, one for execution, and one for the full-fledged pipeline test.

### Q13.10 The initial milestone does not require every planned module. Which modules should be included in M0, and which should be deferred?
First set up the history, because if the history isn't set up in a good way, the whole Bayesian logic gets messed up. The second thing is maybe the security or testing part, whether it's working or not. And the human-in-the-loop one. I don't know a lot about this one.

### Q13.11 The platform contains configuration values, API keys and production credentials. How should these be separated?
Create a local file or a local folder for them, because we don't have to show them. But I don't really know how I would hide them.

### Q13.12 Engineers need to modify prompts without losing historical versions. How should prompts be versioned?
Each prompt has versions. We make the changes and commit them: the Git workflow, where we can go back to a commit. I think we can delete that commit and go back to the previous version.

### Q13.13 Different developers use different dependency versions locally. How should dependency locking ensure reproducible environments?
I think Docker solves this problem. I don't really know about this question.


## B. Development Toolchain

### Q13.14 Developers need a consistent mechanism to install and manage Python dependencies. Which dependency management approach should the project adopt?
I don't know a lot about these software engineering principles. If I have to guess, we download some third-party, open-source software or something. I don't really know, to be honest.

### Q13.15 Two developers install the same dependencies but receive different versions. How could a lockfile prevent this inconsistency?
A lockfile is a generated file that records the exact version, source and integrity hash of every dependency in the project, so repeated installs are the same. That's how it prevents it: it records the exact version and everything, so another environment gets the same environment.

### Q13.16 Developers need PostgreSQL, Temporal and other supporting services running locally. How should the development environment orchestrate them?
They run on the local machine, so there's an exact location of each service on that machine. They get orchestrated when we give the literal path: because of that path, the platform can go there and integrate with it. I don't know a lot about this.

### Q13.17 A new engineer joins the team and needs to run the entire platform without manually configuring every dependency. Which services should the local development environment contain?
There should be a requirements file (dependencies or something like that), so the new engineer just has to run one command and everything important gets installed.

### Q13.18 Code changes are frequently merged without checking formatting, types or tests. How should the CI pipeline validate each change?
First we run the CI tests. For changes there's first the security check, then end-to-end testing, then a smoke test or something. There are a lot of tests, so in CI/CD if any test fails we get to know which test failed, whether there's a bug in the code, or whether the test is flaky.

### Q13.19 Python code contains inconsistent formatting and common linting errors. Which static analysis tool should be introduced?
I think CI/CD. It depends on which Python code; for the AI SRE's code, I don't know which tool checks formats, so I won't name one.

### Q13.20 The platform contains several modules with unclear input and output types. How could static type checking detect incorrect assumptions?
It should check whether an input exists for that output or not. If the output type is unclear, we don't know whether we support that type, so we're just making an assumption. The type checking checks whether that type exists, and whether our application supports it.

### Q13.21 The team needs to verify application behavior automatically. Which testing framework should be used?
CI/CD, I guess. In CI/CD we automate the build, release and all, and there are a lot of tests, maybe with GitHub Actions. I don't know anything about it.

### Q13.22 Unit tests need to run without paying for external model calls, while some integration tests require real providers. How should offline tests and paid integration tests be separated?
Separate them so that the real-provider tests all run at one time. It shouldn't be that a unit test runs, then at a random time a real-provider test comes, then a unit test again; that way the developer gets disturbed. So it should be at one particular time. I don't know how any of these work, so I'm not sure.

### Q13.23 A developer accidentally runs an integration test using production credentials. How should the development and testing environments prevent this?
It's easy: we don't run it on production credentials at all. The environments are separate, and the test environment is the closest to the real one. So an integration test there is like doing the integration test on production as well: if it passes there, it would pass on production too.


## C. Testing Strategy

### Q13.24 A Python function processes an incident but produces incorrect output for certain inputs. Which tests should isolate this behavior?
A test that checks every single input, whether it gives the correct output. Not all at once: isolate each input and check it separately, in parallel. If one gives the incorrect output, we know exactly which one, and then we fix that issue.

### Q13.25 The API writes an incident to PostgreSQL, but the record contains incorrect relationships. Which database integration tests should validate this?
I don't know about the tests a lot. The nature of the test should be that it checks whether the relationships are correct or not. I don't know the exact name of the test.

### Q13.26 A Temporal workflow needs to wait for approval and resume after a signal. How should workflow behavior be tested?
First run it and get it to the point where it needs an approval, then test it, with automated tests as well. It should test that when we give the approval, the signal arrives and it resumes from that point. And one more: it mustn't create its own approval, like resuming without us approving it. That should be the nature of the test.

### Q13.27 The model adapter works with mocked responses but fails when communicating with the real provider. Which integration tests are required?
We have to test it with the real provider: make the environment and test it with the real provider. I don't know the exact name of the tests.

### Q13.28 The sandbox needs to execute code against an actual disposable service. How should this environment be tested?
The environment should be tested with an actual disposable service, to see whether the code really gets executed there. I first thought it's a simple question, but I don't know a lot about testing, and it will definitely be something more than I'm thinking.

### Q13.29 The agent can be manipulated using malicious log content. Which security tests should validate its boundaries?
This is prompt injection. Write down all the cases that can happen and test them end to end. Put malicious log content, with a lot of variations, in the sandbox or similar situations, and see whether the agent follows it and gets manipulated. If yes, it failed the test.

### Q13.30 Some behaviors cannot be fully verified through automated tests. Which manual demonstrations should be required before release?
I don't know, to be honest. I don't know a lot about automated tests.

### Q13.31 The monitoring provider sends the same incident multiple times. How should duplicate intake be tested?
Send the alert multiple times, and see whether it works or not.

### Q13.32 A Temporal worker crashes halfway through an investigation. How should workflow recovery be tested?
Crash it intentionally, then test whether what we assumed, built and expected is really happening, with that latency and in that manner.

### Q13.33 An approval request is replayed after a previous decision has already been recorded. How should the system prevent duplicate authorization?
It should check the database, whether the approval has been given or not.
- **Same decision (a duplicate):** by seeing the database, show the engineer that the approval request is already fulfilled and that they're duplicating it. Don't act on it, and also save that they tried to duplicate it. I'm not sure it should be saved, but I'm assuming it should.
- **Changed decision:** first ask the engineer whether they want to change the decision, do the security things, escalating and everything decided before, and then change the decision.

### Q13.34 An engineer modifies a patch after approval. How should the test suite verify that execution is blocked?
We have already saved the hashed version. The test suite checks whether the patch has changed, and if it has, we break it and test that. The test suite sees whether it is still executing: whether it goes on to the next step that comes after the approval and continues even after the patch was modified.

### Q13.35 A production write succeeds, but the dispatcher crashes before receiving its response. How should this failure scenario be tested?
Create the exact same situation: crash the dispatcher after the production write succeeds, then test it.

### Q13.36 The database is restored from a backup containing active investigations. How should recovery and reconciliation be tested?
Create the situation multiple times, with all the variations that can happen, and test each variation separately (in parallel). If a test fails in a particular variation, we know which one failed.

### Q13.37 Every milestone must demonstrate tangible progress. What evidence should be required before considering a milestone complete?
Deterministic checks and deterministic tests, in every milestone, that check whether the progress has really been made, so we're not blindly trusting an LLM, SLM or any model. A deterministic test never lies.


## D. Milestone Design

### Q13.38 The team wants to build the platform before introducing any AI model. Which minimum capabilities would demonstrate that the core system works?
The core capability is getting to the root cause. Most of that is deterministic: Bayes' rule and the Bayesian system, plus information theory (the cheapest evidence with the highest value). Finding the evidences would be done by AI, because we use RAG or something similar to get the evidences and feed them to the LLM, and the LLM runs the Bayesian part. Once the threshold is crossed, we know this can be the cause. Writing the fix is the LLM's task. If we don't want to introduce any AI model, the platform can do the diagnosis and give the possible diagnosis to the human, saying it can be wrong. When the human writes the code or the fix, the testing is in the sandbox, and after that everything is deterministic as well.

### Q13.39 The first milestone needs a demonstrable result rather than just a collection of completed tasks. What observable end-to-end outcome should it produce?
The first milestone is getting to the possible root cause: getting an alert, then with that alert, the history and everything we have, showing the possible hidden states that could be the cause. Observable: we take the information and the past history, compare the trigger with the history, and show "these can be the root causes".

### Q13.40 The initial workflow operates with deterministic responses, but stakeholders now want real AI-generated diagnoses. At which milestone should actual model providers be introduced?
What are the model providers for? The maths is deterministic, even if it runs inside the model. So the model is used to explain the results in simple language instead of mathematical terms. I think the evidences collected through RAG are put into the model, the model turns the raw text and paragraphs into evidences and runs the maths on them. First we have to prove whether the deterministic part can get to the root diagnosis. So the third or fourth milestone, maybe. I don't know.

### Q13.41 The platform can collect incident information but cannot make decisions about what to investigate next. At which milestone should agent capabilities be introduced?
After collecting the information, it looks at it and decides what to investigate next. That's purely information theory: expected information gain against the value (money or something like that). So I think the second milestone, because in the first milestone we can do something else.

### Q13.42 The agent can investigate incidents but does not have access to internal runbooks. At which milestone should retrieval capabilities be introduced?
The evidences and their information come from retrieval. Not the second milestone but the third, because before retrieval we can pass the information manually and check whether it works, and then introduce the retrieval capability.

### Q13.43 The platform generates proposed patches, but currently has no isolated execution environment. At which milestone should the sandbox be introduced?
The fourth or fifth milestone, because it's one of the latest steps.

### Q13.44 The sandbox can successfully test patches, but production actions still lack authorization controls. At which milestone should human approval be introduced?
The sandbox was in the fourth. After that there's testing, and after testing the human approval, so the sixth milestone, I think.

### Q13.45 Approved actions can be represented and validated, but the platform cannot modify the target application. At which milestone should actual write execution be introduced?
Just after the approval.

### Q13.46 The platform works in a development environment, but its own failures are not monitored. At which milestone should production operational monitoring be introduced?
At the end. I don't know how many milestones there are, but at the end. It runs in parallel and doesn't interact with our application at all.

### Q13.47 The organization wants to establish whether future model improvements are genuinely useful. At which milestone should the baseline evaluation suite be frozen?
I don't know. To be honest, I didn't really understand this question.

### Q13.48 The team has several experimental improvements that are not essential for the initial product. Which improvements should be moved into optional experimentation rather than blocking the core implementation?
What are our core things? Bayes' rule and the diagnosis, then writing the fix, then getting into production, then testing whether everything is working. Improvements are improving the core product, so first we build the core thing and the core logic, and the improvements come later. It's like learning the form of the bench press in the gym first, and then adding the weight gradually.


## E. Project Management

### Q13.49 The implementation contains several dependent milestones. How should dependencies between milestones be represented?
Each milestone has its dependencies, and each dependency has the "why" behind it: why it's there, what it does and what it's connected to.

### Q13.50 Some engineers can work on database schemas while others develop model adapters. How should parallel development opportunities be identified?
Parallel development means one engineer doesn't have to wait for another's work to continue. Open the project down to the core level. See which things each engineer will build, and what one engineer needs another to build first. That engineer builds it first and passes it on, and meanwhile the other builds the things that don't need that information. So open it to the core level and see which things can be worked on in parallel.

### Q13.51 The team wants to begin coding, but critical architecture decisions remain unresolved. Which decisions must be finalized before implementation starts?
Did we validate all the assumptions we made? Is every unknown resolved? Does the architecture satisfy every stakeholder? Can the architecture be adopted by engineers? These must be finalized before implementation starts.

### Q13.52 The platform depends on external model providers, but their availability and capabilities have not been confirmed. How should these unresolved dependencies be tracked?
Find all the dependencies that exist right now, set aside the resolved ones and the unresolved ones, and keep monitoring whether each dependency gets confirmed or validated.

### Q13.53 Some implementation decisions affect production security and data integrity. Which decisions should require explicit human review?
The decisions about production security, data integrity, and anything dangerous that can be a big threat to the application if something goes wrong before executing it: a human has to review those. If a step isn't dangerous and can be rolled back easily, and if something goes wrong we can identify it easily after the step, we can put a layer after it that checks whether it's correct.

### Q13.54 Engineers mark tasks as completed, but stakeholders cannot establish whether the milestone actually works. How should milestone completion criteria be defined?
First, write the milestone in very simple language. Then actually show the evidence, in reports or something. We can't show the code, but we can explain in business language what the milestone means (like "getting to the root problem"), explain what each milestone does, and how they work combined.

### Q13.55 Management wants to see tangible progress after each milestone. Which demonstrations should be prepared for stakeholders?
Show what each milestone does and what has been done in it, and how much time it saves, how it brings more revenue or improves quality compared with humans doing it manually. Compare the agent doing the task with a human doing everything manually: the time, the burnout, the quality, the money saved. For each milestone, so they can see each one is worth putting in.

### Q13.56 The team completes the entire implementation, but another engineering team needs to understand the decisions and limitations. What should the final implementation report contain?
What we implemented and every single component: what it does, why it's there, its trade-offs and the alternatives. How we implemented it, which errors we faced and how we resolved them, and what you might face in the future. And the decisions we took in the implementation or before it.

### Q13.57 Engineers discover that a proposed implementation requires changing a previously approved architectural boundary. At which point should they stop and request architectural approval?
I don't really understand why this question is here. It's common sense: they stop at the point where they can't decide, or where executing the next steps without the approval would get them into huge trouble.

### Q13.58 The platform passes most tests but still has an unresolved authorization bypass. Which failures should prevent the system from being released?
The failures that can damage us a lot: crashing everything, changing data or deleting something from the original source, components stopping, the model telling lies, the model executing without human approval, the model somehow interacting with the production credentials. The dangerous failures.
