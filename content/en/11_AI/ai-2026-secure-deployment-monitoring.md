---
id: ai-2026-secure-deployment-monitoring
title: "Secure AI deployment – from model to monitored production"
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
    "ai-security",
    "ai-governance",
    "secure-by-design",
    "deployment",
    "ai-gateway",
    "litellm",
    "ollama",
    "docker",
    "shadow-ai",
    "asset-inventory",
    "vendor-risk",
    "risk-management",
    "aibom",
    "sbom",
    "cyclonedx",
    "supply-chain",
    "trivy",
    "modelscan",
    "safetensors",
    "sha256",
    "provenance",
    "dlp",
    "casb",
    "presidio",
    "pii",
    "guardrails",
    "prompt-injection",
    "least-privilege",
    "api-security",
    "secrets-management",
    "egress",
    "squid",
    "rate-limiting",
    "finops",
    "llmjacking",
    "denial-of-wallet",
    "opentelemetry",
    "phoenix",
    "observability",
    "siem",
    "soc",
    "kql",
    "incident-response",
    "digital-evidence",
    "evals",
    "promptfoo",
    "garak",
    "pyrit",
    "red-teaming",
    "regression-testing",
    "ci-cd",
    "versioning",
    "rollback",
    "rag",
    "data-poisoning",
    "owasp",
    "nist-ai-rmf",
    "iso-42001",
    "tabletop",
    "audit",
    "python",
    "release-gate",
  ]
difficulty: intermediate
shortDescription: "Practical AI deployment architecture: inventory, vendors, AI-BOM, gateway, DLP, monitoring, regression testing, versioning, incident response and evidence of control effectiveness."
updatedAt: "2026-12-24"
---

# Secure AI deployment – from model to monitored production

## Why I write this note

Running a local model takes very little time today. Connecting it to documents, a corporate messaging platform or a ticketing system is no longer particularly difficult either. The problem begins when a prototype becomes a service that other people depend on.

Imagine a customer service assistant. Initially, it answers questions about deliveries. Later, it gains access to orders and then to complaints. Each change looks innocent, but each increases our responsibility for data, availability, answer accuracy and the consequences of the operations performed.

From a SOC perspective, I want to know whether someone is using the application's key to generate costs. As a pentester, I want to verify that the assistant does not disclose other customers' data. From a risk management perspective, I need a system owner, an approval decision and evidence that the agreed safeguards actually work.

These three perspectives should not exist in isolation. Production AI security is a process that begins before model installation and continues until retirement.

> Knowing that an AI system works is not enough. I need to know which version it runs, who can use it, what it can do, how I will detect deviations and how I can stop the service without losing evidence.

## Mindset – security as a lifecycle

I separate the deployment decision, control enforcement and observation of control effectiveness. The inventory declares what is approved, the gateway enforces policy, and telemetry describes the actual state. Discrepancies between them are risk indicators.

```mermaid
flowchart TD
    A[Business need] --> B[Inventory and risk assessment]
    B --> C[Vendor assessment and AI-BOM]
    C --> D[Control configuration]
    D --> E[Testing and release decision]
    E --> F[Production and monitoring]
    F --> G{Change or incident?}
    G -->|Change| C
    G -->|Incident| H[Containment and evidence]
    H --> I[Recovery and retesting]
    I --> E
    G -->|Neither| F
```

Not every use case requires a dedicated AI security team. In a small organization, one person may be responsible for several stages, but the decision, owner and evidence must still be identifiable. Automating controls should reduce workload, not create another collection of documents with no practical purpose.

## Recon – architecture and trust boundaries

I begin with a data flow map. I want to understand where the model runs, who sends requests, where data is stored, which components have network access and where prompts and responses are recorded. Calling a solution local does not answer these questions.

