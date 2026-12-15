---
id: ai-2026-saas-api-local
title: "SaaS, API or a local model? - designing a secure AI architecture"
team: red-blue
domain: ai
section: fundamentals
type: knowledge
angle: mental-model
sourceTrack: narzedziownik-ai
tags:
  [
    "ai",
    "llm",
    "slm",
    "saas",
    "api",
    "local-llm",
    "self-hosted",
    "hybrid-architecture",
    "inference",
    "open-weight",
    "open-source",
    "model-licensing",
    "hugging-face",
    "ollama",
    "lm-studio",
    "llama-cpp",
    "vllm",
    "open-webui",
    "anythingllm",
    "mlx",
    "gguf",
    "safetensors",
    "quantization",
    "q4-k-m",
    "kv-cache",
    "ram",
    "vram",
    "gpu",
    "cpu",
    "unified-memory",
    "memory-bandwidth",
    "mixture-of-experts",
    "prefill",
    "decode",
    "ttft",
    "throughput",
    "batching",
    "embedding",
    "reranker",
    "rag",
    "multimodal",
    "bielik",
    "pllum",
    "polish-language",
    "tokenization",
    "prompt-caching",
    "model-routing",
    "litellm",
    "api-gateway",
    "tco",
    "finops",
    "llmjacking",
    "secret-management",
    "data-classification",
    "data-residency",
    "data-retention",
    "zdr",
    "gdpr",
    "dlp",
    "sso",
    "supply-chain",
    "vendor-lock-in",
    "exit-strategy",
    "evals",
    "ai-governance",
  ]
difficulty: intermediate
shortDescription: "Choosing SaaS, API, local and hybrid architectures, selecting models and hardware, quantization, inference security, token costs, TCO and exit strategy."
updatedAt: "2026-12-15"
---

# SaaS, API or a local model? – designing a secure AI architecture

## Why I write this note

Running a model on my own computer is incredibly satisfying. I can disconnect from the internet, ask a question and watch the answer being generated on my own hardware. But moving from an experiment like this to a system that processes corporate documentation is an entirely different problem.

Is a local model always more secure? Is inference free once I buy a server? Will a larger model be better at analyzing Polish invoices? Will 100 tokens per second be enough for an entire department? Each of these questions requires different evidence.

> I do not choose a model independently of the process. First, I establish which data may be processed, what quality I need and who will maintain the solution.

## Mindset – a model is not an architecture

I distinguish four layers that are often lumped together in everyday conversation.

| Layer     | Meaning                                        | Example                                         |
| --------- | ---------------------------------------------- | ----------------------------------------------- |
| Model     | Weights, architecture and generation mechanism | Bielik, Qwen, Claude family                     |
| API       | Programmatic access to inference               | HTTP, SDK, Chat Completions-compatible endpoint |
| Product   | Service with an account, contract and features | Corporate chat, assistant platform              |
| Interface | Means of interaction                           | Web, CLI, IDE, custom application               |

The same model may be available directly from its developer, through a public cloud or within a ready-made product. Each channel may have different retention, data processing, billing and feature access terms. A model name alone is not sufficient information for a risk assessment.

In the solution register, I record the provider, product, plan, model identifier, region, API version and process owner. This prevents a product name change from automatically being treated as a change to the entire architecture.

## Recon – four deployment approaches

| Criterion       | SaaS                 | API                        | Local                    | Hybrid                 |
| --------------- | -------------------- | -------------------------- | ------------------------ | ---------------------- |
| Integration     | Ready-made interface | Custom application         | Own infrastructure       | Multiple channels      |
| Cost            | Seats                | Usage                      | Hardware and maintenance | Mixed                  |
| Data control    | Service terms        | Contract and configuration | Own safeguards           | Routing policy         |
| Getting started | Usually fast         | Requires integration       | Requires configuration   | Requires orchestration |
| Scaling         | Provider             | Provider and limits        | Hardware capacity        | Depends on the path    |
| Risk            | Product lock-in      | API lock-in                | Hardware and expertise   | Complexity             |

SaaS works well when employees need a ready-made tool for writing, translation and analysis. An API allows inference to be integrated into ERP, CRM or automation. A local runtime makes sense when data must not leave the environment, offline operation is required or workloads are steady. Hybrid architecture allows a separate channel to be selected for each process.

However, I do not assume that owning a server automatically satisfies security requirements. Logs, backups, administrator accounts, vulnerabilities and unauthorized access risks still exist.

