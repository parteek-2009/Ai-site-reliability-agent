# Layer 10 — Final Answers (agreed after review)

These are the agreed answers after I reviewed the AI's recommendations (`03_AI_Answers.md`) against my originals (`02_Original_Answers.md`). They are the input for **Artifact 10 — Inference and Retrieval Specification**.

No owner names are recorded.

### Review decisions
| Q | Decision |
|---|---|
| 10.1 – 10.4, 10.6 – 10.9, 10.12, 10.14 – 10.16, 10.18, 10.19, 10.22 – 10.24, 10.26, 10.28 – 10.32, 10.34, 10.35, 10.37, 10.38, 10.40, 10.41, 10.44, 10.47, 10.50, 10.53, 10.54, 10.56, 10.58, 10.60 – 10.64 | My answer and the AI's merged |
| 10.5 | My answer and the AI's merged; my two-children example kept; Tinker stays out of v1 |
| 10.10, 10.11 | My deterministic layer kept as the gateway's adapters; the small-model converter dropped |
| 10.13 | My point (the values depend on the task) and the AI's field list merged |
| 10.17 | Both approaches recorded; the choice is decided later |
| 10.20 | My re-ask with the reason kept; the small-model repair dropped |
| 10.21 | AI answer approved (not answered) |
| 10.25 | The unit is the token; my per-part averages kept for the budget |
| 10.27 | My per-purpose caps kept, enforced by the API, not only told to the model |
| 10.33 | My point (provider delays shown with the reason) kept; the clock isn't stopped |
| 10.36 | AI answer approved (I was unsure; my guess was right) |
| 10.39 | My automatic switch kept, turned on only after the second provider passes the fixtures |
| 10.42, 10.43, 10.48, 10.49 | v1 stays BM25 with heading-based chunks; my meaning-based and combined ideas go to later versions |
| 10.45 | AI answer approved (not answered directly) |
| 10.46 | AI answer approved (I was unsure) |
| 10.51 | Measured on a labelled test set; my "show the engineer" kept as matched words and engineer marks |
| 10.52 | My answer and the AI's merged; runbook drafts kept as an optional choice for the organisation |
| 10.55 | My masking idea kept at ingestion; deletions handled with tombstones |
| 10.57 | Deterministic selection first; the small model only helps rank and never silently drops |
| 10.59 | Both sources kept side by side; my "collect other evidence, then the human" kept |

---

## A. Model Provider Architecture

### Q10.1 The platform needs to transform input instructions into generated tokens. Which computational model performs this operation?
- **An LLM or SLM.** Instructions go in as text and the answer comes out as text, generated one token at a time, each time predicting the next token.
- The **tokenizer** is only the first and last step: it cuts text into tokens before the model reads it, and turns tokens back into text. It doesn't generate.

### Q10.2 The engineering team wants to use a model, but different companies provide access to models through different interfaces. How should the underlying model be distinguished from the provider delivering it?
- **The model** is the capability itself, like Anthropic's Claude or OpenAI's model.
- **The provider** is how that capability is reached: the infrastructure and API around it. The same Anthropic model can be reached directly, through AWS Bedrock or through Google Vertex.
- The platform records both separately: the provider (who served it, through which API) and the exact model ID. The same model through two providers can differ in price, limits, features and the data agreement.

### Q10.3 The team needs to use a model without operating GPU infrastructure. Which inference delivery approach would support this?
- **Managed inference through a provider API**, paid per use (D-12).
- The payment covers the model, the inference service and the GPUs; running them well is the provider's responsibility.

### Q10.4 The organization wants complete control over its model-serving infrastructure. How would self-hosted inference differ from using an external provider?
- **Self-hosted:** the GPUs are the organisation's own; an open-source model, whose weights it holds, runs on them with an inference engine like vLLM. Nothing leaves its walls, so privacy and control are its own. But maintenance and monitoring are its own too: if it breaks, it fixes it, usually faster than waiting for a provider.
- **External provider:** the data goes to the provider's servers to get the answer, and running everything is the provider's job.
- The trade-off: own GPUs are paid for even when idle, GPU skills are needed, and the best closed models (Claude, GPT) can't be self-hosted.