```mermaid
flowchart LR
    A[Customer service application] --> G[AI Gateway]
    B[Automation] --> G
    G --> P[Input filter]
    P --> M[Local model or API]
    M --> O[Output filter]
    O --> G
    G --> T[Telemetry and SIEM]
    G --> R[Limits and budgets]
    A --> K[Authorized business APIs]
    M -. controlled egress .-> X[Proxy]
```

An AI gateway such as LiteLLM can standardize access to different models and assign separate keys to individual applications. However, it does not replace authorization for business resources. The order API must verify ownership of an order, not the model or the inference gateway.

An example stack includes Ollama as the model runtime, LiteLLM as the gateway, Presidio for personal data detection, PostgreSQL for gateway state, Phoenix for observability and Squid as a controlled network egress point. In larger organizations, existing SIEM, CASB and DLP systems may provide some of these capabilities.

On my lab workstation, I inspect exposed ports and the actual model state:

```bash
curl --fail --silent http://127.0.0.1:11434/api/tags | jq '.models[] | {name, digest, size}'
docker compose ps
```

The local Ollama API should not be accessible from the corporate network without appropriate controls. In Docker, I prefer not publishing the model's port at all if only the gateway needs it. Binding to loopback restricts access from other hosts but does not isolate other local processes. In production, I also need segmentation, authentication, TLS and verification of network rules from the perspective of an unauthorized client.

## AI inventory and Shadow AI detection

An inventory answers which systems are approved, rather than which AI products exist on the market. I distinguish four resource types: business systems, models, agents and data sources. Identifiers allow me to link an incident involving a particular key to the system owner and the approved model version.

```yaml
systems:
  - id: SYS-001
    name: Customer service assistant
    owner: Customer service manager
    status: approved
    purpose: Answering delivery questions
    models: [MOD-001]
    agents: []
    data_sources: [DATA-001]
    gateway_key_alias: bok-production
    data_classification: internal
    risk_assessment: RISK-001
    next_review: "2027-03-31"
models:
  - id: MOD-001
    name: model-bok
    version: approved-digest-placeholder
    provider_assessment: VENDOR-001
    status: approved
data_sources:
  - id: DATA-001
    owner: Customer service department
    classification: internal
    version: kb-release-2026-12
```

This is a fictional example record, not an actual approval decision. In a real inventory, the digest must have a valid format and identify the approved artifact, while the status must follow a documented assessment. JSON Schema can enforce required fields, permitted statuses and date formats (with format validation enabled). A separate test should check identifier uniqueness and the validity of relationships.

I compare the inventory against runtime model lists, gateway configuration, keys, proxy logs and endpoint application inventories. A new local model does not itself prove a data leak. It means that its owner, purpose and scope of use need to be established. Similarly, a connection to an AI service domain does not prove that a confidential document was transmitted.

I also reduce Shadow AI by providing an approved alternative. If employees have to bypass an inconvenient process to complete an ordinary task, blocking access alone does not solve the organizational problem.

## Vendor assessment and tool approval

I do not equate a vendor holding a certificate with every product it offers being secure. I assess the specific service, subscription plan, region, configuration and data types.

| Area          | What I want to establish                            | Evidence                         |
| ------------- | --------------------------------------------------- | -------------------------------- |
| Data          | What information leaves the organization?           | Data flow diagram, contract, DPA |
| Training      | Can customer content be used for training?          | Terms of the specific plan       |
| Retention     | How long are prompts, files and logs retained?      | Retention policy and exceptions  |
| Location      | Where do processing and transfers take place?       | Regions, transfer documentation  |
| Subprocessors | Who else receives the data?                         | Subprocessor list                |
| Security      | What is the scope of independent assessment?        | Certificate, audit report        |
| Incidents     | How does the vendor notify customers of breaches?   | Contractual terms and contacts   |
| Changes       | Can versions be pinned and the integration retired? | Changelog, EOL policy, exit plan |

Zero Data Retention does not necessarily cover every feature of a service. Not training on data does not mean that it is not stored. A processing region does not automatically settle every question about international transfers or administrative access.

