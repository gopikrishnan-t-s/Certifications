# AI-103: 50 Scenario-Based Multiple-Choice Questions
**Purpose:** Original exam-style practice for Microsoft Certified: Azure AI Apps and Agents Developer Associate. Not actual Microsoft exam questions.

**Note:** This is a standalone 50-question set, not a reconstruction of the earlier interactive quiz.

## Questions, Options, Answers, and Explanations

### Question 1
**Scenario:** Deploy a chat application that must call a hosted language model. \
**What is the best approach?**

A. Deploy a supported model in Microsoft Foundry. \
B. Disable monitoring \
C. Store credentials directly in client code \
D. Use a spreadsheet as the inference endpoint

**Correct answer: A. Deploy a supported model in Microsoft Foundry.**

**Explanation:** A model deployment supplies the inference endpoint used by the application.

### Question 2
**Scenario:** Keep API secrets out of application source code. \
**What is the best approach?**

A. Use managed identity and secure secret storage. \
B. Disable monitoring \
C. Retrain the model for every request \
D. Store credentials directly in client code

**Correct answer: A. Use managed identity and secure secret storage.**

**Explanation:** Identity-based access reduces embedded credentials and simplifies rotation.

### Question 3
**Scenario:** Reduce harmful responses from a public chatbot. \
**What is the best approach?**

A. Use a static FAQ page \
B. Disable monitoring \
C. Store credentials directly in client code \
D. Configure content safety filters and test adversarial prompts.

**Correct answer: D. Configure content safety filters and test adversarial prompts.**

**Explanation:** Safety filtering and evaluation complement prompt instructions.

### Question 4
**Scenario:** Make a model answer from private company policies. \
**What is the best approach?**

A. Disable monitoring \
B. Use a spreadsheet as the inference endpoint \
C. Use retrieval-augmented generation with Azure AI Search. \
D. Use a static FAQ page

**Correct answer: C. Use retrieval-augmented generation with Azure AI Search.**

**Explanation:** Retrieval supplies relevant enterprise context at inference time.

### Question 5
**Scenario:** Choose a model for a strict latency budget. \
**What is the best approach?**

A. Retrain the model for every request \
B. Disable monitoring \
C. Use a static FAQ page \
D. Benchmark candidate deployments with representative prompts.

**Correct answer: D. Benchmark candidate deployments with representative prompts.**

**Explanation:** Actual latency and quality depend on workload and deployment.

### Question 6
**Scenario:** Return predictable JSON for downstream code. \
**What is the best approach?**

A. Disable monitoring \
B. Store credentials directly in client code \
C. Retrain the model for every request \
D. Use structured outputs or a supported JSON schema.

**Correct answer: D. Use structured outputs or a supported JSON schema.**

**Explanation:** Schema constraints improve machine-readability over free-form instructions.

### Question 7
**Scenario:** Prevent a chat assistant from forgetting recent turns. \
**What is the best approach?**

A. Use a spreadsheet as the inference endpoint \
B. Disable monitoring \
C. Use a static FAQ page \
D. Send relevant conversation history or use managed conversation state.

**Correct answer: D. Send relevant conversation history or use managed conversation state.**

**Explanation:** Models need context supplied in the request or maintained by the service.

### Question 8
**Scenario:** Handle temporary model throttling. \
**What is the best approach?**

A. Use a spreadsheet as the inference endpoint \
B. Apply exponential backoff and respect retry guidance. \
C. Use a static FAQ page \
D. Disable monitoring

**Correct answer: B. Apply exponential backoff and respect retry guidance.**

**Explanation:** Transient capacity limits should not trigger uncontrolled retries.

### Question 9
**Scenario:** Compare two prompts for answer quality. \
**What is the best approach?**

A. Retrain the model for every request \
B. Run evaluations on a representative labeled test set. \
C. Use a static FAQ page \
D. Use a spreadsheet as the inference endpoint

**Correct answer: B. Run evaluations on a representative labeled test set.**

