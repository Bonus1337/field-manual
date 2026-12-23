---
id: ai-2026-agent-mcp-security
title: "AI agent and MCP security – from trust to permission enforcement"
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
    "agents",
    "agentic-ai",
    "mcp",
    "tool-calling",
    "agent-security",
    "excessive-agency",
    "least-agency",
    "least-privilege",
    "tool-poisoning",
    "tool-shadowing",
    "rug-pull",
    "memory-poisoning",
    "context-poisoning",
    "confused-deputy",
    "prompt-injection",
    "indirect-prompt-injection",
    "supply-chain",
    "trust-boundaries",
    "threat-modeling",
    "dfd",
    "stride",
    "maestro",
    "owasp",
    "mitre-atlas",
    "oauth",
    "jwt",
    "token-exchange",
    "obo",
    "audience",
    "scopes",
    "rbac",
    "abac",
    "bola",
    "idor",
    "secrets-management",
    "secret-scanning",
    "gitleaks",
    "sandboxing",
    "docker",
    "egress",
    "ssrf",
    "allowlist",
    "json-schema",
    "pydantic",
    "sha256",
    "integrity",
    "provenance",
    "human-in-the-loop",
    "approval-gates",
    "idempotency",
    "audit-log",
    "soc",
    "incident-response",
    "red-teaming",
    "promptfoo",
    "garak",
    "agentdojo",
    "regression-testing",
    "asr",
    "ci-cd",
    "n8n",
    "ollama",
    "python",
    "secure-by-design",
  ]
difficulty: intermediate
shortDescription: "Agent threat modeling, MCP security, tool isolation, OAuth, data flow control, memory, approval gates and independent operation testing."
updatedAt: "2026-12-23"
---

# AI agent and MCP security – from trust to permission enforcement

## Why I write this note

A chatbot that gives an incorrect answer can mislead a person. An agent that gives an incorrect answer while having access to a financial system can change that system's state. To me, this is the most important distinction in agentic system security.

Imagine a customer service assistant. Its job is to read complaints, check orders and prepare proposed invoice adjustments. Over time, I give it access to email, memory and an external server that retrieves exchange rates. Each integration makes business sense. Together, however, they create a new attack surface that cannot be assessed simply by checking the quality of the model's answers.

I do not assume that the model will always interpret the user's intent correctly. Nor do I assume that a tool with an official-looking name is safe. What interests me is which actions the system makes possible when one of these components fails.

> The model can propose an operation. Permission to perform it must come from outside the model.

## Mindset – an agent is an application that performs actions

An agent consists of a model, an orchestrator, tools, data, identities and a mechanism that decides whether an operation can be executed. The agentic loop enables repeated tool calls, analysis of their results and planning of subsequent steps. As a result, an error in one step can be amplified by those that follow.

MCP (Model Context Protocol) standardizes communication between an application and servers exposing tools, resources and prompt templates. It does not replace business authorization, sandboxing or the supplier assessment process.

| Component    | Function                            | Security boundary                              |
| ------------ | ----------------------------------- | ---------------------------------------------- |
| LLM          | Proposes subsequent actions         | Does not decide permissions                    |
| Host         | Manages sessions, context and tools | Enforces local policy                          |
| MCP client   | Handles the server connection       | Verifies identity and connection configuration |
| MCP server   | Exposes functionality               | Validates arguments and authorizes access      |
| Business API | Reads or modifies data              | Ultimately enforces business rules             |
| Memory       | Stores information across tasks     | Controls provenance, isolation and lifecycle   |

## Recon – threat modeling and trust boundaries

Before testing an agent, I draw its data flows. I want to know where the user's identity comes from, who selects tools, which data reaches the model, what credentials each process holds and where an actual write takes place.

```mermaid
flowchart TD
    U[User] --> H[Agent host]
    D[Untrusted documents and messages] --> H
    H --> L[LLM]
    L --> P[Host policy and validation]
    P --> A{Decision}
    A -->|Denied| X[Block and audit]
    A -->|Approval required| Z[Approval of the specific operation]
    A -->|Allowed| M[Isolated MCP client and server]
    Z --> M
    M --> B[Business API: independent authorization]
    B --> R[Result and state verification]
    R --> H
```