### Q10.5 The platform currently uses Claude, but the engineering team wants to experiment with Tinker. How should their different responsibilities and execution models be evaluated?
- **Tinker** is for fine-tuning open-source models for a very specific task. **Claude** is a general model, made specific through prompts and skills.
- Fine-tuning changes the model's behaviour fundamentally, because it changes the weights. Prompting only instructs it.
- **The two-children example:** the first child is told "do this, don't do that". The second child naturally does what is wanted and naturally avoids what isn't, and still gets a few instructions so there's no chance of error. The fine-tuned model is the second child; the prompted general model is the first.
- **How they run:** Claude is a call (request in, answer out). Tinker is a job: training runs on the organisation's data, and the trained model then still has to be served somewhere.
- **Evaluated on:** who does what (data preparation, training runs, evaluation, serving), cost, quality on the platform's fixtures, and upkeep (re-training when things change).
- A company usually can't afford to fine-tune big models. Complex tasks still need big general models; a small fine-tuned model fits a narrow task.
- Tinker stays out of v1 (D-62, D-67); it's a later-version option.
- **The open-source small-model experiment:** test open-source small models against Claude's and OpenAI's small models on the narrow tasks. If the quality has no significant difference, choose the open-source ones, because they cost much less; the big models stay for the big tasks. Compared on the same fixtures: quality, cost per task, speed and how often the output is malformed. Used through a hosted API that serves open models, so D-12 (no own GPUs) still holds. The coordinator (deterministic code) still controls the cycle, and the big model proposes.

### Q10.6 The organization wants to use managed inference instead of maintaining its own serving infrastructure. Which operational responsibilities would be transferred to the provider?
- Maintaining the GPUs: electricity, cooling, hardware failures.
- Keeping the service available most of the time, and scaling it for load.
- The serving software and a good inference service, model updates, and the security of their servers.
- One API call is all the platform needs; problems on their side are their headache. Everything around the call stays the platform's (Q10.9).
- **The concurrent-incident limit still applies with an API.** The limit comes from the provider's rate limits (A-23), the budget (R-16), the people who review and approve, and shared causes (A-10), not from GPUs. D-42 (10 at once, provisional) stays.

### Q10.7 The team proposes running its own GPU cluster even though its current inference volume is small. What workload or control requirements would justify this decision?
- **Privacy:** data so sensitive that it must never go into other servers and must stay inside the organisation's own infrastructure.
- **Control:** full control over the model and what it does and doesn't do.
- **Also:** a law or contract forbidding data leaving (for example, a country), no internet connection at all (air-gapped), a custom or fine-tuned model no provider will serve, or very low guaranteed delay.
- Without one of these, small volume doesn't justify it. Masking (R-40) already covers most privacy needs.

### Q10.8 A team wants to serve models efficiently using GPU memory and batching optimizations. Which model-serving infrastructure could support this?
- **vLLM.** Its PagedAttention stores the model's working memory in small pages so GPU memory isn't wasted, and its continuous batching adds new requests to the running batch without waiting.
- Others in the same family: SGLang, TGI, TensorRT-LLM.
- Quantization (shrinking the weights) is a separate trick that vLLM supports; it isn't the batching.

### Q10.9 Different inference providers are responsible for model execution, but the platform still needs consistent application behavior. Which responsibilities should belong to the provider and which should remain inside the application?
- **The provider:** running the model, the calculation and LLM internals, inference, handling requests and big inputs, following the instructions, and keeping the model on its GPUs.
- **The application:** everything around it, whichever provider is used: giving the model good and complete inputs, guardrails, retrieval, taking the output safely to the right place, and the next steps.
- In the platform's terms: masking (R-40), prompts and skill files, the output schema and validation (D-47), the tool registry and policy checks (R-82, R-45), retries (R-78), budgets and timeouts (R-15, D-46), records (R-63) and fallback (D-62).
- The provider only turns input into output; the platform can't blame it for everything.

---

## B. Model Gateway

### Q10.10 The agent directly communicates with three different model providers, each requiring a different request format. How would you introduce one internal model interface?
- The agent gives its request in **one format** to a deterministic layer in between, which converts it into each provider's format.
- That layer is the **model gateway**, with **one adapter per provider** (D-62). The agent only speaks the platform's ModelRequest; the adapter turns it into Anthropic's or OpenAI's format and turns the answer back.
- It sends to the one chosen provider, not to all of them.
- Converting formats is exact, mechanical work, so it's code, not a model.