### Data classification as a decision gate

Example internal policy (not a universal legal requirement):

| Data         | Personal SaaS       | Enterprise SaaS                | Approved API                   | Local                             |
| ------------ | ------------------- | ------------------------------ | ------------------------------ | --------------------------------- |
| Public       | According to policy | Yes                            | Yes                            | Yes                               |
| Internal     | No                  | Yes                            | Yes                            | Yes                               |
| Confidential | No                  | After assessment and redaction | After assessment and redaction | Yes, with access controls         |
| Restricted   | No                  | No                             | No                             | Approved offline environment only |

Quality and price assessments cannot override an absolute data restriction. If policy prohibits sending a document outside the organization, even an excellent cloud benchmark result changes nothing.

```mermaid
flowchart TD
 A[Process and data classification] --> B{Can data be sent externally?}
 B -->|No| C[Local inference]
 B -->|Yes| D{Is integration required?}
 D -->|No| E[Enterprise SaaS]
 D -->|Yes| F[Approved API or hybrid]
 C --> G[Quality and performance testing]
 E --> G
 F --> G
 G --> H[TCO and deployment decision]
```

I enforce this policy technically through SSO, user groups, DLP, permitted endpoints, egress controls and an API gateway. A statement in a model instruction is not an access control mechanism. DNS blocking can help restrict domains, but cannot distinguish personal and enterprise accounts within the same service; identity or tenant controls are also necessary.

## Model types – not every operation needs an LLM

| Component  | Function                        | Example application               |
| ---------- | ------------------------------- | --------------------------------- |
| LLM        | Generation and reasoning        | Analysis of complex documentation |
| SLM        | Small language model            | Ticket classification             |
| Multimodal | Processing different modalities | Reading an invoice scan           |
| Embedding  | Vector representation           | Searching procedures              |
| Reranker   | Reassessing result relevance    | Selecting passages for context    |

There is no single rigid parameter threshold for an SLM. In practice, the term often refers to models below roughly 10 billion parameters that can run on a typical device. Size is no substitute for testing on the actual task.

In an example experiment using fictional data on November 23, 2026, three models achieved the same score of 10/10 on message classification. When extracting ten invoice fields, the small Bielik 1.5B scored 6/10, while Gemma 4 E4B and Claude Opus 5.5 both scored 10/10. This is the result of a specific experiment, not a guarantee for other documents or a universal ranking.

### Embeddings, reranking and RAG

Semantic search compares text representations. A question about a soaked sack may retrieve a damaged-shipment procedure even if it does not contain the same words. Keyword search remains valuable, particularly for document numbers, identifiers and proper names.

```mermaid
flowchart LR
 A[Question] --> B[Embedding and keyword search]
 B --> C[Top 50 candidates]
 C --> D[Reranker]
 D --> E[Top 5 passages]
 E --> F[LLM]
 F --> G[Answer with sources]
```

The numbers 50 and 5 are an example configuration, not mandatory settings. I evaluate recall@k, ranking relevance and final answer correctness. If retrieval fails to provide the relevant passage, even a very capable model may lack the evidence needed to answer.

Example components to compare include bge-m3, Qwen3-Embedding, multilingual-e5, PolDense and reranking models. MMTEB measures embedding quality across languages, while PIRB focuses on Polish information retrieval. An overall score is no substitute for tests on my own corpus.

Indexing 2,000 documents of 2,000 tokens each means processing four million tokens. At illustrative rates of USD 0.02 and 0.13 per million, this costs USD 0.08 and 0.52 respectively. The financial cost is small, but the potential scope of disclosure is substantial: the contents of the entire knowledge base are sent to an external API. Local embeddings reduce this transfer, but passages sent to a cloud LLM remain subject to data protection rules.

## Open-weight is not the same as open source

Access to weights allows a model to run in my own runtime, but does not establish whether its training data or training code are open, or whether unrestricted use is permitted.

Before deployment, I check the model card, base license, fine-tuned version's license and redistribution terms. Apache 2.0 and MIT differ from licenses with commercial, territorial or usage-threshold restrictions. An NC designation is an important signal for legal review, and a GGUF file does not remove the restrictions of the base model.

Bielik and PLLuM are examples of model families developed with Polish in mind. I do not assume that every version has the same license or that a Polish model wins every Polish-language benchmark.

An open-weight model can be hosted by an external provider. In that case, I retain the potential portability of the weights, but still send data outside my own infrastructure.

## Practice – running a local model

