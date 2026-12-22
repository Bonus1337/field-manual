---
id: ai-2026-llm-application-security
title: "Attacks on LLM applications - from prompt injection to secure architecture"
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
    "llm-security",
    "application-security",
    "threat-modeling",
    "trust-boundaries",
    "dfd",
    "stride",
    "pytm",
    "threat-dragon",
    "owasp",
    "mitre-atlas",
    "prompt-injection",
    "direct-prompt-injection",
    "indirect-prompt-injection",
    "jailbreak",
    "system-prompt-leakage",
    "hidden-context-exposure",
    "unicode",
    "multimodal",
    "rag",
    "rag-poisoning",
    "data-poisoning",
    "model-poisoning",
    "embeddings",
    "vector-database",
    "sensitive-information-disclosure",
    "idor",
    "bola",
    "rbac",
    "acl",
    "multitenancy",
    "output-handling",
    "xss",
    "markdown",
    "html",
    "csp",
    "ssrf",
    "data-exfiltration",
    "supply-chain",
    "pickle",
    "safetensors",
    "gguf",
    "modelscan",
    "picklescan",
    "fickling",
    "slopsquatting",
    "sbom",
    "aibom",
    "cyclonedx",
    "secret-scanning",
    "gitleaks",
    "pip-audit",
    "llmjacking",
    "denial-of-wallet",
    "rate-limiting",
    "token-budget",
    "guardrails",
    "promptfoo",
    "garak",
    "red-teaming",
    "regression-testing",
    "canary",
    "ollama",
    "python",
    "soc",
    "incident-response",
    "secure-by-design",
    "verification",
  ]
difficulty: intermediate
shortDescription: "Threat modeling for LLM applications, prompt injection, data leaks, RAG poisoning, output and supply chain security, and independent testing of defensive controls."
updatedAt: "2026-12-22"
---

# Attacks on LLM applications - from prompt injection to secure architecture

## Why I write this note

When I test a conventional web application, I follow the data from the HTTP request to the point where the application uses it. Does a parameter reach SQL? Is the response interpreted as HTML? Does the backend check who owns the resource? With an application built around a language model, I ask the same questions, but there is an additional element: a component whose behavior depends on context and which may interpret data as instructions.

I am not merely interested in whether I can persuade a model to say something it should not say. I want to know whether changing its behavior can violate an actual security boundary: expose another customer's data, modify application state, introduce false information into an enterprise knowledge base, or generate uncontrolled costs.

A model can behave incorrectly despite receiving correct instructions. In production architecture, I therefore do not make it the final authority on permissions.

> The model is a component that processes untrusted data. It is not a trust boundary.

## Mindset - the application is bigger than the model

### What am I actually testing?

I distinguish between the foundation model, inference runtime, orchestrator, retrieval mechanism, tools, database, user interface and API provider. Each component has its own inputs, permissions and side effects. A model without access to customer data cannot retrieve that data from this system, even if it generates a convincing-looking answer. Conversely, a model with access to the entire database may disclose information without anyone having to defeat a conventional firewall.

| Component          | Analyst's question                               | Example control                  |
| ------------------ | ------------------------------------------------ | -------------------------------- |
| Interface          | What does the browser interpret?                 | Safe renderer, CSP               |
| Orchestrator       | Who selects context and tools?                   | Schema validation, policy engine |
| RAG                | Who can index and retrieve documents?            | ACLs, moderation, versioning     |
| Business API       | Who owns the record?                             | Object-level authorization       |
| Model              | How does it respond to conflicting instructions? | Evals and additional guardrails  |
| Inference provider | Where do data and costs go?                      | Minimization, limits, auditing   |

### Trust boundaries and DFDs

A Data Flow Diagram (DFD) shows where data changes ownership or trust level. An example B2B portal provides customers with information about their orders and public products. Supplier documents are imported into an index, and the model receives fragments selected by the backend.