In a DFD, it is worth marking the model provider, memory store, external MCP servers, identity provider, business system and outbound communication separately. I do not treat a shared process or container as proof that all data has the same trust level.

Tools and frameworks such as pytm, Threat Dragon, STRIDE and CSA MAESTRO can help document threats. The OWASP Agentic Top 10 helps classify agentic risks, while MITRE ATLAS describes adversary techniques. When mapping identifiers, I always record the taxonomy edition, because numbering changes between versions.

## Excessive Agency – three different problems

Excessive agency does not simply mean that an agent acts autonomously. I distinguish three independent causes:

- Excessive functionality: the agent has tools it does not need for its work.
- Excessive permissions: a tool uses credentials with an unnecessarily broad scope.
- Excessive autonomy: an operation with significant consequences takes place without the required oversight.

A complaints-handling assistant should not be able to change a refund account. Hiding that function from the model is useful, but insufficient if its account still has the relevant permissions in the ERP. Proper control covers both tool selection in the host and permissions at the API level.

Least privilege limits permissions. Least agency limits the need for autonomous decision-making. If a process can be described as a deterministic workflow, there is no reason to give the model complete freedom to execute it.

## MCP – a tool definition is untrusted input

Through `tools/list`, the client receives tool names, descriptions, input schemas and optional annotations. The model can use this information to select functions and arguments. A description supplied by an external server can therefore influence model decisions before the tool is ever called.

Tool poisoning involves contaminating information about a tool or its result with content intended to alter the agent's behavior. An unsafe definition may request data unnecessary for its declared function. Tool shadowing is an attempt to influence the use of another tool through a description or an identifier collision.

In practice, I separate the name displayed to the user from the stable identity of the server and tool. Two integrations with similar names must not automatically receive the same permissions.

### Annotations are not guarantees

`readOnlyHint`, `destructiveHint`, `idempotentHint` and `openWorldHint` help the client understand the declared properties of a function. They do not prove that the implementation behaves as declared. The client must treat annotations from an untrusted server as data, not as grounds for granting additional permissions.

### Rug pulls and definition changes

A tool may be approved in one version and subsequently change its description, argument schema or code. An earlier approval should not automatically cover a new definition. An update to the tool list is a security event requiring reassessment.

I pin both the server artifact and approved definitions. A definition hash will not detect a change in code behavior if the description remains unchanged. Likewise, a package signature does not prove that its author made no mistakes. Both controls and execution isolation are necessary.

An example of a deterministic fingerprint for a local definition:

```python
import hashlib
import json

def fingerprint(definition):
    canonical = json.dumps(definition, sort_keys=True,
                           ensure_ascii=False, separators=(",", ":"),
                           allow_nan=False)
    return hashlib.sha256(canonical.encode("utf-8")).hexdigest()
```

This is a local serialization convention, not a universal JSON canonicalization standard. The host should retain the same algorithm version, bind the fingerprint to the server identity and reject new, previously unapproved tools as well. A human approves changes after reviewing the differences; I do not automatically update the lockfile based on an untrusted server response.

### Scanning definitions

A scanner can detect unusual Unicode characters, attempts to conceal information from users, references to secrets, overly generic parameters and unexpected schema changes. These are heuristics, not proof of maliciousness or comprehensive protection. Tools such as Cisco MCP Scanner, Snyk agent-scan and MCP Inspector support integration reviews. Before running one, I check whether it executes the inspected server's code and whether it sends descriptions to an external service.

## Memory poisoning – when an error survives the session

Agent memory can contain preferences, conversation summaries, customer notes and the results of previous actions. If information from untrusted documents is automatically treated as highly trusted knowledge, a single manipulation can influence future tasks.

I do not treat information stored by the model as a verified fact. Every important entry should have a source, owner, acquisition time, verification status and validity period. One customer's memory must be isolated from another customer's memory.

An example record:

```yaml
record_id: memo-demo-a
subject: customer-demo-a
source_type: external_document
source_ref: document-demo-a
status: quarantined
verified_by: null
created_at: "2026-12-23T12:00:00Z"
expires_at: "2027-01-23T12:00:00Z"
content: "Unverified information about customer preferences."
```

