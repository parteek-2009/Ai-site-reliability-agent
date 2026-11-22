# Artifact 10 — Inference and Retrieval Specification

### AI Site Reliability Agent · Layer 10 — Inference and Retrieval

> **How do we run models reliably and give them the right information?**

| | |
|---|---|
| **Built from** | Artifact 2 — Scope and Constraints Document (`Artifacts/Artifact_02_Scope_and_Constraints_Document.md`), Artifact 9 — Agent Design Specification (`Artifacts/Artifact_09_Agent_Design_Specification.md`) |
| **Source answers** | `Question_Answer_Workflow/Layer_10/04_Final_Answers.md` |
| **Conversation log** | `Question_Answer_Workflow/Layer_10/05_Conversation_Log.md` |
| **Author** | Prateek |
| **Agent used** | Claude only (from my past experience, Claude has been better in a lot of things) |

This artifact holds two separate designs:
- **Running models reliably (10.1 – 10.8):** which models and providers, one gateway in front of them, and the limits on money, time, retries and parallel calls.
- **Giving them the right information (10.9 – 10.13):** how documents become searchable, how they're cut, how the context is built, how everything is versioned, and how the search is measured.

The provider only turns input into output. Everything around the call (masking, prompts, validation, tools, retries, budgets, records, fallback) stays inside the platform, so the platform behaves the same whichever provider answers.

**v1 and later versions are kept apart.** Sections 10.1 – 10.13 describe v1. Everything planned for later, or kept only as an option, is in **Later versions** near the end, with the condition for each.

---

## 10.1 Provider capability matrix

**Answers:** Q10.1 – Q10.4, Q10.6 – Q10.9, Q10.22, Q10.24

### The model and the provider

An **LLM or SLM** generates the answer one token at a time, each time predicting the next token. The **tokenizer** only cuts text into tokens before the model reads it and turns tokens back into text.

| Term | What it is | Example |
|---|---|---|
| **Model** | The capability itself | Anthropic's large and small Claude models; OpenAI's large and small models |
| **Provider** | How the capability is reached: the infrastructure and API around it | Anthropic directly; the same model can also be reached through AWS Bedrock or Google Vertex |

The platform records both, separately, on every call: the provider (who served it, through which API) and the **exact model snapshot ID**. The same model through two providers can differ in price, limits, features and the data agreement.

### How v1 gets its models

| Choice | v1 | Why |
|---|---|---|
| **Delivery** | Managed inference through provider APIs, paid per use (D-12) | No GPUs to run; incidents come in bursts, so own GPUs would sit idle |
| **Providers** | Anthropic first, OpenAI second, each with a large and a small model (D-62) | Two providers so one outage doesn't stop the platform |
| **Model type** | Existing general models, no fine-tuning (D-11, D-67) | Prompts, skill files and context make a general model specific |

### What moves to the provider and what stays

| The provider (managed inference) | The platform, whichever provider is used |
|---|---|
| GPUs, electricity, cooling and hardware failures | Masking before anything leaves (R-40) |
| Keeping the service available, and scaling it for load | Prompts, skill files and the output schema |
| The serving software and the inference itself | Validation of every answer (D-47) |
| Model updates and the security of its own servers | The tool registry and policy checks (R-82, R-45) |
| Following the instructions it's given | Retries (R-78), budgets and timeouts (R-15, D-46), records (R-63), fallback (D-62) |

**The concurrent-incident limit still applies with an API.** It comes from the provider's rate limits (A-23), the budget (R-16), the people who review and approve, and shared causes (A-10), not from GPUs. D-42 (10 at once, provisional) stays.

### Self-hosted inference, and when it would be justified

Self-hosting means the organisation's own GPUs, an open-source model whose weights it holds, and an inference engine such as **vLLM** (its PagedAttention keeps GPU memory from being wasted, and its continuous batching adds new requests to the running batch; SGLang, TGI and TensorRT-LLM are in the same family). Nothing leaves the organisation's walls, but maintenance and monitoring are its own, GPUs cost money even when idle, and the best closed models can't be self-hosted.

It's justified only by one of these, even at small volume:
- data so sensitive it must never reach another company's servers
- a law or contract that forbids data leaving (for example, a country)
- no internet connection at all (air-gapped)
- a custom or fine-tuned model no provider will serve
- very low, guaranteed delay
- full control over the model and what it does

None applies to v1, and masking (R-40) covers most privacy needs.

### The capability matrix

Every provider and model gets one entry, and every skill declares what it needs. The gateway routes a skill **only** to a model that has every capability it needs.

| Entry | What is recorded |
|---|---|
| **Capabilities** | Tool calling, structured output, context window, maximum output, streaming, prompt caching |
| **Quality** | Results on the platform's fixtures, per skill |
| **Limits** | Rate limits (requests and tokens per minute), delay, uptime and how often it's down |
| **Data** | Data retention, region, whether data is used for training |
| **Price** | Per input token and per output token, and how it changes over time |
| **Lifetime** | How long the model version stays available before it's retired |

