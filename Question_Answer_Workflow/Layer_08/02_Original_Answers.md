# Layer 8 — Original Answers (without AI)

Source: `Transcripts/Layer_08.md`.

These are my own answers, before any AI review. The wording is only cleaned up from the spoken transcript. No AI suggestions are added here.

Author: Prateek.

**Not answered:** Q8.13 (I had already answered it in earlier questions), Q8.14, Q8.42 and Q8.45 (I didn't know). Q8.39 I was unsure about.

---

## A. Workflow Fundamentals

### Q8.1 — Representing and coordinating the order
- Some steps are deterministic: their sequence is already decided. Other steps only come up if there is an edge case, or don't need a particular sequence.
- Every investigation has a general sequence, and every step that happens gets a sequence number: in which number which step was done.
- It's the workflow of Temporal: we've already decided what the workflow is, which steps run in sequence and which in parallel, and we have a visual of it. Temporal runs it.

### Q8.2 — A function that continues independently of its process
- First pre-decide which steps are dependent on the output of that Python function.
- The ones not dependent on its output run in parallel.
- The ones that are dependent wait for the function to finish (in sync, sequentially). If it crashes, we don't get the output, so we try to restart it.

### Q8.3 — The whole investigation in one HTTP request
- If anything goes wrong with that one request, the entire investigation stops.
- One request means only one timeout, and it's very big, because it covers the whole investigation.
- Example: the investigation has four components (collecting logs, then other steps). If one component gets stuck or fails and gives no output, we don't get any notification, because we only have one timeout for the whole thing. We have to wait until that big timeout is hit, and only then find out it was stuck on the first one.
- If every component has its own call with its own timeout (decided by the methods already discussed), that timeout is much lower than the whole request's. If it fails, we know exactly at that time which component failed, and a lot of time is saved.

### Q8.4 — Local variables after a worker crash
- The local things get destroyed.
- The in-memory state (the model's context) is lost too.
- But the things we save side by side are not affected. Another worker continues from that point, the context is fed into it, and it continues.

### Q8.5 — What must survive a restart
- Every information should survive.
- It will survive, because we save every single thing side by side, so after a crash or restart we continue from the point where we left.

### Q8.6 — Guarantees to continue from the last completed step
- Saving everything in detail side by side.
- Making a highly compact, very valuable summary, built in a way that if the worker reads it, it continues from that point with similar behaviour and the same policies. The worker is given the whole context.

### Q8.7 — Preserving execution history
- Every step gets saved side by side, in the format already decided: the 5 W's and 1 H and all the decisions it made.
- Engineers can see which steps got finished, at the level of detail they want.

### Q8.8 — Rebuilding progress from history
- We save every single thing side by side. When a worker crashes, a new worker comes in its place, but it has to know the previous things.
- So we make a summary of what was saved, in a way that the model continues from that point without any problem.
- The summary is very important, so something has to be built around it so it gives exactly the information that's needed after the crash.

### Q8.9 — Restrictions on workflow code
- (I understood re-executing as re-running after a crash.)
- The worker receives the incident, and the incident ID is already linked with the saved progress.
- Rule: the new worker checks that incident ID to see whether there's any progress on it. If there is, it starts from it. If not, it's a new incident, and it starts from scratch.

### Q8.10 — Separating coordination from external operations
- External things: we don't have access to their code, only to what they produce. We just depend on the output.
- The workflow code is ours: we write it, so its behaviour, reliability, design patterns and whether it crashes are decided by us. If something fails there, it's our responsibility.
- If an external system is down we have to take responsibility because we use it, but we don't control it, so we decide backups for that case.

### Q8.11 — A model call succeeds, then the workflow crashes before recording the result
- If the result isn't recorded, we have to do it again, because we need that result.
- We saved every single thing we put into that model, so we retry with that same context, to get a similar result.

## B. Temporal

### Q8.12 — Replacing background threads and database flags
- Temporal. If it crashes somewhere, it starts from that particular point, so we know where we are.
- Besides Temporal, our own system saves every output side by side, used for the next step if needed.
- So our durable execution system replaces this approach.

### Q8.13 — Preserving progress across worker restarts
- Not answered again: already answered many times in the questions above.

### Q8.14 — Which component polls for and runs pending work
- Not answered. I thought we had decided it somewhere (maybe the API), but I didn't remember.

### Q8.15 — Routing work to workers
- Every piece of information we save is connected to the incident ID.
- When the saved information is passed on, the next component checks which incident ID it is connected to, so it gets to the appropriate next worker, or the sub-worker inside a worker.

### Q8.16 — Which unit calls an external API or database
- A separate component that calls it and receives the output, drawn visually in a different shape to show it's external.
- What matters is the information we receive from it, so it's saved side by side.

### Q8.17 — Retrying when a model provider is down
- Already decided in the previous layers: the three retries, then the backup.

### Q8.18 — Time limits around external operations
- For each type of incident there's a time limit: the worst case, or the largest window it takes, extended a bit.
- If it crosses its limit, retry; the three-step process: first, second, third, then pass to the backup.

### Q8.19 — Resuming on a human decision
- Once everything is tested from all angles, the human has to resume it.
- When it's resumed, the fix goes into a new version of the app, through CI/CD testing into deployment, and the process continues after that.

### Q8.20 — Waiting 24 hours without a process
- The human-in-the-loop timer values per priority were already decided in the previous artifacts.
- If it isn't answered, it has to escalate to the higher level.

### Q8.21 — An approval expires while waiting
- The system should be designed so approvals don't expire.
- Even if one expires, it must not delete anything.
- First escalate to the higher levels and to more people, to get attention. If that level doesn't answer either, escalate again. The platform will not tolerate nobody answering.

### Q8.22 — Cancellation while the workflow is running
- It should not delete anything, as decided before.
- It depends on which process it is in:
  - In investigation (the read-only and collecting things), stop at that point, or complete to the nearest checkpoint and then stop, save everything and don't continue.
  - If it's writing a production change, undoing it right then would be very bad. Finish the change or roll it back, in a safe way, so there's no business impact.

### Q8.23 — New workflow code while investigations are running
- Anything already running continues in the old way, with the old code.
- Investigations that start from scratch after the update start with the new code.

### Q8.24 — Temporal history versus the business timeline
- Temporal's history is different from our history.
- They remain separate: ours is saved in our own database tables, and Temporal's is somewhere else.

## C. State Machine Design

### Q8.25 — Which states the incident can occupy
- **First answer:** it depends on the level the engineer is looking at. At the highest level: received, investigating, diagnosis, repair, resolved. The deeper levels would have more states.
- **Later (in the same recording):** keep the states at the high level only. Practically, even at a deeper level the engineer just needs to know whether it is investigating or doing something else. More would be over-engineering. Claude can give the states proper names.

### Q8.26 — The initial state
- Escalate, because the incident isn't in the history: it's the first time, so even the root cause can't be diagnosed. Escalate with the reason.

### Q8.27 — Investigating to diagnosed
- It crosses the threshold.
- Everything that exists is saved.

### Q8.28 — Testing to review when some tests fail
- First, it must fix the actual error.
- Second, it must not cause other problems or errors.
- If there's a test that the change can't pass in any possible way, no matter what changes are made, it can go from testing to review.

### Q8.29 — Awaiting approval to applying
- Everything is saved, the tests passed, and it got the human authorization.
- The human who authorizes it must have the authority to authorize it.
- If something about the human's decision doesn't get saved, there's a retry.

### Q8.30 — The approver rejects
- It depends on the reason.
- If the reason is, for example, that something in the code can create problems in production, it goes back to writing the patch. Before that, it first investigates whether the reason is even true, because humans can make mistakes too.
- If it's the best change possible, with no alternative, and it fails one or two tests (not the must ones) because of this change, it goes to the human again, clearly saying that this test failed because there was no alternative and the change is needed.
- If the reason means it has to go back to investigation or re-diagnosis, it does that.

### Q8.31 — Approval unanswered past its expiry
- The action escalates to the higher level.
- The incident changes to Escalated, because the approval didn't come.

### Q8.32 — A crash during a production operation
- Explain the reason (the application crashed).
- Retry: if it can continue from that point, continue; if it has to start from the first point, do that.
- It can also ask the human whether it should continue.

### Q8.33 — The dispatcher timed out, but the change may have happened
- Test it. But testing also takes time, so don't waste time.
- If testing takes long, ask the dispatcher itself, with the context, whether it's completed and whether there's anything more to do.
- If testing takes a lot less time than asking the dispatcher, test it. This needs an experiment.

### Q8.34 — Establishing the actual state
- Put a checker between every connecting thing.
- If an output comes and we're unsure whether it's completed, the checker checks it with deterministic rules and then passes it on. Everything depends on the output in the end.

### Q8.35 — Applied, but verification still finds failures
- It's a failure, so we go back to the same incident.
- If it's the same error as the incident's, it didn't fix that cause.
- If it's a different error, maybe related to our change: either create a new incident, or go back and, with that information, do the investigation again.

### Q8.36 — Cancel before any external change
- It's in the investigation state, so it remains in the investigation state; it doesn't go to the next one.

### Q8.37 — Cancel after a production write started
- First find the nearest safest checkpoint.
- If it's safe to stop there, stop there. If not, and going back is safe, go back from there. If going forward and then going back is safe, do that.
- It depends on which is the safe thing to do.

### Q8.38 — Two workers, incompatible states
- A state checker: a very simple deterministic layer with if/else rules and the names of the states we support.
- If it gets an incompatible state, it rejects it first, then checks where the incident actually is and makes the correct state.

### Q8.39 — Who owns the canonical business state
- I wasn't sure. A trusted place that stays private: saved in the database.

## D. Distributed Systems Failures

### Q8.40 — Delivered more than once
- It means it gets in two or more times. We should guarantee it won't be a duplicate, and we already designed something to stop it.
- This guarantee is at least once.

### Q8.41 — Discarded if delivery can't be confirmed
- At least once, or exactly once.

### Q8.42 — Why exactly-once is hard
- I don't know.

### Q8.43 — API, workflow and SDK retries together
- Every time, there are three requests: one for the API retry, one for the workflow retry, one for the SDK retry.

### Q8.44 — Centralising retry ownership
- First idea: don't let any component do the retry itself. A separate thing checks whether the model request is failing, and it does the retry, not the components.
- Second idea: before a component retries, it checks whether another component has already made the request, and only then does it.

### Q8.45 — Timed out but maybe still running
- I don't know.

### Q8.46 — PostgreSQL down while collecting evidence
- Everything else depends on the evidence: it updates the probabilities, and the next step happens based on that. So the steps that depend on the evidence stop, because they don't have the data.
- Small steps running in parallel that don't depend on the evidence keep running.

### Q8.47 — Temporal down while incidents arrive
- Assuming it's temporary: save everything we receive, give it its incident ID, and put it in a queue.
- When Temporal is available again it catches up from the queue, ranked by importance, so P0 goes first, as decided earlier.

### Q8.48 — An unknown production write
- Check whether the outcome is complete and safe.
- Different external checkers, deterministic ones, check whether the output is complete and safe.
