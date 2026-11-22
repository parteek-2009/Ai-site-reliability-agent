# Layer 10 — Inference and Retrieval: Questions

Source: `AI_SRE_Engineering_Worksheet_1.pdf`, Layer 10.

**Central question:** How do we run models reliably and give them the right information?

**Built from:** Artifacts 2 and 9 (Scope and Constraints Document, Agent Design Specification).

**Focus for this layer:** Two related but separate engineering problems: running models reliably (Parts A – C), and supplying them with the right information (Parts D – E). Keep the two designs distinct.

**Deliverable:** Artifact 10 — Inference and Retrieval Specification (Provider capability matrix · Model gateway contracts · Claude adapter · Tinker adapter · Budget policy · Concurrency policy · Retry and timeout policy · Token accounting · BM25 ingestion and search · Chunking strategy · Context assembly · Prompt versioning · Retrieval evaluation).

---

## A. Model Provider Architecture

**Q10.1** The platform needs to transform input instructions into generated tokens. Which computational model performs this operation?

**Q10.2** The engineering team wants to use a model, but different companies provide access to models through different interfaces. How should the underlying model be distinguished from the provider delivering it?

**Q10.3** The team needs to use a model without operating GPU infrastructure. Which inference delivery approach would support this?

**Q10.4** The organization wants complete control over its model-serving infrastructure. How would self-hosted inference differ from using an external provider?

**Q10.5** The platform currently uses Claude, but the engineering team wants to experiment with Tinker. How should their different responsibilities and execution models be evaluated?

**Q10.6** The organization wants to use managed inference instead of maintaining its own serving infrastructure. Which operational responsibilities would be transferred to the provider?

**Q10.7** The team proposes running its own GPU cluster even though its current inference volume is small. What workload or control requirements would justify this decision?

**Q10.8** A team wants to serve models efficiently using GPU memory and batching optimizations. Which model-serving infrastructure could support this?

**Q10.9** Different inference providers are responsible for model execution, but the platform still needs consistent application behavior. Which responsibilities should belong to the provider and which should remain inside the application?

## B. Model Gateway

**Q10.10** The agent directly communicates with three different model providers, each requiring a different request format. How would you introduce one internal model interface?

**Q10.11** The platform needs to switch providers without rewriting the agent. How should provider-specific communication be isolated?

**Q10.12** One provider returns tool calls in a different structure from another. How should response formats be normalized?

**Q10.13** Different agent tasks require different model instructions, parameters and capabilities. Which fields should a ModelRequest contain?

**Q10.14** The application needs to record the generated response, token usage and execution metadata. Which fields should a ModelResult contain?

**Q10.15** A provider returns text, tool calls and other structured content in one response. How should these content types be represented?

**Q10.16** The model requests a tool operation, but the application needs to validate it before execution. How should tool proposals be represented?

**Q10.17** A provider refuses to perform a requested operation. How should the application represent and handle this refusal?

**Q10.18** A model stops generating because it reached a token limit rather than completing the response. How should the application distinguish these outcomes?

**Q10.19** A streaming response disconnects halfway through generation. How should the application detect an incomplete response?

**Q10.20** A provider returns truncated JSON that cannot be parsed. How should the application handle incomplete structured output?

**Q10.21** A model returns valid JSON, but the contents violate the application's expected schema. How should the response be validated?

**Q10.22** One provider does not support structured output or tool calling required by an agent skill. How should the gateway handle capability incompatibility?

**Q10.23** An investigation must be reproducible months later. Which model and checkpoint identity information should be preserved?

**Q10.24** The organization wants to compare multiple providers before selecting one. Which capabilities and limitations should be included in a provider comparison?

## C. Inference Budgets

**Q10.25** The model charges according to the amount of text it processes and generates. What unit should the platform use to measure this consumption?

**Q10.26** Two model requests contain different amounts of input and generated output. How should their token usage be distinguished?

**Q10.27** An investigation makes 20 model calls and produces an unexpectedly large bill. How should the platform estimate and control inference expenditure?

**Q10.28** An investigation requires multiple model calls, but the organization wants to enforce a maximum expenditure. How should a per-incident budget be established?