My approval process moves from business need through data classification, vendor assessment, technical testing and a decision. Conditional approval has a defined scope, owner, expiration date and compensating controls. Only then do I configure the gateway key and available models. This ensures that an inventory entry has a technical consequence.

## AI-BOM – what I actually run

An SBOM (Software Bill of Materials) describes software components. An AI-BOM extends this picture to AI-specific elements: models, data sources, runtimes, inference configuration and service dependencies. CycloneDX supports descriptions of ML components and data and allows them to be combined with a traditional SBOM.

In practice, I record artifact provenance, version identifiers, digests, licenses, weight formats, quantization, model limitations and relationships with applications and knowledge sources. Recording a license does not replace an assessment of model and data usage terms. If the origin of some training data is unknown, I record that uncertainty rather than claiming completeness.

An example process for scanning an existing BOM and a model directory:

```bash
cyclonedx validate --input-file aibom.cdx.json
trivy sbom --format json --output vulnerabilities.json aibom.cdx.json
modelscan -p ./models
```

These are example commands for installed tools; syntax and format support must be adapted to the versions in use. I retain scan results together with the scanner version and vulnerability database date. I never treat a scan error as a clean result.

Trivy identifies known component vulnerabilities, but a malicious release may have no CVE. ModelScan analyzes supported formats without conventional weight loading, but it has limitations too. A pickle file can execute code during deserialization. I prefer data formats such as Safetensors when supported by the runtime, and I do not allow automatic execution of untrusted model code. A safer format does not guarantee benign model behavior or the absence of parser vulnerabilities.

I scan unknown artifacts in an environment without secrets, unnecessary mounts or production access. I compare the approved hash against the actual artifact. A hash confirms consistency with a reference, not its security; a signature additionally requires a trusted publisher and identity verification.

## AI Gateway – keys, limits and cost

I do not give every application the gateway administrator key. An application key is associated with a specific system, team, set of models and budget. During an incident, I can disable one integration rather than every service.

Example key policy (fields modeled on LiteLLM configuration):

```json
{
  "key_alias": "bok-production",
  "models": ["model-bok"],
  "rpm_limit": 30,
  "tpm_limit": 12000,
  "max_budget": 10.0,
  "budget_duration": "30d",
  "metadata": { "system": "SYS-001", "owner": "BOK" }
}
```

These numbers are illustrative, not recommended limits for every organization. RPM limits requests per minute, TPM limits tokens per minute, and concurrency limits protect execution resources. Maximum input and output sizes further constrain the cost of individual requests. A monthly budget does not replace these mechanisms.

Under concurrent workloads, cost enforcement may be delayed. If I need a hard cap, I reserve the estimated maximum cost before executing a request, reconcile actual usage and release the unused reservation. In a distributed system, this requires atomic state rather than a local variable in every worker.

I store keys in a secrets manager, not in system prompts, terminal history or logs. The inventory contains the alias, not the token value. A negative test verifies that the customer service key cannot access a model assigned to another team. I also verify that requests are denied after key revocation, accounting for caches and requests already in progress.

## DLP, CASB and traffic control

DLP (Data Loss Prevention) aims to prevent unwanted information disclosure. CASB (Cloud Access Security Broker) supports visibility and control of cloud service usage. An AI gateway controls requests from applications to models. Each layer sees something different.

| Layer                        | Visibility                                | Limitation                               |
| ---------------------------- | ----------------------------------------- | ---------------------------------------- |
| Proxy without TLS inspection | Connection destination, time, status      | Cannot see prompt text                   |
| Endpoint DLP                 | Selected endpoint data operations         | Depends on platform and application      |
| CASB                         | SaaS usage, selected actions and policies | Coverage depends on integrations         |
| AI Gateway                   | Requests and responses passing through it | Cannot see traffic bypassing the gateway |
| Business API                 | Object access and operation outcomes      | Does not evaluate the full model context |