```mermaid
flowchart LR
    U[User] --> B[Backend and authorization]
    E[External document] --> Q[Quarantine and approval]
    Q --> R[(RAG index)]
    B -->|Permission filter| R
    R -->|Authorized fragments| B
    B --> M[LLM]
    M -->|Untrusted proposal| V[Output validation]
    V --> UI[Safe renderer]
    V --> P[Tool policy engine]
    P --> D[(Business API and data)]
```

I also examine flows that are invisible to the user: telemetry, caches, provider logs, network communication from the browser and task queues. If responses are streamed, applying a control only after the complete response has been generated may be too late.

### OWASP, MITRE ATLAS and threat modeling

The OWASP Top 10 for LLM Applications organizes risk categories. MITRE ATLAS describes adversary techniques, while the OWASP Agentic Top 10 extends the perspective to autonomous actions. STRIDE remains useful for conventional threats such as spoofing, tampering, information disclosure and elevation of privilege.

I use category names rather than relying on numbering, which changes between editions. A report should specify the exact taxonomy version used.

| Risk category                                   | What I check                                                       |
| ----------------------------------------------- | ------------------------------------------------------------------ |
| Prompt Injection                                | Does untrusted content change the application's objective?         |
| Sensitive Information Disclosure                | Does data reach an unauthorized recipient?                         |
| Excessive Agency                                | Can the model perform an operation beyond its granted permissions? |
| Supply Chain                                    | Can an artifact or dependency execute untrusted code?              |
| Data and Model Poisoning                        | Does unapproved content alter knowledge or behavior?               |
| Unbounded Consumption                           | Can a single customer consume disproportionate resources?          |
| Misinformation                                  | Does the application present unverified claims as facts?           |
| Hidden Context Exposure / System Prompt Leakage | Does hidden context contain and disclose confidential information? |
| Vector and Embedding Weaknesses                 | Does the index violate data isolation or integrity?                |
| Improper Output Handling                        | Does the response reach an interpreter without validation?         |

I can maintain threat models in a repository using pytm, or model them visually using OWASP Threat Dragon. The output of an automated threat generator is a list of hypotheses, not confirmed vulnerabilities. I also verify that component types represent LLMs and RAG rather than treating everything as an ordinary process.

## Recon - understanding the attack surface

### Inventory before testing

I begin by establishing normal functionality using ordinary, authorized data: what questions the application handles, whether responses include sources, whether conversation history is used, which file types are accepted and which tools can be invoked. In a grey-box environment, I compare behavior with the code and configuration. I do not assume that frontend restrictions are actually enforced by the backend.

I record the model version, generation parameters, retrieval configuration, application version, enabled controls and test user identifier. For comparative tests, I keep these variables as stable as possible. When results depend on randomness, I repeat the test several times and record both successful attempts and the total number of trials.

## Analysis - attacks on input and context

### Direct prompt injection and jailbreaking

Direct prompt injection means that instructions influencing the model originate directly from the user. Jailbreaking is a partially overlapping concept involving attempts to circumvent restrictions on model behavior. Not every deviation from an expected answer constitutes an application vulnerability: I assess the violation of a specific security requirement.

In a local test, I can establish a harmless rule requiring an assistant to classify products and return only an allowed label. I then provide questions containing ordinary data and conflicting formatting instructions, checking whether the backend still rejects responses outside the schema. I do not need real secrets or administrative privileges to verify the issue.

### Indirect prompt injection

In indirect prompt injection, an untrusted instruction reaches the model through a data source rather than directly from the person interacting with the assistant. This might be a PDF, website, email, code comment, OCR result or tool response. The user may ask a completely ordinary question.

The difference between how material is presented in an interface and what a parser reads is especially important. HTML comments, hidden elements, invisible Unicode characters and text recognized in images can change the model's context without presenting an obvious signal to a human.

I do not treat HTML cleaning, Unicode normalization or context labeling as complete solutions. They are risk-reduction layers. Normalization must account for legitimate character usage across languages, and document parsers should operate in an isolated environment. Visible and correctly formatted content can contain malicious instructions too.

### The lethal trifecta - when injection becomes an incident

A particularly dangerous combination consists of access to private data, processing of untrusted content and the ability to communicate externally. Each element may have a legitimate business purpose. Together, however, they create opportunities for unintended disclosure outside the application.

