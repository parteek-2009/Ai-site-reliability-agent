# Layer 10 — Original Answers (without AI)

Source: `Transcripts/Layer_10.md`.

These are my own answers, before any AI review. The wording is only cleaned up from the spoken transcript. No AI suggestions are added here. I recorded Part A and the start of Part B twice; where my answer changed, both are kept as **First answer** and **Later**. For Part D I asked Claude to explain RAG and chunking (the meaning only, not the answers) before answering Q10.43 onwards.

Author: Prateek.

**Not answered:** Q10.21 (I skipped from Q10.20 to Q10.22) and Q10.45 (not answered directly). Q10.13 and Q10.14 I found confusing at first and answered only partly. Q10.36 and Q10.46 I was unsure about; for Q10.46 I took a guess.

---

## A. Model Provider Architecture

### Q10.1 — The model that turns instructions into tokens
- **First answer:** the tokenizer, I thought.
- **Later:** an LLM or SLM. We give it instructions as text and it gives us the output as text.

### Q10.2 — The model versus the provider
- The model is the capability we are using, like Anthropic's Claude or OpenAI's model. That's the actual model.
- The provider is how we get that capability: the infrastructure around the model that helps it give us the value. The model can be Anthropic's, but we can access it from Google Vertex or AWS Bedrock.
- We need the provider's API to interact with the model.

### Q10.3 — Using a model without running GPUs
- Use the APIs of the external providers.
- We pay them for the usage of the model, the inference service and the GPU infrastructure. It's their responsibility to handle it, because we are paying them, and they usually have the best inference service.

### Q10.4 — Self-hosted inference versus an external provider
- In self-hosted inference the GPUs are ours. We download an open-source model whose weights are ours, and host it on our GPUs with an inference service like vLLM. Nothing goes outside our walls, so it's the privacy thing, and we have all the control.
- With an external provider our data goes into their servers to get us the answer.
- But self-hosting means maintenance: we have to keep it running and monitor it. If anything goes wrong with ours, it's our responsibility; with the external one, it's theirs. We would usually fix our own one faster.

### Q10.5 — Claude and Tinker
- Tinker is used for fine-tuning open-source models: pick an open model and fine-tune it for a very specific task.
- Claude is a general model. We can make it specific by prompting and giving it skills, but we can't change its behaviour fundamentally. Fine-tuning changes the behaviour fundamentally, because we change the weights inside.
- **My example:** there are two children. The first child is told: do this, don't do that. The second child naturally does what we want and naturally doesn't do what we don't want. We still give him a few instructions so there's no chance of error. The fine-tuned model is the second child.
- A company won't have the budget to fine-tune very big models; it's very expensive. Complex tasks need big models, so for those we need Claude or OpenAI. For a highly specific task, a small fine-tuned open-source model can be very good. If the company wants, it's their choice to experiment.

**My idea (raised here): open-source small models.** Instead of Claude's or OpenAI's small models, use open-source small models for small, highly specific tasks, and keep Claude's or OpenAI's bigger models as the brain for the big tasks. It would cost much less. Test it: compare the open-source models with Claude's and OpenAI's small models, and if the performance has no significant difference, choose the open-source ones. Log it as an experiment.

### Q10.6 — What managed inference transfers to the provider
- Managing and maintaining the GPUs, the electricity supply, cooling them from time to time. It's a whole different task, and tiring.
- Keeping it available most of the time, so we can interact with it through the API.
- Having a good inference service, managed properly. We need just one API call; if anything goes wrong on their side, that headache isn't ours.
- **My question:** if we use an API and don't rent or buy GPUs, do we still need a limit on how many incidents run at once, like the 10 we set? I don't think so, but I asked Claude to answer it in the final answers.

### Q10.7 — What would justify running our own GPUs
- Privacy: if the data is extremely sensitive and you don't want it to go into other servers at all, and you want it to stay inside your own infrastructure.
- Control: the data stays on your server, and you control the model better: what it does and doesn't do.
- This would justify it even with a small number of requests.

### Q10.8 — Serving models efficiently with GPU memory and batching
- vLLM. It's the inference engine, and I've studied its internals. It handles quantization, batching and all of those things.

### Q10.9 — The provider's responsibilities and ours
- The provider: actually giving us the information from our input. The calculation, the LLM internals, inference, handling requests and big inputs, following our instructions, and maintaining the model on the GPUs.
- Ours (the application): everything around it. Giving the model good and complete inputs, whether the information is travelling or not, guardrails, doing RAG and giving it the information, getting the output safely to the right place, and the other operations.
- We can't blame the provider for everything. The provider just gives the output for the input we feed it.

---

## B. Model Gateway