**Explanation:** Repeatable test cases expose regressions and tradeoffs.

### Question 10
**Scenario:** Track token usage and cost. \
**What is the best approach?**

A. Store credentials directly in client code \
B. Disable monitoring \
C. Retrain the model for every request \
D. Record prompt and completion token metrics.

**Correct answer: D. Record prompt and completion token metrics.**

**Explanation:** Token measurements support budgeting and optimization.

### Question 11
**Scenario:** Let an agent look up current order status. \
**What is the best approach?**

A. Expose an authenticated order-status tool. \
B. Give the agent unrestricted administrator access \
C. Add more instructions to the system prompt only \
D. Use a static text completion without tools

**Correct answer: A. Expose an authenticated order-status tool.**

**Explanation:** Tools let agents obtain data unavailable in the model context.

### Question 12
**Scenario:** Allow an agent to call an external API safely. \
**What is the best approach?**

A. Give the agent unrestricted administrator access \
B. Validate tool inputs and authorize every operation. \
C. Let the model bypass application authorization \
D. Add more instructions to the system prompt only

**Correct answer: B. Validate tool inputs and authorize every operation.**

**Explanation:** Tool calls need the same security controls as normal application requests.

### Question 13
**Scenario:** Share reusable tools across agent clients. \
**What is the best approach?**

A. Disable tool-call logging \
B. Use a compatible Model Context Protocol server. \
C. Add more instructions to the system prompt only \
D. Give the agent unrestricted administrator access

**Correct answer: B. Use a compatible Model Context Protocol server.**

**Explanation:** MCP standardizes discovery and invocation of external tools.

### Question 14
**Scenario:** Coordinate specialized agents for research and drafting. \
**What is the best approach?**

A. Let the model bypass application authorization \
B. Use an orchestrated multi-agent workflow. \
C. Disable tool-call logging \
D. Use a static text completion without tools

**Correct answer: B. Use an orchestrated multi-agent workflow.**

**Explanation:** Delegation separates responsibilities and requires clear handoffs.

### Question 15
**Scenario:** Prevent an agent from issuing refunds without approval. \
**What is the best approach?**

A. Use a static text completion without tools \
B. Disable tool-call logging \
C. Require a human approval gate before the refund tool executes. \
D. Let the model bypass application authorization

**Correct answer: C. Require a human approval gate before the refund tool executes.**

**Explanation:** High-impact actions should not rely on model judgment alone.

### Question 16
**Scenario:** Avoid infinite tool-calling loops. \
**What is the best approach?**

A. Let the model bypass application authorization \
B. Add more instructions to the system prompt only \
C. Set step limits, timeouts, and termination conditions. \
D. Give the agent unrestricted administrator access

**Correct answer: C. Set step limits, timeouts, and termination conditions.**

**Explanation:** Bounded execution prevents runaway cost and stalled workflows.

### Question 17
**Scenario:** Debug why an agent chose the wrong tool. \
**What is the best approach?**

A. Give the agent unrestricted administrator access \
B. Add more instructions to the system prompt only \
C. Inspect traces of prompts, tool calls, and outputs. \
D. Use a static text completion without tools

**Correct answer: C. Inspect traces of prompts, tool calls, and outputs.**

**Explanation:** Observability reveals the decision path and failure point.

### Question 18
**Scenario:** Limit which customer records an agent can retrieve. \
**What is the best approach?**

A. Disable tool-call logging \
B. Use a static text completion without tools \
C. Enforce user-scoped authorization in the retrieval tool. \
D. Let the model bypass application authorization

**Correct answer: C. Enforce user-scoped authorization in the retrieval tool.**

**Explanation:** A system prompt is not a substitute for access control.

### Question 19
**Scenario:** Keep an agent from obeying malicious instructions in documents. \
**What is the best approach?**

A. Treat retrieved content as untrusted and constrain tool permissions. \
B. Disable tool-call logging \
C. Give the agent unrestricted administrator access \
D. Use a static text completion without tools