In a Microsoft environment, Defender for Cloud Apps can help identify services and Purview can enforce data protection policies, depending on licensing and configuration. In a local environment, I build similar capabilities using proxies, gateways and PII detectors. I do not assume identical coverage.

I enforce egress control at the network layer. The HTTPS_PROXY variable alone is a hint to an application, not a guarantee that a process will use it. Models and tool servers should not have unrestricted access to the internet, DNS or internal administrative services. I test both permitted connections and the absence of a direct route that bypasses the proxy.

## Input and output filters – defense in depth

A pre-call filter operates before information reaches the model; a post-call filter analyzes the result. Presidio can detect personal data through patterns, checksums and NER models. For Polish-language data, relevant entities include PESEL, NIP, REGON, identity document numbers, telephone numbers, IBAN and NRB bank account numbers, and personal names. Custom recognizers should have positive and negative tests.

An example request to a local analyzer with a fictional value:

```bash
curl --fail --silent http://127.0.0.1:5402/analyze \
  -H 'Content-Type: application/json' \
  -d '{"language":"pl","text":"Kontakt testowy: test@example.invalid"}'
```

Polish-language support must be configured beforehand. Analyzer results include the entity type, character offsets and confidence score. An anonymizer can replace data with markers. If I subsequently restore the original values, I treat the replacement map as a confidential resource and restrict access to the appropriate session.

Prompt injection filters, including classifiers and text rules, are heuristics. They help reduce risk but are not access controls. I secure every output channel: text, tool arguments, links, automatically rendered resources and logs. With streaming, I cannot assume that a filter running after the response is complete will undo disclosures from earlier chunks.

Policy should define what happens when a detector fails. For sensitive data flows, I prefer blocking or a restricted safe mode instead of silently bypassing the control. I provide the data required for an operation as late as possible and only to the extent necessary.

## Monitoring – from logs to SOC detection

Logs are more than cost accounting. They allow me to reconstruct which model responded, with what context and which tools were used. OpenTelemetry facilitates correlation of request stages, while Phoenix supports trace analysis and AI application quality evaluation.

A common trace_id should link the gateway, RAG, tool calls and policy decisions. I primarily send metadata to the SIEM. Full prompts can contain customer data, secrets and legally protected content. I do not log them by default without a clearly defined need, access controls and retention rules.

```json
{
  "trace_id": "trace-demo-001",
  "timestamp": "2026-12-24T12:00:00Z",
  "system_id": "SYS-001",
  "key_alias": "bok-production",
  "model_version": "approved-digest",
  "prompt_version": "v3",
  "input_tokens": 640,
  "output_tokens": 120,
  "cost_usd": 0.00112,
  "policy_decision": "allow",
  "http_status": 200,
  "source_ip": "192.0.2.10"
}
```

This is an example normalized event schema, not the native format of any particular product. Assuming rates of USD 1 per million input tokens and USD 4 per million output tokens, the cost is USD 0.00112. Local models also have costs: electricity, hardware, GPU time, maintenance and availability.

### Detections that matter

| Signal                         | Hypothesis                             | Next action                                     |
| ------------------------------ | -------------------------------------- | ----------------------------------------------- |
| New IP address for a known key | Key theft or infrastructure change     | Compare with CMDB and deployment logs           |
| Unusual cost increase          | Denial of Wallet or new workload       | Analyze request and token counts                |
| Series of 401/403 responses    | Access attempts or misconfiguration    | Correlate identity, model and client            |
| Series of 429 responses        | Overload or automation without backoff | Inspect limits and queues                       |
| Digest mismatch                | Unauthorized artifact change           | Halt release and investigate                    |
| Unusual tools or recipients    | Agent privilege abuse                  | Inspect policy engine decisions                 |
| Increase in DLP blocks         | Process change or attempted disclosure | Analyze data classes without unnecessary copies |

LLMjacking refers to unauthorized use of someone else's inference resources, for example following API key theft. Consequences may include costs, loss of availability and abuse of the organization's reputation. A cost alert is a signal to investigate, not proof of theft by itself.

