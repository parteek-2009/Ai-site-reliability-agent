# Layer 10 — AI Answers (review, challenges and recommendations)

Reviewer: Claude (Anthropic).
Input: my original answers (`02_Original_Answers.md`), Artifacts 1–9 and `Decision_Log.md` (R-1 to R-91, D-1 to D-86, A-1 to A-41).

For each question there is a review of the original answer, then a recommended answer.

This is the AI's first review, **before** my feedback. The agreed version is in `04_Final_Answers.md`.

**Points flagged in the review:**
- **Q10.5 and the open-source idea:** Tinker stays rejected for v1 (D-62, D-67); the open-source small-model test is an experiment, and D-62 changes only if it wins.
- **Q10.10:** a small model for converting formats would be dropped; deterministic adapters (D-62).
- **Q10.11:** D-13 and D-62 call OpenAI the backup; it can be renamed, but its role is unchanged.
- **Q10.17:** a refusal isn't retried or sent to the other provider (R-78).
- **Q10.20:** no model repairs truncated JSON (D-47).
- **Q10.27:** a limit told to the model isn't enforcement; the API's maximum output tokens is (R-45).
- **Q10.33:** provider delays don't stop the investigation clock (R-14).
- **Q10.39:** the question suggests fallback disabled at first; D-13 and D-62 say always switch. Keep D-13, switched on only after the backup passes the fixtures.
- **Q10.42, Q10.43, Q10.48, Q10.49:** v1 stays BM25 with heading-based chunks; vector, semantic and hybrid search only if testing shows misses (D-63, D-67).
- **Q10.55, Q10.57, Q10.59:** tombstones, not fetching originals per search (D-63); no silent dropping by a small model; contradictions kept visible (R-23, R-29).
- **Q10.21, Q10.45:** filled in by the AI (not answered). **Q10.13, Q10.14:** filled in (partly answered). **Q10.36, Q10.46:** filled in (unsure).
- **New items:** incident memory (Q10.23), runbook drafts approved by a human (Q10.52), the open-source small-model experiment, per-incident parallel call limits, the research after all the layers.

---

## A. Model Provider Architecture

### Q10.1 The model that turns instructions into tokens
**Review:** Correct (the later answer). The tokenizer only cuts text into tokens and back; it doesn't generate.

**Recommended:** an LLM or SLM generates the answer one token at a time, predicting the next token each time.

### Q10.2 The model versus the provider
**Review:** Correct.

**Recommended:** record both separately: the provider (who served it, through which API) and the exact model ID. The same model through two providers can differ in price, limits, features and the data agreement.

### Q10.3 Using a model without running GPUs
**Review:** Correct; this is D-12.

**Recommended:** managed inference through a provider API, paid per use.

### Q10.4 Self-hosted versus an external provider
**Review:** Correct.

**Recommended:** add the trade-off: GPUs are paid for even when idle, GPU skills are needed, and the best closed models (Claude, GPT) can't be self-hosted.

### Q10.5 Claude and Tinker
**Review:** Correct; a strong example. Consistent with D-62 and D-67.

**Recommended:** they run differently. Claude is a call: request in, answer out. Tinker is a job: training on your data, and then the trained model still has to be served. Evaluate on who does what (data preparation, training, evaluation, serving), cost, quality on the fixtures, and upkeep (re-training). The two-children example goes into the final answers and the artifact. The open-source small-model idea is a good experiment: same fixtures, comparing quality, cost per task, speed and how often the output is malformed. The open models can be used through a hosted API, so D-12 still holds. The coordinator (deterministic code) controls the cycle and the big model proposes (R-81).

### Q10.6 What managed inference transfers
**Review:** Correct.

**Recommended:** add scaling, model updates, hardware failures, the serving software and the security of their servers. Everything around the call stays ours (Q10.9). On the side question: yes, the limit on concurrent incidents still applies with an API, because of the provider's rate limits (A-23), the budget (R-16), the people who review and approve, and shared causes (A-10). D-42 stays.

### Q10.7 What would justify own GPUs
**Review:** Correct.

**Recommended:** add a law or contract forbidding data leaving (for example, a country), no internet connection (air-gapped), a custom model no provider will serve, and very low guaranteed delay. Masking (R-40) already covers most privacy needs.

### Q10.8 Efficient serving
**Review:** Correct; quantization is a separate trick.

**Recommended:** vLLM (PagedAttention, continuous batching); also SGLang, TGI, TensorRT-LLM.

### Q10.9 The provider's responsibilities and ours
**Review:** Correct.