**Correct answer: A. Treat retrieved content as untrusted and constrain tool permissions.**

**Explanation:** Prompt injection can arrive through tool results or retrieved files.

### Question 20
**Scenario:** Test an agent before production release. \
**What is the best approach?**

A. Let the model bypass application authorization \
B. Evaluate task success, safety, and tool behavior. \
C. Disable tool-call logging \
D. Add more instructions to the system prompt only

**Correct answer: B. Evaluate task success, safety, and tool behavior.**

**Explanation:** Agent quality includes actions as well as final text.

### Question 21
**Scenario:** Search a large set of internal PDFs. \
**What is the best approach?**

A. Use an image generation model \
B. Create an Azure AI Search index and ingestion pipeline. \
C. Use text-to-speech synthesis \
D. Disable search field attributes

**Correct answer: B. Create an Azure AI Search index and ingestion pipeline.**

**Explanation:** An index makes extracted document content queryable.

### Question 22
**Scenario:** Automatically ingest files from Azure Blob Storage. \
**What is the best approach?**

A. Use text-to-speech synthesis \
B. Configure an Azure AI Search data source and indexer. \
C. Use a translation API \
D. Use an image generation model

**Correct answer: B. Configure an Azure AI Search data source and indexer.**

**Explanation:** Indexers can pull supported source content into an index.

### Question 23
**Scenario:** Extract text from scanned pages during indexing. \
**What is the best approach?**

A. Use OCR in an enrichment skillset. \
B. Store documents only in a local folder without indexing \
C. Disable search field attributes \
D. Use a translation API

**Correct answer: A. Use OCR in an enrichment skillset.**

**Explanation:** OCR turns image-based text into usable text fields.

### Question 24
**Scenario:** Extract named entities from indexed documents. \
**What is the best approach?**

A. Use text-to-speech synthesis \
B. Use an image generation model \
C. Add an entity-recognition enrichment skill. \
D. Disable search field attributes

**Correct answer: C. Add an entity-recognition enrichment skill.**

**Explanation:** AI enrichment produces fields not present in raw source metadata.

### Question 25
**Scenario:** Search by meaning rather than exact wording. \
**What is the best approach?**

A. Store documents only in a local folder without indexing \
B. Use an image generation model \
C. Use vector search with suitable embeddings. \
D. Disable search field attributes

**Correct answer: C. Use vector search with suitable embeddings.**

**Explanation:** Embeddings represent semantic similarity.

### Question 26
**Scenario:** Combine keyword precision and semantic similarity. \
**What is the best approach?**

A. Use text-to-speech synthesis \
B. Use hybrid search. \
C. Use a translation API \
D. Use an image generation model

**Correct answer: B. Use hybrid search.**

**Explanation:** Hybrid retrieval combines text and vector search signals.

### Question 27
**Scenario:** Improve ranking of retrieved passages. \
**What is the best approach?**

A. Use text-to-speech synthesis \
B. Disable search field attributes \
C. Store documents only in a local folder without indexing \
D. Use semantic ranking when supported.

**Correct answer: D. Use semantic ranking when supported.**

**Explanation:** A semantic ranker can reorder candidate matches for relevance.

### Question 28
**Scenario:** Restrict results to documents owned by the caller. \
**What is the best approach?**

A. Disable search field attributes \
B. Use an image generation model \
C. Apply security filters based on authorized document IDs or principals. \
D. Use a translation API

**Correct answer: C. Apply security filters based on authorized document IDs or principals.**

**Explanation:** Retrieval must respect document-level access boundaries.

### Question 29
**Scenario:** Provide category filters in a search interface. \
**What is the best approach?**

A. Store documents only in a local folder without indexing \
B. Use a translation API \
C. Use an image generation model \
D. Mark the category field facetable.

**Correct answer: D. Mark the category field facetable.**

**Explanation:** Facetable fields support navigation by available values.

### Question 30
**Scenario:** Sort search results by last updated date. \
**What is the best approach?**