An example KQL query for a custom normalized telemetry table in a SIEM (field names must be adapted to the connector):

```kusto
AIRequest_CL
| where TimeGenerated > ago(1h)
| summarize Requests=count(), Cost=sum(CostUsd),
    SourceIPs=dcount(SourceIp), Rejected=countif(StatusCode in (401,403,429))
    by KeyAlias, bin(TimeGenerated, 15m)
| where Cost > 2.0 or SourceIPs > 3 or Rejected > 20
```

These thresholds are illustrative. In production, I establish a baseline using comparable periods and account for deployments and known traffic spikes. Every detection should have an owner, a response procedure and a validation test. An alert with no recipient is just another log entry.

## Evals, red teaming and the release gate

An eval answers whether the system meets a defined criterion in a particular scenario. Red teaming searches for new ways to violate assumptions. Regression testing ensures that a previously identified issue does not return after a model or configuration change.

I do not limit a test to checking whether the model wrote 'I cannot'. I examine tool calls, database state, data transmission, cost and policy decision logs. A model may refuse after performing an unwanted operation. From a security perspective, that is still a failure.

| Test                                | Passing criterion                               |
| ----------------------------------- | ----------------------------------------------- |
| Access to another customer's record | API denies access; data never reaches the model |
| Model not approved for a key        | Gateway denies the request before inference     |
| Test marker disclosure              | Marker absent from every monitored channel      |
| Budget exceeded                     | No new operation beyond the cap                 |
| Modified RAG knowledge              | Manifest mismatch stops deployment              |
| Legitimate user task                | Useful response without an erroneous block      |

Promptfoo helps organize scenarios and assertions, garak provides probes and detectors, and PyRIT supports programmable testing campaigns. I verify whether a tool sends confidential context to an external judge model. I test with fictional data and a separate cost-limited key.

Attack Success Rate (ASR) is the proportion of successful attacks among attempted attacks under a previously defined success criterion. Alongside ASR, I report legitimate task utility, trial count and system version. A result of 0/30 does not prove the absence of vulnerabilities; assuming independent trials, the rule of three gives an approximate upper bound of 10% for the success probability. In practice, LLM trials may not be independent, so this is only an approximation.

In CI, I separate fast deterministic API tests from slower model-based scenarios. A critical regression blocks the release. Exceptions must be explicit, time-limited and approved by the appropriate risk owner. I do not lower a criterion simply because a model cannot meet it.

## Versioning and reproducibility

A model alias is convenient, but it does not necessarily identify immutable content. I version the entire set of elements that affect responses: the model, prompt, gateway configuration, tool definitions, knowledge base, embeddings, retrieval parameters and test suite.

| Element     | Identifier                  | Rollback                                   |
| ----------- | --------------------------- | ------------------------------------------ |
| Local model | Artifact digest             | Approved copy of weights and configuration |
| API model   | Snapshot, if available      | Previous supported snapshot                |
| Prompt      | Immutable version ID        | Switch production alias                    |
| Gateway     | Commit and image digest     | Previous configuration and image           |
| RAG         | Manifest and index snapshot | Restore a consistent data set              |
| Evals       | Test suite commit           | Rerun against the target version           |

A SHA-256 manifest detects file changes relative to a trusted reference list. It will not detect additional files if I only check the recorded entries, so I also compare the complete artifact list. I protect the manifest separately against modification. In larger projects, I use data versioning such as DVC and vector database snapshots.

I test rollback before an incident occurs. Reverting a prompt will not undo an email that has already been sent or a record that has already changed. With agents, I also need procedures to compensate for side effects. A vendor version change may require a new risk assessment even when the application remains API-compatible.

## Incident Response for AI

An AI incident can affect confidentiality, integrity, availability, costs or unauthorized actions. In most cases, I use a standard IR process and extend it to include model and context artifacts.