LM Studio offers a graphical interface for downloading and running models. Ollama is well suited to terminal-based work and automation. llama.cpp provides greater control over inference parameters, while vLLM is designed, among other things, to serve models to multiple users. Open WebUI and AnythingLLM are application layers, not models themselves.

To start, I choose a small instruct model from a trusted repository, with quantization suited to my available memory. A context of 4,096–8,192 tokens is a reasonable starting point for short tasks, but not for every document.

Example using Ollama (confirm the model identifier in the library):

```bash
ollama run gemma4:e4b
ollama list
ollama ps
ollama show --license gemma4:e4b
ollama show --template gemma4:e4b
```

The API can be tested without building an application:

```bash
curl --fail-with-body http://127.0.0.1:11434/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"gemma4:e4b","messages":[{"role":"user","content":"Explain the difference between RAM and VRAM in two sentences."}],"temperature":0}'
```

Ollama and LM Studio can expose OpenAI-compatible endpoints. Compatibility with the basic format does not imply identical support for tools, images, JSON Schema, streaming or reasoning parameters. I verify every API extension I use in a test environment.

## Quantization and hardware

Quantization reduces the precision used to represent weights. This allows a model to occupy less memory. The trade-off may be lower quality, and an unsuitable combination of hardware and kernels may also reduce speed.

| Format    | Characteristics                                     |
| --------- | --------------------------------------------------- |
| FP16/BF16 | Typically 16 bits per weight                        |
| Q8_0      | High precision with lower memory usage              |
| Q4_K_M    | Popular memory/quality compromise                   |
| Q2_K      | Aggressive compression, greater risk of degradation |

In one Llama 3 8B comparison, agreement with the reference model on the most probable token was 97.7% for Q8_0, 91.9% for Q4_K_M and 71.1% for Q2_K. This is not the percentage of correct answers. In another experiment, Bielik 4.5B in Q2_K generated incoherent character sequences, and Q8 was faster than Q4 on the CPU tested. I do not automatically generalize these results to other processors and models.

### How much memory do I actually need?

Approximately:

`memory = weights + KV cache + runtime buffers + system memory`

`weights [GB] ≈ parameters [billions] × effective bits / 8`

For an 8B model at an effective 4.9 bits, this gives about 4.9 GB for the weights alone. The KV cache stores key and value representations used by the attention mechanism. It grows with context length and the number of parallel sequences.

For an example model with 32 layers, 8 KV heads, a head dimension of 128 and 2 bytes per element, the result is 128 KiB per token. At 8,192 tokens this is 1 GiB, and at 131,072 tokens it reaches 16 GiB. A model that fits on a 16 GB card with a short context may therefore no longer fit with a long context.

```python
# Simplified estimate for a model with a conventional KV cache.
def estimate(params_b, bits, context, layers=32, kv_heads=8,
             head_dim=128, kv_bytes=2, sequences=1):
    weights = params_b * 1e9 * bits / 8
    kv = 2 * layers * kv_heads * head_dim * kv_bytes * context * sequences
    return weights / 2**30, kv / 2**30

for context in (8192, 131072):
    w, kv = estimate(8, 4.9, context)
    print(f"{context}: weights={w:.2f} GiB, KV={kv:.2f} GiB")
assert estimate(8, 4.9, 8192)[1] == 1
assert estimate(8, 4.9, 131072)[1] == 16
```

This is not an exact calculator for every architecture. It does not account for KV compression, sliding windows, the allocator or buffers. I check the actual size using the model card and runtime measurements. I distinguish GB from GiB.

### CPU, GPU and unified memory

A CPU may be sufficient for small models and batch tasks. A GPU provides substantial parallelism and high memory bandwidth. Apple Silicon uses unified memory shared by the CPU and GPU, making it easier to run large models, but the entire nominal memory capacity is not exclusively available for inference. MLX is one of the ecosystems optimized for this hardware.

When generating tokens for a single sequence, memory bandwidth often becomes the bottleneck. A simplified speed ceiling is bandwidth divided by the size of the active weights. It does not account for attention, runtime overhead or computational limitations.

### Dense versus Mixture of Experts

In a dense model, most weights in the relevant layers participate in the computation of each token. MoE activates selected expert blocks. The total parameter count still matters for memory, while the active parameter count influences computational cost.

I do not buy hardware solely because a model is labeled 70B or 120B. I check its architecture, weight format, actual bandwidth, runtime support and model-specific tests. MoE can deliver very good performance on a device with substantial unified memory, but not every MoE model will be fast in every configuration.