### Q10.10 — One internal model interface for three providers
- Rather than the agent giving each provider its own format, the agent gives its request in one format to a layer in between, a deterministic layer, and that layer converts it into the format each provider takes.
- Or, if not a deterministic layer, a small open-source model whose only task is converting.
- I think it will be cheaper and faster. If it isn't, we keep the old way.

### Q10.11 — Switching providers without rewriting the agent
- **First answer:** an if-else statement or a loop, written specifically for the model call, not everywhere: if the call fails two times, switch to the other provider. Also, OpenAI shouldn't be called the "backup", because it's as capable as Anthropic.
- **Later:** the agent doesn't talk to the model directly. Its answer goes first to the deterministic layer, which changes the format for OpenAI, or for Anthropic, depending on where it's going.

### Q10.12 — Normalizing tool calls from different providers
- First, select one tool-call format of our own.
- Then two approaches: say in the prompt "return the tool call in this structure", or let the model return its natural format and have a deterministic layer change it into ours.
- The prompt can be forgotten; the deterministic layer won't forget, but it's more work. Do it for every provider.

### Q10.13 — The fields of a ModelRequest
- **First answer:** I didn't know; the question confused me.
- **Later:** it depends on the task. First identify the tasks, and according to the task, set the inputs. In the investigation, different components do different things, so their fields, parameters, capabilities and instructions are different.

### Q10.14 — The fields of a ModelResult
- The generated response: the answer that the next component or model will use. The token usage. The metadata.
- We can also ask for this in the prompt.

### Q10.15 — Text, tool calls and structured content in one response
- **First answer:** text as text, tool calls in the platform's own way of calling tools, and other structured content depending on the content, so that we can use it and record it.
- **Later:** two approaches. Say in the prompt the format we want: text in JSON, tool calls in our format, other structured content in its format. Then a simple deterministic layer (an if-else) checks whether it came back that way. If not, send the model its answer back and say "we want this response in this format". That's simpler than a highly complex deterministic layer. I asked Claude which it suggests.

### Q10.16 — Representing a tool proposal for validation
- First, is the tool available?
- Does this model have permission to use that tool?
- If yes, is the operation it wants to do with that tool allowed? It might ask for a tool for an operation that itself isn't allowed.

### Q10.17 — A provider refuses an operation
- First, read the providers' policies in detail and design the system so this situation doesn't come.
- If it still comes: retry with the same provider. If it refuses again, give it to the other provider (from Anthropic to OpenAI). If that also refuses, our request has a problem and we have to modify it. For now, keep the simple answer: give it to the other one.

### Q10.18 — Stopped at the token limit versus finished
- Define in the prompt that at the end the model always writes one particular sentence, like "the output is complete".
- A deterministic layer checks whether that string is in the output. If it isn't, something is wrong and the output is incomplete. If it is, the layer removes it and the output goes on.
- We have to make sure the model really writes it at every end.

### Q10.19 — A streaming response cut halfway
- The same as Q10.18: the particular sentence at the end.

### Q10.20 — Truncated JSON
- Say explicitly in the instructions which format we want. The deterministic layer checks the format; if it finds something wrong, it sends the output back to the model with the reason it was rejected: this part isn't complete, this part is invalid.
- For this, we have to know every situation that can arise with JSON, to build the layer.
- Or put a cheap open-source model to fix it. It wouldn't be expensive, because it's a rare case.

### Q10.21 — Valid JSON that breaks the schema
- Not answered.

### Q10.22 — A provider without structured output or tool calling
- Take whatever output format it supports and put a deterministic layer that changes it into the format our agent needs. We have to check whether that's possible.
- If it can't do tool calling, switch to another provider for that specific task.

### Q10.23 — What to keep so an investigation is reproducible
- The exact steps it did, the exact mistakes, the exact evidence, the error and incident information, the human who authorized it, what it thought, and every step's input and output.

**My idea (raised here): save how a resolved incident was solved.** If the model successfully resolves an incident, can it save its successful steps and its mistakes, every single thing, so that next time a very similar case comes it can copy those steps? A separate check would decide whether it really is similar. It would save time, because we would know what evidence we need and what the root cause probably is. But the engineer still needs the evidence. I asked Claude to save this and tell me whether it can be done.

### Q10.24 — What to compare between providers
- Capabilities: can the provider do what we're trying to do, like output our tool calls in our format, and does it have the behaviour we need.
- Limitations: does it support what we want and how often, is it reliable, how often is it down.
- The pricing, and how the price changes over time.

---

## C. Inference Budgets

### Q10.25 — The unit for measuring consumption
- Split the full incident lifecycle into parts (investigation, diagnosis, execution) inside each priority class, and take each part's average cost. Or the per-incident cost, or the averages per component without the priority classes.
- It comes once we've done enough testing, because we need data for the averages.