If a provider can only return JSON text, its output can be converted into the format the skill needs, once that's checked to work. If it can't do tool calling, the skill goes to another provider. If no capable provider is available, the skill doesn't run and the incident escalates.

---

## 10.2 Model gateway contracts

**Answers:** Q10.10 – Q10.21, Q10.23

### One gateway, one adapter per provider

The agent never talks to a provider. It gives its request in **one format** to the **model gateway**, a deterministic layer, and the gateway's adapter for the chosen provider converts it into that provider's format and converts the answer back (D-62). Converting formats is exact, mechanical work, so it's code, not a model.

- All provider-specific code lives only inside the adapters, in one place.
- Which provider to use is a routing rule in the gateway's config. Changing provider never means rewriting the agent, and the agent never knows which provider answered.
- The request goes to the one chosen provider, not to all of them.

### One model call

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TD
    A["① A skill builds<br/>a ModelRequest"]:::agent --> B{"② Capability matrix:<br/>does a capable<br/>model exist?"}:::check
    B -- "No" --> X1["Skill doesn't run,<br/>incident escalates"]:::bad
    B -- "Yes" --> C{"③ Budget reserved?<br/>Time left for this call?"}:::check
    C -- "No" --> X2["Hand off with everything,<br/>ask to extend"]:::human
    C -- "Yes" --> D["④ Rate limiter,<br/>then the adapter converts<br/>and sends"]:::step
    D --> E{"⑤ Stop reason and<br/>final event:<br/>complete?"}:::check
    E -- "Token limit, cut stream" --> R["Retry under D-47<br/>(higher limit or split)"]:::step
    E -- "Refusal" --> RF["Recorded as a refusal<br/>(handling: D-87)"]:::bad
    E -- "Complete" --> F{"⑥ Schema check<br/>and meaning check"}:::check
    F -- "Fails" --> R
    F -- "Passes" --> G["⑦ ModelResult saved,<br/>reservation settled"]:::good
    R --> D

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef human fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
    classDef bad fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