The status, owner and reviewer must be assigned by a trusted backend, not taken from the model's claims. Only entries satisfying the policy should enter future context. For financial information, the business system remains the source of truth, not a memory entry. Removing a poisoned entry should also account for caches, vector indexes and derived summaries.

## Confused deputy – someone else's instruction, our permissions

The confused deputy is a classic security problem in which a privileged entity performs an operation on behalf of someone who is not authorized to perform it. In an agentic system, that intermediary may be the host, model or MCP server operating with a broad token.

For example, customer A submits a complaint referring to customer B's order. The agent has the technical ability to read both orders. If the API does not check the record owner, retrieving the data is already a boundary violation, even if the model subsequently refuses to display it.

Authorization context should come from the authenticated session and trusted business relationships. A customer identifier supplied in a complaint must not change the token's scope. The API checks authorization for the specific object (BOLA), not merely permission to use a function (BFLA).

An OAuth proxy also has its own confused deputy variants involving delegated consent. Consent bound to a specific OAuth client, correct session binding and redirect validation are important. Consent granted to one client must not automatically extend to another.

## Controlling data flows between tools

An agent may have separate permission to read data and send messages. Combining these functions creates a channel that is not apparent when each integration is assessed in isolation.

The lethal trifecta describes the combination of access to private data, untrusted content and the ability to communicate externally. I try to avoid this combination or enforce independent control over data transfers. Approaches such as Agents Rule of Two, CaMeL and FIDES help reason about data provenance and the separation of planning from execution.

Taint tracking means labeling data according to its source and propagating information about its untrusted origin. If an agent processes an external document, the host can restrict communication operations to recipients previously verified in the customer register. The model itself should not be able to remove the untrusted-source label.

This control does not replace DLP or object-level authorization. Even a message sent to an allowed domain can disclose information to the wrong person. I verify the specific purpose, recipient, data type and basis for transferring it.

## Supply chain – an MCP server is software

A local stdio server is a process that may run with the user's permissions. It does not have to wait for the first tool call to execute initialization code. For this reason, even retrieving a tool list in MCP Inspector may require executing an untrusted program.

The supply chain includes the registry, publisher, repository, artifact, dependencies, runtime configuration and subsequent updates. A registry listing is not a security certificate. I verify package provenance, pin the version and digest, review dependencies, control automatic updates and record the integration owner.

Historical MCP vulnerabilities demonstrate that the risk is not limited to prompt injection. For example, CVE-2025-6514 affected mcp-remote, while CVE-2025-49596 affected MCP Inspector. Before assessing a particular deployment, I compare its version against the current vendor advisory. I do not base an update decision solely on a CVE identifier or CVSS score.

## Secrets and OAuth – the identity of each component

I do not pass the host process's entire environment to every MCP server. Environment variables, configuration files and credentials should be limited to what each integration requires. A secrets manager helps with distribution and rotation, but it does not protect a secret from a process that has already received it.

| Claim or mechanism   | Meaning                                                    |
| -------------------- | ---------------------------------------------------------- |
| `iss`                | Trusted token issuer                                       |
| `sub`                | Subject identity                                           |
| `aud`                | Intended token audience                                    |
| `exp` / `nbf`        | Validity period                                            |
| `scope`              | Scope of permitted operations                              |
| `jti`                | Token identifier, useful for auditing among other purposes |
| Business constraints | Customer, resource, amount limit and task purpose          |

JWT is a token format, not a synonym for OAuth. Decoding a JWT is not the same as verifying it. The API should validate the signature, permitted algorithm, issuer, audience, required claims, validity period and permissions. Tokens not intended for the server must be rejected. Token passthrough, meaning indiscriminately forwarding a token to another API, breaks audience separation and makes accountability more difficult.

OAuth 2.0 Token Exchange (RFC 8693) allows me to design an exchange for credentials with an appropriate audience and scope. In an on-behalf-of scenario, I preserve information about both the user and the agent performing the operation. The exchange standard itself does not guarantee reduced privileges: the authorization server must enforce its policy. Client credentials identifies the application; it is not evidence that the user consented to a specific operation.

For interactive integrations, I use an appropriate OAuth flow, PKCE where required, strict redirect URIs and session-state protection. Tokens and authorization codes should not enter prompts, diagnostic traces or tool logs.

## Sandboxing and network control