### Q10.11 The platform needs to switch providers without rewriting the agent. How should provider-specific communication be isolated?
- The agent doesn't talk to a provider directly. Its request goes first to the gateway, which converts it for whichever provider it's going to.
- All provider-specific code lives only inside the adapters, in one place, not everywhere.
- Which provider to use is a routing rule in the gateway's config. The agent never knows which provider answered.
- The switching rule is already decided: retry once, then the other provider (D-46, D-47, D-62).
- OpenAI is as capable as Anthropic, so it's the second provider rather than a weaker backup; its role (D-13, D-62) is unchanged.

### Q10.12 One provider returns tool calls in a different structure from another. How should response formats be normalized?
- The platform selects **one tool-call format of its own**.
- Each provider's **native tool calling** is used: the provider gets the tool definitions and returns tool calls in its own exact structure. The adapter converts that into the platform's single ToolProposal format, for every provider.
- Only saying the format in the prompt is weaker, because the prompt can be forgotten; the deterministic conversion never forgets.

### Q10.13 Different agent tasks require different model instructions, parameters and capabilities. Which fields should a ModelRequest contain?
- The values depend on the task: each component sets its own instructions, parameters and capabilities. The fields stay the same for every task.
- **A ModelRequest holds:**
  - request ID, incident ID and attempt number
  - the skill name, and the model size class (large or small, not a vendor name)
  - the system prompt and its version, and the skill file version
  - the messages and data, labelled as untrusted (R-45)
  - the allowed tools and the output schema
  - maximum output tokens, temperature, and the timeout or remaining deadline
  - the budget reservation ID and the idempotency key
  - the capabilities needed (tool calling, structured output, context size)

### Q10.14 The application needs to record the generated response, token usage and execution metadata. Which fields should a ModelResult contain?
- The generated response that the next component will use, the token usage and the metadata.
- **A ModelResult holds:**
  - request ID, the provider, the exact model ID that answered, and the provider's own request ID
  - the content blocks (Q10.15)
  - the stop reason (Q10.18)
  - usage: input, output and cached tokens, and the cost worked out from them
  - start and end times, and the delay
  - attempt number and error class, if any
  - the validation result
- Saved as a model_attempts row (D-69).

### Q10.15 A provider returns text, tool calls and other structured content in one response. How should these content types be represented?
- One response becomes **a list of typed blocks**: a text block, a tool-proposal block, a structured-data block, a refusal block. The adapter builds the list from the provider's own blocks.
- The format is stated in the request. A simple deterministic check confirms it came back that way; if not, the model gets its answer back with the error and is asked again for the right format (D-47).
- No complex conversion layer is needed: the adapter only maps fields.

### Q10.16 The model requests a tool operation, but the application needs to validate it before execution. How should tool proposals be represented?
- As a **ToolProposal**, never as an action: the tool name, the arguments, the reason and the evidence it relates to.
- Code checks it against the tool registry (R-82) before anything runs:
  1. Is the tool available?
  2. Is it in this skill's allowed subset (does this model have permission)?
  3. Is the operation allowed: do the arguments fit the tool's schema and the incident's scope?
- The gateway never runs tools.