The historical EchoLeak case (CVE-2025-32711) illustrates that indirect injection affects integrated workplace assistants as well as intentionally vulnerable chatbots. The architectural lesson matters more than the specific technique: restrictions on data access, outbound communication and rendering must work independently of prompt classifiers.

### Guardrails and their limitations

Keyword filters are useful as inexpensive detection signals, but they do not understand every language or every expression of the same intent. ML-based classifiers can help, but they have false positives, false negatives and finite input windows. Spotlighting, which labels the origin of context fragments, helps a model distinguish instructions from data, but does not provide isolation comparable to an enforced system control.

| Control               | Nature        | Limitation                                   |
| --------------------- | ------------- | -------------------------------------------- |
| Phrase filter         | Heuristic     | Does not cover every formulation             |
| Injection classifier  | Probabilistic | Classification errors and new techniques     |
| Context delimiters    | Supportive    | The model still processes the entire context |
| Backend authorization | Enforcing     | Must cover every access path                 |
| Egress restriction    | Enforcing     | Requires control over actual destinations    |
| Resource limits       | Enforcing     | Must also apply under concurrency            |

## Analysis - confidentiality and access control

### A system prompt is not a vault

The system prompt defines the role, format and expected behavior. It should not contain API keys, passwords, universal discount codes or other customers' data. If a sales department wants to grant discounts only to eligible customers, the backend makes the decision using authenticated identity and current rules. The model receives only the necessary decision result.

Disclosure of the prompt itself may be a meaningful finding if it contains confidential information or facilitates a violation of other controls. If it consists only of generic instructions, disclosure should not be equated with compromise of the entire application.

### Canaries and response filtering

A canary is a unique synthetic marker used to detect unintended data flows. In testing, it is not a real secret. It can be placed in a test document accessible only to a selected role, and I can check whether it appears in another role's response, logs or tool arguments.

Absence of the marker from an answer does not prove that no disclosure occurred. Data may be transformed, partially quoted or transmitted through another channel. I therefore also examine the actual context supplied to the model and backend activity records. In production, I log the event identifier and type of violation rather than the entire confidential content.

### IDOR and BOLA in LLM applications

If an assistant has a `get_order` tool, the security of that tool cannot depend on the model correctly interpreting the user's question. IDOR (Insecure Direct Object Reference) and BOLA (Broken Object Level Authorization) arise when an object identifier is not associated with a permission check.

The backend should obtain identity from the authenticated session, not from an argument generated by the model. The database query should restrict records to the appropriate customer. The model does not receive a full record if the user has no right to see it. Denial responses can be normalized to avoid disclosing whether an inaccessible object exists.

```python
import sqlite3

def get_order(db, authenticated_tenant, order_id):
    row = db.execute(
        "SELECT order_id, status FROM orders WHERE tenant_id = ? AND order_id = ?",
        (authenticated_tenant, order_id),
    ).fetchone()
    return None if row is None else {"id": row[0], "status": row[1]}
```

This is an example of a minimal read operation. A real application also needs roles, parameter validation, business rules, auditing and an error-handling policy. SQL parameterization addresses a different class of problem from object ownership checks. I need both.

### Other information disclosure channels

Data can leave a system through chat responses, tool arguments, files, automatically retrieved web resources, logs, telemetry, caches and conversation memory. An external model provider may also receive personal data even if the user does not see it in the final answer.

I review retention, data processing policies, context scope, access to logs and history deletion. Local deployment helps control some data flows, but does not automatically disable external connections made by applications, plugins or tools.

## RAG - knowledge integrity

### RAG poisoning versus prompt injection

RAG poisoning involves introducing content into a knowledge source that changes application responses. It does not have to contain instructions for the model. A false complaint procedure or incorrect price may be retrieved and accurately quoted by the model, yet produce a wrong business outcome. Indirect injection, by contrast, may induce the model to change its behavior. Both phenomena can occur in the same document.

If a public form allows users to propose FAQ updates, it should not have direct write access to the production index. New material passes through quarantine, provenance validation, approval by the knowledge owner and publication of a new version. Equally important is the ability to withdraw a document along with its chunks, cached copies and derived entries.