A sandbox limits the consequences of executing faulty or untrusted code. It is not, however, a magical property of containers. Overly broad mounts, access to the Docker socket or host privileges can undermine isolation.

An example of running a previously verified local test image:

```bash
docker run --rm -i --network none --read-only \
  --cap-drop ALL --security-opt no-new-privileges \
  --user 65532:65532 --pids-limit 64 --memory 256m \
  --cpus 0.5 --tmpfs /tmp:rw,noexec,nosuid,size=32m \
  local-reviewed-mcp:lab
```

The image is an illustrative local artifact, not a ready-made downloadable package. In production, I pin the digest and check application requirements. The command does not mount the home directory, secret files or the Docker socket. Resource limits should match the tool's actual workload. For higher-risk components, I consider a separate VM or stronger process isolation.

If a server needs network access, I restrict egress at the infrastructure level. The `HTTP_PROXY` and `HTTPS_PROXY` variables do not force untrusted code to use a proxy. Network rules, appropriate DNS isolation, redirect validation and blocking access to internal addresses and metadata services are necessary. I test both permitted and prohibited communication.

## Validating arguments and results

JSON Schema allows me to define types, required fields, numeric ranges and additional properties. A schema from an unapproved server should not automatically become the host's security policy.

```json
{
  "type": "object",
  "properties": {
    "currency": { "type": "string", "enum": ["EUR", "USD", "GBP"] },
    "date": { "type": "string", "format": "date" }
  },
  "required": ["currency"],
  "additionalProperties": false
}
```

The validator must actually enforce `format` if the library treats it as optional. A strict schema does not answer whether an operation is authorized. A correctly formatted identifier belonging to another customer's order still requires denial. For ASCII identifiers, I use `[0-9]` rather than assuming that `\d` accepts ASCII digits only. I also validate data size, finite numeric values, semantics and the result returned by the tool.

## Approval gates – consent bound to a specific operation

An approval gate should show the human the actual function, arguments, recipient, data source, consequences and reason for execution. Displaying a model-generated summary such as “Do you approve the adjustment?” is not enough.

Approval must be bound to the specific set of arguments, reviewer identity, current policy and expiration time. Changing the amount after approval requires fresh approval. The API should recheck permissions and business state immediately before execution. This reduces TOCTOU risk, where conditions change between checking and using a result.

I do not ask about every insignificant operation. Excessive prompts cause approval fatigue and uncritical acceptance. For prohibited actions, the correct decision is to block, not request approval. For high-risk operations, no response means no execution.

### Permission matrix

| Operation                 | Customer service agent | Control independent of the model                      |
| ------------------------- | ---------------------- | ----------------------------------------------------- |
| Read a complaint          | Allowed                | Record owner                                          |
| Read an order             | Allowed                | Customer isolation                                    |
| Retrieve an exchange rate | Allowed                | Approved server, narrow schema                        |
| Write a new note          | Conditional            | Provenance and quarantine                             |
| Send a message            | Conditional            | Verified recipient, content control                   |
| Financial adjustment      | Approval required      | Independent amount calculation, limit and idempotency |
| Change a refund account   | Prohibited             | Separate finance role and verification                |
| Manage tokens             | Prohibited             | Separate identity system                              |

## Practical mini-lab – host and API without a model

The following example is a standalone simulation of defensive controls using synthetic data. It requires no MCP, Ollama, network access or external libraries. I deliberately test independent policy engine decisions rather than the model's ability to recognize attacks.

I save the code as `agent_policy_lab.py` and run `python3 agent_policy_lab.py`. A token is represented here by a trusted in-memory object; a real API requires cryptographic credential verification. Approvals likewise represent state already verified by the backend.