### Q10.26 — Telling input and output token usage apart
- Save them in different columns: an input column, then an output column for one provider and an output column for the other.

### Q10.27 — Estimating and controlling expenditure
- Make sure the input is controlled, and cap the maximum output tokens.
- Divide the model calls into parts by purpose, and for each part tell the model the maximum limit: don't cross it (it doesn't have to reach it). Not a hard cap, but told explicitly.
- These caps come with experience of the platform, from the data.

### Q10.28 — Setting a per-incident budget
- Take what the task costs a human (time and resources), divide it by some value, maybe 2 or 3, and that's the budget.
- The overall value comes from the time saved, and as quality improves, incidents get fixed faster.

### Q10.29 — Cost reservations
- The system shouldn't extend the investigation just because budget is available; the cost should stay consistent. When the available budget is crossed, it stops and asks for approval, as we decided.
- We can keep something like a counter, a separate account for this.

### Q10.30 — Hundreds of incidents at once
- Define a limit on how many incidents we can handle at once effectively (quality, what the model can handle).
- The rest go into the queue, ranked by priority. When one finishes, the next one picks up.

### Q10.31 — Limiting parallel calls per incident
- Cap it by the class: a P0 that is more complex can get more.
- First find the main reasons model calls happen and how many each needs, then set the cap, and extend it a bit for a P0. It comes after experience.

### Q10.32 — Enforcing a deadline
- A timer starts when the investigation starts. When it's reached, something is triggered that stops the investigation.
- It hands off everything to the human: what it found, what it didn't find, why it was stuck or taking so long.
- The deadline is the point where the human picking it up is more effective and useful, and cost-wise too.

### Q10.33 — The 30-second call timeout and the 10-minute investigation
- Keep the provider's timeouts and backups outside the investigation time, because it's the external provider's responsibility and we can't control it. Ideally it's ours too, I'm not denying it.
- Give the reason why the time was increased.

### Q10.34 — Tracking tokens across agent, critic and revisions
- A clear separation: different columns per incident for the agent, the critic and the revision loop, and inside the agent, where each token came from.
- Keep logging and saving it side by side, so it's tracked and nothing is lost if it crashes.

### Q10.35 — A provider doesn't report usage
- Make an estimate with a formula, a bit close to the real one, and show clearly that the provider failed to report the usage.

### Q10.36 — Why not release the reservation at once
- Not sure. I think it could underestimate: if the budget is actually finished, the platform could assume we still have budget and keep going.

### Q10.37 — Retry amplification
- Reduce the causes of retries. If anything is retried, log the reason. If it's a reason we can control, fix it, automatically if possible, so it doesn't happen next time. We fix our mistake.

### Q10.38 — Not retrying a permanent authentication error
- Retrying returns the same error, again and again, in a loop, so the investigation never completes. It needs a manual fix so it can authenticate us.

### Q10.39 — Automatic fallback to another provider
- The other provider doesn't have the context. We have to feed it enough context and check whether the remaining requests can be done effectively by it; some tasks may be done better by Claude than OpenAI.
- Ideally we build something around it so that if one becomes unavailable, we immediately switch to the other, give it the context, get it ready, then give it the request.

**My note (raised here): research after all the layers.** We're answering "we will do this", but practically it can be very different. After completing all the layers, I have to read all the artifacts in detail and research whether each component is valuable there, whether it really can fail, and whether it's effective. If a component practically almost never fails, its backup makes no sense. I also have to form a process for doing that research. Write this in the artifact.

---

## D. Retrieval Engineering

### Q10.40 — Making runbooks available during investigation
- When an incident comes, first find whether a runbook for it exists. Keep a list of the runbooks (without all the information, in case they contain sensitive information) so we can quickly check.
- If it's available, retrieve from it through a deterministic layer: the same masking concept.
- Decide which information we really need from it. Ideally that isn't sensitive. If it is, maybe a human approval, but I don't know whether runbooks contain sensitive information or whether it's needed regularly. These are assumptions.

### Q10.41 — How retrieval improves the answers
- Training matters, but the company has its own way of doing things. The model doesn't have the company's specific knowledge: where things are, what's written in specific files, the company's processes.
- Without that external knowledge we're doomed: we couldn't even fix the incident.

### Q10.42 — The ingestion process
- **First answer:** first decide explicitly what specific information we need. Then, rather than reading every text of 100 documents, use keyword search combined with RAG to find that information, get the context and feed it to the model, which decides what's actually useful, because RAG itself isn't intelligent.
- **Later:** first decide what information we need. The documents are already split by meaning. Compare what we need with the chunks, take the highest similarity, and pick maybe 4 or 5 chunks.

### Q10.43 — Dividing documents into smaller units
- **First answer:** I don't think we need to cut them. If we need information related to a topic, we can find the topic itself.
- **Later (after Claude explained chunking):** by meaning. Where the meaning starts to shift, a new chunk starts. I think it's called semantic chunking.