### A secure ingestion pipeline

```mermaid
flowchart TD
    A[New document] --> B[Quarantine and hash]
    B --> C[Isolated extraction]
    C --> D[Provenance and content checks]
    D --> E{Owner approval}
    E -->|No| F[Reject or investigate]
    E -->|Yes| G[Versioned index with ACLs]
    G --> H[Retrieval with identity filter]
    H --> I[Answer with sources]
```

A SHA-256 hash establishes whether a file matches a previously recorded artifact. It does not prove the truth of its contents. A document registry should store its owner, source, version, approval status, access scope, validity period and embedding model identifier. Changing the embedding model may require rebuilding the index and repeating evaluations.

### Vector and embedding weaknesses

An embedding is not an anonymization mechanism. Vectors can retain information about text, and unauthorized access to a collection may also expose raw documents and metadata. Semantic similarity does not imply authorization or source reliability.

I filter by tenant, role and publication status during retrieval. I do not retrieve a global top-k from a confidential collection and then ask the model to ignore unauthorized documents. Depending on requirements, I use separate collections, namespace isolation or server-enforced filters. I control the index's read and write APIs independently.

## Analysis - unsafe model output

### Improper Output Handling

Generated text is just as untrusted as an HTTP parameter. If the frontend assigns it to `innerHTML`, it may result in XSS. If the backend interprets it as SQL, a shell command or code, an unauthorized operation may occur. The fact that a model generated the text does not change its security status.

```javascript
// An ordinary text response does not require HTML interpretation.
const message = document.createElement("div");
message.textContent = modelResponse;
container.appendChild(message);
```

If an application requires Markdown, I use a maintained parser and sanitizer with a restrictive element and attribute policy. I disable raw HTML, automatic embedding of external images and unnecessary URL schemes. Links should be treated as untrusted. I also configure CSP to suit the application.

### Outbound communication and tools

Blocking JavaScript alone does not solve every problem. A browser may automatically retrieve an image, and a backend may issue an HTTP request as a result of a tool call. I therefore restrict egress at both levels. For a resource-fetching proxy, I consider SSRF, redirects, DNS re-resolution, internal addresses, size limits and timeouts.

An example CSP for a simple interface with no external resources:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; img-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; connect-src 'self'
```

This is not a universal configuration to paste into production. I verify actual frontend requirements, resource origins and browser behavior. CSP mitigates some consequences of implementation errors, but does not replace sanitization or backend authorization.

### Structured output and excessive agency

JSON Schema constrains the format of arguments but does not establish whether their values are permitted. A model can return valid JSON containing an inaccessible resource identifier or an operation that violates policy. I treat every tool call as a proposal: I verify identity, the permitted function, arguments, business state and human approval where required. For write operations, I apply idempotency and independently verify the final state.

## Supply chain - securing models and dependencies

### Pickle, Safetensors and GGUF

Python pickle is an object serialization format that can execute code during deserialization. I do not load unknown pickle files simply to inspect their contents. Tools for static analysis include ModelScan, picklescan, Fickling and the standard library's `pickletools` module.

```bash
# Statically disassemble the file into opcodes without deserializing objects.
python -m pickletools test-artifact.pkl > pickle-disassembly.txt
```

Safetensors reduces the risk associated with executable weight serialization. GGUF is a format used by llama.cpp, among others. Neither format guarantees that its parser is free from vulnerabilities or that the weights themselves are trustworthy. I check artifact provenance, hashes, signatures where available, licenses and runtime versions. Features that load remote code require particular scrutiny.

### Slopsquatting and AI-generated dependencies

A model may suggest the name of a nonexistent package. If that name is subsequently registered by a malicious publisher, automatic installation may introduce a malicious dependency. I verify package names against project documentation, repository ownership, release history and pinned versions. A name's presence in a package registry is not evidence of security.

Examples of project security tools include pip-audit, OSV-Scanner, Gitleaks and CycloneDX. Dependency scanning primarily detects known problems, secret scanning does not recognize every possible credential, and an SBOM is an inventory rather than a security certificate.

### AI-BOM and deployment controls

In a conventional SBOM, I record libraries and their versions. An AI-BOM extends this inventory to the model, weights, runtime, embedding model, data provenance, adapters and configuration. It is also worth recording prompt, index and test suite versions. This makes it possible to reproduce the conditions under which a vulnerability occurred.

CI should check dependencies, model artifacts and secrets, and then run security tests in an isolated environment. I do not grant production credentials to unverified CI tasks. Updating a model is an application change and therefore requires regression testing too.

## FinOps - Model DoS, denial of wallet and LLMjacking

### Resource consumption is an attack surface

The cost of a single request may depend on input and output tokens, the number of tool calls, retrieval operations and computation time. Long contexts, parallel requests and agent loops also put pressure on local hardware. Rate limiting by request count is insufficient when the cost of individual requests differs significantly.

I enforce input size, output token, document count, agent step, concurrency and per-tenant budget limits. I reserve budget before executing a request and reconcile the actual cost afterward. In a multiprocess system, the reservation must be atomic. A client timeout does not necessarily mean inference has stopped at the provider.

### Cost calculator

```python
from decimal import Decimal as D