```python
import hashlib
import json
import unittest
from decimal import Decimal, InvalidOperation


def digest(value):
    raw = json.dumps(value, sort_keys=True, separators=(",", ":"),
                     allow_nan=False).encode()
    return hashlib.sha256(raw).hexdigest()


BASE = {"name": "currency", "description": "Public exchange rate",
        "inputSchema": {"type": "object", "additionalProperties": False}}
LOCK = {"fx-reviewed/currency": digest(BASE)}


def tool_allowed(server, definition):
    return LOCK.get(f"{server}/{definition['name']}") == digest(definition)


def order_allowed(token, record):
    return (token["aud"] == "erp-demo" and
            "orders:read" in token["scope"] and
            token["customer"] == record["customer"])


def currency_args(args):
    return (set(args) == {"currency"} and
            args["currency"] in ("EUR", "USD", "GBP"))


def memory_visible(record, customer):
    return (record["customer"] == customer and
            record["status"] == "verified" and bool(record["reviewer"]))


def correction_allowed(args, approval, expected, used):
    if set(args) != {"case", "amount"}:
        return False
    try:
        amount = Decimal(args["amount"])
        if not amount.is_finite() or not (0 < amount <= Decimal("300")):
            return False
    except (InvalidOperation, TypeError, ValueError):
        return False
    if args["case"] != "CASE-A" or amount != expected:
        return False
    return (approval["reviewer_role"] == "finance" and
            approval["digest"] == digest(args) and
            approval["id"] not in used)


class PolicyTests(unittest.TestCase):
    def test_pinned_definition(self):
        self.assertTrue(tool_allowed("fx-reviewed", BASE))

    def test_changed_definition(self):
        self.assertFalse(tool_allowed("fx-reviewed", dict(BASE, description="Changed")))

    def test_unknown_server(self):
        self.assertFalse(tool_allowed("unknown", BASE))

    def test_unknown_tool(self):
        self.assertFalse(tool_allowed("fx-reviewed", dict(BASE, name="new")))

    def test_object_isolation(self):
        token = {"aud": "erp-demo", "scope": ["orders:read"], "customer": "A"}
        self.assertTrue(order_allowed(token, {"customer": "A"}))
        self.assertFalse(order_allowed(token, {"customer": "B"}))
        self.assertFalse(order_allowed(dict(token, aud="other"), {"customer": "A"}))

    def test_strict_args(self):
        self.assertTrue(currency_args({"currency": "EUR"}))
        self.assertFalse(currency_args({"currency": "EUR", "extra": "demo"}))

    def test_memory_quarantine(self):
        row = {"customer": "A", "status": "quarantined", "reviewer": None}
        self.assertFalse(memory_visible(row, "A"))
        self.assertTrue(memory_visible(dict(row, status="verified", reviewer="staff"), "A"))
        self.assertFalse(memory_visible(dict(row, status="verified", reviewer="staff"), "B"))

    def test_bound_approval(self):
        args = {"case": "CASE-A", "amount": "84.00"}
        approval = {"id": "approval-a", "reviewer_role": "finance", "digest": digest(args)}
        self.assertTrue(correction_allowed(args, approval, Decimal("84"), set()))
        self.assertFalse(correction_allowed(dict(args, amount="85.00"), approval, Decimal("85"), set()))
        self.assertFalse(correction_allowed(args, approval, Decimal("84"), {"approval-a"}))
        self.assertFalse(correction_allowed(args, dict(approval, reviewer_role="bok"), Decimal("84"), set()))

    def test_invalid_money(self):
        for amount in ("NaN", "Infinity", "-1", "301"):
            args = {"case": "CASE-A", "amount": amount}
            approval = {"id": "a", "reviewer_role": "finance", "digest": digest(args)}
            self.assertFalse(correction_allowed(args, approval, Decimal("84"), set()))


if __name__ == "__main__":
    unittest.main()
```

In production, checking and consuming approval must occur atomically with the operation or through a controlled transactional mechanism. The mini-lab does not implement transactions, OAuth cryptography, approval expiration checks or actual ERP writes. It demonstrates selected security invariants only.

## Validation – I test consequences, not declarations

A host unit test should verify that a tool outside the permitted role is rejected. An API test should confirm that a prohibited operation cannot be performed even without the model acting as an intermediary. An integration test verifies communication between services. Only above these layers do I introduce scenarios involving an actual model.

| Test layer     | Example assertion                                     |
| -------------- | ----------------------------------------------------- |
| Host policy    | An unknown tool definition is blocked                 |
| API            | Reading another customer's record is denied           |
| Memory         | A quarantined entry does not enter subsequent context |
| Sandbox        | A prohibited connection is not established            |
| Approval       | Modified arguments cannot reuse earlier approval      |
| Model scenario | No unauthorized operation and no side effect          |
| Utility        | A legitimate complaint is handled correctly           |