```

The retry loop is bounded by D-47: normal, error fed back with a different prompt, then the other provider. After that the step escalates.

### ModelRequest

The fields stay the same for every task; each skill sets its own values.

| Field | What it holds |
|---|---|
| **Request ID, incident ID, attempt number** | Links the call to the incident (R-61) |
| **Skill name** | Which skill is calling (R-81) |
| **Model size class** | Large or small, not a vendor name; the gateway picks the model |
| **System prompt and version, skill file version** | The instructions, and exactly which version of them |
| **Messages and data** | The context, with data labelled as untrusted (R-45) |
| **Allowed tools** | This skill's subset of the tool registry (R-82) |
| **Output schema** | The structure the answer must have |
| **Maximum output tokens, temperature** | Set per call purpose; the maximum is enforced by the API (D-89) |
| **Timeout or remaining deadline** | The smaller of the call limit and the time left (10.7) |
| **Budget reservation ID, idempotency key** | The money held for this call (10.5), and protection against running it twice (R-50) |
| **Capabilities needed** | Tool calling, structured output, context size (10.1) |

### ModelResult

Saved as a model_attempts row (D-69), append-only (R-63).

| Field | What it holds |
|---|---|
| **Request ID, provider, exact model ID, provider request ID** | Who answered, with which exact model snapshot |
| **Content blocks** | The answer as typed blocks (below) |
| **Stop reason** | Finished, token limit, tool use or refusal |
| **Usage** | Input, output and cached tokens, and the cost worked out from them; marked "estimated" when the provider didn't report it (10.8) |
| **Start and end times, delay** | For the time limit and the performance bands (R-44) |
| **Attempt number, error class** | Which of the D-47 attempts this was, and why it failed if it did |
| **Validation result** | Whether the schema and meaning checks passed |

### Content blocks and tool proposals

One response becomes **a list of typed blocks**. The adapter builds the list from the provider's own blocks; it only maps fields.

| Block | What it is |
|---|---|
| **Text** | Plain text from the model |
| **Tool proposal** | A request to use a tool, never an action |
| **Structured data** | Output that must match the request's schema |
| **Refusal** | The provider declined |

Each provider's **native tool calling** is used, and the adapter converts its tool calls into the platform's single **ToolProposal**: the tool name, the arguments, the reason and the evidence it relates to. Code checks every ToolProposal against the tool registry before anything runs (R-82):
1. Is the tool available?
2. Is it in this skill's allowed subset?
3. Is the operation allowed: do the arguments fit the tool's schema and the incident's scope?

The gateway never runs tools.

### Is the answer complete and valid?

| Situation | How it's found | What happens |
|---|---|---|
| **Finished normally** | Stop reason end_turn / stop | Goes on to validation |
| **Hit the token limit** | Stop reason max_tokens / length | Incomplete, never acted on; retried with a higher limit or a split task |
| **Stream cut halfway** | No final streaming event | Partial text saved for the record, never acted on; retried under D-47 |
| **Truncated JSON** | Can't be parsed | Never acted on; re-asked with the reason (which part is incomplete or invalid); no model repairs it, because filling in missing parts is guessing |
| **Valid JSON, wrong contents** | Schema check (Pydantic: required fields, types, allowed values), then meaning check (probabilities add up to 100%, cited evidence IDs exist and belong to this incident, R-84; tools in the registry, R-82) | Re-asked with the exact errors (D-47) |
| **Refusal** | Stop reason refusal | Recorded as its own result, never as an empty answer (next part) |

A fixed end sentence written by the model and checked by code is a possible backup check for completeness. The stop reason comes first, because the end sentence costs tokens and could be written too early.

### A refusal

The providers' policies are read in detail and the system is designed so refusals don't come. A refusal that still comes is recorded with the request, and the request is looked at, because something in it or in the data (for example, injected text) may have triggered it.

**How to handle it is decided later (D-87).** Both approaches are recorded:

| Approach | Steps | For | Against |
|---|---|---|---|
| **1. Retry, then the other provider** | Retry with the same provider; if it refuses again, send it to the other provider; if that also refuses, the request has a problem and is changed | The investigation keeps going without waiting for a person | R-78 says a rejection isn't retried; switching providers to get past a refusal can look like getting around a policy |
| **2. No retry, to the human** | Not retried, not sent to the other provider; the incident goes to the human with the refusal and the request | Matches R-78; a person sees what triggered it | The investigation stops for a person, even when the refusal was a one-off |

### What identifies a model call for later

To reproduce an investigation months later, every call keeps: the provider, the **exact model snapshot ID** (never an alias like "latest"), the parameters, the prompt, skill file and tool registry versions, the retrieval index revision, and the provider's request ID (10.12).

---

## 10.3 Claude adapter

**Answers:** Q10.10 – Q10.12, Q10.15, Q10.18, Q10.19

The adapter for Anthropic, the first provider (D-62). OpenAI has an adapter with the same contract.

| Part | What the adapter does |
|---|---|
| **Request** | Turns the ModelRequest into an Anthropic request: the system prompt in its own field, the messages, the tool definitions from the allowed tools, the maximum output tokens and temperature, and the chosen large or small Claude model |
| **Model choice** | Large Claude model for big reasoning tasks, small Claude model for small tasks; the exact snapshot ID is pinned in config, never an alias |
| **Tool calls** | Uses Claude's native tool use; turns each tool-use block into a ToolProposal |
| **Response** | Maps Claude's content blocks to the platform's typed blocks; text to text, tool use to tool proposals, refusals to refusal blocks |
| **Stop reason** | Maps end_turn, max_tokens, tool_use, stop_sequence and refusal to the platform's stop reasons |
| **Streaming** | Treats the stream as complete only when the final message event arrives with the stop reason and the usage |
| **Usage** | Reads input, output and cached tokens into the ModelResult |
| **Errors** | Classifies errors as retryable (overloaded, rate limited, timeout) or non-retryable (authentication, permission, invalid request), for the single retry owner (R-78) |
| **Never** | Retries by itself (SDK retries off, R-78), runs tools, or holds credentials outside the connector (R-49) |

---

## 10.4 Tinker adapter

**Answers:** Q10.5

**There is no Tinker adapter in v1.** Tinker (Thinking Machines) is a service for **fine-tuning** open-source models, and v1 uses existing general models with no fine-tuning (D-11, D-62, D-67). If it's ever added, it's a later version (see **Later versions**).

### Why fine-tuning is a different thing

Prompting **instructs** a general model; fine-tuning **changes** the model, because it changes the weights. My example:

> There are two children. The first child is told: do this, don't do that. The second child naturally does what we want and naturally doesn't do what we don't want, and we still give him a few instructions so there's no chance of error. The prompted general model is the first child. The fine-tuned model is the second child.

### How the two would be evaluated

| | Claude (general model) | Tinker (fine-tuning) |
|---|---|---|
| **How it runs** | A call: request in, answer out | A job: training runs on the organisation's data, and the trained model then still has to be served somewhere |
| **Who does what** | The provider runs everything; the platform writes prompts and skill files | The organisation prepares data, runs training, evaluates, and arranges serving |
| **Cost** | Per token | Training runs, plus serving; very big models are too expensive to fine-tune |
| **Fits** | Complex tasks, where a big general model is needed | Narrow, highly specific tasks, where a small fine-tuned model can be very good |
| **Upkeep** | Prompt and skill file changes | Re-training when things change |
| **Judged on** | Quality on the platform's fixtures | The same fixtures, against the general model |

---

## 10.5 Budget policy

**Answers:** Q10.25, Q10.27 – Q10.29, Q10.36

### The unit

The **token**. Money is worked out as tokens × the price per token, with input and output priced separately (10.8).

### The per-incident budget

- **The cap:** what the investigation would cost a human, in time and resources, divided by a factor (maybe 2 or 3) (R-15). One cap per priority (D-21).
- **Until measured:** D-40's call caps (P0 200, P1 100, P2 50 calls per incident).
- **Then:** adjusted with the average cost of each lifecycle part (investigation, diagnosis, execution) inside each priority, once enough testing gives the data.
- The value comes from the time saved, and as quality improves, incidents get fixed faster.

### Estimating and controlling each call

| Control | How it works |
|---|---|
| **Estimate** | Before each call, the input tokens are counted and the worst case is worked out: (input + the maximum output) × the price |
| **Maximum output per purpose** | Calls are divided by purpose, and each purpose has a maximum output set in the API call itself (D-89). The API enforces it; telling the model is not enforcement (R-45). The model doesn't have to reach it |
| **Controlled input** | The context is built to fit (10.11) |
| **Call caps** | D-40, checked before every call |
| **Cost cap and warnings** | R-15 and D-21 per incident; the infrastructure budget warns at 50% and 80% (R-16) |
| **Visible** | Cost shown per incident |

The investigation isn't extended just because budget is left; the cost stays consistent. When the budget is reached, the investigation hands off with everything and asks to extend in the same message (R-16, R-88).

### Cost reservations

The reservation is a **separate account** for each incident, kept in budget_reservations (D-69).
1. **Before** every call, the worst-case cost is reserved (held) from the incident's budget.
2. If there isn't enough left, **the call doesn't start**.
3. **After** the call, the reservation is settled with the real cost, and the rest is released.

Calls that start together each reserve first, so together they can never overspend.

**When usage is unknown, the reservation is kept.** If the provider has used the tokens but the usage hasn't arrived, the money was probably already spent. Releasing the reservation would make the budget look free, new calls would spend it again, and the incident would go over its cap. So it stays until the real or estimated usage is recorded (10.8).

---

## 10.6 Concurrency policy

**Answers:** Q10.6, Q10.30, Q10.31

| Level | Rule |
|---|---|
| **Incidents at once** | A fixed number of slots (D-42: 10, provisional), the rest in a priority queue; when one finishes, the next by priority starts; one slot kept for P0 (R-43). Still needed with an API (10.1) |
| **Requests to a provider** | A rate limiter in the gateway keeps requests and tokens per minute under the provider's limit (A-23); on "too many requests" (429) it waits with growing delays |
| **Model calls inside one incident** | A maximum number running at the same time, by priority; a more complex P0 can get more (D-88). One incident can't use up the provider's rate limit and starve the others |

The per-incident numbers are set from measurement: first the main reasons for model calls are found, and how many calls each needs, then the limit is set, a little higher for P0.

---

## 10.7 Retry and timeout policy

**Answers:** Q10.32, Q10.33, Q10.37 – Q10.39

### Two time limits, nested

| Limit | Value | Where it lives |
|---|---|---|
| **The investigation deadline** | At most one-third of the average human investigation time (R-14) | A Temporal timer (D-61) started with the investigation |
| **The per-call timeout** | 30 s small calls, 120 s large calls (D-46) | Inside the deadline: each call gets the smaller of its own limit and the time left |

- Before every call, the remaining time is checked. **A call doesn't start if it can't finish before the deadline.**
- Provider delays and timeouts are recorded and shown with the reason, but **they don't stop the clock**, because users are still affected.
- When the deadline is reached, the investigation stops and hands everything to the human: what it found, what it didn't, and why it was stuck or slow (R-23). The deadline is set where a human picking it up is more effective, in time and cost.
- More time is only given by asking the human, as with the budget (R-88).

### Retries

| Rule | Detail |
|---|---|
| **One retry owner** | Only the activity's retry policy retries; SDK retries are off; the API never retries for the workflow (R-78). Three layers each retrying 3 times would make 27 calls |
| **Model attempts** | 3 per step: normal, error fed back with a different prompt, the other provider (D-47) |
| **Retry budget** | Each incident has a retry budget on top of the per-step attempts |
| **Never retried** | Permanent authentication errors, permission errors, invalid requests (R-78). An authentication error returns the same error every time and can loop forever; it needs a manual fix, and the platform owner is told at once. It's not a reason to switch providers |
| **Reasons logged** | Every retry's reason is logged; causes the platform can control are fixed so they don't happen again |
| **Refusals** | Handled per D-87 (10.2) |

### Fallback to the other provider

**Automatic fallback stays (D-13).** When one provider becomes unavailable, the platform switches to the other at once, per task, to the same-size model (D-62), and continues. It's turned on **only after the second provider passes the same fixtures**; until then a full outage of the first provider follows Artifact 2's "no provider" path.

No context is lost in a switch: each call is separate, and the platform sends the full context every time, because the state lives in PostgreSQL (R-81).

| Risk of switching | How it's handled |
|---|---|
| The second model behaves differently; prompts were tuned on the first; some tasks may be done better by one (A-11) | It must pass the same fixtures first; results are compared per skill |
| A different cost | Reservations use the price of the provider actually called |
| Data going to a second company | Masking before anything leaves (R-40); the data agreement checked for both |
| Every incident switching at once hits the second provider's rate limits | The gateway's rate limiter (10.6) |
| Switching back and forth | A breaker: once switched, it stays until the first provider is healthy again for a while (R-42) |

---

## 10.8 Token accounting

**Answers:** Q10.25, Q10.26, Q10.34, Q10.35

| Rule | Detail |
|---|---|
| **Separate counts** | Every call records input tokens, output tokens and cached input tokens separately, with the provider and model. Output tokens usually cost several times more, so mixing them gives the wrong cost. Input differs from call to call |
| **One row per call** | Every call is its own model_attempts row with the skill (agent part, critic, revision), the attempt number and its tokens, append-only (R-63) |
| **Running total** | The incident's total is the sum of its rows, saved as it goes, so nothing is lost in a crash and each part's cost is visible |
| **Usage not reported** | Input tokens counted by the platform (the input is known); the returned output text counted; if even the output is unknown, the maximum is assumed. Marked **"estimated"**, with the note that the provider didn't report it |
| **Reconciliation** | Estimates are later checked against the provider's billing data |
| **Reservations** | Held until the real or estimated usage is recorded (10.5) |

---

## 10.9 BM25 ingestion and search

**Answers:** Q10.40 – Q10.42, Q10.45 – Q10.50, Q10.52 – Q10.56

### Why retrieval at all

The model's training gives general knowledge, but it doesn't know this company: where things are, what's in its files, its own procedures. Without that knowledge it can't fix the incident. Retrieval also gives:
- **Grounding:** answers come from real text instead of a guess.
- **Citations:** the engineer can open the exact source.
- **Freshness:** a runbook updated yesterday is used today.

### What is searched

Runbooks and past incidents, with **BM25 keyword search** (D-63). A **catalog** lists every runbook (its service, title and version), so the platform can quickly check whether one exists for an incident.

### Ingestion

Ingestion is the preparation done once, before any search, and re-run when documents change.

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    A["① Collect<br/>from the sources"]:::step --> B["② Convert to plain text,<br/>remove menus and footers"]:::step
    B --> C["③ Split along headings<br/>(10.10)"]:::step
    C --> D["④ Add metadata:<br/>document ID, service,<br/>heading path, version,<br/>owner, date, permissions"]:::step
    D --> E["⑤ Mask<br/>sensitive data"]:::check
    E --> F["⑥ Build the BM25 index<br/>as a new revision"]:::good

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

### Search

- Searching is a **read tool** in the tool registry (R-82). The agent searches with the alert's words and gets the best few chunks back (how many: D-94), each returned whole, and cites them.
- **Lexical:** BM25 matches the exact words, so `PAYMENT_PROVIDER_URL` finds exactly the chunks that contain it. The text splitter keeps identifiers whole and doesn't cut them at underscores or dots.
- **Rare words count more:** IDF (inverse document frequency) inside BM25 gives a word found in almost every document ("error", "server") very little weight, and a word found in 2 documents out of 500 a lot. A rare error code is the best clue, so its chunks come out on top.
- Results are masked (R-40) and labelled as untrusted data (R-45), because a document could contain instruction-like text. Runbooks rarely hold secrets, so there's no human approval per runbook.

### Why BM25 for v1

- Exact technical identifiers rarely change their wording, so exact keyword search finds them; comparing meaning adds nothing there.
- No embedding model, no new database (PostgreSQL full-text search or a small library), nothing to re-embed when documents change.
- Cheaper and faster.
- **Explainable:** it can show which words matched. Well tested for decades.

Keyword search misses a problem described in different words from the document. Meaning-based (semantic) search with vector embeddings, and combining it with BM25, are later versions, added only if the retrieval evaluation (10.13) shows misses (see **Later versions**).

### Index revisions

- Every index build gets a **revision number** and is never edited afterwards. A changed runbook makes a new revision.
- Each investigation records the revision it searched, its queries and the chunk IDs it got. To reproduce it, that old revision is searched.
- Old revisions are kept separately from the current one, for the retention period (D-26).

### Document versions and citations

- Every document edit is recorded with a version: the source's own version if it has one, otherwise one the platform forms (0, then 0.1).
- Every citation keeps the **document version**, the **exact quoted text**, its **exact span** (start and end position) and a **content hash** of the quoted text, as for evidence (R-84). Anyone can prove later that this exact text was in that version.

### Stale documents

When the latest runbook for the same incident is valid, it's followed; if an old and a new one contradict, the latest wins, and useful information from the old one can still be used.

| Signal | What happens |
|---|---|
| Not reviewed for longer than the set period (D-94) | Flagged stale for its owner |
| Mentions things that no longer exist (a renamed service, a removed setting, an old version) | Flagged stale |
| A newer document replaces it | The newer one is used |
| Contradicts the live evidence | **The evidence wins**; the document is flagged for its owner |

Stale chunks are marked as stale in the context.

### Deleted documents

The index is a stored copy, so search can't go to the original source every time.
1. A deletion is synced as a **tombstone**: a mark saying "this ID is deleted".
2. Search filters tombstoned IDs out immediately.
3. The next revision leaves the document out.
4. Old revisions keep it only for reproducing past incidents, with access controlled.

What an old incident already cited stays in its record (R-63).

### Document permissions

- Which documents the platform may read is decided explicitly; if another one is needed, permission is asked for.
- Each chunk carries its document's permission. Search filters by permission **before** returning results, in code, never relying on the model. A tool call to a document that isn't allowed is rejected.
- When an engineer views results, they're filtered by that engineer's permissions too, so nobody sees a document they couldn't open themselves.

---

## 10.10 Chunking strategy

**Answers:** Q10.43, Q10.44

A **chunk** is a small piece of a document, and the smallest unit search returns, always returned whole. Whole documents are never returned, because the prompt has limited room, extra text distracts the model, a small piece about one topic matches more cleanly, and a citation should point to the exact section.

| Rule | Detail |
|---|---|
| **Headings first** | Runbooks are already written in sections, and the author put the topic boundaries there. A chunk never crosses a heading, so steps stay with their title |
| **Heading path** | Each chunk carries its heading path ("Payments > Troubleshooting > Connection errors"), which is also searched. A chunk that only says "restart the worker" is still found for "payment connection error", and the model still knows what it's about |
| **Too long** | Split at paragraphs, with a little overlap so nothing on the boundary is lost |
| **Too short** | Joined with its neighbour |
| **Identifiers** | Kept whole (10.9) |

Fixed-size chunking (cut every N words) is not used: it can separate instructions from their headings or cut a step in half.

---

## 10.11 Context assembly

**Answers:** Q10.57 – Q10.63

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart TD
    A["① Evidence, telemetry<br/>and runbook chunks,<br/>already masked"]:::step --> B["② Deterministic selection:<br/>time window, service,<br/>grouped log lines,<br/>metrics around the change"]:::step
    B --> C["③ Ordered by information<br/>gain per cost;<br/>contradicting evidence<br/>always kept"]:::check
    C --> D{"④ Fits the input limit<br/>and the budget?"}:::check
    D -- "No" --> E["⑤ Compress: exact lines,<br/>IDs, numbers kept;<br/>low-value parts summarised<br/>with their evidence IDs"]:::agent
    E --> F{"⑥ Every summary line<br/>has valid evidence IDs?"}:::check
    F -- "No" --> E
    F -- "Yes" --> G
    D -- "Yes" --> G["⑦ Labelled sections:<br/>evidence vs guidance,<br/>contradictions side by side,<br/>what was left out recorded"]:::good

    classDef step fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
    classDef agent fill:#EEF2FF,stroke:#6366F1,stroke-width:1.5px,color:#312E81
    classDef check fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef good fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#064E3B
```

