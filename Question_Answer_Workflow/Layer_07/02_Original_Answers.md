# Layer 7 — Original Answers (without AI)

Source: `Transcripts/Layer_07.md`.

These are my own answers, before any AI review. The wording is only cleaned up from the spoken transcript. No AI suggestions are added here.

Author: Prateek.

**About Q7.56 – Q7.64:** I said I don't know Q7.56. I answered Q7.57 – Q7.63 aloud, but the recording missed them; most of those answers were based on the analogies I used in earlier answers, and they weren't strong. I didn't answer Q7.64, because I was unsure.

---

## A. Data Modeling

### Q7.1 — Identifying an incident
- When the incident is received and accepted, give it a unique ID. Any technology can be used to make the ID.
- The workflows and everything that runs under that incident get the same ID, so later everything can be matched.
- Whatever gets saved for that incident also gets the same ID.

### Q7.2 — Service and environment
- When the incident gets its ID, we already know which service and which environment it belongs to, so give the same ID to that as well, so it can be matched.
- Keep the IDs constant: one master ID that works for everything inside that incident. Everything can be tracked by only one ID, with no complexity of IDs.

### Q7.3 — Log, metric and trace as reusable records
- Whatever log, metric or trace information is saved gets the incident's master ID.
- Because it has the ID, it's a reusable record: the ID is used to find the records of that incident and use them for whatever purpose is needed.

### Q7.4 — Evidence attributes
- Two different things: the saved copy, and a link to the **original source**.
- The agent sees the saved copy (because of the masking layer), not the original. But every evidence record gets a link to its original source, the exact point it came from, not to the saved copy.
- Attributes: the link to the original source, the time it was extracted for the agent, and what exactly was used as evidence.

### Q7.5 — Four competing hypotheses
- Why this one was chosen as a possible cause (from history).
- Why it has that much probability.
- Which evidence supports it and which evidence contradicts it.
- The weight of each piece of evidence: which one holds more weightage.

### Q7.6 — The diagnosis
- The why behind it, the exact percentage, what evidence supports it, what evidence contradicts it, and why it was chosen.

### Q7.7 — Diagnosis versus action
- The diagnosis is what the cause is; the action is what is done to fix that cause. One is finding the cause, the other is the fix, so why mix them?
- Keep a clear separation in the saved files: the possible cause in one part, and the actions and exactly what was changed in another.

### Q7.8 — A three-line patch
- Saved as a **proposed fix** (not a fix) and linked to the diagnosis it fixes.
- With the time, the why behind the three lines, how they will fix the diagnosis, and how the agent came up with them (from history or anything like that).

### Q7.9 — Several possible changes
- One diagnosis can have multiple fixes. As decided before with Claude: pick the best and most likely one first and test it. If it fails, and there's a reason the other one could work, test the other ones too.
- Each fix is saved as a proposed one: whether it worked, whether it got tested and passed and approved.
- Each one has the explanation of why it can fix the problem and why it may not.
- If this isn't saved in the previous artifacts already, save it there.

### Q7.10 — The approval record
- The name, the time, which action, which incident, what production change. I think this was already answered in earlier layers.

### Q7.11 — Repeated attempts
- They are in sequence. For each attempt: the exact time, the attempt number, the reason it failed (for example the network), and the exact production action.

### Q7.12 — Execution outcome
- What the result was, which incident it was for, the time, and which component did it.

### Q7.13 — The verification record
- After the fix is applied there's a timeline (a total window of time) where the service is continuously monitored: is the fix working in production, is it returning any error.
- Divide that window into parts and check the metrics in each part: how many times the latency crossed the limit and by how much, which errors came, and whether they are related to the incident or to our fix.

### Q7.14 — Every model attempt
- The prompt, the output of the model, the purpose of the call, the timeline, which number of call it was, which model was used (OpenAI or Anthropic), whether it failed, and whether the previous similar call failed.

### Q7.15 — Budget reservations
- There's a per-call input and output token limit, and the token limit is linked with money.
- Save the token limit, how much that token limit is in money, and how many tokens were actually used.

### Q7.16 — State changes as events
- It depends on what changes. For example the stage jumps from investigation to diagnosis, then writing the fix, then testing.
- Save the time, what changed, and why it changed or what was found. I didn't understand this question a lot.

### Q7.17 — Large logs, reports and patches
- The detailed one is needed, to form a summary for the human and for the agent: if the worker crashes, it can read the summary and continue.
- My question to Claude: should we save the detailed one as well, or make a summary that contains the important things for both purposes and save that? If the detailed one is saved too, there should be another database.

## B. Database Design