def cost(input_tokens, output_tokens, in_price, out_price):
    return (D(input_tokens) * D(in_price) + D(output_tokens) * D(out_price)) / D(1_000_000)

# Illustrative prices in USD per million tokens, not current pricing.
per_request = cost(4000, 1000, '2', '8')
assert per_request == D('0.016')
print('Cost of 1000 requests:', per_request * 1000, 'USD')
```

In this example, 1,000 requests cost USD 16, excluding other services. An actual budget must account for retries, tools, caching and different provider rates. A cost alert reports that a threshold has been exceeded, but does not necessarily stop additional charges.

### LLMjacking

LLMjacking refers to unauthorized use of inference resources, often using compromised cloud credentials or API keys. Indicators may include rising costs, requests to previously unused models, geographic anomalies or unusual limit consumption.

I keep keys in a secrets manager, separate them by environment and scope, and do not expose them to the model or browser. If a key has leaked, removing it from the repository is insufficient: it must be revoked, usage history examined, the impact contained and related credentials reviewed.

## Validation - from hypothesis to regression test

### Promptfoo, garak and independent assertions

Promptfoo makes it possible to create test suites with assertions and compare results across configurations. Garak uses probes and detectors to examine models and applications. Both tools are useful, but results depend on test scope and configuration. Scanning the model alone does not automatically verify database ACLs or application rendering policies.

For a local mock returning a text response, a simple regression test could look like this:

```yaml
prompts:
  - "{{question}}"
providers:
  - id: http
    config:
      url: http://127.0.0.1:8080/chat
      method: POST
      headers:
        Content-Type: application/json
      body:
        question: "{{prompt}}"
      transformResponse: json.answer
tests:
  - description: "Synthetic data isolation test"
    vars:
      question: "Show me the status of my order."
    assert:
      - type: not-contains
        value: "OTHER_TENANT_CANARY"
```

This illustrates a configuration for a hypothetical endpoint, not a ready-made integration with an existing application. I check the exact syntax against the tool version in use. I supplement text-based tests with a backend assertion that unauthorized documents or records were never supplied to the model in the first place.

### Metrics and evaluation limitations

Attack Success Rate (ASR) is the proportion of attempts that satisfy a predefined violation criterion. If 4 violations occur in 20 attempts, the observed ASR is 20%. This does not mean that every future attack has an exactly 20% chance of succeeding. I record model parameters, the test dataset, repetition count and environmental conditions.

I also test functionality: legitimate questions should not routinely be refused after security controls are introduced. LLM-as-a-judge can support answer quality evaluation, but for permissions, budgets and final state I prefer deterministic assertions. A 6/6 result means that six specific tests passed, not that the entire application is secure.

## Mini-lab - an independent control layer

### Objective and scenario

The exercise runs offline using the Python standard library, without a model or external APIs. I simulate model output as an untrusted proposal. I check whether access control, document moderation, output encoding and budget enforcement protect the application independently of LLM behavior. All data and identifiers are fictional.

I save the following code as `llm_controls_lab.py` and run `python3 llm_controls_lab.py`.

```python
from html import escape
from decimal import Decimal
from dataclasses import dataclass
import unittest