A. Use text-to-speech synthesis \
B. Mark the date field sortable and use orderby. \
C. Use a translation API \
D. Store documents only in a local folder without indexing

**Correct answer: B. Mark the date field sortable and use orderby.**

**Explanation:** Sorting requires a sortable field.

### Question 31
**Scenario:** Extract vendor, due date, and total from invoices. \
**What is the best approach?**

A. Use a chatbot without document processing \
B. Use the prebuilt invoice model in Azure Document Intelligence. \
C. Use only a text-to-speech service \
D. Use a basic keyword filter on file names

**Correct answer: B. Use the prebuilt invoice model in Azure Document Intelligence.**

**Explanation:** The prebuilt model targets common invoice fields.

### Question 32
**Scenario:** Extract text and tables from a generic report. \
**What is the best approach?**

A. Ignore field validation \
B. Use the Document Intelligence layout model. \
C. Use a chatbot without document processing \
D. Use a basic keyword filter on file names

**Correct answer: B. Use the Document Intelligence layout model.**

**Explanation:** Layout analysis preserves document structure beyond plain OCR.

### Question 33
**Scenario:** Read handwritten notes from scanned pages. \
**What is the best approach?**

A. Use a basic keyword filter on file names \
B. Use a supported OCR or Read capability. \
C. Ignore field validation \
D. Use an image generation model

**Correct answer: B. Use a supported OCR or Read capability.**

**Explanation:** Read-oriented analysis recognizes printed and handwritten text.

### Question 34
**Scenario:** Process forms with consistent field positions. \
**What is the best approach?**

A. Use an image generation model \
B. Ignore field validation \
C. Train a custom template extraction model. \
D. Use only a text-to-speech service

**Correct answer: C. Train a custom template extraction model.**

**Explanation:** Template models suit relatively stable layouts.

### Question 35
**Scenario:** Process business forms with varied layouts. \
**What is the best approach?**

A. Train a custom neural extraction model. \
B. Use only a text-to-speech service \
C. Use an image generation model \
D. Ignore field validation

**Correct answer: A. Train a custom neural extraction model.**

**Explanation:** Neural extraction handles greater layout variation.

### Question 36
**Scenario:** Route incoming files by document type. \
**What is the best approach?**

A. Use a chatbot without document processing \
B. Use only a text-to-speech service \
C. Ignore field validation \
D. Use a custom document classifier.

**Correct answer: D. Use a custom document classifier.**

**Explanation:** Classification determines the document category before extraction.

### Question 37
**Scenario:** Review uncertain extracted values. \
**What is the best approach?**

A. Use a basic keyword filter on file names \
B. Inspect confidence and send low-confidence results for review. \
C. Use only a text-to-speech service \
D. Ignore field validation

**Correct answer: B. Inspect confidence and send low-confidence results for review.**

**Explanation:** Confidence is an estimate, not proof of correctness.

### Question 38
**Scenario:** Analyze a mix of images, documents, audio, and video. \
**What is the best approach?**

A. Use a basic keyword filter on file names \
B. Use an image generation model \
C. Use only a text-to-speech service \
D. Evaluate Azure Content Understanding analyzers.

**Correct answer: D. Evaluate Azure Content Understanding analyzers.**

**Explanation:** Multimodal analysis can derive structured information across content types.

### Question 39
**Scenario:** Convert extracted document fields into a business record. \
**What is the best approach?**

A. Use an image generation model \
B. Use a chatbot without document processing \
C. Map validated analysis fields into an application schema. \
D. Ignore field validation

**Correct answer: C. Map validated analysis fields into an application schema.**

**Explanation:** Downstream code should validate types and missing values.

### Question 40
**Scenario:** Protect identity documents containing sensitive data. \
**What is the best approach?**

A. Use only a text-to-speech service \
B. Use a chatbot without document processing \
C. Apply least privilege, encryption, and retention controls. \
D. Use a basic keyword filter on file names

**Correct answer: C. Apply least privilege, encryption, and retention controls.**