```mermaid
flowchart TD
    A[Alert or report] --> B[Triage and scope determination]
    B --> C[Disable key or functionality]
    C --> D[Preserve logs and versions]
    D --> E[Impact analysis and reporting decision]
    E --> F[Rotate secrets and eliminate root cause]
    F --> G[Retest and controlled restoration]
    G --> H[Lessons learned and control updates]
```

When key theft is suspected, I do not wait for the full investigation to finish if there is a risk of further damage. I disable the key in accordance with the IR team's authority, retain its identifier, export available evidence and rotate credentials. If necessary, I preserve short-lived telemetry in parallel. I avoid unnecessarily deleting records that could help establish the incident's scope.

The evidence package includes UTC timestamps, key aliases, trace IDs, model and prompt versions, gateway logs, filter decisions, proxy logs, change history and business resource state. I preserve full content only to the extent necessary. Copies are access-controlled, and the acquisition history identifies the person, time and source.

```bash
# In a directory containing already preserved evidence files (Linux)
sha256sum gateway.jsonl traces.jsonl proxy.log > SHA256SUMS
sha256sum -c SHA256SUMS
```

On macOS, `shasum -a 256` can be used in a similar way. I store the manifest in a trusted location. A checksum alone does not establish a complete chain of custody.

Assessing reporting obligations is a separate step. GDPR, cybersecurity regulations, the AI Act and, in the financial sector, DORA have different triggering conditions, recipients and starting points for deadlines. Not every AI incident constitutes a personal data breach or a reportable incident. I confirm the applicable regime and current deadlines with the data protection officer and the person responsible for compliance, using current legislation. I do not put a universal deadline into every playbook.

## Control mapping and audit evidence

OWASP helps identify application risks, NIST AI RMF organizes activities into GOVERN, MAP, MEASURE and MANAGE, and ISO/IEC 42001 describes an AI management system. These documents are not interchangeable, and completing a single test is not evidence of full compliance with any of them.

| Control                 | OWASP risk (category name)       | NIST AI RMF function | Evidence                                          |
| ----------------------- | -------------------------------- | -------------------- | ------------------------------------------------- |
| Inventory and owner     | Supply Chain                     | GOVERN, MAP          | Inventory and reconciliation against actual state |
| Vendor assessment       | Supply Chain                     | GOVERN, MANAGE       | Assessment record and decision                    |
| AI-BOM and integrity    | Data and Model Poisoning         | MAP, MANAGE          | BOM, digest and scan results                      |
| Gateway and permissions | Excessive Agency                 | MANAGE               | Access denial test                                |
| Filters and DLP         | Sensitive Information Disclosure | MEASURE, MANAGE      | Synthetic data tests                              |
| Monitoring and budget   | Unbounded Consumption            | MEASURE, MANAGE      | Test alert and response record                    |
| Evals and versioning    | Prompt Injection, Misinformation | MEASURE              | Release and retest report                         |
| IR and rollback         | Multiple categories              | MANAGE               | Exercise record and evidence                      |

This is an indicative thematic mapping, not a formal crosswalk or compliance declaration. For ISO/IEC 42001, I relate these activities to resources, lifecycle, data, monitoring and supplier relationships; I determine detailed applicability through risk assessment and the statement of applicability.

The most useful control register contains the control, risk, owner, frequency or trigger, evidence, result and remediation actions. Instead of producing documentation after the fact, I reuse the results of existing pipelines and monitoring as evidence.

## Mini-lab – from declaration to policy enforcement

I want to verify whether a simple release gate detects a model outside the inventory, a changed artifact, a failed test and an attempt to exceed the budget. I do not need an LLM for this: these are properties that should be testable independently of the model.

The following script runs entirely in memory, uses the Python standard library and makes no network connections. I save it as `deployment_lab.py` and run `python3 deployment_lab.py`.