**Recommended:** inside the application whatever the provider: masking (R-40), prompts and skill files, the output schema and validation (D-47), the tool registry and policy checks (R-82, R-45), retries (R-78), budgets and timeouts (R-15, D-46), records (R-63) and fallback (D-62).

---

## B. Model Gateway

### Q10.10 One internal model interface
**Review:** The deterministic layer is right. The small-model option is flagged: converting formats is exact work, and a model can make mistakes.

**Recommended:** the model gateway with one adapter per provider (D-62). The agent speaks only the platform's ModelRequest; the adapter converts it and converts the answer back. One chosen provider at a time.

### Q10.11 Isolating provider-specific communication
**Review:** Partly correct; the later answer is right. The fallback is already decided (D-46, D-47, D-62). D-13 and D-62 call OpenAI the backup.

**Recommended:** all provider-specific code only inside the adapters; which provider to use is a routing rule in the gateway's config; the agent never knows which provider answered.

### Q10.12 Normalizing tool calls
**Review:** Correct; the second approach is the stronger one.

**Recommended:** use each provider's native tool calling; the adapter converts it to the platform's single ToolProposal format.

### Q10.13 ModelRequest fields
**Review:** Partly answered: the fields stay the same; only the values change per task.

**Recommended:** request ID, incident ID, attempt number; skill name; model size class (large or small); system prompt and its version, skill file version; messages and data labelled untrusted (R-45); allowed tools and output schema; maximum output tokens, temperature, timeout or remaining deadline; budget reservation ID and idempotency key; capabilities needed.

### Q10.14 ModelResult fields
**Review:** Partly answered.

**Recommended:** request ID, provider, exact model ID, provider request ID; content blocks; stop reason; usage (input, output, cached) and the cost; start and end times; attempt number and error class; the validation result. Saved as a model_attempts row (D-69).

### Q10.15 Content types in one response
**Review:** Correct; the second approach (simple check plus re-asking with the error) is D-47.

**Recommended:** a list of typed blocks (text, tool proposal, structured data, refusal), built by the adapter from the provider's own blocks. No complex conversion layer is needed.

### Q10.16 Tool proposals
**Review:** Correct; this is R-82.

**Recommended:** a ToolProposal (tool name, arguments, reason, related evidence), checked by code against the registry before anything runs; the gateway never runs tools.