### Q10.17 A provider refuses to perform a requested operation. How should the application represent and handle this refusal?
- First, the providers' policies are read in detail and the system is designed so this situation doesn't come.
- A refusal is recorded as **its own result type** with the stop reason "refusal", never treated as an empty answer, and saved with the request.
- A refusal often means something in the request or the data triggered it (for example, injected text), so the request is looked at.
- **How to handle it is decided later.** Two approaches are recorded:
  1. **Retry, then the other provider:** retry with the same provider; if it refuses again, send it to the other provider; if that also refuses, the request has a problem and is changed.
  2. **No retry, to the human:** not retried and not sent to the other provider (a rejection isn't retried, R-78); the incident goes to the human with the refusal and the request.

### Q10.18 A model stops generating because it reached a token limit rather than completing the response. How should the application distinguish these outcomes?
- Every response carries a **stop reason** field: finished normally (end_turn / stop), hit the limit (max_tokens / length), wants to use a tool, or refused. Code reads it.
- A token-limit stop is incomplete and never acted on.
- A fixed end sentence ("the output is complete"), checked and removed by a deterministic layer, is a possible backup check. It costs tokens and could be written too early, so the stop reason comes first.
- Structured output is also validated by its schema, and a cut-off answer fails that check.

### Q10.19 A streaming response disconnects halfway through generation. How should the application detect an incomplete response?
- The last streaming event carries the stop reason and the usage. **No final event means incomplete.**
- The partial text is saved for the record but never acted on, and the call is retried under D-47.

### Q10.20 A provider returns truncated JSON that cannot be parsed. How should the application handle incomplete structured output?
- The format is stated explicitly in the request. A deterministic check finds the problem and the output is never acted on (D-47).
- If the stop reason was the token limit, retry with a higher limit or split the task.
- Otherwise the model gets its output back with the reason it was rejected (which part is incomplete or invalid) and is asked again. The third attempt goes to the other provider.
- No model repairs the JSON: filling in missing parts is guessing the missing content.

### Q10.21 A model returns valid JSON, but the contents violate the application's expected schema. How should the response be validated?
- Two checks, both in code:
  1. **Schema check:** a Pydantic model checks the required fields, types and allowed values (for example, probabilities between 0 and 1).
  2. **Meaning check:** the probabilities add up to 100%, cited evidence IDs exist and belong to this incident (R-84), and tools are in the registry (R-82).
- On failure, the response is re-asked with the exact errors (D-47) and never acted on.

### Q10.22 One provider does not support structured output or tool calling required by an agent skill. How should the gateway handle capability incompatibility?
- Each skill declares the capabilities it needs, and each provider and model has an entry in a **capability matrix**. The gateway routes a skill only to a provider that has them.
- If a provider can at least return JSON text, its format can be converted into the one the agent needs, after checking it works.
- If it can't do tool calling, that task goes to another provider.
- If no capable provider is available, the skill doesn't run and the incident escalates.

### Q10.23 An investigation must be reproducible months later. Which model and checkpoint identity information should be preserved?
- The exact steps, mistakes, evidence, incident information, what it thought, every step's input and output, and the human who authorized it.
- **The model identity:**
  - the provider, and the **exact model snapshot ID**, not an alias like "latest"
  - the parameters (temperature, maximum tokens)
  - the prompt, skill file and tool registry versions
  - the retrieval index revision
  - the provider's request ID
- Even with all of this, a re-run won't be word for word the same, because models aren't fully deterministic. Reproducible means seeing exactly what it saw and did.
- **Incident memory:** when an incident is resolved, the platform writes down the confirmed cause, the evidence that decided it, the steps that worked, the dead ends and mistakes, and the fix. A later incident that a separate check finds very similar retrieves it as a **hint**: check this evidence first, avoid these dead ends. It saves time, but it's never evidence: the engineer still needs fresh evidence from this incident, because two incidents that look the same can have different causes.

### Q10.24 The organization wants to compare multiple providers before selecting one. Which capabilities and limitations should be included in a provider comparison?
- **Capabilities:** tool calling in the platform's format, structured output, context window, maximum output, streaming, prompt caching, and quality on the fixtures.
- **Limitations:** rate limits, delay, uptime and how often it's down, data retention and region, whether data is used for training, and how long a model version stays available.
- **Price:** per input and output token, and how it changes over time.

---

## C. Inference Budgets

### Q10.25 The model charges according to the amount of text it processes and generates. What unit should the platform use to measure this consumption?
- **The token.** Money is worked out as tokens × the price per token.
- For setting the budget (Q10.28), the incident lifecycle is split into parts (investigation, diagnosis, execution) inside each priority, and each part's average cost is measured once enough testing gives the data.

### Q10.26 Two model requests contain different amounts of input and generated output. How should their token usage be distinguished?
- Every call records **input tokens, output tokens and cached input tokens** in separate columns, with the provider.
- Output tokens usually cost several times more than input tokens, so mixing them gives the wrong cost. Input differs from call to call.

### Q10.27 An investigation makes 20 model calls and produces an unexpectedly large bill. How should the platform estimate and control inference expenditure?
- **Estimate:** before each call, count the input tokens and work out the worst case: (input + the maximum output) × the price.
- **Control:**
  - the input is kept controlled
  - model calls are divided by purpose, and each purpose gets a maximum output, set in the API call itself, so the model can't cross it (it doesn't have to reach it)
  - the call-count caps (D-40) and the per-incident cost cap (R-15, D-21)
  - warnings at 50% and 80% (R-16)
  - cost shown per incident