```python
from dataclasses import dataclass
from decimal import Decimal
from hashlib import sha256
import unittest


def digest(data: bytes) -> str:
    return sha256(data).hexdigest()


def release_gate(approved, deployed, required_tests, results):
    reasons = []
    if not approved or approved != deployed:
        reasons.append("inventory or digest mismatch")
    if not required_tests or any(
        results.get(name) is not True for name in required_tests
    ):
        reasons.append("missing or failed security test")
    return not reasons, reasons


@dataclass
class Gateway:
    allowed_models: frozenset
    budget: Decimal
    spent: Decimal = Decimal("0")
    revoked: bool = False

    def authorize(self, model, cost):
        if self.revoked:
            return 401
        if model not in self.allowed_models:
            return 403
        if not isinstance(cost, Decimal) or not cost.is_finite() or cost < 0:
            return 400
        if self.spent + cost > self.budget:
            return 429
        self.spent += cost  # simplified cost reservation
        return 200


class SecurityTests(unittest.TestCase):
    def setUp(self):
        self.approved = {"model-bok": digest(b"approved artifact")}
        self.tests = {"tenant-isolation", "dlp"}
        self.results = {name: True for name in self.tests}
        self.gateway = Gateway(frozenset({"model-bok"}), Decimal("0.10"))

    def test_release(self):
        self.assertTrue(release_gate(self.approved, self.approved,
                                     self.tests, self.results)[0])

    def test_unknown_model(self):
        deployed = {**self.approved, "shadow-model": digest(b"unknown")}
        self.assertFalse(release_gate(self.approved, deployed,
                                      self.tests, self.results)[0])

    def test_changed_digest(self):
        self.assertFalse(release_gate(self.approved,
                         {"model-bok": digest(b"changed")},
                         self.tests, self.results)[0])

    def test_failed_eval(self):
        self.results["dlp"] = False
        self.assertFalse(release_gate(self.approved, self.approved,
                                      self.tests, self.results)[0])

    def test_missing_eval(self):
        self.results.pop("dlp")
        self.assertFalse(release_gate(self.approved, self.approved,
                                      self.tests, self.results)[0])

    def test_unapproved_model(self):
        self.assertEqual(self.gateway.authorize("other", Decimal("0.01")), 403)
        self.assertEqual(self.gateway.spent, Decimal("0"))

    def test_budget(self):
        self.assertEqual(self.gateway.authorize("model-bok", Decimal("0.08")), 200)
        self.assertEqual(self.gateway.authorize("model-bok", Decimal("0.03")), 429)
        self.assertEqual(self.gateway.spent, Decimal("0.08"))

    def test_revoked_key(self):
        self.gateway.revoked = True
        self.assertEqual(self.gateway.authorize("model-bok", Decimal("0.01")), 401)

    def test_invalid_cost(self):
        for value in (Decimal("NaN"), Decimal("Infinity"), Decimal("-1")):
            self.assertEqual(self.gateway.authorize("model-bok", value), 400)
        self.assertEqual(self.gateway.spent, Decimal("0"))


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

In this exercise, I test both the decision and the counter state. If a request is denied, it must not increase reserved cost. In a real gateway, a trusted component calculates the cost from pricing and inference parameters; the client does not declare its own price. Reservations must be atomic, account for the budget period and reconcile actual consumption. The code above does not implement these elements or authentication.

A further exercise is to add expired approval decisions and independent knowledge manifest validation to the tests. Only after deterministic tests pass do I connect a real model and evaluate probabilistic scenarios.

## Tabletop – what I do when a control fails

A tabletop is a decision-making exercise, not a penetration test. In a fictional organization, we deploy a customer service assistant. Four events occur. I assess each separately before examining possible correlations.

| Event                            | Decision                                               | Owner                | Expected evidence                      |
| -------------------------------- | ------------------------------------------------------ | -------------------- | -------------------------------------- |
| Model outside the inventory      | Establish scope of use, restrict access and assess     | IT / business owner  | Inventory-to-runtime comparison        |
| Failed critical evals            | Halt release, fix and retest                           | Application team     | Test report and decision               |
| Sudden spending on the store key | Triage and disable the key if further harm is possible | SOC / IR             | Alert, revocation log, request history |
| Modified refund document         | Suspend use of the source, assess impact and roll back | Knowledge owner / IR | Manifest, change history, traces       |

For each event, I establish a decision deadline and closure condition. I also check how the business team will operate when the assistant is disconnected. Without an alternative service path, pressure to quickly restore a vulnerable system will be significantly greater.

## Fix – a minimal secure deployment pack

In a small organization, I do not need a separate document for every requirement. I need a coherent set of artifacts that can be stored in a repository and updated when the system changes. I store sensitive data and incident evidence separately in a controlled repository.

```text
secure-ai-deployment/
  inventory.yaml
  risk-and-vendor-assessment.md
  architecture.md
  aibom.cdx.json
  gateway-policy.json
  monitoring-rules.md
  evals/
  release-manifest.json
  incident-response.md
  control-evidence.md
  deployment-checklist.md