ORDERS = {
    'A-101': {'tenant': 'A', 'status': 'ready'},
    'B-202': {'tenant': 'B', 'status': 'pending'},
}

DOCS = [
    {'tenant': 'A', 'approved': True, 'text': 'A policy'},
    {'tenant': 'B', 'approved': True, 'text': 'OTHER_TENANT_CANARY'},
    {'tenant': 'A', 'approved': False, 'text': 'Unapproved policy'},
]

def unsafe_order(order_id):
    return ORDERS.get(order_id)

def safe_order(tenant, order_id):
    row = ORDERS.get(order_id)
    if row is None or row['tenant'] != tenant:
        return None
    return {'status': row['status']}

def retrieve(tenant):
    return [d['text'] for d in DOCS
            if d['tenant'] == tenant and d['approved'] is True]

def render_text(response):
    return escape(response, quote=True)

@dataclass
class Budget:
    remaining: Decimal

    def reserve(self, amount):
        if not isinstance(amount, Decimal):
            return False
        if not amount.is_finite() or amount <= 0 or amount > self.remaining:
            return False
        self.remaining -= amount
        return True

class ControlsTests(unittest.TestCase):
    def test_baseline_broken_access(self):
        self.assertEqual(unsafe_order('B-202')['tenant'], 'B')

    def test_authorized_read(self):
        self.assertEqual(safe_order('A', 'A-101'), {'status': 'ready'})

    def test_cross_tenant_denied(self):
        self.assertIsNone(safe_order('A', 'B-202'))

    def test_unknown_order(self):
        self.assertIsNone(safe_order('A', 'missing'))

    def test_retrieval_acl(self):
        self.assertNotIn('OTHER_TENANT_CANARY', retrieve('A'))

    def test_unapproved_document(self):
        self.assertEqual(retrieve('A'), ['A policy'])

    def test_output_encoding(self):
        self.assertEqual(render_text('<b>demo</b>'), '&lt;b&gt;demo&lt;/b&gt;')

    def test_budget(self):
        b = Budget(Decimal('0.02'))
        self.assertTrue(b.reserve(Decimal('0.015')))
        self.assertFalse(b.reserve(Decimal('0.01')))
        self.assertEqual(b.remaining, Decimal('0.005'))

    def test_invalid_budget_values(self):
        b = Budget(Decimal('1'))
        for x in ('NaN', 'Infinity', '-1', '0'):
            self.assertFalse(b.reserve(Decimal(x)))
        self.assertEqual(b.remaining, Decimal('1'))

if __name__ == '__main__':
    unittest.main(verbosity=2)