**Explanation:** Extraction does not remove privacy and compliance obligations.

### Question 41
**Scenario:** Transcribe customer support calls. \
**What is the best approach?**

A. Use Azure AI Speech speech-to-text. \
B. Use Azure Blob Storage alone \
C. Use a document classifier for all text operations \
D. Use an image generation model

**Correct answer: A. Use Azure AI Speech speech-to-text.**

**Explanation:** Speech recognition converts spoken audio into text.

### Question 42
**Scenario:** Generate spoken responses from text. \
**What is the best approach?**

A. Use an invoice extraction model \
B. Use Azure Blob Storage alone \
C. Use Azure AI Speech text-to-speech. \
D. Use a search index as a speech synthesizer

**Correct answer: C. Use Azure AI Speech text-to-speech.**

**Explanation:** Speech synthesis produces audio from text.

### Question 43
**Scenario:** Build a low-latency conversational voice assistant. \
**What is the best approach?**

A. Use a document classifier for all text operations \
B. Evaluate real-time voice interaction capabilities. \
C. Use Azure Blob Storage alone \
D. Use a search index as a speech synthesizer

**Correct answer: B. Evaluate real-time voice interaction capabilities.**

**Explanation:** Streaming and interruption handling matter for live conversations.

### Question 44
**Scenario:** Translate support messages between languages. \
**What is the best approach?**

A. Use Azure Blob Storage alone
B. Use a supported Azure translation capability.
C. Use a document classifier for all text operations
D. Use an invoice extraction model

**Correct answer: B. Use a supported Azure translation capability.**

**Explanation:** Translation is different from language detection.

### Question 45
**Scenario:** Detect the language of unknown text. \
**What is the best approach?**

A. Use Azure Blob Storage alone \
B. Use a document classifier for all text operations \
C. Use an image generation model \
D. Use language detection.

**Correct answer: D. Use language detection.**

**Explanation:** Language identification can precede translation or routing.

### Question 46
**Scenario:** Extract people, organizations, and locations from text. \
**What is the best approach?**

A. Use a document classifier for all text operations \
B. Use named entity recognition. \
C. Use an invoice extraction model \
D. Use Azure Blob Storage alone

**Correct answer: B. Use named entity recognition.**

**Explanation:** NER identifies entity spans and categories.

### Question 47
**Scenario:** Detect personally identifiable information in messages. \
**What is the best approach?**

A. Use PII recognition and appropriate redaction. \
B. Use Azure Blob Storage alone \
C. Use a search index as a speech synthesizer \
D. Use a document classifier for all text operations

**Correct answer: A. Use PII recognition and appropriate redaction.**

**Explanation:** PII detection supports privacy-aware processing.

### Question 48
**Scenario:** Answer questions about an uploaded image. \
**What is the best approach?**

A. Use a vision-capable multimodal model. \
B. Use an image generation model \
C. Use Azure Blob Storage alone \
D. Use a search index as a speech synthesizer

**Correct answer: A. Use a vision-capable multimodal model.**

**Explanation:** The model must support image input to reason over image content.

### Question 49
**Scenario:** Create an image from a text prompt. \
**What is the best approach?**

A. Use a search index as a speech synthesizer \
B. Use a supported image generation model. \
C. Use Azure Blob Storage alone \
D. Use a document classifier for all text operations

**Correct answer: B. Use a supported image generation model.**

**Explanation:** Image generation differs from image analysis.

### Question 50
**Scenario:** Roll out an AI app with measurable reliability. \
**What is the best approach?**

A. Use an image generation model \
B. Use staged deployment, monitoring, and rollback plans. \
C. Use a document classifier for all text operations \
D. Use Azure Blob Storage alone

**Correct answer: B. Use staged deployment, monitoring, and rollback plans.**

**Explanation:** Production operations require observability and safe release practices.

## Official Study Resources

- [AI-103 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103)
- [Certification overview](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-apps-and-agents-developer-associate/)