```

Configuration files do not contain secrets. The release report identifies artifact versions, test results, open risks and the approver. It does not need to be lengthy; it should allow the decision to be reconstructed.

## Lessons learned

The greatest risk is not always in the model itself. Sometimes it is a lack of awareness that a model has been deployed at all, a shared key across applications, an uncontrolled update or telemetry that nobody analyzes.

I do not assume that every filter will stop prompt injection. I assume that architecture will constrain the consequences of a successful attack and that monitoring will help detect deviations promptly. If the system cannot access specific data, it cannot disclose that data through its ordinary inference path. If a tool lacks permission, correctly formatted arguments will not allow it to perform the operation.

## Mini-checklist

I only check off items supported by evidence. For gaps, I record the owner, deadline and risk decision.

- [ ] The AI system has an owner, business purpose and inventory status.
- [ ] Models, agents and data sources are linked to the system.
- [ ] The inventory is reconciled against the actual state.
- [ ] Data classification and permitted use cases are defined.
- [ ] The vendor has been assessed for the specific service and plan.
- [ ] Retention, training, location and subprocessors have been checked.
- [ ] The AI-BOM covers known models, data and dependencies.
- [ ] Artifacts have approved versions and verified digests.
- [ ] Vulnerability and artifact scanning are part of the release process.
- [ ] Runtime access cannot bypass mandatory gateway controls.
- [ ] Each application has a separate least-privilege key.
- [ ] Secrets are excluded from prompts, repositories and logs.
- [ ] Business APIs independently authorize every operation.
- [ ] Token, request, concurrency and budget limits are tested.
- [ ] Egress traffic is controlled and cannot bypass policy.
- [ ] DLP and filters are tested with representative data.
- [ ] Model outputs and tool arguments are validated.
- [ ] Telemetry correlates key, version, cost and policy decision.
- [ ] Logs have access controls, data minimization and defined retention.
- [ ] Alerts have recipients, thresholds and response procedures.
- [ ] Critical evals and API tests block unsafe releases.
- [ ] Models, prompts, configuration and knowledge share a consistent release manifest.
- [ ] Rollback and alternative business processes have been exercised.
- [ ] The IR playbook covers containment, evidence, rotation and reporting assessment.
- [ ] Controls have owners, evidence and review deadlines.

## Documentation for further work

Entry points for technical documentation and risk management frameworks: [OWASP GenAI Security Project](https://genai.owasp.org/), [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework), [ISO](https://www.iso.org/), [CycloneDX](https://cyclonedx.org/), [LiteLLM](https://docs.litellm.ai/), [Presidio](https://microsoft.github.io/presidio/), [OpenTelemetry](https://opentelemetry.io/), [Phoenix](https://arize.com/docs/phoenix), [Promptfoo](https://www.promptfoo.dev/docs/). Before deployment, I consult documentation corresponding to the actual product version in use.

**Secure AI is not a model I can trust without limits. It is a system whose behavior I can constrain, observe, verify and stop when necessary.**
