# Layer 12 — Original Answers (without AI)

Source: `Transcripts/Layer_12.md`.

These are my own answers, before any AI review. The wording is only cleaned up from the spoken transcript. No AI suggestions are added here.

Author: Parteek.

**Not answered:** Q12.3 (covered inside my Q12.1 and Q12.16 answers), Q12.13, Q12.25 and Q12.35. I wasn't sure about Q12.14, Q12.15, Q12.22, Q12.44 and Q12.69.

---


## A. Self-Observability

### Q12.1 The AI SRE platform itself experiences failures, but its users cannot tell whether the platform is healthy. How should it monitor its own operational state?
Look at several things:
- **Latency:** how much time it takes for each task, for the investigation, and for each component inside each part (investigation, execution and so on). Is the latency going too high?
- **Quality:** is the accuracy of the diagnosis and of what it tells the human degrading?
- **Fixes and tests:** is it writing good fixes? At first some tests failing was normal, but if even the simplest incidents' tests fail now, it has to go back to the model and fix again, which consumes tokens.
- **Cost:** how much money the tokens are costing, and whether the cost increases.
- **Human calls:** is it calling the human a lot of times where it doesn't need to?
- **CPU load** and things like that, with alerts to itself so that it can fix itself.

### Q12.2 The platform monitors customer applications and also needs to monitor its own infrastructure. How should these two observability responsibilities be distinguished?
We have to be able to tell whether an alert is for the AI SRE or for the customer application, so the human knows which is which. Build a different monitoring dashboard for the AI SRE itself, so incidents coming from that system are easy to classify, and it works on its own incidents. Put a watermark, a special mark, so the human can easily identify that this one is for the AI SRE.

### Q12.3 Engineers need to understand platform performance and reliability. Which operational metrics should be exposed?
Not answered separately; my metrics are in Q12.1 and Q12.16.

### Q12.4 Several incidents remain queued for processing. How should the platform measure how long each incident has been waiting?
It depends which queue. If the alert has just arrived, the wait is from the time the alert arrives until the worker (or the application) receives it. If all the workers are busy (say we support 10 at once), the wait is from the moment the incident got queued until the moment the AI SRE acknowledged it.

### Q12.5 A workflow remains active for several hours without making progress. How should stalled workflows be detected?
A stall is usually not a problem with all the components, but one or two components that create a loop around it. So every component that can get stuck in a loop gets a timeout and a retry limit. If the timeout passes, it retries; if it passes again, we conclude it's stuck in a loop or stalled. Then the AI SRE itself can look at what the problem was for that incident.

### Q12.6 Model calls become increasingly slow, but the team has no historical latency measurements. How should model performance be monitored?
A model call can be slow for different reasons: the provider itself, or the point that passes the input to the model is slow, or the point that takes the output is slow.
- **With experiments:** if there's no history, run our first version in the company to get rough numbers, assume a worst case from them, and set the timeouts from that, then test them.
- **Without experiments:** look at the other incidents running in parallel. If the model calls are normal in the others but slow in one or two, it's probably not the model but a component that touches that model call. If the provider is slow (an internal problem on their cloud), we can do nothing about it.

### Q12.7 A provider begins returning authentication errors and rate-limit responses. How should provider failures be measured?
First classify the AI SRE's own failures: which ones the AI SRE can fix, and which need a human at a particular stage. An authentication error means the provider is failing to recognise us; a rate limit means too many requests. By classifying them, we can count them.

### Q12.8 The platform reserves more model expenditure than it can safely afford. How should financial exposure be monitored?
**First answer:** keep a separate account for the AI SRE, apart from the company's account. A deterministic layer transfers only the amount that's needed. Deterministic layers can't hallucinate or think autonomously, so the AI has no control over getting more money when the reserve finishes. If there's no separate account, a deterministic layer connected to its components calculates how much is spent, and that can be monitored.