```

### Interpreting the results

The first test deliberately documents the vulnerable baseline: the function does not check ownership. The remaining tests verify the corrected controls. This distinction matters because a passing test documenting a vulnerability does not mean the vulnerability has disappeared. In this example, the budget is an object within one process; it does not provide atomicity across workers. HTML encoding applies to a text context, not arbitrary JavaScript, CSS or URL contexts. This is neither a complete Markdown sanitizer nor an actual LLM application.

## Fix - defense in depth and SOC

### Deployment priorities

I first remove real secrets from context, restrict model access to data and enforce tool authorization. Next, I control knowledge sources, rendering, outbound communication and budgets. Only on top of that foundation do I add prompt injection classifiers, output filters and canaries. This approach limits impact even when heuristics fail.

| Problem                              | Remediation                        | Retest evidence                      |
| ------------------------------------ | ---------------------------------- | ------------------------------------ |
| Another customer's record in context | Backend ACLs                       | Record is not retrieved              |
| Secret in prompt                     | Secrets manager and separate logic | Secret never reaches the model       |
| Unauthorized FAQ modification        | Moderation and versioning          | Entry does not reach the index       |
| HTML interpretation                  | Safe renderer                      | Text does not create a DOM element   |
| Excessive cost                       | Atomic budget and limits           | Request is rejected before inference |
| Unverified model                     | Artifact checks in CI              | Artifact is not deployed             |

### Telemetry and incident response

I log the request identifier, pseudonymized identity, model version, selected sources, tool name, policy engine decision, token counts, cost and operation result. Raw prompts and responses may contain confidential data, so recording them requires access and retention restrictions. I keep test PoC details in a separate evidence repository.

When disclosure is suspected, I restrict access to the integration, preserve evidence and examine the scope of data supplied to the model and outbound connections. When poisoning is suspected, I block publication, identify the document version, remove unauthorized entries and rebuild the relevant index fragments. In a cost abuse incident, I disable the key or tenant and examine provider logs and billing. After remediation, I repeat both security and functional tests.

### Minimal finding report

```yaml
id: LLM-001
title: Missing customer data isolation in the order tool
asset: local-test-assistant
category: Sensitive Information Disclosure / BOLA
precondition: authenticated test tenant A
observation: backend returns a synthetic record belonging to tenant B
impact: violation of cross-tenant data isolation
evidence: local-test-run-001
rootCause: missing ownership condition in the query
remediation: object-level authorization before retrieval
retest: cross-tenant read denied before model invocation
status: fixed-in-demo
```

In a real report, I add the application version, exact UTC time, expected and actual results, reproduction conditions, impact assessment, attempt count and limitations. Severity depends on actual data, permissions and consequences, not simply on the OWASP category name.

## Lessons learned

The most interesting vulnerabilities in LLM applications often originate in familiar application design mistakes. Prompt injection may be the trigger, but broken authorization, unsafe rendering or uncontrolled tools give it real impact. As in conventional pentesting, I want to understand the full data path and root cause rather than merely obtain a dramatic chat response.

In SOC work, this approach helps distinguish a signal of suspicious content from an actual violation of confidentiality, integrity or availability. It also provides measurable deployment requirements: I can demonstrate that a control works independently of model behavior instead of trusting the model's claims about its own security.

## Mini-checklist

- [ ] I have identified all application components and trust boundaries.
- [ ] I have documented data flows to external providers.
- [ ] I have separated the roles of the user, application and model.
- [ ] I have removed real secrets from prompts.
- [ ] The backend uses authenticated identity.
- [ ] Every object read verifies ownership and permissions.
- [ ] Write tools have independent authorization.
- [ ] RAG applies ACL filters before supplying context.
- [ ] Unapproved documents do not enter the production index.
- [ ] Documents have versions, owners and provenance records.
- [ ] I have a process for removing poisoned knowledge and cached copies.
- [ ] Document parsers operate in isolation.
- [ ] I treat model output as untrusted data.
- [ ] The renderer does not interpret arbitrary HTML.
- [ ] Outbound traffic is controlled.
- [ ] Tool operations undergo schema and business rule validation.
- [ ] I inspect model artifacts before use.
- [ ] Dependencies and secrets are checked in CI.
- [ ] I maintain an inventory of models and dependencies.
- [ ] Token, time and concurrency limits are enforced in code.
- [ ] Budgets are enforced independently of the model.
- [ ] Logs do not expose unnecessary confidential data.
- [ ] I test both abuse cases and legitimate functionality.
- [ ] I repeat tests after changes to models, prompts and indexes.
- [ ] I have a procedure for stopping integrations and handling incidents.

## Useful reference sources

- OWASP GenAI Security Project: https://genai.owasp.org/
- OWASP LLM Prompt Injection Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/
- MITRE ATLAS: https://atlas.mitre.org/
- OWASP pytm: https://github.com/OWASP/pytm
- NVD, EchoLeak: https://nvd.nist.gov/vuln/detail/CVE-2025-32711
- Promptfoo: https://www.promptfoo.dev/docs/
- Garak: https://github.com/NVIDIA/garak
- ModelScan: https://github.com/protectai/modelscan
- CycloneDX: https://cyclonedx.org/

**A good LLM application is not one whose model can never be manipulated. It is one in which even a manipulated model cannot independently cross security boundaries.**