### Prefill, decode, TTFT and throughput

- Prefill: processing the prompt before generation.
- Decode: generating successive response tokens.
- TTFT: time to first token, including queuing and other overhead.
- Throughput: aggregate system processing rate, particularly important with multiple users.

A measurement of 120 tokens/s for one user does not establish that 140 users will achieve the same performance. Batching increases GPU utilization, but may alter individual request latency. For a production service, I measure p50 and p95 TTFT, total response time, errors and throughput at the target concurrency level.

## Security – local inference is also an attack surface

A local model server is not necessarily offline. The runtime may include cloud features, download models, use connectors or access a web search engine. I check outbound traffic, not just the application name.

The main risk categories include unauthorized API access, leakage of logs and memory, file parser vulnerabilities, malicious model artifacts, prompt injection and uncontrolled communication with external services.

One historical example of a runtime vulnerability is CVE-2024-37032 (Probllama), affecting Ollama. During updates, I check current vendor and CERT advisories rather than relying on a historical version number.

### Secure configuration

Example systemd override on Linux:

```ini
[Service]
Environment="OLLAMA_HOST=127.0.0.1:11434"
Environment="OLLAMA_NO_CLOUD=1"
```

After changing the configuration, I restart the service according to its documentation and check the listening socket:

```bash
ss -ltnp | grep 11434
```

On macOS, I similarly check the listening socket using `lsof -nP -iTCP:11434 -sTCP:LISTEN`. The variable that disables cloud features must be confirmed for the installed version; egress control remains the ultimate safeguard.

I provide network access to other employees through an authenticated reverse proxy with TLS, rate limiting and authorization. Administrative operations such as downloading, creating and deleting models should not be available to ordinary users. From an authorized test host, I verify that the runtime's direct port remains inaccessible outside the intended network segment.

### Model supply chain

I do not treat a model file as an innocent document. A format using pickle can execute code during deserialization. Safetensors mitigates that particular risk, while GGUF enables convenient distribution of quantized weights, but no format guarantees the security of the parser, chat template or model behavior.

I download artifacts from trusted repositories, record the revision and checksum, and inspect the license and chat template. I test new models in an environment isolated from production and free of secrets. I do not execute unfamiliar model code simply because a repository card suggests doing so.

### Privacy, retention and jurisdiction

Not training on customer data does not mean that the data is not stored. Abuse monitoring logs, conversation history, caches, backups and telemetry are separate matters. ZDR (Zero Data Retention) requires checking the scope of features, endpoints, contractual terms and exceptions.

An EU region does not by itself resolve questions of provider jurisdiction or data transfers. My assessment includes the data processing agreement, subprocessors, transfer mechanisms, retention, staff access and data deletion capabilities. Specific legal and product terms require current verification.

The principles of data minimization, access protection, retention, handling data subject rights and backup security still apply in a local environment. A model should not receive every corporate document simply because those documents physically remain within the same network.

## Validation – quality and the Polish language

I test the tasks that will actually be performed. Example categories include invoice extraction, message classification, complaint responses, proofreading and summarizing notes.

For extraction, I distinguish format correctness from value correctness. JSON may be syntactically valid while containing an invented payment deadline. For summarization, I check whether the model has omitted dates or turned an open issue into an approved decision.

I assess Polish separately in terms of inflection, syntax, industry terminology, punctuation and fidelity to the source. PLCC evaluates linguistic and cultural knowledge; PIRB evaluates retrieval. OneRuler concerns information retrieval in long contexts, so a high score for Polish does not prove that Polish is the best language for prompting.

I also use deterministic tools for simple tasks. LanguageTool can help identify language errors, a JSON Schema validator checks structure, and Python or ERP software performs calculations. Not every operation requires an LLM to generate text.

## FinOps – tokens and the real cost of AI

A token is not a word. The same text can contain different numbers of tokens depending on the tokenizer. In one measurement, Polish text used approximately 1.5 times as many tokens as its English equivalent in the models tested, whereas the Bielik tokenizer showed the opposite relationship. I do not treat any multiplier as a constant for all documents.

I calculate API costs separately for input, output, caching, tools and reasoning. Hidden reasoning tokens may be billed as output, depending on the provider. I account for retries, errors and integration costs.

Example calculator using illustrative rates, not a current pricing schedule:

