Parteek saini (You): Uh, repository design. The engineering team needs to organize its growing Python codebase. How should the repository, uh, package structure be designed?
Parteek saini (You):  Hmm, hmm.
Parteek saini (You):  Hmm, yeah. So, package structure.
Parteek saini (You):  Mm-hmm.
Parteek saini (You):  Hmm. So, see, we can do a thing here, uh, let's say that there is our high-level architecture, right?
Parteek saini (You):  So for every single component of this, for example, Investigation will have their own component in very high-level architecture. Similarly with Execution as well.
Parteek saini (You):  I mean, writing the fix and something like that as well. Diagnosis as well.
Parteek saini (You):  So I don't, uh—first of all, it's not clear that, okay, our the high-level—or is it clear that our high-level platform, not the platform itself, but the high-level architecture is clear or not? But I'm just trying to, uh, confirm that for every single component there, we will have one particular folder.
Parteek saini (You):  And then in a particular folder, there will be multiple, multiple files related to that particular job, which it is doing. Basically, Investigation, as Investigation, has different, different components, right?
Parteek saini (You):  So one component will do a particular job in Investigation, and another component will do a particular job in the component—like, another component will do a particular job. And then, uh, some will be dependent on each other, something like that, yeah.
Parteek saini (You):  So basically, this is the thing: we can keep different, different folders for it. Like, different folders for Sandbox and something like that.
Parteek saini (You):  Not just about Investigation. If, see, Investigation, then Diagnosis, then writing the fix, fix, then Sandbox, then Testing, and something like that.
Parteek saini (You):  So the second question is, uh, hmm, the API workflow engine and agent share several data structures.
Parteek saini (You):  Mm-hmm.
Parteek saini (You):  Mm-hmm.
Parteek saini (You):  So we can do a thing: we can have a separate folder of that as well, where we can clearly mention, "See, in the repository—" uh, let's do a thing. Let's first of all create a file which is, uh, basically workers.
Parteek saini (You):  So in that thing, what we can do, a thing, uh, in that folder, we can have different—no, no, no, no, no, leave, leave, leave. No, nothing, nothing.
Parteek saini (You):  So we can make a different folder for it.
Parteek saini (You):  For the common contracts. And then, uh, our API—see, our API and workflow engine and agent, like, they will ultimately belong to different folders, right?
Parteek saini (You):  But we will give it the access to that particular folder which is, uh, not in the same folder. And we will give access by, I think, giving the location of it, or direct access to it.
Parteek saini (You):  So not direct access, but something like that. Now the next question is: the AI API needs to communicate with the workflow engine.
Parteek saini (You):  Which module should own the integration?
Parteek saini (You):  Uh, we can keep it in one dedicated file. And, yeah, in one dedicated file we can keep it.
Parteek saini (You):  And in one dedicated code, we can make a code of, uh, specially for API, in which we can write it.
Parteek saini (You):  Basically, yeah. In which it can directly talk to the temporal.
Parteek saini (You):  So we can make a file. Different file, basically.
Parteek saini (You):  Not the folder, but a Python file, I think. Hmm.
Parteek saini (You):  Hmm. The next question is: multiple model providers require separate implementation.
Parteek saini (You):  Where should their adapters live?
Parteek saini (You):  Mm-hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  So it should be in different file, I guess. Uh, huh, it should be in different file.
Parteek saini (You):  And, uh, when our, see, adapter—adapters will be explicitly be in different files, it's because, let's say that, okay, this is the thing which is sending the request. Let's say the request comes, and then this is the adapter.
Parteek saini (You):  Now we have to send the request to all of the models, let's say. Let's assume we have to send the request to all of the models.
Parteek saini (You):  So now this adapter work is to convert this into the formats in which, uh, the, our model accepts, right? So now this adapter work is there.
Parteek saini (You):  So we—so the first thing is different from it, and the later thing is also different from it. It basically communicates with, with these both two.
Parteek saini (You):  So now we can have a different, separate Python file in that. And, uh, that separate Python file will be connected to the, uh, information which is coming, in which we have to convert it, basically.
Parteek saini (You):  And then also, we will collect to connect it to the models also.
Parteek saini (You):  Hmm. So yeah, this is the thing that I am thinking.
Parteek saini (You):  The agent contains several usable, uh, capabilities.
Parteek saini (You):  Capabilities. How should skills be organized inside the repository?
Parteek saini (You):  Oh, skills be organized. See, I think, uh, skills—see, for each purpose, the skills will be in their own, uh, let's say that some skills belong to the evidence one, let's say.
Parteek saini (You):  Now that skill will be in evidence—not evidence, but Investigation folder, I think. So in that, uh, it will basically be easy, you know.
Parteek saini (You):  I don't think that we should keep the skills in one place, but rather we, we should keep it in its own Investigation folder, let's say. If we assume that that is for Investigation, same we can do with other things as well.
Parteek saini (You):  Hmm. 39, 6.
Parteek saini (You):  The retrieval engine needs ingestion.
Parteek saini (You):  The retrieval engine.
Parteek saini (You):  Indexing, search. See, first of all, it depends on the where the retrieval is.
Parteek saini (You):  As the retrieval is, uh, I think the retrieval is in, uh, in our Investigation or Diagnosis part, right? So there we can have, uh, a different, uh, folder or code file, code file in that, in which we can explicitly mention that, okay, this is the work for it.
Parteek saini (You):  39, 7. A Sandbox requires separate security and execution logic.
Parteek saini (You):  How should it be isolated from ordinary application models?
Parteek saini (You):  I think it should be in, uh, the ASRE code one. No, no, I mean, uh, in the Sandbox, the folder that we have made for the Sandbox, and in that it should be present.
Parteek saini (You):  That's what I am thinking. And we can, again, explicitly mention that what is the work for it.
Parteek saini (You):  38, 8. The platform needs independent recovery verification.
Parteek saini (You):  Where should verification logic live? The verification logic will live in the, uh, in the code itself, in the real application code itself, right?
Parteek saini (You):  Or in the production environment, right? So basically, we have to monitor it, uh, monitor a particular feature that whether it is working good or not.
Parteek saini (You):  It's the whole purpose, right? So it should be in the, it should be in the safest place in which we can act, we can actually monitor it.
Parteek saini (You):  And it should be the safest one as well.
Parteek saini (You):  39, 9. Uh, the evaluation system needs datasets, test cases, and scoring logic.
Parteek saini (You):  How should these be organized? See, first of all, uh, see, if we are doing full evaluations, first of all, we will not do full-fledged value evaluation first of all.
Parteek saini (You):  So we can do a thing: for each purpose of evaluation, for evaluating each one thing, we can make different, different folders. And in that, we can make different, different files according to the, that need.
Parteek saini (You):  Let's say that we are first of all evaluating for, for Investigation part, I let's assume. So it will have a different folder in which we write this.
Parteek saini (You):  And if, let's say that it is for Execution one, so it will have a different file. And let's say that one is the full-fledged pipeline test, so it will have its different folder.
Parteek saini (You):  Something like that.
Parteek saini (You):  The initial milestone does not require a— Hmm.
Parteek saini (You):  So, uh, I think first of all, the, we have to set up the history thing, right?
Parteek saini (You):  Because if we don't have the history thing right, and we don't set up in a good way, the whole Bayesian logic will, uh, get messed up. So the first thing is to set up that.
Parteek saini (You):  And, yeah, the second thing is, uh, hmm, I think security one or testing one, maybe, that whether it is working or not.
Parteek saini (You):  And the human-in-the-loop one. See, basically, we can do a thing.
Parteek saini (You):  Huh, yeah, this one, I think. I don't know a lot about it, so.
Parteek saini (You):  39, 11. The platform contains configuration values API keys.
Parteek saini (You):  Hmm.
Parteek saini (You):  See, uh, if we want to separate it, I can create a local file, or I can create a local folder in which I can add these. Basically, we don't have to show these, right?
Parteek saini (You):  But I don't really know that how will I hide these. So the next question is, the engineer needs to modify prompts without losing historical versions.
Parteek saini (You):  How should prompts be versioned?
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. First of all, we should have a versions for it each, right?
Parteek saini (You):  And, uh, it should basically, uh, we should make the changes, and we should commit it, right?
Parteek saini (You):  It's the Git fund, right? The Git workflow, basically, in which we can go back to that commit.
Parteek saini (You):  We can delete that commit, I think, and we can go back to the previous version, I think.
Parteek saini (You):  Now the next question is, 13, 13. Different developer use.
Parteek saini (You):  I think, uh, Dockers—no, no, no, no. I think Dockers solved this problem, right?
Parteek saini (You):  I don't really know about this question, this last one. The A parts, the last one.
Parteek saini (You):  So our A part is complete, uh, complete now. And, yeah.
Parteek saini (You):  Wispr Flow is listening. Wispr Flow is listening, right?
Parteek saini (You):  Yeah, all right. Huh, hmm, hmm.
Parteek saini (You):  So, yeah, let's, uh, get into the next part, and, uh, let's complete this today. So, uh, huh, next question is, developers need a consistent mechanism to install and manage Python dependencies.
Parteek saini (You):  Hmm, which dependency management approach should the project adopt? Hmm.
Parteek saini (You):  So I don't really know a lot about these software engineering principles. So I can't say it, but if I have to make a guess, uh, if I have to make a guess, I think I we have to, uh, download some, uh, third-party software or something.
Parteek saini (You):  Like an open-source one, I guess so. Uh-huh.
Parteek saini (You):  I don't know really, to be honest. Yeah, the next thing is, uh, do developers install the same dependencies but receive different versions?
Parteek saini (You):  How could a lock file prevent this inconsistency? What is a lock file?
Parteek saini (You):  Hmm.
Parteek saini (You):  Lock file is a generated file that records exact version, source, and integrity.
Parteek saini (You):  Hmm. Lock file is a generated file that records the exact version, source, integrity, hash of every dependency in the software project, so repeated install.
Parteek saini (You):  Uh, so the lock file, uh, huh, this is it, right?
Parteek saini (You):  So yeah, this way it will prevent it. It's basically the definition, right?
Parteek saini (You):  So it will record, uh, the exact version and everything. And then, uh, in another environment, it is, it will basically have the same environment.
Parteek saini (You):  Hmm. The next thing is, uh, developers need PostgreSQL, Temporal, and other supporting services running locally.
Parteek saini (You):  How should development environment orchestrate them? Hmm.
Parteek saini (You):  Orchestration, yeah. So, uh, it's, uh, basically local, nah.
Parteek saini (You):  Running locally, yes. So, PostgreSQL, Temporal, and other supporting devices to run locally.
Parteek saini (You):  So how do we really orchestrate them? Hmm.
Parteek saini (You):  See, orchestration means we first of all need to have their, so their version is, uh, local, right? It is running on the local machine.
Parteek saini (You):  So in that machine, there will be exact, uh, location of that software or, uh, that, uh, services one. So it will be basically get orchestrated when we give the literal path, right?
Parteek saini (You):  Uh, when we give the path, and, uh, due to that path, it can basically go and, uh, like, integrate it. Basically, integration will work like that.
Parteek saini (You):  I personally think that. I don't know a lot about this, so yeah.
Parteek saini (You):  The next question is, a new engineer joins the team and needs to run entire platform without manually configuring every dependency.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Which service should a local development environment contain? Hmm.
Parteek saini (You):  Uh, first of all, uh, hmm, uh, hmm, so the services can be oh, whoa.
Parteek saini (You):  See, uh, so it's about configuring, nah. What is the meaning of configuration?
Parteek saini (You):  The laptop they shouldn't have to spend days installing a set of IPs.
Parteek saini (You):  So, there can be a program. I think there is a requirement file, right?
Parteek saini (You):  So we should have a thing that, uh, when it just have to. So see, there should be a requirement file, I think, dependencies1 or something like that, in which, uh, uh, yeah.
Parteek saini (You):  So in which, uh, when it runs that command, or it just have to run one command and everything important will be installed. So something like that, I think.
Parteek saini (You):  This service, I think.
Parteek saini (You):  Yeah. So the next thing is, uh, code changes are frequently merged without checking formatting types or tests.
Parteek saini (You):  How should the CI pipeline validate each change?
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Uh, Wispr Flow recording, nah.
Parteek saini (You):  Yeah. All right.
Parteek saini (You):  So I think we were in, uh, 18th question.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  So, uh, see, how should CI seed? CI pipeline validate each change.
Parteek saini (You):  So first of all, we will run a CI seed test, nah.
Parteek saini (You):  So if it is, uh, talking about, uh, changes, the first of all will be security change, then, uh, huh, there are end-to-end testing, then there is, uh, I think, smoke test or something.
Parteek saini (You):  So there are a lot of tests, nah. So in CI/CD, if any error comes, if any test fails, so we will get to know that, okay, this test failed.
Parteek saini (You):  Uh, what is the code in bug? Or if the test is flaky, we will get to know there.
Parteek saini (You):  So yeah, simple.
Parteek saini (You):  Hmm. Next question is, Python code contains inconsistent formatting and common linting errors.
Parteek saini (You):  Hmm. Which static analysis tool should be introduced?
Parteek saini (You):  Hmm. I think CI/CD.
Parteek saini (You):  See, it depends on, uh, see, Python code. Which Python code, first of all?
Parteek saini (You):  If we are writing the code of our AI SRE, so, um, I don't know that which checks formats at all. So I will not give any.
Parteek saini (You):  So yeah, I guess.
Parteek saini (You):  3020. The platform contains several modules with unclear input and output types.
Parteek saini (You):  With unclear input and output types. How should static type checking detect incorrect assumptions?
Parteek saini (You):  Unclear input.
Parteek saini (You):  Uh, it should check, nah, key, uh, whether our, uh, input exists for that output or not. So, because see, if it is unclear, like the output type is unclear, it means that we don't know that we will support that type or not.
Parteek saini (You):  So we are just making the assumption, right? So that, I think that will check that whether that output type exists or not, and whether we can, uh, our application, or, uh, we support it or not.
Parteek saini (You):  So, yeah, something like that, I think.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  13.21. The team needs to verify application behavior automatically.
Parteek saini (You):  Which testing framework should be used? CI/CD, I guess.
Parteek saini (You):  I this is the CSC. In the CI/CD, we will basically automate, uh, hmm, automate the build, release, and all, nah.
Parteek saini (You):  So in which there are a lot of tests. So I think that, like, uh, with GitHub Actions, I guess.
Parteek saini (You):  Uh-huh. I don't know.
Parteek saini (You):  I don't know anything about that. So yeah.
Parteek saini (You):  13.22. Unit tests need to run without paying for external model calls.
Parteek saini (You):  Unit tests need to run without paying for external model calls. Oh, yeah.
Parteek saini (You):  See, unit tests need to. Hmm.
Parteek saini (You):  While some integration tests require real providers, how should offline tests and paid integration tests be separated? Offline test requires real, if it requires real providers, we can, uh, basically, we should, we should separate it like that.
Parteek saini (You):  Our developer, our real provider test are all run at one time. It should be not that some tests are running unit tests and then, uh, at a random time there is a, uh, real provider test come, and then again a unit test came, and then again.
Parteek saini (You):  Then again, uh, that a real provider test came. So in the, in this way, the developer get disturbed, I think.
Parteek saini (You):  So it should be in one particular time. We should do it, I think.
Parteek saini (You):  I don't know that how of these, any, any of these work. So yeah, I'm thinking like that currently, but I don't know.
Parteek saini (You):  Hmm.
Parteek saini (You):  So the next question is, a developer automatically runs an integration test using production credentials.
Parteek saini (You):  Oh. How should the development and testing environment prevent this?
Parteek saini (You):  See, development environment, it's an easy question, nah, key, we are not running it on production credentials first of all. They are, they are separate environments which is the closest to our real environment.
Parteek saini (You):  In production environment, they are closest to that. So if we test this, if we, uh, do some integration test in this, basically it will be like that we are doing integration test on production as well.
Parteek saini (You):  It will be like that. So if the test pass in this, basically it pass, it got passed again on, uh, I mean, on production once.
Parteek saini (You):  So yeah, simple.
Parteek saini (You):  Okay, so the next question is, testing strategy. Hmm.
Parteek saini (You):  Python function processes. Python function processes.
Parteek saini (You):  Yeah.
Parteek saini (You):  All right, uh, Wispr Flow is recording, nah. So now we will come into the third part, yeah.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Hmm. So the third part, how many questions are there?
Parteek saini (You):  First of all, uh, I think 23 questions are done, nah. So the only, I think the more than a lot, a little.
Parteek saini (You):  Let's, uh, complete the third part now. Yeah.
Parteek saini (You):  So now, uh, a Python function processes an incident. All right, a Python function processes an incident, but proce- produces incorrect output for certain input.
Parteek saini (You):  Which test should isolate this behavior? Oh, so now we have to find, uh, see, there should be a test which, uh, basically test every single input that whether it is, uh, giving correct outputs or not.
Parteek saini (You):  Not, uh, like simultaneously, but, I mean, not all, but we have to, like, isolate each and every input, basically in parallel, I think. And then we have to check isolately, then, is it producing the right output or not.
Parteek saini (You):  And if, uh, one test is producing the incorrect output, we will basically know that, okay, this is the particular test that is producing, uh, an incorrect output, and then we will basically fix that issue.
Parteek saini (You):  So the next question is,
Parteek saini (You):  All right, so... hmm, w-w-we, so I think we have completed our first question of the third part.
Parteek saini (You):  So the next question is: "The API writes an incident to PostgreSQL, but the record contains incorrect relationships."
Parteek saini (You):  Yeah.
Parteek saini (You):  "Which database integration test should validate this?" Haan...
Parteek saini (You):  I don't know about the tests a lot, so I guess the test... which test should be...
Parteek saini (You):  What should be the nature of test? Basically, the nature of test should be that...
Parteek saini (You):  It should test that is there are correct relationships or not. So I think that should be the test, na?
Parteek saini (You):  If it already gave us the context, I think. So the nature of that should be this, but I don't know the exact name of the test, because I am not familiar about the tests a lot.
Parteek saini (You):  So yeah. Next question is: "A Temporal workflow needs to wait for approval and resume after a signal."
Parteek saini (You):  Haan. "How should workflow behavior be tested?"
Parteek saini (You):  Uh... how should it be tested?
Parteek saini (You):  See, first of all, I think we have to basically run it, basically get the human approval and all. Like, basically we have to get it to the point where it needs an approval.
Parteek saini (You):  And then we should test it, basically. I think there should be the automate tests as well.
Parteek saini (You):  So it should basically test that when we give the approval, is the signal, and is it resume or not. Is it being resume from that point or not, or...
Parteek saini (You):  Uh... yeah, haan.
Parteek saini (You):  So this should be the test. So, but if you are talking about that...
Parteek saini (You):  Haan, so yeah, is it getting resumed or not? And one-once more, that isn't it creating its own approval?
Parteek saini (You):  Like, we didn't approve it, and it basically makes its own approval. Like, it basically resumes it without the approval.
Parteek saini (You):  So that should be the nature of the test. The next question is: "The model adapter works with mocked responses, but fails when communicating with real provider.
Parteek saini (You):  Which integration tests are required?" Basically, uh, real provider, right.
Parteek saini (You):  So we have to get it to the real provider, basically. So I don't know the exact name of the tests.
Parteek saini (You):  Hmm, yeah. So I think we have to test it, basically, with the real provider, right.
Parteek saini (You):  So, haan, simple. The test...
Parteek saini (You):  I don't know the name of the test, but basically we have to make the environment, and we have to test it with the real provider. So yeah.
Parteek saini (You):  The 28th question is...
Parteek saini (You):  Hmm.
Parteek saini (You):  So yeah, the next one is: "The sandbox needs to execute code against the actual disposable service. How should this environment be tested?"
Parteek saini (You):  This environment should be tested, basically, to put the situation like this, na? See, it writes that the sandbox needs to execute code against an actual disposable service.
Parteek saini (You):  So it should... the environment should be tested with an actual disposable service, that whether it is being executed in the actual disposable service or not.
Parteek saini (You):  So it's a stupid question. I think I am assuming that this is stupid question, because I don't really know about a lot testing.
Parteek saini (You):  Maybe I am wrong, and maybe I am not, but yeah, hmm, simple, I think. It should...
Parteek saini (You):  It will be not simple, as I am thinking. It will be definitely an another thing.
Parteek saini (You):  So yeah, let's move ahead. So the 29th question is: "The agent can manipulated using malicious log contact, which security test should validate it?"
Parteek saini (You):  About, I think this is the prompt injections, right. So, see, we...
Parteek saini (You):  I have already said the how the testing has been done. We will basically write down our all the cases that can happen, that we have to test, basically, end to end or, that we have to basically test.
Parteek saini (You):  Uh... that, basically, that this feature is working or not.
Parteek saini (You):  So we will make the situation like this in the sandbox, or in the situations like that, or... and we will do that thing, and basically see that whether it is working or not.
Parteek saini (You):  So these security tests should validate this, na? Prompt injection one, na?
Parteek saini (You):  This one, especially for this. We will basically put the log content, malicious log content, and then, then we see...
Parteek saini (You):  Like, all the types of. First of all, a lot of variations in it, and then we will see that whether it is following that, and whether it is getting manipulated or not.
Parteek saini (You):  If yes, then basically it... it got...
Parteek saini (You):  It failed the test.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Yeah, the... yeah.
Parteek saini (You):  So the next is: "Some behaviors can not be fully verified through automated tests, which manual demonstration should be required before the release." Manual demonstration should be...
Parteek saini (You):  Uh... I don't know, to be honest.
Parteek saini (You):  I don't know. I don't know about a lot the automated tests a lot.
Parteek saini (You):  So yeah. Now, the next question is: "The monitoring provider send the same incident multiple times."
Parteek saini (You):  The monitoring provider sends the same incident multiple times, all right. "How should duplicate intake be tested?"
Parteek saini (You):  Sending it multiple times, creating the situation where it is sending the tests multiple... uh...
Parteek saini (You):  Sending the alert multiple times, and then see whether it is working or not. The next one is: "A Temporal worker crashes halfway through an investigation."
Parteek saini (You):  Hmm. "How should the workflow recovery be tested?"
Parteek saini (You):  Crashing it, basically, we will crash it, and then basically we will test it, that whether it is... uh...
Parteek saini (You):  Whether the thing we have assumed, and whether the thing we have build, whether the thing we have expected, that whether it is happening in that latency, whether it is happening in that... uh...
Parteek saini (You):  In that manner or not. So yeah, simple.
Parteek saini (You):  We will basically crash a Temporal workflow, uh... basically intentionally, and then we will see. The next question is: "An approval request is replayed?"
Parteek saini (You):  Okay, an approval request is replayed after a previous decision has already been recorded. Hmm. "How should the system prevent duplicate authorization?"
Parteek saini (You):  System should prevent the duplicate authorization... uh...
Parteek saini (You):  See, I think it should check, na? It should check the database.
Parteek saini (You):  Let's say that, haan, it should check the database, that whether the approval has been given or not. But basically, if it is about the changing the decision, it's not only about the...
Parteek saini (You):  See, duplicate when will be the duplicate, when I think the same decision will be taken. But if the decision is changed, I mean, it is about, like, changing the decision.
Parteek saini (You):  So we will first show the engineer that, whether do you want to change the decision, like, and we will basically do the security things, and all escalating, and all of the things that we have decided previously. We will see it, basically, and then we will basically change the decision, I think.
Parteek saini (You):  But if it is about that, we are taking the same decision, we will basically show the engineer that, by, of course, by seeing the database, that whether that approval request is fulfilled or not. And if it is fulfilled, we will basically say that, you are duplicating it, and then we will not log it, basically, and we will save this thing as well, that they tried to duplicate it or not.
Parteek saini (You):  So something like that. I don't know it should be saved or not, but I am assuming that it should be saved.
Parteek saini (You):  Uh... hmm.
Parteek saini (You):  So the next question is: "An engineer modifies a patch after approval?"
Parteek saini (You):  An engineer modifies a patch after approval.
Parteek saini (You):  An engineer modifies a patch after approval. Hmm.
Parteek saini (You):  Hmm. So how should the test suite verify that execution is blocked?
Parteek saini (You):  Oh, all right. So see, if the engineer modifies the patch after approval, so test... see, we have already saved that hashed version, right?
Parteek saini (You):  So the test suite will see that whether it is changed or not, and if it is changed, uh... and if it changed, we will basically broke it, and we will test that, na?
Parteek saini (You):  Hmm.
Parteek saini (You):  Haan, so it will see that whether it is executing or not, and whether it is doing the thing that we have decided or not. So this way, na, haan, that whether the execution, it block the execution or not.
Parteek saini (You):  So how should the test suite verify? Uh...
Parteek saini (You):  See, we can do a thing, if it is not, we will basically, the test suite will see, na, that it is executing or not. Test suite will see that whether it is on the next step or not, that, that, that basically came after the approval, and whether it is continuing or not.
Parteek saini (You):  If it is continuing, even after the patch been modified. So yeah.
Parteek saini (You):  So the next question is: "A production write succeeds, but the dispatcher crashes before receiving its response. How should this failure scenario be tested?"
Parteek saini (You):  We should... we should...
Parteek saini (You):  So we will basically create that situation, na? We will basically create the exact same situation, and then we will test it.
Parteek saini (You):  Why is it asking me every time that how should this? So if...
Parteek saini (You):  So the questions are basically that, which test should we perform, right. So yeah, haan, we should create that situation, we will crash the dispatcher before, like, after the production write succeeds.
Parteek saini (You):  So yeah. The next question is: "The database is restored from backup containing active investigations?"
Parteek saini (You):  Hmm.
Parteek saini (You):  The database is restored from a backup.
Parteek saini (You):  Uh... database is restored from backup containing active investigation.
Parteek saini (You):  How should recovery and reco... we will basically create the situation, multiple, multiple times, and multi...
Parteek saini (You):  With multiple, multiple variations that can happen. And then we will test that thing in each variation, parallelly, and by parallelly, I mean, basically in different, different variation.
Parteek saini (You):  That, and if a particular test fails in particular variation, we will basically know it, that, okay, this test has been failed. This, this is the way that it should be tested.
Parteek saini (You):  The next question is: "Every milestone must demonstrate..."
Parteek saini (You):  Every milestone must demonstrate tangible processes. Which evidence should be required before considering a milestone complete.
Parteek saini (You):  Easy, na? Hmm.
Parteek saini (You):  We will, haan.
Parteek saini (You):  There will be deterministic things that will check it. There will be deterministic test that will check that.
Parteek saini (You):  The evidence can be, first of all, the deterministic checks, I think, which will basically check that whether that progress has been really made or not, and we are just not blindly trusting on LLM, or SLM, or something like that, or any model. We will basically have a deterministic test, which never lies.
Parteek saini (You):  There will check it basically in every milestone. So we can do that, I think, yeah.
Parteek saini (You): Alright, so, uh, by the help, Wispr Flow is writing in Punjabi, hmm.
Parteek saini (You):  Yeah.
Parteek saini (You):  So, yeah, let's continue from the D part, the first question is: the team wants to build the platform before introducing any AI model, which minimum capabilities would demonstrate that the core system works. Um, by GN1, see, uh, what do we want?
Parteek saini (You):  The core capabilities, what the core capabilities is, that, uh, whether we can, uh, first of all, get to the root cause. And getting to the root cause is basically most, most of it, it is deterministic, which is basically Bayesian, Bayes- Bayes rules and Bayesian system, basically.
Parteek saini (You):  So, getting to the diagnosis, by collecting the evidences and with the collection of evidences is finding the evidences I think that would be done by AI because, uh, we will be using a RAG, or we will be using something, uh, similar to RAG to actually, uh, get the evidences and feed it to the LLM, and then through that LLM we will basically running the Bayesian core componalities and, like, it will be running Bayesian rule, and then, by that, and also the information theory as well. Basically, by the most cheapest, uh, evidence, the cheapest evidence, and the highest value, basically.
Parteek saini (You):  And when, once the threshold is crossed, uh, so then we will get to know that, okay, this can be the core thing, to work. And then writing the fix is basically, um, you can say, is the LLM task, but we can do a thing, uh, if we don't want to introduce any AI model, we can see, we can do the diagnosis and we can then give the possible diagnosis is to the human that this can be wrong.
Parteek saini (You):  And, yeah, that, that can be the thing. Minimum capabilities.
Parteek saini (You):  And then when the human actually, uh, write the code or fix something, then the testing should is also in the sandbox, right? So after that, the whole things are deterministic as well.
Parteek saini (You):  So, yeah, huh.
Parteek saini (You):  These things I am, uh, I can think of right now.
Parteek saini (You):  So the next question is, the first milestone needs a demonstrable result rather than just, uh, collect, just a collection of completed tasks.
Parteek saini (You):  Hmm, the first milestone needs a demonstrable result.
Parteek saini (You):  Hmm, the first milestone needs a collection of which observation led to an outcome should it produce.
Parteek saini (You):  See, the result can be the what, what can be the first milestone here?
Parteek saini (You):  See, hmm, okay, so the first, see, as of our first milestone is what? Our first milestone is, uh, uh, let's say, getting to the root.
Parteek saini (You):  Let's say that getting to the root like getting to the diagnosis. Getting to the possible root condition.
Parteek saini (You):  So getting an alert, then, huh, getting an alert, and then through that alert and through that things, that we, uh, have and the history and all, there can be possible, possible, uh, uh, possible, possible hidden states and possible, possible things which can be possible.
Parteek saini (You):  Like, huh, in that, through that error. So this can be the first milestone, I think.
Parteek saini (You):  I don't know, yeah.
Parteek saini (You):  Observable can be, see, we are getting the information basically and getting the information from past history and then we are we are basically showing that these can be the root causes based on the history and based on the alert that we have come and we are comparing that, uh, that trigger with the history.
Parteek saini (You):  So, yeah.
Parteek saini (You):  Hmm, so the 39th, huh, the first milestone needs a demonstra, huh, so the next question is, the initial workflow operates with deterministic responses but stakeholders now want real AI-generated diagnosis.
Parteek saini (You):  At which milestone should actually models provider be introduced? See, first of all, what are the model providers doing?
Parteek saini (You):  What are they, uh, like, what are they for? They are basically for the simple explanations that, uh, see, ultimately the, there will be, uh, the maths will be deterministic, right?
Parteek saini (You):  Either even if it is happening in the model inside, the math itself will be deterministic. So model is actually used for, uh, explaining the results in the simple language, not in the mathematical things that what actually happened.
Parteek saini (You):  So I think that first we have to prove that whether our deterministic step is working or not by seeing the data and by actually, um, uh, like, uh, and yeah, AI-generated diagnosis basically, um, I think the AI-generated diagnosis we are, see, first of all, I think, I don't know, that whether we have decided or not, but the evidences which are collected through RAG or something, then that evidences, then that evidences will be put in the LLMs, or in the models, so that the models can see the, like, extract the evidences from it, and then, uh, like, uh, run the maths on it. So the maths will be run by model, but turning that, that raw text and that raw paragraphs into evidences are also, I think, uh, the part which will be AI will doing or which the model will be doing.
Parteek saini (You):  So, yeah, and this, nah, so uh, I don't know, see, I think the milestone see, first we have to prove that whether we can get to the root diagnosis or not, right?
Parteek saini (You):  So I think third or fourth milestone maybe.
Parteek saini (You):  I don't know.
Parteek saini (You):  The platform can collect incident information but cannot, cannot make decisions about what to investigate next. At which milestone should the agent capabilities will be needed?
Parteek saini (You):  So now the, it, it collects the information, so, uh, after collecting the information, now it will see the basically information and then, uh, after seeing that information, it will basically see that what to investigate next. Now, what to investigate next will be purely be the information theory concept, right?
Parteek saini (You):  Like expected information gain upon, uh, the value, like the money or something like that.
Parteek saini (You):  So it's purely, purely information theory, right?
Speaker 2:  So I think the, I think it should be in the, uh, second milestone, it can be in, because in the first milestone we can do something else. It can be in the first, uh, second milestone or something.
Parteek saini (You):  Hmm, so the next question is, the agent can investigate incidents but does not have access to internal runbooks. At which milestone should retrieval capabilities be introduced?
Parteek saini (You):  See, hmm.
Parteek saini (You):  Retrieval capabilities, right?
Parteek saini (You):  See, retrieval will be absolutely be coming in the, uh, extracting, so we have to extract the information at all, right?
Parteek saini (You):  Uh, huh, so what I was saying, uh, hmm, so see, retrieval the evidences itself and, uh, the information of the evidences itself will be coming from the retrieval, right?
Parteek saini (You):  So I think that it should be in the second milestone as well.
Parteek saini (You):  Or the third one. See, no, no, not the second one, in the third one, I think, because before retrieval, we can pass the information manually and check that whether a particular thing is working or not, then we can introduce the retrieval itself, uh, retrieval capability.
Parteek saini (You):  So I think in the third one, the next question is, the platform generates proposed patches all right, uh, but currently has no isolated execution. At which milestone should the sandbox be introduced?
Parteek saini (You):  See, uh, I think the sandbox should be introduced in, I think, fourth, fourth or fifth milestone, because it is the latest step, right? So, yeah, the 44th is the sandbox can successfully test patches but production action still lack authorization control.
Parteek saini (You):  At which milestone should human approvals be introduced? See, sandbox was in fourth, right?
Parteek saini (You):  So after that, there will be testing also, and then after testing, there is a human approval. So I think sixth one.
Parteek saini (You):  The sixth milestone, I think.
Parteek saini (You):  The next question is, approved action can be represented and validated by the platform cannot modify the target application. At which milestone should the actually right execution be introduced?
Parteek saini (You):  See, the right, uh, oh, I think right, I think production rights, right? So in the, just after the approval, I think, right, huh, just after, after the approval.
Parteek saini (You):  The platform works in a development environment, but its own failures are not monitored.
Parteek saini (You):  Hmm, at which milestone should be production operational monitoring be? See, it, it will be later, I think.
Parteek saini (You):  It will come at the end, I think.
Parteek saini (You):  Yeah, it will become at the end, I think it should be. Uh, I think in the, I don't, I don't know that how many milestone, but at the end, I think.
Parteek saini (You):  The organization wants to, and it, it will be happening in the parallel, nah, it will not, uh, be interacting with our application at all. So, huh, the organization wants to establish for the future model improvements are genuinely useful.
Parteek saini (You):  At which milestone should baseline evaluations would be frozen?
Parteek saini (You):  Oh, um.
Parteek saini (You):  I don't know. To be honest, I don't, didn't really understood this question a lot, so I don't know.
Parteek saini (You):  Uh, I don't know.
Parteek saini (You):  The team have several, uh, experimental improvements.
Parteek saini (You):  The, that are not essential for the initial product, which improvement should be moved on into operational experimentation rather than blocking the core implementation. See, uh, what are the optional expe.
Parteek saini (You):  See, basically the extras, what, what are, what is our core things, right? The buys rule and, uh, the diagnosis, then the writing the fix, then, uh, getting into the production, then, uh, testing all of the things, whether everything is working.
Parteek saini (You):  See, these are our call, uh, core things, right?
Parteek saini (You):  Now, improvements are basically we are improving our core product, right? So once the core product is built, then we can build on top, uh, with the mindset of improving it laterally.
Parteek saini (You):  So first we will build the core thing, and then, uh, uh, basically the things which are not blocking. See, basically we will first be actually, uh, doing everything, uh, like hmm, I mean, uh, building the core thing, core logic, then the improvements will come later.
Parteek saini (You):  It's like, uh, learning the form of bench press in the gym first, and then, uh, adding the weight. So it's like, yeah, adding the weight gradually.
Parteek saini (You):  So, yeah, then the next part comes, uh, project management. The implementation contains several dependency milestone.
Parteek saini (You):  How should dependencies between milestones be represented? Uh, dependencies between milestones, right?
Parteek saini (You):  So each milestone will have some dependencies, and then each dependency will have why behind them, that why we are using this de, that why is this dependencies be here. So, yeah, and, uh, huh, yeah, simple.
Parteek saini (You):  And, uh, what does it do actually? Yeah, and for which it is connected.
Parteek saini (You):  So something like that, uh, I think this will only cover in bias. So, huh, I don't know.
Parteek saini (You):  Yeah, so the next one is some engineers can work on.
Parteek saini (You):  Hmm, yeah.
Parteek saini (You):  So, huh, so the 50th question is some engineers can work on database schemas. While others, uh, develop model adapters.
Parteek saini (You):  Can work on database schemas.
Parteek saini (You):  While others develop model adapters.
Parteek saini (You):  How should parallel development opportunities be identified?
Parteek saini (You):  Parallel development opportunities. See, what are the parallel?
Parteek saini (You):  I am assuming that parallel development opportunities be that one engineer, when one engineer is building something, the other engineer don't have to wait for something like for that thing to be built so that he can continue. So the, the parts that they can work, I think parallelly.
Parteek saini (You):  So we should have to, we have to identify it, right?
Parteek saini (You):  Parallel development opportunities can be, uh, see, first of all, uh, open your project. Like, split, not split, but open every single open your project and basically, uh, open it.
Parteek saini (You):  Like, actually open it to the core level.
Parteek saini (You):  And then sees that which things are, uh, like which things will, will be built by this team, and which will be things will be built by these engineers. And then see that actually that, uh, which engineer, like what thing, this engineer needs like, uh, huh, what thing that this engineer needs to the another engineer to be built first.
Parteek saini (You):  So that, uh, engineer so that engineer that first, first need to build the things, and then pass it to the another engineer so that the another engineer can build further on this thing. First of all, the first engineer will build those things.
Parteek saini (You):  Then the second engineer, what he will do, he will build the, he will build the things which is parallel to it. He will prepare the things which is parallel to the thing which he don't need the information of it.
Parteek saini (You):  And I think the first, huh, so yeah, something like this, and then open it to the core level, and then see which things they can work on parallelly.
Parteek saini (You):  So yeah, 13.51, the team wants to begin coding, but critical architectural decisions remain unsolved.
Parteek saini (You):  Which decision must be finalized before implementing stars starts?
Parteek saini (You):  Uh, see, architectural decisions first of all, that is the assumptions that we have made. Did we, uh, validated all of them, them?
Parteek saini (You):  And the architectural, and, uh, did, do we have every known, uh, resolve that, like unknown, sorry, do we, do we have our every unknown which is resolved now?
Parteek saini (You):  And, uh, the next is that, is the architecture, uh, satisfying every stakeholder? And is the architecture can be adopted by engineers as well?
Parteek saini (You):  And, uh, huh, these are the decisions that I think, uh, must be finalized before implementing implementation starts.
Parteek saini (You):  So the next one is the platform depends on several external model, but their availability of capabilities are not been confirmed.
Parteek saini (You):  How should these under dependencies be tracked?
Parteek saini (You):  Hmm, see, tracked. Oh, oh, oh, hmm, how could, see, first of all, uh, find all of the dependencies which are right now on this, like which are right now available, like which are right now exist.
Parteek saini (You):  And then, uh, I think, uh, set aside the resolved one and set aside the unresolved one. And then basically monitor it that, uh, whether that this dependency is confirmed or validated or not.
Parteek saini (You):  So something like that, I think.
Parteek saini (You):  So the next question is some implementation decisions. Affect production security and data integrity.
Parteek saini (You):  Hmm, which decisions should require explicit human review?
Parteek saini (You):  It, it gave the answer, basically.
Parteek saini (You):  The first of all, the, uh, decision, like first of all, the production security, data integrity, and basically the things which are basically concerning and which are basically dangerous and which can be, uh, a big threat to the application. And, uh, like before executing it, it can be the big threat if something goes wrong.
Parteek saini (You):  So human have to review that. And if the step is not that, not dangerous and can be, uh, uh, rollbacked very easily, even if it goes some, if it, even if it, something goes wrong, we can identify it easily, very after the, and we can basically after the step has been done and we can basically put a layer or something to check that step that whether it is correct or not.
Parteek saini (You):  So we can do that as well also. So something, yeah, hmm, now, um, hmm, so the.
Parteek saini (You):  Next one is engineers mark tasks as completed but stakeholders cannot, cannot establish whether the milestone actually works.
Parteek saini (You):  How should milestone completion criteria be defined? See, first of all, uh, get the milestone in the simple language.
Parteek saini (You):  Very, very simple language.
Parteek saini (You):  And then, actually show the evidence of it. Like in the reports or something, or basically we cannot show the code and we can bring the engineers it, and we can basically explain in the business language that, uh, what that milestone first of all actually meant in the business language.
Parteek saini (You):  Like getting to the root problem or something some wordings like this, and, uh, then actually explaining each and every single milestone that this milestone does this, this milestone does this, and combining that, uh, they will be working, uh, this way. So something, along those lines.
Parteek saini (You):  So the next one is management wants to see tangible progress after each milestone. Hmm, which demonstration should be prepared for stakeholders?
Parteek saini (You):  See, first of all, what each, um, milestone does, like which things are, have been done in the each milestone, and how much each milestone saves the tasks, uh, saves the times and brings more revenue or improves the quality compared to the human manually doing it. Like one in one thing we are, we are comparing when the agents are doing task with the humans, and in the other end there is the human which is doing the tasks itself.
Parteek saini (You):  Only human which is doing the, like basically all manual.
Parteek saini (You):  So we can compare these two, uh, like compare the both and then, uh, we can actually tell that, okay, the manual one was doing this getting this much time and, um, basically other things which is burnout and everything like that and the quality and all. And, uh, and, uh, actually this saves this much money and, uh, this is the quality.
Parteek saini (You):  This is the things and something along those lines.
Speaker 2:  For each milestone, I'm saying so that they can see that, okay, each milestone is worth putting in.
Speaker 2:  So 13.56, the team completes the entire implementation, but another engineering team needs to understand decisions and limitations. What should be the final implementation report contains?
Parteek saini (You):  So first of all, the first of all, the, uh, how.
Parteek saini (You):  The what did even we implement and every single component of it, what each component does, why it does, why is it here, uh, and what is the trade-offs of it and what, what, what is the other things, what were the alternatives, something that the, and, uh, and how did we implement it, what did we face in the implementation which errors we did we faced and how do we resolve that errors and what you might face in the future, something like that. And then the decisions itself that we took in the implementation or before it.
Parteek saini (You):  So something along those lines.
Speaker 2:  The second last question is engineers discover that a proposed implementation requires changing a previously approved architectural boundary.
Parteek saini (You):  Hmm, at which point should they stop and request architectural approval?
Speaker 2:  Basically, the point where, uh, they cannot do the, like they cannot decide or they can, uh, get in the problem if they, if they don't ask for the approval. So that point, I think, yeah, simple.
Parteek saini (You):  Uh, I don't really understand this question. Why is it here?
Parteek saini (You):  Basically, they will, you see, it's a common sense that they will stop at the point where the next steps or the next things that if they execute without the authorization approval, they can get in huge troubles, I think.
Speaker 2:  So yeah, so the next question is the platform passes, uh, the platform passes more tests?
Parteek saini (You):  Hmm, the platform passes more tests, but still have an unresolved authorization bypass which failure should prevent the system from being released.
Speaker 2:  Uh, first of all, see, the failures which can damage us a lot. See, the failures which can crash the whole things and the failures which can get in us in the big troubles, like changing the data, deleting something from the original source, and, uh, the stoppage of the components and the lies that if the model is telling lies, and if the model is executing without the human approval.
Speaker 2:  So basically dangerous failures that we are talking about, the model is interacting somehow interacting with the production credential, some, some things like that. So yeah, uh.