**Q10.29** The system starts several expensive model requests simultaneously without checking available budget. How could cost reservations prevent this?

**Q10.30** Hundreds of incidents arrive at once and overload the model provider. How should the platform control concurrent inference requests?

**Q10.31** One incident launches ten parallel reasoning operations while another launches only one. How should per-incident concurrency be limited?

**Q10.32** An investigation continues making requests after its useful execution window has expired. How should a deadline be enforced?

**Q10.33** A model request times out after 30 seconds, but the overall incident investigation is allowed to run for 10 minutes. How should the two time limits be distinguished?

**Q10.34** The agent, critic and revision loop each generate additional tokens. How should cumulative token consumption be tracked?

**Q10.35** A provider fails to report usage after completing a request. How should the platform account for uncertain expenditure?

**Q10.36** The provider has consumed tokens, but the application has not received the usage information. Why should the system avoid immediately releasing the reserved budget?

**Q10.37** Several components retry model calls independently, causing costs to multiply. How should the system control retry amplification?

**Q10.38** A request fails because of a permanent authentication error. Why should this type of failure not be retried?

**Q10.39** One model provider becomes unavailable, and the system automatically sends every request to another provider. What risks would this introduce, and why might automatic cross-provider fallback remain disabled initially?

## D. Retrieval Engineering

**Q10.40** The agent investigates an unfamiliar application but does not know the organization's operational procedures. How should internal runbooks be made available during investigation?

**Q10.41** The model has no access to relevant external knowledge and produces answers using only its existing parameters. How could an external knowledge retrieval mechanism improve its responses?

**Q10.42** The organization has hundreds of operational documents that need to become searchable. How should the ingestion process work?

**Q10.43** Documents contain several topics and sections. How should they be divided into smaller retrievable units?

**Q10.44** Naive fixed-size chunking separates important technical instructions from their headings. How could heading-aware chunking preserve document structure?

**Q10.45** Engineers search for exact error codes, function names and configuration identifiers. Which lexical retrieval method would be appropriate?

**Q10.46** A document contains a rare error identifier that appears in only a few documents. How should retrieval account for the importance of rare terms?

**Q10.47** Keyword matching fails when the user describes a problem using different terminology from the documentation. How could vector embeddings improve retrieval?

**Q10.48** Engineers need to search documents based on conceptual similarity rather than exact words. Which search mechanism could support this?

**Q10.49** Keyword retrieval and semantic retrieval each miss relevant documents in different situations. How could their results be combined?

**Q10.50** The initial platform needs reliable retrieval of exact technical identifiers without introducing unnecessary infrastructure. Why might BM25 be a reasonable starting point?

**Q10.51** The retrieval system returns ten documents, but engineers do not know whether they are relevant. How should retrieval quality be measured?

**Q10.52** Runbooks change over time, but an old investigation needs to be reproduced. How should immutable retrieval index revisions be maintained?

**Q10.53** The agent cites a runbook paragraph, but the original document has changed. How should the source document version and exact text span be preserved?

**Q10.54** An old runbook describes a procedure that is no longer valid. How should stale documentation be detected?

**Q10.55** An administrator deletes a document, but the retrieval system continues returning its content. How should deleted documents be handled?

**Q10.56** An engineer can access only a subset of organizational runbooks. How should retrieval enforce document-level permissions?

## E. Context Engineering

**Q10.57** The model receives thousands of log lines, several metrics and multiple runbooks. How should the application decide which information belongs in its context?

**Q10.58** The agent needs to combine live application telemetry with historical operational documentation. How should these different information sources be assembled?

**Q10.59** Two evidence sources contradict each other. How should the context preserve this disagreement rather than silently removing it?

**Q10.60** The context becomes too large for the model's input limit. How should information be compressed while preserving important details?

**Q10.61** An investigation produces more information than the available token budget can accommodate. How should the system prioritize evidence?

**Q10.62** A context summarizer removes source references while compressing evidence. How should provenance be preserved?

**Q10.63** The agent generates a conversational summary of an incident, but engineers need to verify the original observations. Why should summaries not replace canonical evidence records?

**Q10.64** An engineer wants to reproduce a diagnosis from six months ago. Which prompt, model, context and retrieval versions should be preserved?