```python
def api_cost(requests, input_tokens, output_tokens, input_price,
             output_price, reasoning_tokens=0, fx=4.0):
    usd = requests * (input_tokens * input_price +
          (output_tokens + reasoning_tokens) * output_price) / 1_000_000
    return usd, usd * fx

base = api_cost(300_000, 1000, 500, 2, 10)
reasoning = api_cost(300_000, 1000, 500, 2, 10, 5000)
assert base[0] == 2100
assert reasoning[0] == 17100
print(base, reasoning)
```

In this example, an additional 5,000 reasoning tokens per request increases the monthly cost from USD 2,100 to USD 17,100. That is approximately 8.14 times as much. This does not mean that every reasoning mode generates that many tokens.

### Caching, batching and routing

Prompt caching allows a recurring prefix of instructions or documents to be reused. I check minimum length, cache lifetime, write costs and read costs. Caching should not result in mixing data from different customers or retaining outdated instructions.

A batch API can reduce the cost of tasks that do not require an immediate response. Routing allows classification to be assigned to a small model and more difficult analysis to a larger one. A cascade invokes another model when the previous one fails validation. Every fallback must respect data classification.

An API gateway, such as LiteLLM, can centralize keys, budgets, metrics and provider selection. However, the gateway itself is a critical component that requires updates and access control. An external aggregator also changes the list of entities processing the data.

### LLMjacking and spending controls

A compromised API key allows an unauthorized party to generate costs at the organization's expense. I store keys in a secrets vault, separate them by service and environment, rotate them, and monitor unusual usage volumes and regions.

A budget alert reports that a threshold has been exceeded. A hard limit is intended to stop further calls. I do not assume that configuring a budget automatically means requests will be blocked. I test gateway behavior when the limit is exceeded, the billing database is unavailable or the provider returns an error.

## TCO – the cost of the entire solution, not just the model

`TCO = purchase + deployment + licenses + inference + energy + maintenance + servicing + replacements`

In one illustrative scenario involving the extraction of 1,600 invoices per month, the estimated 36-month cost was approximately PLN 18,000 for an EU batch API, PLN 50,000 for an owned PC with a 16 GB GPU, and PLN 167,000 for an expensive integrator proposal. This is a historical costing scenario dated November 23, 2026, not a market quotation. The differences primarily reflect labor, acquisition and servicing costs.

Practical extension: my own calculation of three alternatives using illustrative assumptions (net amounts in PLN).

```python
def tco(initial, monthly, months=36):
    return initial + monthly * months

variants = {
    "SaaS": (2000, 900),
    "API": (8000, 100 + 4 * 150),
    "Local": (12000, 70 + 6 * 150 + 200),
}
for name, (initial, monthly) in variants.items():
    print(name, tco(initial, monthly))
```

Before making a decision, I examine scenarios involving increased volume, higher token prices, hardware replacement and greater administrator workload. I compare the cost of one correctly completed task rather than the cost of a request alone. SaaS without suitable automation is not a full replacement for an API in a batch process.

## Vendor lock-in and exit strategy

A model may be retired, an endpoint changed or a rate increased. Local deployments also have dependencies: CUDA, a particular runtime, configuration formats, hardware availability and the knowledge of a single person.

I design an adapter layer, store prompts and configurations in a repository, maintain an independent test suite and prepare a data export plan. A common API format and MCP can facilitate integrations, but they do not eliminate functional differences between providers.

In the contract, I check model retirement policies, change notifications, retention, price increases, export, data deletion and migration support. The contingency plan also includes a manual way to perform the process if no permitted model is available.

## Mini-lab – choosing an architecture for a document-processing workflow

The following exercise is a standalone practical extension. I choose a fictional invoice extraction process. I do not need real customer data.

1. I prepare 20 synthetic documents with different date formats, currencies, values and missing fields.
2. I define the expected JSON and reference values.
3. I run a small instruct model locally, recording the model, quantization and context length.
4. I compare it with a larger model in an approved test environment using the same data.
5. I measure field accuracy, format correctness, TTFT, total time and memory usage.
6. I test missing data, contradictory amounts and a document containing an instruction directed at the model.
7. I prepare a decision matrix and calculate TCO over 36 months.

Example output format:

```json
{
  "invoice_number": "TEST-001",
  "currency": "PLN",
  "gross_total": "1230.00",
  "due_date": null
}
```

I represent a missing payment deadline as null instead of allowing the model to guess it. The output goes to a validator and an employee, not directly into the accounting system.

### Decision matrix