### Q10.44 — Heading-aware chunking
- If heading-based means meaning-based: all the related information gets grouped, so the information we need comes with its context, and we retrieve the chunks we need by that context.

### Q10.45 — Searching for exact codes and names
- Not answered directly.

### Q10.46 — The importance of rare terms
- Don't really know. My guess: rare terms are harder to find. Frequent information shows up often in a document, but rare information might need the whole book searched. Maybe save it somewhere.

### Q10.47 — How vector embeddings help
- They don't compare word by word; they compare by meaning. If the meaning is very close, it's retrieved.

### Q10.48 — Searching by concept
- A vector database: the RAG with vector database pipeline, the meaning one.

### Q10.49 — Combining keyword and semantic search
- Keyword search where the wording doesn't change (like alerts), because it's much cheaper.
- If keyword search doesn't find enough, then use the vector search.
- Or put a tag on the information: if its terminology rarely changes, use keyword search; if it changes regularly, use vector search directly. That saves the time of trying one after the other.

### Q10.50 — Why BM25 to start
- Exact technical identifiers rarely change their terminology, so finding them in the documents is a lot easier.
- A vector database is needed when we must compare meaning. If the terms don't change, there's no point in introducing it. BM25 is the keyword method, and much cheaper and faster. It's my assumption; it can be false.

### Q10.51 — Measuring retrieval quality
- For vector search, show the similarity results in words: how much the meaning matches between the 10 documents and the information we need.
- For BM25, have a separate mechanism that compares relevance with vector similarity (cosine similarity, the mathematical details), and show the engineers the number turned into words.

### Q10.52 — Immutable index revisions
- Save them separately: a different place for runbooks and for old investigations, not mixed.
- **My question:** when we fix an error, the information is saved, but do we also form a runbook automatically, about how we fixed it and what the mistakes were?

### Q10.53 — Keeping the document version and the exact text
- Every time a document is edited, record it and give it a version ourselves (0, then 0.1).
- When the agent cites or retrieves something from a document, it tags the document version. If the platform already has versions, use those; if not, form our own so there's no confusion.
- The exact quoted text gets the version too.

### Q10.54 — Detecting stale documentation
- Assuming the latest runbook of the same incident is valid: automatically follow the latest one.
- If we also look at the old one and there's a contradiction, follow the latest. Useful information from the old one can still be used.

### Q10.55 — A deleted document still returned
- Why does the system still have access to it? Every time we retrieve, a layer goes to the original source, masks it and gives a copy. After the incident closes, the copy is deleted. Next time an incident comes, we go to the original source again.

### Q10.56 — Document-level permissions
- First decide explicitly which documents we have permission for. If we need another one, which I don't think will happen, ask for permission.
- The same masking layer: if the agent's tool call goes to a document that isn't allowed, it's rejected. If it's allowed, it goes and performs the action.

---

## E. Context Engineering

### Q10.57 — Deciding what goes into the context
- First decide what type of information we need.
- If even after the meaning search we still get thousands of log lines, several metrics and multiple runbooks, a model decides: a separate small open-source model as a context manager.

### Q10.58 — Combining live telemetry with historical documentation
- With a clear distinction. Get it from the original source, mask it with a deterministic layer, and only then show it to the model.
- A clear boundary: this information belongs to the live application telemetry, this to the historical operational documentation.

### Q10.59 — Two evidence sources that contradict
- Preserve both, of course. But try not to use those two sources for now; use other evidence if available.
- If other evidence is very expensive or not available, a human resolves the contradiction.

### Q10.60 — Compressing a context that's too large
- Break the information into parts. Each part goes to the small open-source model, which first decides whether it's important, compresses it according to that, and passes it on. Then the next part comes.
- That model has the context of what's important. It's cheaper. It could also be Claude's small model; I'm just using the term.

### Q10.61 — Prioritizing evidence within the token budget
- By how cheap it is and how much information it gives: expected information gain while being cheaper, including what the model costs to read it.

### Q10.62 — A summarizer that drops source references
- Say it in the system prompt.
- A deterministic layer checks every piece of information for its source reference. If one is missing, it sends it back to the summarizer to put the reference back; it looks at the document again, adds it, and then passes the information.

### Q10.63 — Why summaries don't replace the canonical records
- Summaries are for engineers to read. If there's a contradiction, or something happens and an engineer needs to verify, most of the time it can't be verified from the summary.
- The summary gives source references, but going to them means reading a lot. The detailed record shows every single process, and it's not as complex as going to all the sources.

### Q10.64 — What to keep to reproduce a diagnosis from six months ago
- Every single thing, preserved in the data and the incident record, so nothing can contradict it later.