- The caps are measured on fixtures and set from experience of the platform.

### Q10.28 An investigation requires multiple model calls, but the organization wants to enforce a maximum expenditure. How should a per-incident budget be established?
- Take what the task costs a human (time and resources) and divide it by a factor, maybe 2 or 3 (R-15).
- A cap per priority (D-21), with D-40's call caps until it's measured, then adjusted with the per-part averages from Q10.25.
- The value comes from the time saved, and as quality improves, incidents get fixed faster.

### Q10.29 The system starts several expensive model requests simultaneously without checking available budget. How could cost reservations prevent this?
- The investigation isn't extended just because budget is left; the cost stays consistent. When the budget is crossed, it stops and asks for approval (R-16).
- **The reservation is a separate account:** before every call, the worst-case cost is reserved (held) from the incident's budget in budget_reservations (D-69). If there isn't enough left, the call doesn't start.
- After the call, the reservation is settled with the real cost and the rest is released. Calls starting together each reserve first, so together they can never overspend.

### Q10.30 Hundreds of incidents arrive at once and overload the model provider. How should the platform control concurrent inference requests?
- A limit on how many incidents run at once effectively, with the rest in a priority queue; when one finishes, the next by priority starts (R-43, D-42).
- A **rate limiter** in the gateway keeps requests and tokens per minute under the provider's limit (A-23). On a "too many requests" error (429), it waits with growing delays.

### Q10.31 One incident launches ten parallel reasoning operations while another launches only one. How should per-incident concurrency be limited?
- Each incident gets a maximum number of model calls running at the same time, by priority: a more complex P0 can get more.
- So one incident can't use up the provider's rate limit and starve the others.
- First the main reasons for model calls, and how many each needs, are found; then the numbers are set from measurement.

### Q10.32 An investigation continues making requests after its useful execution window has expired. How should a deadline be enforced?
- A timer starts with the investigation (a Temporal timer, D-61). When it's reached, the investigation stops and hands everything to the human: what it found, what it didn't, and why it was stuck or slow (R-14, R-23).
- Before every call the remaining time is checked; a call doesn't start if it can't finish before the deadline.
- The deadline is the point where a human picking it up is more effective, in time and cost.

### Q10.33 A model request times out after 30 seconds, but the overall incident investigation is allowed to run for 10 minutes. How should the two time limits be distinguished?
- **They're nested.** The per-call timeout (D-46: 30 s small, 120 s large) lives inside the overall deadline (R-14). Each call gets the smaller of its own limit and the time left.
- Provider delays and timeouts are recorded and shown with the reason, but they don't stop the clock, because users are still affected.
- If more time is needed, the human is asked to extend it, as with the budget (R-88).

### Q10.34 The agent, critic and revision loop each generate additional tokens. How should cumulative token consumption be tracked?
- A clear separation: every call is its own model_attempts row with the skill (agent part, critic, revision), the attempt and its tokens, append-only (R-63).
- The incident's running total is the sum of those rows, saved as it goes, so nothing is lost in a crash and each part's cost is visible.

### Q10.35 A provider fails to report usage after completing a request. How should the platform account for uncertain expenditure?
- An estimate, close to the real number, clearly marked **"estimated"**, with the note that the provider didn't report usage.
- The input tokens are counted by the platform (the input is known) and the returned output text is counted. If even the output is unknown, the maximum is assumed.
- Later it's reconciled with the provider's billing data.

### Q10.36 The provider has consumed tokens, but the application has not received the usage information. Why should the system avoid immediately releasing the reserved budget?
- The money was probably already spent. If the reservation is released, the budget looks free, new calls spend it again, and the incident goes over its cap.
- So the reservation stays until the real or estimated usage is recorded.

### Q10.37 Several components retry model calls independently, causing costs to multiply. How should the system control retry amplification?
- **One retry owner** (R-78): only the activity's retry policy retries, with SDK retries off. Three layers each retrying 3 times would make 27 calls.
- A retry budget per incident.
- Every retry's reason is logged. Causes the platform can control are fixed so they don't happen again.