### Q7.18 — Which tables
- An incidents table, so each incident can be written. Evidence linked to the incident table. The hypotheses can also go in the incident table, with the why behind them.
- Diagnoses and patches as well.
- Approvals and execution attempts as different tables: the approval has the human's name and the exact patch they approved.

### Q7.19 — One incident, many diagnoses
- One-to-many. An incident can have a first, second, third, fourth diagnosis, and it also saves which one it tried first, whether it failed, and which one it tried next.

### Q7.20 — Two requests create the same incident
- Make the incident ID from the exact wording that comes with the incident. Another incident with the same wording gets the same ID, and if the same ID tries to make a new row, it's easily prevented, because that ID is already in the database.

### Q7.21 — Which records are immutable
- Everything. Once something is saved (what the agent did, what humans did, what happened at which time), it should never be changed later. Read-only. I can't think of anything that should be changed.

### Q7.22 — Hundreds of evidence records and several patches
- First I thought of classifying every evidence type into its own sub-types, but that's not what the question asks.
- Every evidence collected for an incident has that incident's ID, so it's linked that way. The patches are linked the same way.

### Q7.23 — Approval history
- A different table. For every incident: the exact incident and its summary, who approved, which action they approved, approved or rejected, the time.
- If rejected, the message and context they gave, so the agent can go back and do the thing.
- Which diagnosis and which patch it was.

### Q7.24 — Two workers update the same incident
- Why are two workers working on one incident? There's one worker, but there can be parallel sub-workers inside it.
- If they're parallel, each saves its own specific values, so both can update at the same time and we record what each one updated.
- If both change the same thing, only one can be saved: while one is updating the database, the second waits in a queue until the first change is saved, then it's allowed to make its change.

### Q7.25 — Tracking state versions
- If two truly parallel sub-workers overwrite each other's changes, that's a problem in our architecture.
- Exactly the same millisecond is very rare. If one worker starts making changes and the other comes after, let the first one complete; then the second gets access, and its change is the latest.

### Q7.26 — Columns versus JSONB
- Information that always has the same shape can go into normalised columns. I'm not sure about this question a lot.

### Q7.27 — Migrations without losing information
- When new features are added, new tables can be added and linked, but nothing can be deleted, and the linkage between existing tables isn't changed.

## C. API Design

### Q7.28 — Submitting an incident
- The API between the monitoring system and the incident receiver component: that endpoint and its request contract.

### Q7.29 — Current state
- The high-level flow is: receive the incident, investigate, diagnose, write the fix, test it. Everything is in one of these states.
- Inside each big state there are different, different small operations (investigation has many; execution has many).
- To get the current state: see which small operations are running right now (not the completed ones), and which big state they're grouped under: investigation, diagnosis, testing. We can't simply say "investigation is running" without seeing what exactly is running inside.
- This is the high-level diagram I'm using as an example; the real one can be different.

### Q7.30 — The event timeline
- Each small operation has its timeline: started here, finished here. When all of them complete, the big state (like investigation) is complete.
- Give the engineer different levels: the most high-level one (what it did for the incident, what evidence it collected), then a more detailed level, then more, down to every single exact thing with the timeline.
- The timeline is visible in every level; the deeper the level, the shorter the timelines. The API catches these timelines.

### Q7.31 — Reviewing an AI patch safely
- Give the engineer every single information: the test results, the diagnosis, the patch it wrote.
- A separate part that says what the risks are if the patch turns out to be wrong.
- Every decision the AI took with the reasoning behind it, the 5 W's and 1 H, every single step, and which things couldn't be determined by the tests.
- Some things can't be tested, for example production, because the sandbox can't replicate production exactly. If a patch does great in the sandbox, most of the time it does good in production too, but the chance of a difference isn't zero. Present these risks so the engineer can take a good decision.

### Q7.32 — Approving
- The engineer sees everything and then approves. The API connected to the human in the loop, the one that moves it to execution when approved, accepts it.

### Q7.33 — Rejecting
- The engineer has to give the reason why it's unsafe.
- The reason goes to the agent, so it can go back to the investigation, the patch or the diagnosis if needed, with that context.
- The rejection is recorded with the reason and the name.

### Q7.34 — Stopping an investigation
- First a **pause** button, to stop the investigation for some time (if engineers are doing something or reviewing something). Pause saves everything and stops the worker, so when it continues, the worker catches up from the saved info.
- A **cancel** that stops immediately, and cancelling means everything is deleted.
- Cancelling needs the name, whether they have the permission to cancel, the reason, a notification if needed, a double check (asking for their password again), and the cancellation is recorded.