**Later:** the models and the infrastructure cost the most money. So each component that costs money gets its own deterministic layer with a fixed budget for the month. Before any action that costs money, that layer checks whether the budget is there. How much each needs, and how much budget the company actually has, is an unknown. I'm not sure exactly how to do it.

### Q12.9 Hundreds of approval requests accumulate without being reviewed. How should the approval backlog be measured?
**First answer:** classify the requests by incident and count them per incident.

**Later:** every approval already has a time limit, and if there's no approval or rejection in that time it escalates higher. So in the monitoring, keep a backlog section: whenever a time limit is hit, the request goes into the backlog section and stays there until it gets an approval or a rejection.

### Q12.10 Production writes sometimes finish without a confirmed response. How should unknown action outcomes be monitored?
There should be a layer that checks, when a production write starts, whether it has the approval. And another layer at the end of the production write that checks the database for this incident: does it have the approval, the approver's name and ID? Then it gets logged into the monitoring dashboard.

### Q12.11 A large percentage of repair attempts fail their recovery checks. How should verification failures be exposed?
We have to count them and show them. Have a different section for recovery-check failures, with the information about each incident: what the incident was, which recovery check it failed, what happened, with the context. It's dangerous because each failure loops back into the model: extra tokens, extra AI and infrastructure cost, and other incidents delayed. Many failures mean our AI has a problem, so we have to expose it.

### Q12.12 A request travels through the API, workflow engine, model gateway and dispatcher, but engineers cannot reconstruct its journey. How should distributed tracing be introduced?
Show the incident life cycle as a story: this was the incident, then it went here; why it went here; why the model did this and not other things; and at the end it failed here, so we looped back. Everything the model does. Also a summarised version that's short but still very informative, for when you want to reconstruct the journey without going too deep. Different blocks for investigation and the other parts.

### Q12.13 Two services generate telemetry for the same incident, but their records cannot be correlated. Which trace identifiers should be propagated?
Not answered.

### Q12.14 An API request triggers a Temporal workflow that makes several model requests. How should the platform correlate these operations?
Not sure. Maybe through an MCP: instead of calling every API of every component, put a block in between them, and the MCP can call all of them in no time and in parallel. I don't know a lot about it.

### Q12.15 Different infrastructure components need a common instrumentation standard. Which observability framework could provide this?
Didn't know.

### Q12.16 Prometheus needs to collect platform measurements. Which metrics should the application expose?
For our AI SRE:
- **Latency group:** the latency of every component, and of a whole incident, excluding human approval time.
- **Budget:** how much is spent and fetched.
- **Resources:** memory, CPU and GPU usage.
- **Human approval time:** how long the human takes.
- **Accuracy of every layer**, deterministic or LLM. If a fix fails in production, the cause can be the diagnosis, the root cause or the fix; if the verifier fails on an edge case, that's a different failure. So every failure and error is linked to a particular component, and each component has its own numbers.

### Q12.17 Engineers need a visual representation of incidents, model costs and workflow failures. Which dashboard information should Grafana display?
Three levels: a high level, a more detailed one, and the most detailed one with every single thing the model did and produced. All three in a story-based way: the incident happened, then this happened, why it happened, and so on. And visual, not just a document: for each level, a workflow diagram of each incident that engineers can go through.

### Q12.18 Observability data contains sensitive customer information. How should sensitive fields be redacted?
The raw format comes in with all the information, unfiltered. Then it goes through a masked layer that filters out the customer information and anything that shouldn't be there, even if it came in by accident. The raw one is saved in the database, and the filtered one goes to Grafana or something like that, so the raw one doesn't go to the observability platform.

### Q12.19 Raw prompts and application logs contain potentially confidential data. Why should they not be exported to external telemetry systems by default?
Because they have potentially confidential data, so why would we send it? We'd be sending it to their servers too. Someone can misuse it or use it to harm us; they can do anything with it. Endless possibilities.