### Q10.38 A request fails because of a permanent authentication error. Why should this type of failure not be retried?
- Retrying returns the same error every time and can loop, so the investigation never finishes (R-78). It needs a manual fix.
- The platform owner is told at once. It's also not a reason to switch providers silently.

### Q10.39 One model provider becomes unavailable, and the system automatically sends every request to another provider. What risks would this introduce, and why might automatic cross-provider fallback remain disabled initially?
- **Context isn't lost:** each call is separate and the platform sends the full context every time, because the state is in PostgreSQL (R-81).
- **The risks:**
  - the second model behaves differently, and the prompts were tuned on the first (A-11); some tasks may be done better by one than the other
  - a different cost
  - data going to a second company
  - every incident switching at once hits the second provider's rate limits
  - switching back and forth
- **The decision:** automatic fallback stays (D-13): when one becomes unavailable, the platform switches at once, sends the context and continues. It's turned on only after the second provider passes the same fixtures; until then a full outage hands off to the human.

---

## D. Retrieval Engineering

### Q10.40 The agent investigates an unfamiliar application but does not know the organization's operational procedures. How should internal runbooks be made available during investigation?
- A **catalog** (list) of the runbooks: each one's service, title and version, so the platform can quickly check whether one exists.
- The runbooks are put into the BM25 index (D-63). Searching them is a **read tool** in the tool registry (R-82): the agent searches with the alert's words, gets the best few chunks back, and cites them.
- Runbook text is masked (R-40) and labelled as untrusted data (R-45), because a document could contain instruction-like text.
- Runbooks rarely hold secrets, so no human approval per runbook is needed. Permissions are in Q10.56.

### Q10.41 The model has no access to relevant external knowledge and produces answers using only its existing parameters. How could an external knowledge retrieval mechanism improve its responses?
- Training gives general knowledge, but the model doesn't know this company: where things are, what's in the files, its own procedures. Without that knowledge it can't fix the incident.
- **Grounding:** the answer comes from real text instead of a guess, so fewer made-up answers.
- **Citations:** the engineer can open the exact source.
- **Freshness:** a runbook updated yesterday is used today.

### Q10.42 The organization has hundreds of operational documents that need to become searchable. How should the ingestion process work?
- Ingestion is the preparation done once, before any search:
  1. **Collect** the documents from their sources.
  2. **Convert** to plain text and remove menus and footers.
  3. **Split** along headings (Q10.43).
  4. **Add metadata:** document ID, service, heading path, version, owner, date, permissions.
  5. **Mask** sensitive data.
  6. **Build the BM25 index** and give it a revision number (Q10.52).
- Re-run when documents change.
- Deciding what information is needed, and taking the top few chunks, happen later, at search time.

### Q10.43 Documents contain several topics and sections. How should they be divided into smaller retrievable units?
- **Headings first.** Runbooks are already written in sections, and the author put the topic boundaries there.
- A section that's too long is split at paragraphs, with a little overlap. A tiny section is joined with its neighbour. Each chunk keeps its heading path.
- A chunk is the smallest unit search returns, and it's returned whole.

### Q10.44 Naive fixed-size chunking separates important technical instructions from their headings. How could heading-aware chunking preserve document structure?
- Heading-aware chunking uses the **document's own headings**, so related information stays grouped with its context.
- A chunk never crosses a heading, so steps stay with their title.
- Each chunk carries its heading path ("Payments > Troubleshooting > Connection errors"), which is also searched. A chunk that only says "restart the worker" is still found for "payment connection error", and the model still knows what it's about.

### Q10.45 Engineers search for exact error codes, function names and configuration identifiers. Which lexical retrieval method would be appropriate?
- **BM25 keyword search.** Lexical means it matches the exact words, so `PAYMENT_PROVIDER_URL` finds exactly the chunks that contain it.
- The text splitter keeps identifiers whole and doesn't cut them at underscores or dots.

### Q10.46 A document contains a rare error identifier that appears in only a few documents. How should retrieval account for the importance of rare terms?
- A rare word is the **best clue**, so it gets more weight. This is **IDF (inverse document frequency)** inside BM25.
- A word in almost every document ("error", "server") gets very little weight; a word in 2 documents out of 500 gets a lot. So the chunks with the rare code come out on top.

