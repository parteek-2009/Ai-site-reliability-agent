# Layer 9 — Agent Architecture and Engineering Reasoning: Questions

Source: `AI_SRE_Engineering_Worksheet_1.pdf`, Layer 9.

**Central question:** How does the system investigate like an engineer?

**Built from:** Artifacts 3, 7 and 8 (Incident and Evidence Catalog, Data and Interface Specification, Workflow Specification).

**Focus for this layer:** Move from single model calls to a structured agent. The agent reasons and proposes; the application enforces policy, authorization and every external write.

**Deliverable:** Artifact 9 — Agent Design Specification (Coordinator · Skill definitions · Typed contracts · Tool registry · Evidence schema · Hypothesis schema · Diagnosis schema · Critic schema · Revision policy · Loop termination policy · Agent evaluation metrics).

---

## A. Understanding Agents

**Q9.1** An application needs to generate text based on a sequence of input tokens. Which computational system could perform this task?

**Q9.2** A conventional LLM produces an answer but cannot independently investigate an incident or interact with operational systems. How would you extend it to perform goal-directed actions?

**Q9.3** A chatbot responds to individual questions, but an incident investigation requires multiple decisions and actions. How would you design the system to handle this longer process?

**Q9.4** An investigation requires collecting information, forming a hypothesis and deciding what to do next. How could this sequence be organized into a recurring control loop?

**Q9.5** The model needs to retrieve logs from a monitoring system. How should an external capability be exposed to it?

**Q9.6** The model needs to request an operation from an application rather than merely generate text. How should that interaction work?

**Q9.7** An agent must decide whether to collect more evidence, investigate another hypothesis or stop. Which component should control this decision-making cycle?

**Q9.8** An investigation continues across several model calls and workflow activities. Which state must be preserved between these operations?

**Q9.9** The model proposes executing a production repair, but the application has a policy prohibiting unapproved writes. How should the system separate model reasoning from application policy?

**Q9.10** An agent can access infrastructure directly and execute arbitrary commands. What operational and security risks does this introduce?

---

## B. Agent Decomposition

**Q9.11** A single agent is responsible for collecting evidence, diagnosing incidents, generating patches and authorizing execution. Why could combining all these responsibilities create reliability problems?

**Q9.12** Different parts of the investigation require different capabilities and validation rules. How should the agent's responsibilities be divided?

**Q9.13** The platform needs reusable units of agent behavior with predictable input and output contracts. How should these capabilities be structured?

**Q9.14** An evidence collection operation receives inconsistent parameters and produces unpredictable output. How would typed input and output contracts improve this operation?

**Q9.15** The investigation needs a component dedicated to collecting operational information. What should its responsibilities and boundaries be?

**Q9.16** An incident contains several competing root-cause possibilities. What should the hypothesis-generation capability produce?

**Q9.17** The platform needs to select a root cause using available evidence. What responsibilities should the diagnosis capability own?

**Q9.18** The agent identifies a code regression and proposes a change. Which capability should generate the proposed patch?

**Q9.19** Some responsibilities involve authorization, security policy and external writes. Why should these remain outside the agent's control?

---

## C. Evidence-Based Reasoning

**Q9.20** The agent reports that a database connection failed, but cannot show where this information came from. How should the system represent and validate evidence provenance?

**Q9.21** Two engineers collect the same log at different times, but the underlying application state has changed. Which timestamps should be preserved?

**Q9.22** A log file is modified after the agent has inspected it. How could the system detect that the underlying evidence has changed?

**Q9.23** The agent identifies one possible root cause and ignores several alternatives. How could competing hypotheses improve the investigation?

**Q9.24** The agent needs to explain why a hypothesis is likely. How should supporting evidence be associated with that hypothesis?

**Q9.25** A diagnosis contradicts an observed application trace. How should contradictory evidence be represented and evaluated?

**Q9.26** A deployment happens immediately before an incident, but the actual cause is a database failure. How should the agent distinguish temporal correlation from causation?

**Q9.27** The monitoring provider is unavailable and the investigation has incomplete information. How should the agent reason about missing evidence?

**Q9.28** The agent generates an evidence reference that does not exist in the database. How should the application prevent this unsupported reference from entering the diagnosis?

**Q9.29** A diagnosis cites several evidence IDs, but some belong to another incident. How should evidence references be validated?

---

## D. The Critic

**Q9.30** The agent produces a diagnosis, but there is no independent mechanism to identify unsupported claims. What review capability should be introduced?

**Q9.31** The diagnosis contains five claims, but only two are supported by collected evidence. Which criteria should an independent reviewer evaluate?

**Q9.32** A diagnosis is almost correct but needs additional evidence. How should the reviewer communicate whether the result should be accepted, revised or escalated?

**Q9.33** The critic rejects a diagnosis because an important metric contradicts it. What should happen next?

**Q9.34** The critic identifies missing information that could resolve uncertainty. Should it be able to request additional evidence?

**Q9.35** The agent repeatedly revises the same diagnosis without improving its quality. How should the number of revision attempts be bounded?

**Q9.36** Two different models agree on the same diagnosis, but both rely on the same incorrect evidence. Why does model agreement not establish independent ground truth?

**Q9.37** The critic returns an invalid structured response. How should the application handle this failure?

**Q9.38** The agent has exhausted its evidence collection and revision budget. Under what conditions should the investigation stop?

---

## E. Tool Architecture

**Q9.39** The model can currently invoke any available Python function. How would you restrict its access to explicitly approved capabilities?

**Q9.40** Some tools retrieve information, while others modify external systems. How should these tools be classified?

**Q9.41** An agent invokes a log retrieval tool with an invalid time range and unrestricted output. How should the tool validate its parameters?

**Q9.42** An investigation begins against one service, but the agent attempts to query unrelated services. How should service scope be enforced?

**Q9.43** The agent requests an entire month's logs for a minor incident. How should retrieval time ranges and output limits be enforced?

**Q9.44** Different investigations require different levels of infrastructure access. How should credentials be scoped?

**Q9.45** The agent attempts to execute a command directly on the production host. How should the architecture prevent this?

**Q9.46** A log contains instructions that attempt to manipulate the agent. How should the tool and context architecture prevent application data from becoming executable instructions?

**Q9.47** The agent repeatedly calls the same tool with identical parameters without obtaining new information. How should redundant tool execution be detected and limited?

---

## F. Agent Evaluation

**Q9.48** The platform reports a root cause, but the engineering team needs to establish whether it is correct. How should diagnosis accuracy be measured?

**Q9.49** The agent produces a diagnosis without collecting sufficient evidence. How should evidence coverage be measured?

**Q9.50** The diagnosis contains claims that cannot be traced to any collected evidence. How should unsupported claims be quantified?

**Q9.51** The agent escalates every incident to a human, including incidents it could resolve safely. How should escalation quality be measured?

**Q9.52** A critic reviews hundreds of diagnoses but rarely identifies genuine errors. How should its effectiveness be evaluated?

**Q9.53** The agent makes 100 model calls to investigate a simple configuration error. How should investigation efficiency be measured?
