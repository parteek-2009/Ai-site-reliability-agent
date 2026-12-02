Session 1: agent design principles and lessons from Boti and Honk

Don't trust the agent when it says "done"

When the agent claims a fix, check it with a deterministic test that runs outside the agent: a fresh run of the protected tests in an isolated sandbox.
The agent must not be able to edit or delete the protected tests. A policy engine should block that, not just an instruction in the prompt.
Use an independent verifier that hasn't seen how the code was written, like the separate verifier in Genesis, so the agent can't write tests that just pass its own code.

Boundaries and controls

The model only asks for tools. A deterministic policy engine decides whether each request is allowed and then runs it.
The model should ask for the evidence it needs based on the error (logs, metrics, Amplitude data) instead of getting every piece of evidence up front.
Treat the agent like an intern: only the access it needs. Define what it can reach and what it may do.
Flow: the agent finds a patch → it's verified in a restricted sandbox → it moves to the trusted zone for final testing → a PR is opened → a human approves it → it goes to production.

Log every layer

Plan for things going wrong and make every layer traceable, for example with Langfuse or OpenTelemetry. Which tool you pick is a separate decision.

Spotify/Honk ideas to borrow

Fewer tools. More tools means more ways to fail and more security risk, such as prompt injection. Say in your write-up that you chose fewer tools because of the Honk blog.
Three defenses before a human sees it:
Deterministic checks (build, lint, tests) triggered by a stop hook when the agent says "done"
An LLM judge that compares the diff with the prompt to check the agent did only what was asked
A sandbox with limited permissions
Prompts should describe the end state, say when not to make the change, include before/after examples, include something the agent can run to check itself, and let the agent say what was unclear.

Boti ideas to borrow

Add a guardrail classifier in front of the agent: a small LLM or trained classifier, tested on its own test set.
Apply Boti's retrieval idea to past incidents: short summaries plus comparative summaries ("how this incident differs from its neighbours"). Load the full text only when there's no clear winner.
For past incidents, use keyword search on error codes first. Move to semantic search or reranking when keyword results aren't enough.

Architecture and story

Your AI SRE will mix fixed workflow steps and agent loops. Know which part is which.
If you use several agents (diagnose, hypothesize, patch), give each a focused skills.md file.
The "missing line" he stressed most: start from pattern 1 (a single model call) and climb the ladder step by step. Show how cost per task and latency change at each step so the project tells a story. Keep version 1 tightly controlled.
At each step, say who has control: when the model decides and when you or the stakeholders do.
Keep Temporal, but explain why you needed it, for example compared with LangGraph.
Design around adoption and stakeholders, not around what sounds fancy.
Finish the AI SRE first. Clone Boti or Honk later in the breakout rooms.
Session 2: should we even build it?

Event-driven triggers

Build a dummy e-commerce platform that keeps sending monitoring alerts to a monitoring platform. Those alerts start the AI SRE.

Stakeholders

List all of them: users hitting the issues, engineers, product owners, engineering managers, DevOps, risk management, customer management, security, compliance, legal, the budget owner, operators, and affected workers.
Affected workers: the SRE's job changes to maintaining and improving the AI SRE over time.
For each stakeholder, answer the questions he listed:
Will this help me or slow me down?
What does it cost, and what do we save?
How do I know it's broken, and can I turn it off?
What data does it see and change, and is it logged?
Who is responsible when it goes wrong?

Cost model

Tokens in and out per complete run, per sub-workflow and per component, plus which model each step uses.
Infrastructure (storage, logging, OpenTelemetry), divided by runs per month.
Cost of human review, build time, and monthly maintenance: prompts and skills files that break when models change, and eval sets to catch drift as real incidents change.
Compare the human cost per task with the agent cost per task. Include error rates and the cost of an error on both sides, because humans make mistakes too.
Work out ROI and the payback period.

Ladder of mistakes

List the failures: wrong diagnosis, wrong patch, an unintended fix, hallucination, and so on.
Rank them by cost. A mistake caught by a check costs a retry, one caught by a reviewer costs minutes, and one that reaches a customer costs money, trust and legal trouble.
Place defenses (deterministic check → LLM judge → human review) so cost goes down at each layer.
Think through failures from every stakeholder's side.

Value vs. cost-of-error matrix

Use value per task against cost of an error to decide whether to automate, assist, pilot, or not build yet.
Apply it to small components too, such as whether the sandbox is worth its cost.
The AI SRE overall is an assistant, since a human approves the patch, but parts inside it can be fully automated.

Multi-agent, properly

Four different prompts isn't a multi-agent system. Each agent needs its own context, tools and live data, and the agents need to work with each other.

Process before architecture

Interview the stakeholders, watch and time the current work, then write a revised problem statement. Expect it to keep changing.
Collect data first: past incidents from every source (one adapter per source). Generate a report from it, turn the report into skills files, and only then decide the architecture and constraints.
Ship a small MVP in days and grow from there based on proven value.