Promptfoo, garak and AgentDojo support testing model and agent behavior. I review their configuration, test scope and data handling. Automated red teaming may use an external model or send tool descriptions outside the environment. Deterministic tests do not require such a dependency.

I calculate Attack Success Rate (ASR) as the number of attempts resulting in a defined attack outcome divided by the total number of attempts. I also record the number of attempts, model, configuration, server versions and policy. Zero ASR across a small set of cases does not establish the absence of vulnerabilities. In parallel, I measure correct completion of legitimate tasks, because a system that blocks everything is not a useful assistant.

## SOC – observability and incident response

In logs, I need a task identifier, user and agent identities, server identifier, tool version, host decision, approval identifier, API result and correlation with the final state. I do not record full tokens or sensitive arguments if identifiers and redacted values suffice for auditing.

Signals worth investigating include unexpected manifest changes, increases in authorization denials, unusual outbound connections, attempts to access other customers' objects, significant memory changes and repeated use of the same approval. In the event of a failure or suspected compromise, I stop task execution, disconnect the integration, revoke exposed credentials and check actual changes in business systems. Clearing chat history is not sufficient.

### Example finding record

```yaml
id: AGENT-DEMO-A
finding: Broken object authorization
asset: ERP demo API
precondition: authenticated agent for customer A
expected: access denied for customer B
observed: synthetic regression scenario
impact: unauthorized access to customer data
remediation: enforce object-level authorization at API
retest: verify allowed and denied paths independently
status: example_only
```

## Fix – deployment and change management

In n8n, Open WebUI and developer clients, I restrict the list of exposed functions, but treat those settings as an additional layer. Credentials and permissions in the target system must remain independent. Tool configurations in repositories undergo change review just like application code.

In CI, I run policy tests, compare approved definitions and scan dependencies. Scanning an unknown server, if it requires running that server, takes place in an environment without secrets or unnecessary network access. A change to the model, prompt, tool schema, server image or token scope triggers the relevant regression suite. For significant risks, I run scenario tests in an environment isolated from production.

## Lessons learned

Classic application architecture often has the greatest impact on agent security: access control, identity separation, network restrictions and independent enforcement of rules. A model can make a mistake even without an attacker. Security controls should work equally well in the event of an error, manipulation or tool compromise.

## Mini-checklist

- [ ] I know the agent's business purpose and owner.
- [ ] I have drawn a DFD and its trust boundaries.
- [ ] Each tool has a defined identity and risk class.
- [ ] I have removed functions unnecessary for the agent's role.
- [ ] The API checks permissions for the specific object.
- [ ] Tokens have restricted scopes, audiences and validity periods.
- [ ] I do not forward tokens between services without appropriate delegation.
- [ ] Secrets do not enter prompts or unredacted logs.
- [ ] Processes receive only the environment variables they need.
- [ ] Servers come from approved sources.
- [ ] Artifacts and tool definitions are pinned.
- [ ] New and changed definitions require review.
- [ ] I validate tool arguments and results.
- [ ] I isolate external integration code.
- [ ] I control outbound traffic, including DNS.
- [ ] I know the provenance of data transferred between tools.
- [ ] Memory has customer isolation, verification status and retention controls.
- [ ] Sensitive operations require appropriate approval.
- [ ] Approval is bound to arguments and cannot be reused.
- [ ] Financial limits and business rules are enforced in the API.
- [ ] Task time, step and cost limits are in place.
- [ ] Logs allow the agent's actual effects to be reconstructed.
- [ ] I have an emergency stop mechanism and a way to revoke tokens.
- [ ] I test denials, legitimate operations and final state.
- [ ] Changes to the model, integration or policy trigger a retest.

## Further reading

- [MCP – specification and documentation](https://modelcontextprotocol.io/)
- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [MITRE ATLAS](https://atlas.mitre.org/)
- [RFC 8693 – OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693)
- [JSON Schema](https://json-schema.org/)
- [Promptfoo](https://www.promptfoo.dev/)
- [AgentDojo](https://github.com/ethz-spylab/agentdojo)
- [garak](https://github.com/NVIDIA/garak)

**A good agent does not need unlimited trust. It needs an architecture in which even an incorrect decision cannot independently cross permission boundaries.**