Scores range from 1 to 5, and the weights add up to 100%. Example matrix for a confidential process, assuming that all alternatives being scored have already passed the security gate:

| Criterion                | Weight | SaaS |  API | Local | Hybrid |
| ------------------------ | -----: | ---: | ---: | ----: | -----: |
| Data protection          |    25% |    2 |    4 |     5 |      5 |
| Quality                  |    20% |    3 |    5 |     3 |      5 |
| TCO                      |    15% |    2 |    5 |     3 |      4 |
| Integration              |    10% |    1 |    5 |     4 |      5 |
| Maintenance              |    10% |    5 |    4 |     2 |      3 |
| Portability              |    10% |    2 |    3 |     5 |      4 |
| Availability and latency |     5% |    4 |    4 |     4 |      5 |
| Deployment time          |     5% |    5 |    4 |     2 |      3 |
| Weighted score           |   100% | 2.65 | 4.35 |  3.70 |   4.45 |

A weighted score does not override restrictions on data transfers. For restricted data, I reject any alternative that violates policy regardless of its score. Hybrid architecture wins in this particular example, but it is not the automatic choice for every organization.

## Fix – how I evaluate an AI server proposal

| Integrator's claim                                                 | What I verify                                   |
| ------------------------------------------------------------------ | ----------------------------------------------- |
| AI is free after purchase                                          | Energy, servicing, updates, staff               |
| The model has 47B parameters, so it performs like the best chatbot | Tests on my own data and the license            |
| 120 tokens/s for everyone                                          | Concurrency and the model used in the benchmark |
| Q2 quantization saves memory                                       | Task quality and stability                      |
| Complete privacy                                                   | Egress, logs, backups, permissions              |
| Passwordless access makes work easier                              | Segmentation and authentication                 |

Before accepting a deployment, I require a reproducible benchmark, operational documentation, a recovery test and the ability to disable the service. I do not pay for a parameter count on paper, but for the ability to execute a specific process securely.

## Lessons learned

The largest model does not always offer the best quality-to-cost ratio. Local deployment does not automatically mean privacy. Open weights do not mean unrestricted licensing. High throughput in a single session does not prove that a system can serve an entire organization. The cheapest inference may become the most expensive architecture once I account for labor and correcting errors.

## Mini-checklist – before deployment

- [ ] I have defined the process and its owner.
- [ ] I have established the data classification and permitted channels.
- [ ] I have distinguished the model, product, API and interface.
- [ ] I have checked the license of the specific model version.
- [ ] I have verified artifact provenance and revision.
- [ ] I have tested at least 20 representative cases.
- [ ] I have checked factual accuracy and Polish-language quality.
- [ ] I validate formats and values independently of the model.
- [ ] I have checked weight memory, KV cache and overhead.
- [ ] I have measured prefill, decode and TTFT.
- [ ] I have tested concurrency.
- [ ] I have restricted listening interfaces and API access.
- [ ] I have enabled authentication and segmentation.
- [ ] I have verified outbound traffic and cloud features.
- [ ] I have established log retention and backup protection.
- [ ] I have verified provider terms and subprocessors.
- [ ] I store keys outside the codebase.
- [ ] I have tested hard spending limits.
- [ ] I have measured token counts on my own texts.
- [ ] I have calculated TCO over 36 months.
- [ ] I have accounted for downtime and maintenance costs.
- [ ] Fallback does not violate data classification.
- [ ] I have independent regression tests.
- [ ] I have a migration plan and a manual fallback procedure.
- [ ] I know who updates the solution and when to disable it.

## Further reading

- Ollama documentation: https://docs.ollama.com/
- LM Studio: https://lmstudio.ai/docs
- llama.cpp: https://github.com/ggml-org/llama.cpp
- vLLM: https://docs.vllm.ai/
- Open WebUI: https://docs.openwebui.com/
- LiteLLM: https://docs.litellm.ai/
- Hugging Face: https://huggingface.co/docs
- Open Source AI Definition: https://opensource.org/ai
- Small Language Models are the Future of Agentic AI: https://arxiv.org/abs/2506.02153
- OneRuler: https://arxiv.org/abs/2503.01996

The reported experimental results are historical measurements from specific configurations in November 2026. The calculation examples and mini-lab are educational. Current pricing, licenses, model identifiers and legal terms must be confirmed before deployment.

> A good AI system is not one that runs the largest model. It is one that performs the right task, on the right data, at a predictable cost and under human control.
