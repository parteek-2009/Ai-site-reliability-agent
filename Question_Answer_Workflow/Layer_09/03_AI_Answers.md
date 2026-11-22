# Layer 9 — AI Answers (review, challenges and recommendations)

Reviewer: Claude (Anthropic).
Input: my original answers (`02_Original_Answers.md`), Artifacts 1–8 and `Decision_Log.md` (R-1 to R-80, D-1 to D-82, A-1 to A-39).

For each question there is a review of the original answer, then a recommended answer.

This is the AI's first review, **before** my feedback. The agreed version is in `04_Final_Answers.md`.

**Points flagged in the review:**
- **Q9.7:** the LLM controlling the cycle conflicts with R-27, R-28 and R-72: the coordinator (deterministic code in the workflow) decides; the LLM proposes.
- **Q9.9:** partial: the human is one layer, but code enforcement of the policy is missing (R-45, R-48, R-52).
- **Q9.14, Q9.42:** a prompt or skill file instructs, but only code enforces (typed contracts checked by code; connectors limited to the incident's services, R-47).
- **Q9.22:** Git doesn't fit logs; a content hash taken at collection (R-50, R-62) is the comparison.
- **Q9.25:** "it has the highest probability, so of course" needs a guard: weigh, don't count (R-29); an unexplained contradiction escalates (R-23).
- **Q9.44:** partial: masking hides secrets but doesn't scope access (R-17, R-49, R-52).
- **Q9.16:** new decision: the "other rare causes" box with provisional cut-offs.
- **Q9.32:** new decision: the near-threshold sandbox test, as evidence only.
- **Q9.46:** new decision: the instruction detector, changed (deterministic scanner first, a small model with no tools and no power, labelled not cut out).
- **Q9.35, Q9.49:** partial; filled in.
- **Q9.17:** filled in by the AI (not answered). **Q9.21, Q9.52:** filled in (unsure).

---

## A. Understanding Agents

### Q9.1 The system that generates text from input tokens
**Review:** Correct.

**Recommended:** a language model (a transformer) that predicts the next token from the tokens before it. The GPU is the hardware it runs on, not the system itself.

### Q9.2 Extending an LLM to goal-directed actions
**Review:** Correct, and a strong framing.

**Recommended:** the harness (the loop, the tools, memory and retrieval) around the LLM is what makes it an **agent**. The model only proposes; the application decides and performs (R-45).

### Q9.3 Handling the longer process
**Review:** Correct.

**Recommended:** add: the longer process runs as the incident workflow (R-72). Each step is saved, so the investigation survives crashes, and the loop keeps going across many model calls.

### Q9.4 The recurring loop
**Review:** Correct.

**Recommended:** observe → update → decide → act, repeated until a stopping condition (Q9.38). The loop is owned by the coordinator in the workflow, not by the model (Q9.7).

### Q9.5 Exposing an external capability
**Review:** Correct.

**Recommended:** expose it as a **tool** in the tool registry: a name, a description and a typed input. The model sees only that description. When the model asks for it, the platform calls the read-only connector (D-30), which holds the credentials and talks to the monitoring API. The result is masked and given back to the model as data.

### Q9.6 Requesting an operation
**Review:** Correct.

**Recommended:** the model returns a structured **tool request** (the tool name and its parameters). The application validates it (Q9.41), checks the scope and budget, runs it, saves the result as evidence, and returns the result to the model as data. The model never runs anything itself.

### Q9.7 Who controls the decision cycle
**Review:** conflicts with R-27, R-28 and R-72. Q9.12's own point ("the math, not the hard task") supports keeping it in code.

**Recommended:** the **coordinator** controls the cycle: deterministic code inside the workflow. The next evidence is chosen by information gain per cost (R-27); the move to Diagnosed happens only at the threshold with the link holding (R-28); it stops on the budget, time and escalation conditions (R-23). The LLM proposes hypotheses, which evidence would help, and its reasons. The coordinator decides.

### Q9.8 The state preserved
**Review:** Correct.

**Recommended:** specifically: the stage and current step, the hypotheses with their current probabilities, the evidence IDs (found and missing), the tool-call ledger (Q9.47), the critic's verdicts and the revision count, the budget used, and the context file (R-38). All in PostgreSQL, not in the model's memory.

### Q9.9 Separating reasoning from policy
**Review:** partial.

**Recommended:** the model's output is only a **proposal**, in a fixed format with an action from a fixed list (R-45). Deterministic policy code checks it. Only an approved, fingerprinted action reaches the executor, the only part with write access (R-48, R-52). The model has no path to production, so the policy doesn't depend on the model behaving.

### Q9.10 Risks of direct access
**Review:** Correct.

**Recommended:** add: a prompt injection in a log turns into a real command; secrets leak; a wrong fix runs with no approval; cost runs away; nobody can audit what it did. This is why there's no shell (R-46).

---

## B. Agent Decomposition

### Q9.11 One agent doing everything
**Review:** Correct.

**Recommended:** add: one context gets overloaded; a mistake in one part spreads to the others; it can't be tested part by part; authorising its own work means it checks itself (Q9.19).

### Q9.12 Dividing the responsibilities
**Review:** Correct.

**Recommended:** one coordinator plus skills: evidence collection, hypothesis generation, diagnosis, patch writing, critic. Each skill has its own instructions (the skill file), typed contract and allowed tools. Kept in code: the information-gain choice, the Bayes update and the threshold. Outside the agent completely: approval and execution. The summary is the context file (R-38).

### Q9.13 Reusable units with contracts
**Review:** Correct.

**Recommended:** each skill is a unit with a purpose, its skill file, a typed input and output contract, the tools it may use, its model size (D-62) and its limits; the same skill is reused by every investigation.

### Q9.14 Typed contracts
**Review:** partial: a prompt alone doesn't guarantee the format.

**Recommended:** keep the explicit instructions. The contract is also **checked by code** (Pydantic): wrong types, a missing field or an out-of-range value is rejected before anything runs, and the output is checked the same way. A prompt tells the model what to do; only a check guarantees it was done.

### Q9.15 The evidence collection component
**Review:** Correct (R-27, R-40, D-30).

**Recommended:** add the boundaries: only the incident's services, time-range and size limits, every item saved with its source link and hash.

### Q9.16 What hypothesis generation produces
**Review:** Correct; the rare-causes box is a new decision.

**Recommended:** keep all of it. Each hypothesis also carries its probability and why (R-28), supporting and contradicting evidence with weights, the evidence still to check and how it would be confirmed. The probabilities add up to 100% because the states are mutually exclusive.

### Q9.17 The diagnosis capability
**Review:** not answered.

**Recommended:** it picks the hypothesis that crossed the threshold; writes the diagnosis (the cause, its probability, every claim with cited evidence IDs, why the others were ruled out, what would confirm it); hands it to the critic. It doesn't choose fixes and doesn't decide the threshold (code does).

### Q9.18 Who writes the patch
**Review:** Correct.

**Recommended:** the patch-writing skill (R-31): the smallest change, 2–3 candidates as branches, never editing tests. The sandbox and the verifier decide whether it passes (R-32, R-52).

### Q9.19 Why these stay outside the agent
**Review:** Correct, and a strong answer.

**Recommended:** a part can't check itself with the same reasoning that made the mistake, which is why the approver, the policy check and the executor are separate (R-48, R-52).

---

## C. Evidence-Based Reasoning

### Q9.20 Evidence provenance
**Review:** Correct (R-12).

**Recommended:** every evidence record has its source, connector, query, time range, collected time, source link and hash (R-62). A claim without a valid evidence ID is removed (Q9.28).

### Q9.21 Which timestamps
**Review:** unsure; the answer "both" is right.

**Recommended:** both collections are kept as separate evidence, each with when it happened (the log line's own time), the time range queried and when it was collected. So nobody mistakes the later state for the earlier one.

### Q9.22 Detecting changed evidence
**Review:** Git doesn't fit logs; the comparison idea is the right one.

**Recommended:** a **content hash** is taken when the evidence is collected (R-50, R-62). Before the diagnosis is used, the source is fetched again and re-hashed; a different hash means it changed. Logs can change by rotation, truncation or late-arriving lines. The saved copy stays as it was.

### Q9.23 Competing hypotheses
**Review:** Correct.

**Recommended:** add: it stops anchoring on the first idea, such as the deploy (Q9.26).

### Q9.24 Associating evidence with a hypothesis
**Review:** Correct.

**Recommended:** that count is the **likelihood**. The link is the `hypothesis_evidence` record: hypothesis, evidence, supports or contradicts, weight (R-62). The explanation cites those evidence IDs.

### Q9.25 Contradictory evidence
**Review:** the representation is correct; "it has the highest probability, so of course" needs a guard.

**Recommended:** a "contradicts" link with its weight. A strong contradiction isn't outweighed just because more evidence supports the cause: weigh, don't count (R-29). It must be explained, or the diagnosis isn't accepted; if it can't be explained, escalate (R-23).

### Q9.26 Correlation versus causation
**Review:** Correct; matches R-24.

**Recommended:** yes, recent changes are the most common cause, but not always, which is why it's checked and not assumed. A deployment counts as the cause only if its changes link to the error **and** the sandbox rollback removes it (R-19). If the rollback doesn't remove it, its probability drops and the database evidence decides.

### Q9.27 Missing evidence
**Review:** Correct with the later flow.

**Recommended:** keep the flow. Missing evidence is recorded as missing, never treated as "no problem"; the agent continues at lower confidence (R-22); recovery is "can't tell" while monitoring is down. Matches R-8, R-23 and R-27.

### Q9.28 A reference that doesn't exist
**Review:** Correct.

**Recommended:** code checks every cited evidence ID against the database before the diagnosis is saved; a missing ID removes that claim and is recorded; the model is asked again with the error (D-47).

### Q9.29 Evidence from another incident
**Review:** Correct.

**Recommended:** code checks that each cited evidence's incident ID matches this incident (R-61); a mismatch is removed and recorded.

---

## D. The Critic

### Q9.30 The review capability
**Review:** Correct.

**Recommended:** the **critic**, the diagnosis reviewer (R-58): separate from the diagnosis, its own instructions, no power. Code does the mechanical checks first (Q9.28, Q9.29).

### Q9.31 The reviewer's criteria
**Review:** Correct.

**Recommended:** add: the evidence actually says what the claim says; the probabilities follow the rules; the alternatives were considered; the contradictions are explained; nothing important is missing. Here 3 of 5 claims are unsupported, so it's not accepted.

### Q9.32 Accept, revise or escalate
**Review:** the exception is a new decision.

**Recommended:** three verdicts: accept, revise (with the exact evidence needed), escalate, with reasons. For "almost there", revise. If no evidence is left and it's within 1–2% of the threshold, a sandbox test may be run **as evidence only**, updating the probability; it never skips the guard to Diagnosed or the approval.

### Q9.33 The critic rejects
**Review:** Correct.

**Recommended:** the metric is added as contradicting evidence, the probabilities are updated, back to Investigating, both sides checked, the revision count goes up (Q9.35).

### Q9.34 Requesting more evidence
**Review:** Correct.

**Recommended:** the critic can request specific evidence; the coordinator collects it, read-only, within the budget; the human can do the same after the threshold. The critic itself never collects or acts.

### Q9.35 Bounding revisions
**Review:** partial: a cap is needed.

**Recommended:** at most 2 revisions per diagnosis (provisional), and a "no improvement" rule: if a revision doesn't change the probabilities or close the critic's issues, stop. Then escalate with everything (R-23).

### Q9.36 Model agreement
**Review:** Correct, and the example is good.

**Recommended:** agreement only counts when the sources are independent; two models on the same evidence are one source. Ground truth comes from independent checks: the sandbox test, the rollback result, recovery on the live service (R-5).

### Q9.37 An invalid critic response
**Review:** Correct.

**Recommended:** within the 3 attempts (D-47). Never acted on while invalid. Still invalid: the diagnosis counts as **not reviewed**, fails closed and escalates.

### Q9.38 When it stops
**Review:** Correct; these are R-23's conditions.

**Recommended:** add: the revision cap is reached (Q9.35), the critic stays invalid (Q9.37). Asking to extend in the same message is R-16, with the timers from D-48.

---

## E. Tool Architecture

### Q9.39 Restricting access
**Review:** Correct.

**Recommended:** a **tool registry**, an allowlist. The model sees and can call only registered tools; each skill gets only its subset; anything else is refused.

### Q9.40 Classifying tools
**Review:** Correct.

**Recommended:** three classes: **read** (the agent), **sandbox** (only inside the disposable sandbox), **write** (only the executor, after approval, never the agent).

### Q9.41 Validating parameters
**Review:** Correct.

**Recommended:** the typed contract is checked by code before it runs: start before end, within the incident's window and cap, a row and size limit, the service allowed. A failure is returned to the model as an error, and nothing runs.

### Q9.42 Service scope
**Review:** a skill file instructs, but only code enforces.

**Recommended:** keep the rule; enforce it in code: connectors are limited to the incident's service plus its known dependencies from the services catalog (R-47). Anything else is refused and recorded.

### Q9.43 Time ranges and output limits
**Review:** Correct.

**Recommended:** add hard caps in the tool by priority (a maximum time range around the incident start, row and byte limits); large results truncated with a summary and the full file in the artifact store (R-59).

### Q9.44 Scoping credentials
**Review:** partial: masking hides secrets but doesn't scope access.

**Recommended:** credentials are held only by connectors (R-49); read-only, per service, short-lived and scoped to the incident; sensitive sources need human approval (R-17); only the executor holds write credentials (R-52).

### Q9.45 A command on the production host
**Review:** Correct (R-46, R-52, R-60).

**Recommended:** no shell, no production credentials, no route.

### Q9.46 Instructions inside a log
**Review:** the separation is correct (R-45); the detector is a new decision and needs two changes.

**Recommended:** a deterministic scanner flags instruction-like text first; the separate small model labels any instructions, with **no tools and no power**. The text is **labelled, not cut out**: deleting it would change the evidence, and the attempt itself is evidence (R-45). The main model reading the instructions first is what the attack wants, so it isn't its first job.

### Q9.47 Redundant tool calls
**Review:** Correct.

**Recommended:** a **tool-call ledger** in code: the tool plus its parameters make a key; a repeat returns the saved result; repeats are counted and after a limit the skill is stopped and the coordinator decides.

---

## F. Agent Evaluation

### Q9.48 Diagnosis accuracy
**Review:** the 86-out-of-100 idea is calibration.

**Recommended:** **calibration**: when it says 86%, it should be right about 86% of the time. **Accuracy**: the diagnosis against the confirmed root cause, from fixtures with known causes and human-confirmed incidents, as top-1 and top-3.

### Q9.49 Evidence coverage
**Review:** partial: a strong history can cross the threshold with little evidence.

**Recommended:** measure coverage separately: of the evidence types the case needed, how many were checked; how many pieces the chosen cause rests on.

### Q9.50 Quantifying unsupported claims
**Review:** Correct on prevention.

**Recommended:** unsupported claims ÷ all claims per diagnosis, counted when the checker catches them. The target in the final diagnosis is 0; the rate before checking shows how much the model invents.

### Q9.51 Escalation quality
**Review:** the policies are listed from R-9, R-23, R-30, Q9.27 and Q9.38.

**Recommended:** measured on fixtures with a known right answer: **unnecessary escalations** and **missed escalations** (the more dangerous one).

### Q9.52 Evaluating the critic
**Review:** unsure; the point given is a false rejection.

**Recommended:** plant **known-wrong diagnoses** in fixtures and measure how many the critic catches; also measure false rejections.

### Q9.53 Investigation efficiency
**Review:** Correct.

**Recommended:** per incident class: model calls, tokens, cost and time; evidence collected for the uncertainty removed; compared against the bands (R-44), the time limit (R-14) and the budget (R-16). 100 calls on a simple config error shows as late.