### Q10.17 A refusal
**Review:** Flagged: retrying or switching providers on a refusal goes against R-78. The first point (design so it doesn't happen) and the last (look at the request) are right.

**Recommended:** recorded as its own result type with the stop reason "refusal"; not retried and not sent to the other provider; the incident goes to the human with the refusal and the request, because a refusal often means something in the data triggered it.

### Q10.18 Token limit versus finished
**Review:** A smart idea, but providers already give a stop reason.

**Recommended:** read the stop reason field (end_turn / stop, max_tokens / length, tool use, refusal). A token-limit stop is incomplete and never acted on. The end marker is a possible backup check, but it costs tokens and can be written too early. Structured output fails schema validation when cut off.

### Q10.19 A cut streaming response
**Review:** The stream has its own signal.

**Recommended:** the final event carries the stop reason and usage; no final event means incomplete; partial text is saved but never acted on; retried under D-47.

### Q10.20 Truncated JSON
**Review:** The first approach is D-47. The small-model repair is flagged: it guesses the missing content.

**Recommended:** never acted on; if the stop reason was the token limit, retry with a higher limit or split the task; otherwise re-ask with the error; the third attempt goes to the other provider.

### Q10.21 Valid JSON, wrong schema
**Review:** Not answered.

**Recommended:** a schema check (Pydantic: required fields, types, allowed values) and a meaning check (probabilities add up to 100%, evidence IDs exist and belong to the incident, R-84; tools in the registry, R-82). On failure, re-ask with the exact errors (D-47).

### Q10.22 Capability incompatibility
**Review:** Correct.

**Recommended:** each skill declares the capabilities it needs; a capability matrix lists each provider and model; the gateway routes only to capable providers; conversion works if the provider can return JSON text; with no capable provider the skill doesn't run and the incident escalates.

### Q10.23 Reproducibility
**Review:** Correct; the model identity specifically is missing. The incident-memory idea works.

**Recommended:** the provider and the exact model snapshot ID (not an alias), parameters, prompt, skill file and tool registry versions, retrieval index revision, provider request ID. A re-run won't be word for word the same. Incident memory: on close, the confirmed cause, deciding evidence, steps that worked, dead ends and the fix are written and retrieved for a similar incident as a hint, never as evidence.

### Q10.24 Provider comparison
**Review:** Correct.

**Recommended:** capabilities (tool calling, structured output, context window, maximum output, streaming, prompt caching, quality on fixtures); limits (rate limits, delay, uptime, price per input and output token, data retention and region, training on data, model retirement dates).

---

## C. Inference Budgets

### Q10.25 The unit
**Review:** The answer is about setting the budget (Q10.28), not the unit.

**Recommended:** the token; money is tokens × the price. The per-part averages are kept for the budget.

### Q10.26 Input and output tokens
**Review:** Correct idea; input isn't constant across calls.

**Recommended:** each call records input, output and cached input tokens separately; output tokens usually cost several times more.

### Q10.27 Estimating and controlling
**Review:** Flagged: a limit told to the model isn't enforcement (R-45).

**Recommended:** estimate the worst case before each call (input + maximum output) × price; maximum output tokens per purpose set in the API call; call caps (D-40), the cost cap (R-15, D-21), warnings at 50% and 80% (R-16); caps measured on fixtures.

### Q10.28 Per-incident budget
**Review:** Correct; this is R-15.

**Recommended:** a cap per priority (D-21) from the human cost, D-40's call caps until measured.

### Q10.29 Cost reservations
**Review:** The "separate account" is the reservation.

**Recommended:** reserve the worst-case cost before each call in budget_reservations (D-69); if not enough is left, the call doesn't start; settle with the real cost afterwards.

### Q10.30 Many incidents at once
**Review:** Correct; R-43 and D-42.

**Recommended:** add a gateway rate limiter under the provider's limits (A-23), waiting with growing delays on 429.

### Q10.31 Per-incident parallel calls
**Review:** Correct.

**Recommended:** a maximum number of concurrent model calls per incident, by priority; the numbers measured (open).

### Q10.32 The deadline
**Review:** Correct; R-14, R-23, a Temporal timer (D-61).

**Recommended:** before every call check the remaining time; a call doesn't start if it can't finish before the deadline.

### Q10.33 The two time limits
**Review:** Flagged: stopping the clock during provider delays goes against R-14.

**Recommended:** nested: each call's timeout is the smaller of its own limit (D-46) and the time left; delays recorded and shown; more time only by asking the human, as with the budget (R-88).

### Q10.34 Tracking cumulative tokens
**Review:** Correct.

**Recommended:** one model_attempts row per call with the skill, attempt and tokens, append-only (R-63); the running total is the sum.

### Q10.35 Missing usage
**Review:** Correct.

**Recommended:** count the input ourselves, count the returned output, mark it estimated, assume the maximum if the output is unknown, reconcile with the billing data.

### Q10.36 Not releasing the reservation
**Review:** Unsure; the guess is right.

**Recommended:** the money was probably already spent; releasing makes the budget look free, and new calls overspend. Keep it until real or estimated usage is recorded.

### Q10.37 Retry amplification
**Review:** Correct; add R-78.

**Recommended:** one retry owner, SDK retries off, a retry budget per incident, and the retry reasons logged.

### Q10.38 Permanent authentication errors
**Review:** Correct; R-78.

**Recommended:** add: tell the platform owner at once; not a reason to switch providers.

### Q10.39 Automatic cross-provider fallback
**Review:** Context isn't lost: each call sends the full context, and the state is in PostgreSQL (R-81). Flagged against D-13.

**Recommended:** risks: different behaviour (A-11), prompts tuned on the first, different cost, data going to a second company, every incident switching at once hits the second provider's rate limits, switching back and forth. Keep automatic fallback, switched on only after the second provider passes the fixtures.

---

## D. Retrieval Engineering

### Q10.40 Making runbooks available
**Review:** The list is the right start (a catalog).

**Recommended:** runbooks in the BM25 index (D-63) with metadata; searching them is a read tool (R-82); results labelled untrusted (R-45) and masked (R-40); no per-runbook human approval; permissions in Q10.56.

### Q10.41 Why retrieval helps
**Review:** Correct.

**Recommended:** add grounding (fewer made-up answers), citations, freshness.

### Q10.42 Ingestion
**Review:** Deciding what we need and taking the top few happen at search time. Flagged: v1 is BM25 only (D-63, D-67).

**Recommended:** collect, convert to text, split along headings, add metadata, mask, build the BM25 index with a revision number; re-run when documents change.

### Q10.43 Smaller units
**Review:** Semantic chunking is real but needs an embedding model (D-67).

**Recommended:** headings first; long sections split at paragraphs with overlap; tiny ones joined; each chunk keeps its heading path.

### Q10.44 Heading-aware chunking
**Review:** Heading-aware uses the document's own headings, not measured meaning.

**Recommended:** a chunk never crosses a heading; each chunk carries its heading path, which is also searched.

### Q10.45 Exact codes and names
**Review:** Not answered directly.

**Recommended:** BM25; the text splitter keeps identifiers whole.

### Q10.46 Rare terms
**Review:** Unsure; the guess is the opposite of how it works.

**Recommended:** IDF inside BM25: a rare word is the best clue and gets more weight.

### Q10.47 Vector embeddings
**Review:** Correct.

**Recommended:** different words, close vectors ("payment won't connect" and "provider endpoint unreachable").

### Q10.48 Searching by concept
**Review:** Correct; not v1.

**Recommended:** semantic search with embeddings; pgvector in PostgreSQL would avoid new infrastructure if it's ever needed.

### Q10.49 Combining keyword and semantic search
**Review:** The ideas are options; flagged: v1 is BM25 only.

**Recommended:** run both and merge with reciprocal rank fusion; "keyword first, vector if too little" is hard for code to judge; tags need upkeep.

### Q10.50 Why BM25 first
**Review:** Correct.

**Recommended:** add no embedding model or new database, nothing to re-embed, explainable, well tested.

### Q10.51 Retrieval quality
**Review:** A score measures closeness, not correctness.

**Recommended:** a labelled test set from fixtures and confirmed past incidents; recall@10, precision@10, MRR; show matched words; engineers mark results useful or not.

### Q10.52 Index revisions
**Review:** Partly correct.

**Recommended:** every index build gets a revision number and is never edited; the investigation records the revision, query and chunk IDs; old revisions kept for the retention period. On the question: no automatic runbook exists; the platform could draft a runbook update for a human to approve, never editing runbooks itself (R-10).

### Q10.53 Version and exact span
**Review:** Correct.

**Recommended:** add the exact span (start and end) and a content hash, as for evidence (R-84).

### Q10.54 Stale documentation
**Review:** Correct; detection signals are missing.

**Recommended:** last-reviewed date and owner, mentions of things that no longer exist, a newer document replacing it, a contradiction with live evidence (the evidence wins); stale chunks marked in the context.

### Q10.55 Deleted documents
**Review:** Flagged: the index is a stored copy; fetching originals per search doesn't fit D-63.

**Recommended:** a tombstone on deletion, filtered from search immediately, left out of the next revision, kept in old revisions only for reproducing past incidents, with access controlled; what an old incident cited stays (R-63).

### Q10.56 Document-level permissions
**Review:** Correct.

**Recommended:** each chunk carries its document's permission; filtered before results, in code; also filtered by the viewing engineer's permissions.

---

## E. Context Engineering

### Q10.57 What goes into the context
**Review:** Flagged: a small model choosing what to drop could drop the deciding evidence.

**Recommended:** deterministic first: time window and service, repeated log lines grouped, metrics turned into numbers around the change, top runbook chunks, ordered by information gain per cost (R-27); what was left out is recorded.

### Q10.58 Live telemetry and documentation
**Review:** Correct.

**Recommended:** each piece labelled with source type, time and ID; telemetry is evidence, documents are guidance; all untrusted data (R-45).

### Q10.59 Contradicting sources
**Review:** Flagged: setting both aside hides the contradiction (R-23, R-29).

**Recommended:** both in the context side by side, the disagreement stated; collect other evidence; escalate if unexplained.

### Q10.60 Compressing the context
**Review:** Partly correct.

**Recommended:** deterministic compression first; exact error lines, IDs, numbers and times kept; only low-value parts summarised, keeping evidence IDs; originals in the record.

### Q10.61 Prioritizing evidence
**Review:** Correct; R-27.

**Recommended:** add: contradicting evidence is always kept.

### Q10.62 Provenance in summaries
**Review:** Correct; the R-84 pattern.

**Recommended:** a summary line without valid evidence IDs isn't used.

### Q10.63 Summaries versus canonical records
**Review:** Correct.

**Recommended:** add: summaries can be wrong or incomplete; the canonical records are hashed and append-only (R-63, R-84), and the approval and audit depend on them (R-53).

### Q10.64 What to keep for reproduction
**Review:** Correct; listed.

**Recommended:** prompt and skill versions, model snapshot and parameters, tool registry version, index revision, queries and chunk IDs, the exact context sent, evidence hashes, outputs, code and worker version.