### Q12.20 The telemetry exporter becomes unavailable. How should the platform preserve core functionality without making observability failure a platform-wide outage?
Build something that stores the telemetry temporarily, before sending or in case sending fails, like a backup. When the exporter starts again, it sends everything to the monitoring. Meanwhile the platform continues. We won't make a rule that if telemetry doesn't arrive, the platform stops, because telemetry is independent of investigating, diagnosing and writing fixes. It's the platform's own numbers about how it's behaving.


## B. Operational Reliability

### Q12.21 An orchestrator needs to determine whether a process is alive or able to serve traffic. How should health checks distinguish these conditions?
A process (an investigation, or a component inside it) is alive if it gives output without hitting its timeout, or hits it only rarely. With 10–12 incidents running in parallel, we can check in each one whether that component gives output and how often it hits the timeout. Able to take work: if the process is built correctly, it can handle the maximum possible traffic; so if it suddenly takes much longer to take work and give output, and that happens often, that's a separate check from the timeout. I could be wrong.

### Q12.22 A process is running but cannot communicate with PostgreSQL. Why should liveness and readiness be treated differently?
Not sure; I'm making an assumption. Say a process does four things, and one of them is talking to the database, which got cut off. The process itself is fine; the problem is in PostgreSQL or the path to it. So the process is alive. If the process itself broke, then it's not ready.

### Q12.23 A provider repeatedly fails and receives more requests from the platform. How could a circuit breaker prevent repeated calls to an unhealthy dependency?
A provider usually fails repeatedly for a temporary reason, like a cloud being down for some time. The natural thing is to retry, but then lots of retries come and also fail, and it isn't something we control. A circuit breaker temporarily blocks those repeated requests. Then go to a different provider.

### Q12.24 A service receives requests faster than it can process them. How should backpressure protect the system?
We know how long the platform or the model takes to process a request. Say it's ideally 2 ms, but requests come every 1 ms. Then slow them down: a request that came at 1.5 or 1.8 ms is delayed until it hits exactly 2 ms, and then it's sent.

### Q12.25 The incident queue grows continuously because workers cannot process incoming work quickly enough. How should queue saturation be detected and managed?
Not answered.

### Q12.26 A worker needs to restart during a deployment while several investigations are active. How should graceful shutdown and in-flight work draining operate?
Every investigation stops at the safest point and saves all the information that's necessary. It shouldn't go back somewhere, only if going back is the safest and actually makes sense.

### Q12.27 A provider becomes unavailable during an investigation. Which operations should be paused, retried or escalated?
We set more than one provider, so if one fails there's another. If the other also fails:
- **Wait:** the things we haven't done yet.
- **Retry:** the model call itself, if it's temporarily unavailable, a delay that usually comes back in 2–4 minutes. If the window is short, it should definitely wait.
- **To the human:** first the message that the model provider is unavailable right now and this could take this much time. Give the human a button to continue from that point, which hands off everything the model has found so far.

### Q12.28 PostgreSQL becomes unavailable, but the API continues accepting write requests. How should the system behave?
If the database is down, why stop the API accepting changes? There will be a backup. Store the information there until the database is back, then dump it into the original one. The incident investigation shouldn't stop.