### Q10.47 Keyword matching fails when the user describes a problem using different terminology from the documentation. How could vector embeddings improve retrieval?
- Embeddings compare **meaning**, not words: if the meaning is very close, the chunk is retrieved.
- "Payment won't connect" and "provider endpoint unreachable" share no words, but their vectors sit close together.
- A later-version option (Q10.49).

### Q10.48 Engineers need to search documents based on conceptual similarity rather than exact words. Which search mechanism could support this?
- **Semantic search** with vector embeddings: a vector database, the RAG pipeline with meaning search.
- It doesn't strictly need a separate database: PostgreSQL can store vectors with pgvector, which avoids new infrastructure (D-67).
- Not in v1 (D-63); a later-version option.

### Q10.49 Keyword retrieval and semantic retrieval each miss relevant documents in different situations. How could their results be combined?
- **v1 uses BM25 only** (D-63). If testing shows misses, a later version adds semantic search and combines them.
- The usual way is to run both and merge the two lists with **reciprocal rank fusion**: a chunk ranked high in either list, or in both, rises to the top.
- Other options recorded for then: keyword search first and semantic search only if it finds too little (cheaper, but "too little" is hard for code to judge), or tagging information by whether its wording changes (keyword for stable wording, semantic for changing), which needs the tags kept up to date.