### Q7.35 — Is the process running?
- Check which process is running, then check the API connected to it and whether it's running. I don't have a lot of information about APIs.

### Q7.36 — Ready for traffic?
- Readiness is shown by the testing. I don't know this one.

### Q7.37 — Metrics
- Each incident has stages like investigation, and each stage has the early / ideal / late timeline. The numbers are collected from there.
- The API exposes where those numbers are saved: the latency and the load I decided in earlier layers.

### Q7.38 — Permission failure
- Notify the owner. If it keeps happening, temporarily stop it, so they can't even apply for it, and escalate to the service owner and higher authorities.

### Q7.39 — Authentication and authorization
- Only people with permission can log in with their account. We have a list of what each account can and can't do, and the endpoints are designed according to that. If they don't have access, the API request fails.

### Q7.40 — Versioning
- If something depends on the old API, keep the old API there. The new API receives the information through the old API and passes it on. I don't know a lot about this.

### Q7.41 — Internal file path exposed
- Design it so the API doesn't have permission to fetch the file path. Put a filter on the response: if there's something sensitive, remove it, and escalate to the human.

## D. Event Architecture

### Q7.42 — Reconstructing the whole history
- The high-level flow (receive the alert, investigate, diagnose, write the fix, test), and each one has different operations inside.
- A page with different levels of understanding of the incident: the most high-level one with the timeline and a high-level summary, then two or three more levels in more depth, where the operations get split and grouped and connected to the level above.
- At the lowest level: every small operation with its timeline, the reasoning, the 5 W's and 1 H, what it did, what it produced, what it received and why.

### Q7.43 — Many components reacting to a state change
- First design the operations: inside a component (for example investigation, say ten operations), which run in parallel, which depend on which, when each starts, which are async.
- For example three run in parallel and one needs all three results; then two depend on that one and run in parallel.
- A notifier for the starting operations and for the next ones: whenever the information is received, the notification starts that specific operation.

### Q7.44 — Common event envelope
- If some information is needed by several components again and again, prepare it in a file when we have access to the data. When a worker needs it, it copies it from that file instead of finding it again from the scattered information.

### Q7.45 — Common fields
- The sources of every evidence it claims it found, the why behind every single decision, and whatever explains every step and what happened to it.

### Q7.46 — Same content, different occurrences
- We can't rely only on the wording. Make an ID from the exact wording, the exact time and the exact reasoning, with a function that makes the ID. Even if the content is the same, the IDs are different.

### Q7.47 — Arriving in the wrong order
- Every event under an incident has a time. The correct order is by that time.

### Q7.48 — Global or per-incident order
- Independently, per incident. Why would it be globally ordered? Events are a summary of something that happened; the timeline is recorded per incident.

### Q7.49 — Same event received twice
- The ID is made by the function from the time, the exact content and the reasoning. If the ID matches exactly, it's a duplicate, not a new event. We assume the reasoning stays constant, since a duplicate is the exact same thing appearing again.

### Q7.50 — A later event before an earlier one
- Events are ordered by time, so if one is missing, the one after it shows that an earlier one is missing.
- Before putting an event in order, check the database: is there one with an earlier time that hasn't gone yet? If yes, it goes first.

### Q7.51 — Resuming after a disconnect
- If the timeline is gone, find out the current time and continue from there; the time may be a bit off.
- Or: save the incident timeline somewhere else, not only on the dashboard, so if it's not found on the dashboard, it's taken from there.

### Q7.52 — Real-time updates without polling
- Just like the levels for past incidents, the live incident has levels too: high level, mid level, low level. Same updates, different amounts of detail.
- A separate page the engineer can see, visual and written, in a good format and easy to read.

### Q7.53 — Why not show Temporal's history directly
- It can contain information engineers aren't meant to see, and maybe architecture details engineers shouldn't see.

## E. The Distributed Transaction Problem

### Q7.54 — Saved in PostgreSQL, Temporal down
- The incident already has an ID.
- Run a check: compare the incidents in the database with the investigations that are running. If something is in the database but isn't running in an investigation yet, start it.

### Q7.55 — Workflow started, record not saved
- If the workflow crashes in between, there's no context: what do we show the engineer, what is even going on? They can't trust it. How do we summarise everything?
- We won't know which state we are in, why we are in it, or the reasoning. This should not happen.

### Q7.56 — Why one PostgreSQL transaction isn't enough
- I don't know this one.

### Q7.57 – Q7.63
- Answered aloud, but the recording missed them. Most were based on the analogies from earlier answers.

### Q7.64 — When Kafka is justified
- Not answered; I was unsure.