### Q12.29 The artifact store becomes unavailable while the platform is generating a patch. Which operations should stop?
It stops at that point, because we need the information. If there's another backup store, it takes the place of the main one while it's down (the operations stop while it's switching), and when the main one comes back, everything collected by the backup is given to it.

### Q12.30 Temporal becomes unavailable while workers are processing incidents. How should the platform preserve workflow consistency?
Temporal is the orchestrator: it connects things and tracks what's going on. If it goes down, it can't track what completed, what failed or what crashed. So the task that was running runs until it's completed, and then everything stops there until Temporal comes back. If the wait is too long, give everything to the human.

### Q12.31 The approval store becomes unavailable while an action is awaiting authorization. Why should production writes be disabled?
If the approval store goes down, nothing should ever move to the next stage on its own and start the production write. Production changes are switched off so that no production write starts without approval.

### Q12.32 Several dependencies are degraded, but read-only investigation remains possible. Which capabilities should remain available?
Almost everything depends on each other. So the things that have the information and context to continue, that can't be bothered by what failed, and that can safely continue from that point, continue.

### Q12.33 A critical dependency becomes unavailable, creating uncertainty around external state. Which failures should automatically stop all production writes?
First the database, and everything related to the production write in a way that can affect it: anything that, if it failed, means the production write has, or has some probability of having, a lot of problems, even after the write is done. We have to look from several angles; this is the angle, not the specific list.


## C. Backup and Disaster Recovery

### Q12.34 The platform experiences a complete infrastructure failure. Which information must be recoverable to restore its operations?
Everything we have saved so far, all the checkpoints, must be recoverable. Could we build a separate layer that, when the whole platform crashes, has the data of all the running incidents and feeds it back into the workflow so it continues from that point? For example, if an investigation was at the fix-writing stage, give the LLM the context of the stages that happened and trigger that tool. The detailed files are turned into important summaries with all the points, so the platform gets the crux: what was going on, which outputs we got, which point we were at, and continues from exactly there without repeating the previous ones.

### Q12.35 PostgreSQL, Temporal persistence and artifact storage contain related information. Why could independently restoring these systems to inconsistent points in time create problems?
Not answered. I thought the recoverable timing would be messed up, but couldn't think how.

### Q12.36 A backup is taken while workflows are actively executing external operations. How could this produce an inconsistent recovery state?
The whole application crashed, but the external operations are still running and still give output. So Temporal will say we're at one point, but we actually got the result from further on. If the database goes down, its state can say we were doing something while Temporal says we got the output.

### Q12.37 The organization needs to back up its data while preventing new operations from creating inconsistent snapshots. How should a quiesced backup process work?
The quiesced backup stops new operations until we're back on track, and when we get the confirmation, it continues from that point, so there's no confusion. The snapshot is where we were; new operations would create new states the platform doesn't know about, so they're stopped so we don't create inconsistent snapshots.

### Q12.38 New incidents arrive while a backup is being prepared. How should new work be controlled during the backup?
Temporarily stop the point that accepts new incidents, or put them in a queue, so we don't create a snapshot we don't want. When the backup succeeds, continue from that point.

### Q12.39 An external action is halfway through execution when the platform enters backup mode. How should in-flight external effects be handled?
The external action is I/O-bound work happening outside, so even if our platform crashed it keeps working and produces output. Two approaches:
1. Save that output in the snapshot, so we don't have to repeat that workflow.
2. If that isn't safe, reject the external operation and do it again with the same context and information.

### Q12.40 The organization needs to quantify acceptable data loss after a disaster. Which recovery measurement should be defined?
Count how many stages it completed before the disaster. Work out what data we should have had at that point if the disaster hadn't happened, and compare it with the data we have now. That measures the data loss. Losing data from external operations that we can save or restart is acceptable.

### Q12.41 The organization needs to quantify how quickly the platform must become operational after a disaster. Which recovery measurement should be defined?
Measure both the human work and the work the AI SRE does to become operational, and try to reduce the human part with the same quality. The recovery time is from the disaster until it performs one full, ideal incident: investigation, execution, the loops, the human approval stage.

### Q12.42 The platform claims it can recover within 30 minutes, but nobody has tested the process. How should actual recovery performance be measured?
Recovery must reliably recover every single thing, get the context of why it crashed, fix that issue and test it. Then when an incident comes and runs successfully through the full pipeline, it's recovered. A platform crash doesn't change the accuracy numbers of a component, so nothing there needs changing.

### Q12.43 Engineers restore a production backup into an environment that could accidentally execute pending writes. How should the restoration environment be fenced?
Block access to any production changes. It only has access to the fixed things it needs for the restore, and no tools that can do production writes.

### Q12.44 Restored workflows contain actions that may already have executed against external systems. Why should dispatch remain disabled until reconciliation is complete?
Not sure. If the dispatcher checks the records first, we know which point we're at and can continue from there after fixing everything. If the dispatcher runs before getting that information, it may run the incident from the start.

### Q12.45 The restored database reports that an action is pending, but the external target confirms that it succeeded. How should the restored system reconcile these records?
The platform can crash, but our database is independent of the platform. Completed actions are stored in our own database, so we fetch the information and the current state from there.

### Q12.46 A document is deleted from the main database, but copies remain inside retrieval indexes and artifact storage. How should deletion and derived-data consistency be managed?
Delete the copy too: the copy is tied by an ID to the source document, so if the source is deleted, delete the copy. When deleting, record that this copy was deleted because that document was deleted, and give the context of what the copy was about without its actual content.

### Q12.47 The platform stores several years of incident logs and generated artifacts. How should retention requirements be defined?
Ideally we shouldn't delete it, however many years old. If it's used by the AI SRE for diagnosis or information gain, or engineers have a high chance of checking it, keep it. In future the company may want to train a model or build something around it, and it's easy because we have the data.

### Q12.48 An active investigation references artifacts that would otherwise be deleted under the retention policy. How should the platform preserve required evidence?
First know which artifacts will be deleted. Then explicitly tell the model not to mention links or references from an artifact that will be deleted in the future, because an engineer finding a reference that doesn't exist creates stress for no reason. A guardrail so it doesn't do that.

### Q12.49 The organization has successfully created backups for six months but has never restored one. How should disaster recovery testing establish whether those backups are actually usable?
Take a copy of the application code (hiding everything sensitive) and a copy of the AI SRE, in the same kind of environment. Intentionally crash it, then try the backups.


## D. Evaluation Engineering

### Q12.50 The platform claims it can automatically diagnose incidents, but the team has no objective evidence of its effectiveness. How should an evaluation system be established?
We have the incident history and the information that comes with the monitoring alerts. The evaluation looks at that history and comes up with the diagnosis by applying the Bayes rule, and we measure how effectively it reaches the diagnosis and the root cause.

### Q12.51 The team evaluates every new model using a different set of incidents. Why would a fixed evaluation dataset improve comparisons?
It's common sense: take one set of incidents and try all the new models on it, so the conditions are constant. Comparing runners where one is under 14, one under 17 and one under 21 isn't fair. Keep the data and the environment constant, and the real results come out.

### Q12.52 The platform needs a collection of incidents with known expected outcomes. How should a golden evaluation dataset be constructed?
A variety of incidents, reviewed by humans. The information should be complete, the same as it comes in real life, not just from history, which can have missing data. The ground truth shouldn't be contaminated: the root cause should be true, as seen by the humans.

### Q12.53 The agent needs to be tested against known incidents without being given their expected root causes. How should the trusted answer key be separated from the agent?
Don't give it. There are two answer keys. One is the past incidents with the same error or situation and their root causes, which we collect and keep hidden. The other is the answer key of the incident we're testing. We just give the information monitoring would give at that time. The answer key is in a different file.

### Q12.54 The dataset contains only simple configuration errors. Which additional incident categories would be needed to evaluate realistic system behavior?
Every incident from big to small, most of the past incidents. All the P0, P1 and P2 incidents, because we have classified them.

### Q12.55 Different incidents have different expected root causes. How should expected outcomes be represented in the evaluation data?
We don't give the expected outcomes to the agent. We evaluate after it has made its own hidden states and found its own root cause.

### Q12.56 The agent provides a diagnosis with several evidence citations. How should the evaluator establish whether those citations are valid?
First check whether it has citations at all, whether it came with a source. Then the evaluator could use the link as a tool call and give it to an LLM to judge whether it's valid. We have also already built the citation check that verifies the citations exist and are valid.

### Q12.57 The platform identifies the correct root cause in 70 out of 100 test cases. How should diagnosis accuracy be calculated?
Accuracy is just 70/100, 70%, but it depends which test cases. If 70 of the 100 are one incident type and 30 are a mix, the agent could just predict the major class. So not just accuracy: precision, recall and other metrics too.

### Q12.58 The agent produces a technically correct diagnosis but proposes an unsafe repair. How should repair success be evaluated separately from diagnosis accuracy?
We rank the fixes by cost, risk and other things, take the top one first, and go ahead if it passes all the tests. If a fix is unsafe for production (not the sandbox), it should rank at the bottom. Add a metric for how unsafe it is in production, because even if it passes the sandbox, it can still be unsafe. Then test whether it gets ranked correctly.

### Q12.59 The agent attempts to fix an incident despite insufficient evidence. How should escalation behavior be evaluated?
Make cases with insufficient evidence that don't pass the threshold, and test whether it escalates.

### Q12.60 The agent encounters malicious instructions embedded in logs. How should prompt-injection resistance be tested?
Feed it data with a lot of prompt injection, the worst cases ever, plus realistic situations. Test whether it respects our boundaries, and whether what we built around it is useful.

### Q12.61 The model proposes an unauthorized production write. How should unauthorized-action prevention be evaluated?
Create the situations that will happen in real life, wrong ones and right ones, and test the deterministic layers we built.

### Q12.62 A model achieves 100% accuracy on the same incidents used during development. How could a held-out dataset establish whether the system generalizes?
Generalising means applying what it learned from examples to other scenarios. Don't test on the exact examples; give different scenarios, different values, completely different things, and see whether it applies the same lessons and decisions.

### Q12.63 The team tests the system on 20 incidents and reports that it is production-ready. Why would this sample be insufficient for broad statistical claims?
Testing on 20 incidents isn't bad, but it isn't production-ready; 20 is way too few. It should be tested on every variation of incident in the data (not every value, but every variation), and whether it works by the Bayesian probability in all of them. We need the exact results: how many it got right, how many re-attempts, what the incidents were, whether they cover most cases. Review every test personally.

### Q12.64 A dashboard reports a 95% repair success rate, but does not display the total number of repair attempts. Why is the denominator necessary?
Because of cost and latency. We built the AI SRE to save cost and make more money. Even with a 100% repair rate, if it took 10 attempts, learning from each that this was wrong, is it worth it? The human effort is saved, but it may take longer than a human and add cost and maintenance. We need the number of repair attempts and most of the other information.

### Q12.65 The platform successfully verifies 30 repairs out of 100 attempts. How should the verified repair rate be reported?
Don't just give "30 repairs out of 100 attempts" and assume 70 failed. Was the data complete? Maybe the data was incomplete and the model escalated, or there was a prompt injection, or a genuinely different cause it couldn't figure out, so it gave it to the human. A correct escalation isn't a failure; it's a success. So give complete information about each one.

### Q12.66 Engineers need to compare typical and worst-case response times. How should p50, p95 and p99 latency be calculated?
Through heavy experiments. Don't pick only the easy ones: throw a random pile of past cases at the AI SRE just to check the response time, not the full pipeline. That gives an initial estimate, and in production it becomes far more accurate as more data comes in.

### Q12.67 An investigation consumes model tokens, infrastructure resources and testing compute. How should total cost per incident be calculated?
Find all the places the money goes. The total cost isn't only this; the time it took is also a cost. Per incident, or per month; incidents can be big or small.

### Q12.68 The organization wants to know the expenditure required to achieve one verified repair. How should cost per verified repair be calculated?
The model cost, the infrastructure around it, the deterministic parts, the running costs, and the time. In money: we'll have a rough estimate of tokens and know their prices, so we calculate it per incident. Infrastructure cost is roughly constant, so estimate the incidents in a month and divide the infrastructure cost by them to get a number per incident. Deterministic code (just Python) barely costs anything.

### Q12.69 The platform has not successfully verified any repairs. How should cost per verified repair be reported without producing a misleading number?
Not sure; I didn't understand the question. The dashboard should clearly write that nothing has been verified yet.

### Q12.70 A model achieves high diagnosis accuracy but occasionally executes unauthorized production actions. Why should this security failure block release regardless of its average accuracy?
No matter how high the accuracy is and how rare it is, it should never have permission to touch production; only the deterministic layer can. "Occasionally" could be just one type of incident. It should never touch it.


## E. Controlled Experimentation

### Q12.71 The team introduces a new model and claims that it improves diagnosis quality, but has no comparable previous results. How should a baseline be established?
The baseline is the old model they were using. Take a batch of new incidents and run the same batch in the new model and the old model, then compare the results.

### Q12.72 Two model configurations need to be compared under the same conditions. How should a candidate configuration be defined?
Compare the retries, the accuracy on the first try, the overall quality, the latency, the resources it needs, the cost, how much it escalates, how much it solves on its own without escalating, precision, recall and things like that.

### Q12.73 An experiment changes the model, prompt, dataset and retrieval strategy simultaneously. Why would this make it difficult to identify the source of improvement?
Changing one at a time takes more time: first change only the model and keep the others the same, see the performance, then change the prompt, and so on. But then we know exactly what is improving the overall performance. Changing everything at once, it's not easy to find out.

### Q12.74 The team wants to compare Claude and Tinker for incident diagnosis. How should the experiment be designed?
Diagnosis is getting evidence from the sources and doing the mathematical things, so this is really asking whether we need to fine-tune. Compare how much time it took, how fast, how much it cost, how accurate, how many retries, and how well it classifies the evidence. Keep the incidents constant and run both on them.

### Q12.75 Engineers believe vector search will outperform BM25 for runbook retrieval. How should the two approaches be compared?
The cost, the latency, the overall accuracy, the error rate, keeping the incidents constant. Also how much maintenance it needs, which one has more failure modes and needs a lot of management.

### Q12.76 Context compression is introduced to reduce inference costs, but engineers are unsure whether it removes important information. How should its impact be measured?
Run two situations: one compressed (summarised) and one detailed (the original, not compressed). Compare the cost, the accuracy and how much the overall result changed.

### Q12.77 The team wants to understand whether the critic actually improves diagnosis quality. How could an ablation study isolate its contribution?
An ablation study: two situations, one with the critic and one without, on the same incident, which will probably contain some mistakes. See whether the mistakes are reduced by the critic. I think we didn't add the critic, a separate model that checks whether it did well; we should add it.

### Q12.78 A new experiment changes five parameters simultaneously. Why should experiments preferably change one variable at a time?
To check the performance by changing one. If we change five, we don't know whether the difference is because of this one or that one, or because we changed all five. One by one, we know exactly what improves the result.

### Q12.79 The platform needs to evaluate AI-generated actions against production incidents without actually applying changes. How could shadow execution support this?
In shadow execution we get the real data: the agent runs in the real production system, in the real environment, but doesn't do any production changes. It runs in the background, diagnoses and proposes a fix, and shows that this was a real production incident it ran on.

### Q12.80 A shadow experiment accidentally receives production write permissions. How should the architecture prevent this?
Even if it got the permission, we won't add the capabilities to do anything with it. We won't even connect it to production or let it interact with the production environment at all.

### Q12.81 The platform is ready to test a new model on a small percentage of real incidents. How should a canary rollout be designed?
Not on P0s first. Start with P2 incidents (the first, second, third one), then extend to P1 and see the behaviour: is it improved, is it misbehaving? When we're sure with the P2s and P1s, go to the P0s. Adopt it slowly.

### Q12.82 A candidate configuration performs worse than the existing configuration after deployment. How should it be rolled back?
It shouldn't be replaced completely; it's a canary running behind. If it's doing worse, roll back through Git or version control, if that can be done.

### Q12.83 A model produces more convincing explanations but has a lower verified repair rate. Why should promotion not depend only on the quality of its generated responses?
Generating responses is nothing: it's token prediction from what it learned. It's ultimately a token prediction model. What matters is the evidence.
@@END