### Q10.50 The initial platform needs reliable retrieval of exact technical identifiers without introducing unnecessary infrastructure. Why might BM25 be a reasonable starting point?
- Exact technical identifiers rarely change their wording, so exact keyword search finds them easily. Comparing meaning adds nothing there.
- Cheaper and faster, with no embedding model and no new database (it runs inside PostgreSQL's full-text search or a small library), and nothing to re-embed when documents change.
- **Explainable:** it can show which words matched. Well tested for decades.

### Q10.51 The retrieval system returns ten documents, but engineers do not know whether they are relevant. How should retrieval quality be measured?
- A score measures closeness, not correctness, so quality is measured on a **labelled test set**: questions whose right chunks are already known, from the fixtures and the confirmed past incidents.
- **Measured:**
  - **recall@10:** of all the right chunks, how many came back in the top 10
  - **precision@10:** of the 10 that came back, how many are right
  - **MRR:** how high the first right one was
- Measured separately from the diagnosis.
- Engineers see which words matched each result, and can mark a result useful or not; their marks feed the test set.

### Q10.52 Runbooks change over time, but an old investigation needs to be reproduced. How should immutable retrieval index revisions be maintained?
- Every index build gets a **revision number** and is never edited afterwards. A changed runbook makes a new revision.
- The investigation records the revision it searched, the query and the chunk IDs it got. To reproduce it, that old revision is searched.
- Old revisions are kept separately, not mixed with the current one, for the retention period.
- **Runbook drafts (optional):** after resolving an incident, the platform can write a draft runbook (or a runbook update) about how it was fixed and what the mistakes were, and a human reviews it before it becomes a runbook. It's an option the organisation can choose, not mandatory, and whether it's actually good is decided after research. The platform never edits runbooks by itself (R-10).

### Q10.53 The agent cites a runbook paragraph, but the original document has changed. How should the source document version and exact text span be preserved?
- Every document edit is recorded and gets a version: the source's own version if it has one, otherwise one the platform forms (0, then 0.1), so there's no confusion.
- Every citation is tagged with the document version, the exact quoted text, its exact span (start and end position) and a content hash of the quoted text, as for evidence (R-84).
- So anyone can prove later that this exact text was in that version.

### Q10.54 An old runbook describes a procedure that is no longer valid. How should stale documentation be detected?
- When the latest runbook for the same incident is valid, it's followed. If the old and the new contradict, the latest wins; useful information from the old one can still be used.
- **Detection signals:**
  - a last-reviewed date and an owner; flagged stale after a set time
  - it mentions things that no longer exist (a renamed service, a removed setting, an old version)
  - a newer document replaces it
  - it contradicts the live evidence: **the evidence wins** and the document is flagged for its owner
- Stale chunks are marked as stale in the context.

### Q10.55 An administrator deletes a document, but the retrieval system continues returning its content. How should deleted documents be handled?
- The index is a stored copy, so search can't go to the original source every time.
- A deletion is synced as a **tombstone** (a mark saying "this ID is deleted"); search filters tombstoned IDs out immediately, and the next revision leaves the document out.
- Old revisions keep it only for reproducing past incidents, with access controlled. What an old incident already cited stays in its record (R-63).
- The masking layer applies when the document is copied in at ingestion.

### Q10.56 An engineer can access only a subset of organizational runbooks. How should retrieval enforce document-level permissions?
- Which documents the platform may read is decided explicitly. If another one is needed, permission is asked for.
- Each chunk carries its document's permission. Search filters by permission **before** returning results, in code, never relying on the model; a tool call to a document that isn't allowed is rejected.
- When an engineer views results, they're filtered by that engineer's permissions too, so nobody sees a document they couldn't open themselves.

---

## E. Context Engineering

### Q10.57 The model receives thousands of log lines, several metrics and multiple runbooks. How should the application decide which information belongs in its context?
- First decide what type of information is needed.
- **Deterministic code selects:**
  - filter by the incident's time window and service
  - group repeated log lines into one line with a count and a few examples
  - turn metrics into the numbers around the change
  - take the top few runbook chunks
  - order by information gain per cost (R-27)
- What was left out is recorded.
- A small model (open-source, or Claude's small model) can help rank, as a context manager, but it never silently drops anything.

### Q10.58 The agent needs to combine live application telemetry with historical operational documentation. How should these different information sources be assembled?
- With a clear boundary. Each piece is taken from its original source, masked by the deterministic layer, and only then shown to the model.
- Each piece is labelled with its source type, time and ID: this belongs to live telemetry, this to historical documentation.
- Live telemetry is **evidence**. Documents are **guidance**: they say what usually helps, not what's happening now. All of it is labelled as untrusted data (R-45).

### Q10.59 Two evidence sources contradict each other. How should the context preserve this disagreement rather than silently removing it?
- Both are preserved, **in the context, side by side**, with their sources and times, and the disagreement is stated plainly. The contradiction itself is a clue (R-29).
- Other evidence is collected to settle it, if available.
- If other evidence is very expensive or not available and the contradiction can't be explained, a human resolves it (R-23).

### Q10.60 The context becomes too large for the model's input limit. How should information be compressed while preserving important details?
- **Deterministic compression first:** remove duplicates, aggregate, and keep exact error lines, IDs, numbers and times as they are.
- Then the information is broken into parts, and only the low-value parts are summarised, by a cheaper small model that decides what's important. Every summary keeps its evidence IDs.
- The originals always stay in the record.

### Q10.61 An investigation produces more information than the available token budget can accommodate. How should the system prioritize evidence?
- By **expected information gain per cost** (R-27), where the cost includes what the model costs to read it.
- Evidence that contradicts the leading cause is always kept.

### Q10.62 A context summarizer removes source references while compressing evidence. How should provenance be preserved?
- The system prompt tells the summarizer to keep every source reference.
- A deterministic layer checks every piece of the summary for its source reference. If one is missing, it goes back to the summarizer, which looks at the source again and adds it before the information is passed on.
- A summary line without valid evidence IDs isn't used (R-84).

### Q10.63 The agent generates a conversational summary of an incident, but engineers need to verify the original observations. Why should summaries not replace canonical evidence records?
- Summaries are for engineers to read. When there's a contradiction or something must be verified, the summary usually can't prove it.
- Going to the sources from the summary means reading a lot; the detailed record shows every step without that.
- A summary can be wrong or leave things out. The canonical records are hashed and append-only (R-63, R-84), and the approval and the audit depend on them (R-53).

### Q10.64 An engineer wants to reproduce a diagnosis from six months ago. Which prompt, model, context and retrieval versions should be preserved?
- Everything, in the incident record, so nothing can contradict it later:
  - the prompt and skill file versions
  - the exact model snapshot and parameters
  - the tool registry version
  - the retrieval index revision, the queries and the returned chunk IDs
  - the exact context sent (stored, or its hash plus a stored copy)
  - the evidence hashes and the outputs
  - the code and worker version
- A re-run shows exactly what it saw, but won't be word for word the same.