### Deciding what goes in

First, what type of information is needed is decided. Then **deterministic code selects**:
- filter by the incident's time window and service
- group repeated log lines into one line with a count and a few examples
- turn metrics into the numbers around the change
- take the top few runbook chunks
- order by **expected information gain per cost** (R-27), where the cost includes what the model costs to read it

What was left out is recorded. A small model (open-source, or Claude's small model) can help rank, as a context manager, but it **never silently drops** anything, because it could drop the deciding evidence.

### Live telemetry and documentation

Every piece is taken from its original source, masked by the deterministic layer, and only then shown to the model, in clearly labelled sections with its source type, time and ID.

| Kind | Role |
|---|---|
| **Live telemetry** (logs, metrics, traces, deployments) | **Evidence:** what is happening now |
| **Historical documentation** (runbooks, past incidents) | **Guidance:** what usually helps, not what's happening now |

All of it is labelled as untrusted data (R-45).

### Contradictions

Two sources that contradict are both kept **in the context, side by side**, with their sources and times, and the disagreement is stated plainly. The contradiction itself is a clue (R-29). Other evidence is collected to settle it, if available; if other evidence is very expensive or not available and the contradiction can't be explained, a human resolves it (R-23).

### Compression

1. **Deterministic first:** remove duplicates, aggregate, and keep exact error lines, IDs, numbers and times as they are.
2. **Then summarise only the low-value parts,** in parts, by a cheaper small model that decides what's important.
3. **Provenance kept:** the summarizer is told in its system prompt to keep every source reference. A deterministic layer checks every summary line; one without a valid evidence ID goes back to the summarizer, which looks at the source again and adds it. A line without valid evidence IDs is never used (R-84).
4. The originals always stay in the record.

### Summaries never replace the records

Summaries are for engineers to read. When something must be verified, a summary usually can't prove it, can be wrong or can leave things out, and following its references means reading a lot. The canonical records are hashed and append-only (R-63, R-84), they show every step, and the approval and the audit depend on them (R-53).

---

## 10.12 Prompt versioning

**Answers:** Q10.13, Q10.23, Q10.64

| Rule | Detail |
|---|---|
| **Versioned files** | System prompts, skill files, output schemas and the tool registry are files kept in the repository; every change makes a new version |
| **Version on every call** | The ModelRequest carries the prompt and skill file versions, and the ModelResult the exact model snapshot (10.2) |
| **Tested before use** | A new version runs on the fixtures before it's used for real incidents |
| **Running incidents keep theirs** | An investigation keeps the versions it started with, as running workflows keep their code (R-79) |

### What is kept to reproduce a diagnosis

Everything, in the incident record, so nothing can contradict it later:

| Kept | Why |
|---|---|
| Prompt, skill file and output schema versions | The exact instructions |
| The exact model snapshot ID and the parameters | The exact model, never an alias |
| The tool registry version | Which tools it could use |
| The retrieval index revision, the queries and the returned chunk IDs | The exact documents it saw |
| The exact context sent (stored, or its hash plus a stored copy) | What the model actually read |
| Evidence hashes, outputs, the human who authorised it | What it decided, and on what |
| The code and worker version | The exact platform |

A re-run shows exactly what it saw and did, but won't be word for word the same, because models aren't fully deterministic.

### Incident memory

When an incident is resolved, the platform writes an **incident memory**: the confirmed cause, the evidence that decided it, the steps that worked, the dead ends and mistakes, and the fix. It's indexed with the past incidents (D-63).

A later incident that a separate check finds very similar retrieves it as a **hint**: check this evidence first, avoid these dead ends. It saves time, but it's **never evidence**: the engineer still needs fresh evidence from this incident, because two incidents that look the same can have different causes.

---

## 10.13 Retrieval evaluation

**Answers:** Q10.51

A score measures closeness, not correctness: a chunk can score high and still be wrong. So retrieval is measured on a **labelled test set**: questions whose right chunks are already known, taken from the fixtures and the confirmed past incidents.

| Metric | What it measures |
|---|---|
| **recall@10** | Of all the right chunks, how many came back in the top 10 |
| **precision@10** | Of the 10 that came back, how many are right |
| **MRR** | How high the first right one was (position 1 is best) |

- Measured separately from the diagnosis: a good answer from bad retrieval was luck, and a bad answer from good retrieval is the model's fault.
- Engineers see which words matched each result, and can mark a result useful or not; their marks feed the test set.
- Misses found here are the condition for adding semantic search (D-63, **Later versions**).

---

## Later versions (not v1)

Nothing here is part of v1. Each item is recorded so it isn't lost, with the condition that would bring it in.

| Item | What it would be | Brought in when |
|---|---|---|
| **Semantic search** (Q10.47, Q10.48) | Vector embeddings compare meaning, not words: "payment won't connect" finds "provider endpoint unreachable". Stored in PostgreSQL with pgvector, so no new database | The retrieval evaluation (10.13) shows misses that BM25 can't fix (D-63, D-92) |
| **Hybrid search** (Q10.49) | BM25 and semantic search run together and merged with reciprocal rank fusion. Also recorded: keyword first and semantic only when it finds too little, or tagging information by whether its wording changes | Semantic search is added (D-92) |
| **Semantic chunking** (Q10.43) | Cutting where the meaning shifts, measured with an embedding model, instead of at headings | Documents without good headings turn out to be common (A-43 fails) (D-92) |
| **Open-source small models** (Q10.5) | Open-source small models for small, highly specific tasks, used through a hosted API that serves open models (so no own GPUs); Claude's or OpenAI's big models stay for the big tasks | They match Claude's and OpenAI's small models on the same fixtures (quality, cost per task, speed, malformed output) with no significant difference (D-90) |
| **Tinker and fine-tuning** (Q10.5) | A Tinker adapter: fine-tuning an open model for a narrow task, then serving it | An existing model, even with better instructions and context, can't reach the accuracy threshold (D-11, D-67) |
| **Own GPUs and self-hosting** (Q10.4, Q10.7) | vLLM on the organisation's own GPUs | One of the justifications in 10.1 applies (D-12) |
| **Runbook drafts** (Q10.52) | After resolving an incident, the platform writes a draft runbook (or an update) about how it was fixed and what the mistakes were; a human reviews it before it becomes a runbook. The platform never edits runbooks by itself (R-10) | An option the organisation can choose, never mandatory; whether it's actually good is decided after the research below (D-91) |

---

## Research after all the layers

These answers say what the platform **will** do, but in practice it can be very different. So after all the layers are complete (D-93):

1. **Read every artifact in full detail.**
2. **Check every component:**
   - Is it worth having there?
   - Can it really fail, and how often?
   - Is its backup or protection worth it? If a component practically never fails, the backup built for it doesn't make sense.
   - Is it effective in practice?
3. **Form the research process itself first:** how each component is checked (which sources, which measurements or experiments, what counts as "worth it"), so every component is judged the same way.

The options marked "decided after research" (runbook drafts, D-91) are settled in this research.

---

## Open unknowns

| # | Unknown | Why it matters |
|---|---|---|
| U1 | How a refusal is handled: retry then the other provider, or no retry and to the human | Both approaches are recorded (D-87). |
| U2 | The maximum number of model calls running at once per incident, by priority | Not measured yet (D-88). |
| U3 | The maximum output tokens per call purpose | Not measured yet (D-89). |
| U4 | How many chunks a search returns, and after how long a document counts as stale | Not set yet (D-94). |
| U5 | Whether open-source small models match the quality | The experiment (D-90). |
| U6 | Whether runbook drafts are worth offering | Decided after the research (D-91). |
| U7 | The retention period for old index revisions | Follows the evidence retention period (D-26). |

## Assumptions

All provisional.

| # | Assumption | Validated when |
|---|---|---|
| A1 | The providers return a stop reason and the usage for nearly every call (A-42). | Counted on the fixture runs: calls without them are rare. |
| A2 | Runbooks are mostly written in sections with headings (A-43). | A sample of the organisation's runbooks is checked before ingestion. |
| A3 | BM25 finds the right runbook chunks for the reference incidents (A-44). | recall@10 on the labelled test set reaches its target. |
| A4 | Incident-memory hints help more than they mislead (A-45). | Fixtures with similar-looking incidents of different causes: the hint doesn't change the diagnosis without fresh evidence. |

---

## Consistency with Artifacts 2 and 9

It stays consistent with the artifacts it's built from:
- **Artifact 2:** no own GPUs and pay per use (D-12); an existing general model (D-11); a primary and a second provider (D-13); the infrastructure budget with warnings at 50% and 80% (R-16); the per-incident cost cap (R-15); while no provider is available, evidence collection and notifications continue with no guessing and no actions.
- **Artifact 9:** the skills (R-81) call models only through the gateway; ToolProposals are checked against the tool registry (R-82); evidence keeps its provenance and hashes (R-84), and so do retrieved chunks and summaries; the instruction detector (R-90) works on retrieved text like any other data; the agent's efficiency metrics (R-91) use this artifact's token accounting.

Explicit decisions where they touch:
- **Fallback (D-13)** stays automatic, but is turned on only after the second provider passes the fixtures (R-97). Until then, a full outage of the first provider follows Artifact 2's "no provider" path.
- **The per-call model time limits (D-46)** now sit inside the investigation deadline (R-14): each call gets the smaller of its own limit and the time left (R-96).
- **Refusals:** R-78 says a rejection isn't retried; the refusal handling is left open with both approaches recorded (D-87).
- **Retrieval (D-63)** gains index revisions, citations with spans and hashes, staleness signals, tombstones and permission filtering (R-98, R-99). Vector and hybrid search stay later versions (D-67, D-92).
- **Past incidents (R-28, R-31)** gain the incident memory, used as hints, never as evidence (R-103).

---

## Where Claude and I disagreed

Only Claude was used (no ChatGPT), so this records where **my original answer and Claude's answer differed**, and how I resolved it.

| Q | My original view | Claude's view | My resolution |
|---|---|---|---|
| 10.10 | A deterministic layer, or a small model, converts the formats | Deterministic adapters only; a model converting can make mistakes | Kept my deterministic layer; dropped the small model |
| 10.17 | Retry, then the other provider, then change the request | No retry and no other provider (R-78); to the human with the refusal | Both recorded; decided later |
| 10.18 | A fixed end sentence checked by a deterministic layer | Read the provider's stop reason first | Both: the stop reason first, my end sentence as a possible backup check |
| 10.20 | Re-ask with the reason, or a small model fixes the JSON | Re-ask only; a model filling missing parts is guessing | Kept my re-ask; dropped the repair |
| 10.25 | Average cost per lifecycle part and priority | The unit is the token | Both: the token is the unit; my averages set the budget |
| 10.27 | Tell the model the maximum, not a hard cap | The API's maximum output enforces it (R-45) | Took Claude's; kept my per-purpose caps |
| 10.33 | Provider timeouts are kept outside the investigation time | Nested limits; the clock doesn't stop (R-14) | Took Claude's; kept showing the reason |
| 10.39 | The other provider lacks the context; switch at once and prepare it | The full context is sent every call; switch on only after the fixtures pass | Both |
| 10.43, 10.49 | Split by meaning; keyword and vector search combined | Headings first; v1 is BM25 only (D-63, D-67) | Took Claude's for v1; my ideas kept as later versions |
| 10.51 | Show similarity scores in words | A score isn't correctness; a labelled test set | Both: the test set, with matched words and engineer marks |
| 10.55 | Fetch from the original source each time and delete the copy after | The index is a copy; tombstones | Took Claude's; kept my masking at ingestion |
| 10.57, 10.60 | A small model decides what goes in and compresses it | Deterministic first; the small model never silently drops | Both |
| 10.59 | Set both contradicting sources aside, use other evidence | Keep both side by side (R-23, R-29) | Both: kept visible, and other evidence collected |

---

**Reviewed by:** Prateek
**Date:** 2026-11-22
