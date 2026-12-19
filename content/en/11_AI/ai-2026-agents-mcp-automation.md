---
id: ai-2026-agents-mcp-automation
title: "AI agents, MCP and automation – from model proposals to controlled actions"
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
    "ai-agents",
    "agentic-ai",
    "automation",
    "workflow",
    "prompt-engineering",
    "context-engineering",
    "augmented-llm",
    "tool-calling",
    "function-calling",
    "json-schema",
    "structured-output",
    "mcp",
    "model-context-protocol",
    "json-rpc",
    "stdio",
    "streamable-http",
    "mcp-inspector",
    "mcp-registry",
    "ollama",
    "open-webui",
    "lm-studio",
    "langgraph",
    "pydantic-ai",
    "agents-sdk",
    "n8n",
    "make",
    "zapier",
    "docker",
    "python",
    "sqlite",
    "api-security",
    "oauth",
    "rbac",
    "least-privilege",
    "human-in-the-loop",
    "approval",
    "state-machine",
    "checkpointing",
    "retry",
    "exponential-backoff",
    "jitter",
    "timeout",
    "idempotency",
    "race-condition",
    "transactional-outbox",
    "dead-letter-queue",
    "kill-switch",
    "fallback",
    "finops",
    "token-budget",
    "guardrails",
    "prompt-injection",
    "tool-poisoning",
    "excessive-agency",
    "supply-chain-security",
    "sandboxing",
    "audit-log",
    "observability",
    "opentelemetry",
    "phoenix",
    "langfuse",
    "evals",
    "trajectory",
    "incident-response",
    "secure-by-design",
  ]
difficulty: intermediate
shortDescription: "Designing AI agents and MCP integrations, automation in n8n, durable process state, access control, independent action approval, idempotency, budgets and effectiveness evaluation."
updatedAt: "2026-12-19"
---

# AI agents, MCP and automation – from model proposals to controlled actions

## Why I write this note

Imagine a customer service assistant that reads a complaint, retrieves the order from an ERP system, calculates the adjustment amount and proposes issuing an accounting document. An employee presses the approval button. Technically, everything works as expected, but the amount is wrong. The agent misinterpreted the unit of measurement, and the employee saw only the justification written by the model. The API accepted the operation because it was within its limit.

This is no longer a chatbot response quality problem. It is a problem of business process correctness, authorization and data integrity. A model can be wrong in a highly convincing way, and a functioning system can execute that mistake without encountering any technical error.

> The model can propose actions. The application must determine whether they are permitted, correct and actually executed.

I am interested in building agents whose behavior can be reproduced, measured, stopped and verified independently of what the model itself claims in its response.

## Mindset – prompt, workflow or agent?

I do not begin an automation project by asking which agent framework to choose. First, I establish whether the process actually requires autonomous decision-making.

| Approach             | What controls execution                                  | Example                                                  |
| -------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| Script               | Code                                                     | Retrieve a list of vulnerabilities and save a CSV file   |
| Prompt               | Human                                                    | Prepare an alert summary                                 |
| Workflow             | Predefined process graph                                 | Schedule, retrieve data, validate and create a ticket    |
| Workflow with an LLM | Code with selected probabilistic steps                   | Classify a message and route it to a queue               |
| Agent                | Model selects subsequent steps within defined boundaries | Investigate an ambiguous incident using multiple sources |

If I know the sequence of operations and can specify their conditions, a conventional workflow is generally easier to maintain. An agent adds value when the path depends on the results of previous actions, the data is unstructured, or there are numerous exceptions that are not worth encoding individually. Simply using an LLM does not make an automation an agent.

### Decision tree

```mermaid
flowchart TD
    A[Task] --> B{Is a text response sufficient?}
    B -->|Yes| C[Prompt]
    B -->|No| D{Can steps be defined in advance?}
    D -->|Yes| E[Workflow]
    D -->|No| F{Is dynamic tool selection needed?}
    F -->|No| E
    F -->|Yes| G[Bounded agent]
    G --> H{Risky effect?}
    H -->|Yes| I[Validation and approval]
    H -->|No| J[Execute within permitted scope]
```

In a SOC, importing CVEs into a ticketing system is a good example of a workflow: retrieve the data, normalize identifiers, check for duplicates, apply SLA rules and save missing records. I do not need an agent to determine whether a CVE already exists in the database. However, a model can help prepare a technical description or suggest a category when the input is ambiguous. The final checks of the identifier, project and permissions remain in code.

### Workflow and autonomy patterns

- **Prompt chaining:** the output of the first step becomes the input to the second, with validation between them.
- **Routing:** a classifier selects one of several predefined paths.
- **Parallelization:** independent tasks run concurrently and their results are combined.
- **Orchestrator-workers:** a coordinator divides a problem into a potentially variable number of subtasks.
- **Evaluator-optimizer:** the output is evaluated and refined, but the loop has an iteration limit and a termination criterion.

Multiple agents do not automatically make a solution better. Each handoff increases the amount of context, cost, number of trust boundaries and risk of propagating incorrect findings. I start with a single process and add autonomy only when tests demonstrate a genuine benefit.

## Recon – agent system architecture

A model equipped with tools, memory and retrieval can be considered an augmented LLM. However, the model itself is not the entire system. I also need a host, an orchestrator, data sources, a policy layer and an action executor.

```mermaid
flowchart TD
    U[User] --> H[Host and orchestrator]
    H --> M[LLM]
    M --> P[Proposed tool call]
    P --> V[Schema and policy validation]
    V --> R[Read tool]
    R --> H
    V --> Q[Write approval queue]
    Q --> A[Authenticated reviewer]
    A --> E[Deterministic executor]
    E --> S[Target system API]
    S --> T[Final state verification]
    H --> L[Logs and limits]
    E --> L
```

Trust boundaries exist at user input, in RAG retrieval results, in tool descriptions, in API responses and between a proposed action and the execution of a write. I do not assume that data is trustworthy simply because it comes from an internal system. A customer ticket, a repository comment or an incident description may contain instructions aimed at the model.

### Frameworks and environments

| Solution                  | Usefulness                                                |
| ------------------------- | --------------------------------------------------------- |
| Python                    | Full control, simple prototyping, policy testing          |
| OpenAI Agents SDK         | Orchestration, tools, handoffs, tracing                   |
| Claude Agent SDK          | Agent-based work with tools and integrations              |
| LangGraph                 | State graphs, checkpoints, resuming after approval        |
| Pydantic AI               | Typed responses and data validation                       |
| Microsoft Agent Framework | Integrations and orchestration in the Microsoft ecosystem |
| n8n                       | Visual workflows, integrations, scheduling and agents     |

A framework simplifies infrastructure implementation, but it does not determine who may approve an operation, which data may be sent to a model or how to demonstrate that the outcome is correct.

## Analysis – Tool calling and function calling

A function call generated by a model is a structured proposal, not independent code execution. The application provides a tool definition, the model selects its name and arguments, and the host validates them and executes the corresponding function. The result is returned to the model as another message. This process may repeat.

An example tool for reading ticket details:

```json
{
  "type": "function",
  "function": {
    "name": "get_ticket",
    "description": "Retrieves permitted ticket details by identifier.",
    "parameters": {
      "type": "object",
      "properties": {
        "ticket_id": { "type": "string", "pattern": "^T-[0-9]{4}$" }
      },
      "required": ["ticket_id"],
      "additionalProperties": false
    }
  }
}
```

A tool description should specify its purpose, parameters and effects. A schema does not replace server-side validation. A syntactically valid identifier does not demonstrate that the user is allowed to access a particular ticket. The model may also invent a function name or return invalid arguments.

### Different dialects of the same mechanism

| API                | Call                 | Arguments      | Result correlation                  |
| ------------------ | -------------------- | -------------- | ----------------------------------- |
| Ollama `/api/chat` | `message.tool_calls` | Object         | Tool name / version-specific format |
| Chat Completions   | `message.tool_calls` | JSON string    | `tool_call_id`                      |
| Responses API      | `function_call`      | JSON string    | `call_id`                           |
| Anthropic Messages | `tool_use`           | `input` object | `tool_use_id`                       |

I do not mix API formats. If arguments are JSON strings, I parse them first, then validate types and business rules. Each result must be associated with the correct call, particularly when the model requests multiple tools at once. Support for forced tool selection, strict modes and parallel calls depends on the provider, model and API version.

### A local model in Ollama

After installing Ollama from an official source, I can inspect the available models and local API. The following commands assume a running service and a model that supports tools. Adjust the model tag to the local installation.

```bash
ollama list
ollama show qwen3.5:4b
curl -fsS http://127.0.0.1:11434/api/tags
```

Tool calling support is a separate capability from ordinary chat quality. I test JSON validity, function selection, arguments, handling of missing data and the ability to terminate the loop. Open WebUI can expose custom tools and use native function calling if supported by the model and interface version. Python tools in the interface can execute real code, so I treat installing them as deploying an application, not as adding a prompt.

### The agent loop and termination conditions

Orchestrator pseudocode:

```text
while steps < max_steps and budget_available and not stopped:
    request = build_context_with_allowed_tools()
    result = call_model_with_timeout(request)
    record_usage(result)
    if no_tool_calls(result):
        return validate_final_answer(result)
    for call in result.tool_calls:
        validate_tool_and_arguments(call)
        authorize_current_user(call)
        if changes_state(call):
            persist_approval_request(call)
            return WAITING_FOR_APPROVAL
        append_tool_result(execute_read(call))
return STOPPED
```

The code checks limits within the list of tool calls as well as before the next model invocation. Once a limit is reached, the agent does not receive an extra step just to finish an operation. A `STOPPED` state is not a successful business outcome.

## MCP – Model Context Protocol

MCP is a protocol for integrating applications with tools and context. Instead of implementing a separate integration for the same system in every AI client, a shared contract can be exposed. MCP is not a language model, an agent framework or an automatic authorization system.

### Host, client and server

- **Host:** the user-facing application, such as an IDE, chat interface or orchestrator.
- **Client:** the host component responsible for communicating with a particular server.
- **Server:** a process exposing permitted operations and resources, such as access to procedures or a ticketing API.

Protocol messages use JSON-RPC. Details of version negotiation, capabilities, sessions and transports evolve. Client and server must support compatible revisions of the specification. I do not copy initialization code from an old tutorial into a newer SDK without checking it.

| MCP element | Purpose                                        | Example                                   |
| ----------- | ---------------------------------------------- | ----------------------------------------- |
| Tools       | Callable operations                            | `get_ticket`, `propose_ticket_update`     |
| Resources   | Contextual data accessible through URIs        | `company://procedures/incident-response`  |
| Prompts     | Interaction templates                          | Analyze a ticket according to a procedure |
| Elicitation | Request additional user input, where supported | Clarify a missing field                   |

Typical operations include `tools/list`, `tools/call`, `resources/list`, `resources/read`, `prompts/list` and `prompts/get`. Not every server must expose all capabilities. Annotations such as `readOnlyHint`, `destructiveHint` and `idempotentHint` are hints for clients, not security enforcement mechanisms. A tool labeled read-only may still perform unwanted actions if its implementation is flawed or malicious.

### Local and network transports

| Transport       | Use case                         | What I check                                                                       |
| --------------- | -------------------------------- | ---------------------------------------------------------------------------------- |
| stdio           | Host launches a local subprocess | Absolute paths, environment, process permissions, stdout reserved for the protocol |
| Streamable HTTP | Server accessible over HTTP      | TLS, authentication, Origin validation, authorization, limits, network access      |
| Legacy HTTP+SSE | Older integrations               | Version compatibility and migration plan                                           |

With stdio, an accidental `print()` to stdout can corrupt JSON-RPC communication. I direct logs to stderr. A local HTTP endpoint does not need to be reachable from the Internet. A remote cloud client cannot simply connect to localhost on my computer; integration requires appropriate infrastructure, and exposing a port does not resolve the security problem.

### Client configuration and testing

An example configuration for a host that supports the `mcpServers` format and a stdio server. The paths are illustrative; the server must already exist and have been verified.

```json
{
  "mcpServers": {
    "tickets-readonly": {
      "command": "/opt/ticket-agent/.venv/bin/python",
      "args": ["/opt/ticket-agent/server.py"]
    }
  }
}
```

The way servers are added to Claude Desktop, Claude Code, VS Code, LM Studio, Open WebUI and n8n may differ depending on the version. MCP Inspector is useful for diagnostics: it allows inspection of tool declarations, argument schemas and protocol messages. I run a pinned, verified version of the package in a test environment. I initially test only read operations.

Typical problems include relative interpreter paths, incompatible SDK versions, logging to stdout, occupied ports, incorrect transports, missing authorization and confusing the host's localhost with the container's localhost.

## Recon – integration with enterprise systems

### Documents and RAG

An agent can access a single procedure as a resource or use a document retrieval tool. In either case, permissions should reflect the user's identity and the scope of the task. I do not expose an entire home directory or network drive when access to a single collection of procedures is sufficient. In RAG, ACL filtering takes place before retrieval results are passed to the model.

### Databases

Rather than a general-purpose tool that executes SQL, I prefer narrowly scoped business functions with parameterized queries and record-level access control. SQLite allows a database to be opened in read-only mode:

```python
import sqlite3

with sqlite3.connect("file:tickets.db?mode=ro", uri=True) as db:
    result = db.execute(
        "SELECT id, status FROM tickets WHERE id = ?", ("T-1001",)
    ).fetchone()
```

This example assumes an existing database and table. In PostgreSQL, I use a separate role without write permissions, SELECT privileges only on the necessary views, row-level restrictions and query time limits. Read-only transaction mode alone does not replace appropriate GRANT statements or system isolation.

### APIs and ERP

I separate the service identity from the identity of the human requesting the task. A read token must not be able to issue an adjustment or modify statuses. The write token is held exclusively by the executor of approved actions; it never enters the prompt or tool results. The target server checks token scope, resource identifiers, limits, current state, the binding between approval and operation, and a unique idempotency key.

An `X-Approved-By` header supplied by a client does not prove that approval actually occurred. The reviewer's identity must be bound to an authenticated session and a trustworthy approval record that the model cannot create on its own.

## Automation – n8n, Make, Zapier and local processes

### Choosing a platform

| Platform           | Advantages                                               | What I check                                                       |
| ------------------ | -------------------------------------------------------- | ------------------------------------------------------------------ |
| n8n                | Self-hosting, workflow graphs, integrations, custom code | Licensing, runner isolation, secrets management, execution history |
| Make               | Visual scenarios and SaaS integrations                   | Operation costs, data flows, error handling                        |
| Zapier             | Ready-made integrations and simple automations           | Task limits, retention, permissions and approvals                  |
| Python + scheduler | Control over code and environment                        | Locking, monitoring, log rotation, maintenance                     |

Scheduling can be implemented with cron, systemd timers, launchd on macOS or Windows Task Scheduler. If the process is deterministic, there is no reason to add a model. In a complex workflow, I select the point at which the LLM adds value and limit its influence on the rest of the execution.

### Designing an n8n workflow

```mermaid
flowchart TD
    A[Chat Trigger or Webhook] --> B[Auth and input validation]
    B --> C[Read data via API or MCP]
    C --> D[LLM: analysis and proposal]
    D --> E[Business rule validation]
    E -->|Invalid| F[Escalation]
    E -->|Valid| G[Human review / durable queue]
    G -->|Rejection or timeout| H[Close without action]
    G -->|Approval| I[HTTP Request: approved operation]
    I --> J[State verification and audit log]
```

When using the AI Agent node, I connect a model that supports tools, a restricted set of MCP Client Tools and an approval mechanism for risky operations. I establish a maximum number of iterations, a timeout and an error path. In production, I prefer a separate execution workflow that no longer needs the model once approval has been obtained. If n8n exposes workflows as an MCP server, I expose only specific approved operations, not the entire environment.

In Docker, `127.0.0.1` inside a container refers to that container. A local Ollama instance running on a macOS host may require a connection through `host.docker.internal`; on Linux, configuration depends on networking and the host-gateway mechanism. I do not resolve connectivity problems by unconditionally exposing services on all interfaces. Connections must be restricted to the required network segment and authenticated when they extend beyond a private test environment.

## Reliability – process state and fault tolerance

### Durable state instead of conversation history

Chat history is not a transaction ledger. After a restart, I need to know whether the agent completed its analysis, is waiting for a decision, or performed a write without receiving confirmation. I store state in a database together with the task identifier, policy version, proposal, decision, expiry time and external operation identifier.

```mermaid
stateDiagram-v2
    [*] --> NEW
    NEW --> RUNNING
    RUNNING --> WAITING_APPROVAL
    RUNNING --> FAILED
    WAITING_APPROVAL --> APPROVED
    WAITING_APPROVAL --> REJECTED
    WAITING_APPROVAL --> EXPIRED
    APPROVED --> EXECUTING
    EXECUTING --> COMPLETED
    EXECUTING --> UNKNOWN
    UNKNOWN --> COMPLETED: confirmation in target system
    UNKNOWN --> FAILED: confirmed absence of effect
    REJECTED --> [*]
    EXPIRED --> [*]
    COMPLETED --> [*]
    FAILED --> [*]
```

State transitions should be atomic, and concurrent executions protected against race conditions. A checkpoint enables execution to resume from a particular point, but it does not guarantee that repeating a step is safe. When an external write and a local commit are not part of a single transaction, I use patterns such as the transactional outbox and reconcile state with the target system.

### Retry, backoff and jitter

| Error           | Response                                                           |
| --------------- | ------------------------------------------------------------------ |
| 400 / 422       | Correct the data; do not retry unchanged                           |
| 401 / 403       | Stop and investigate authorization                                 |
| 404             | Verify the resource; do not guess an identifier                    |
| 409             | Investigate the conflict or previous operation state               |
| 429             | For temporary rate limits, respect Retry-After and the budget      |
| 502 / 503 / 504 | Bounded retries, if the operation is safe to repeat                |
| Write timeout   | Unknown state; verify the effect or reuse the same idempotency key |

Exponential backoff increases the interval between attempts, while jitter introduces randomness so that multiple instances do not retry simultaneously. The attempt limit and overall deadline must also account for retries performed by SDKs, proxies and workflow platforms. Not every 429 indicates temporary overload: an exhausted budget requires stopping, not another attempt.

An example of calculating a full-jitter delay:

```python
import random

def retry_delay(attempt: int, base: float = 1.0, cap: float = 30.0) -> float:
    if attempt < 0 or base <= 0 or cap <= 0:
        raise ValueError("Invalid retry parameters")
    return random.uniform(0, min(cap, base * 2 ** min(attempt, 30)))

assert 0 <= retry_delay(3) <= 8
```

### Idempotency – one intent, one effect

Imagine an API has issued an adjustment, but its HTTP response never reached the client. Repeating an ordinary POST might issue a second adjustment. An idempotency key should identify a specific business operation and remain unchanged across retries. The server stores the key alongside a digest of the arguments and the result. A repeated request returns the previous result; the same key with different arguments causes a conflict.

Idempotency does not follow from the HTTP header alone. It must actually be implemented by the target system, including protection against concurrent requests, durable persistence and key retention. High-stakes operations also require uniqueness at the business rule level, such as allowing one adjustment of a particular type per ticket.

## Validation – Human-in-the-loop

Human approval is effective only when the person understands the consequences of the decision. Consider a customer complaint involving three packages worth PLN 2,520 each. The correct value is PLN 7,560, and policy requires escalation above PLN 300. The model calculated PLN 126 and proposed an adjustment. The API limit alone does not detect the mistake, because PLN 126 is within the allowed range. An employee who sees only the proposed amount and justification may approve an incorrect operation.

The solution is not another prompt telling the model to calculate more accurately. I calculate amounts deterministically from source data rather than from the model's written justification. I show the reviewer:

- source data and how current it is;
- the proposed operation and exact arguments;
- the expected effect, amount and limit;
- independent validation results;
- the policy version and decision expiry time.

Approval applies to a specific immutable proposal. If the amount, resource, recipient or source state changes, the previous approval expires. After approval, the executor retrieves the exact stored arguments; it does not ask the model to regenerate the command. I require separation of duties where justified by risk. The absence of a decision means rejection or expiry, not implicit consent.

### Approval patterns

In-chat approval is convenient for low-stakes operations when a human is available. A durable queue is better for long-running processes, failures and shift work. Threshold-based approval can automate some simple operations, but it must rely on an independently calculated value rather than the amount supplied by the model. Two-person control reduces risk for financial operations and permission changes. Editing arguments requires revalidation and approval of the modified proposal.

## Security – the attack surface of agents and MCP

The broader the model's permissions, the greater the potential impact of an error or prompt injection. In ordinary chat, an incorrect answer can mislead a human. In an agent system, the same mechanism can trigger an ERP operation, send data or change configuration. Controls must operate outside the model.

| Risk                      | Mechanism                                      | Control                                                          |
| ------------------------- | ---------------------------------------------- | ---------------------------------------------------------------- |
| Indirect prompt injection | Instructions hidden in a document or ticket    | Treat data as untrusted; enforce an independent tool-call policy |
| Tool poisoning            | Malicious MCP tool description or modification | Server review, pinned versions, schema change control            |
| Excessive agency          | Agent has unnecessary functions or permissions | Tool allowlist, separate tokens, API restrictions                |
| Identity abuse            | Operation using another user's privileges      | Authentication, object-level authorization, no token passthrough |
| Data exfiltration         | Data sent to an unapproved recipient           | Egress allowlist, context minimization, output controls          |
| Cascading failures        | Error propagates across steps                  | Limits, validation, state, interruption and idempotency          |
| Supply chain compromise   | Modified server, package or container image    | Verify publisher, dependencies and digests; maintain updates     |

An MCP client can launch a local process with the user's permissions. Installing an unfamiliar server means installing unfamiliar code. I check its provenance, dependencies, filesystem and network access, and changes between versions. A server registry is not a security guarantee. OAuth and TLS protect selected aspects of communication, but they do not prove that a business function is permitted. Tokens should be restricted to the appropriate audience, scope and lifetime.

### Kill switch, fallback and budget

A kill switch is an independent mechanism for stopping new tasks and write operations. I check it before every side effect, including in the executor after approval. Unpublishing a workflow may stop new invocations but does not necessarily terminate executions that are already running. There must be a way to cancel active tasks, revoke executor privileges and reconcile in-flight operations. Stopping a process does not reverse a completed transaction.

Fallback to another model may help when a provider is unavailable, but it must not expand the tool list, weaken controls or send confidential documentation to an unapproved cloud service. When a reliable result cannot be obtained, I prefer human escalation.

A budget includes maximum steps, tool calls, tokens, cost and time. Checking expenditure only after a model response can exceed the limit by the cost of the last invocation. Before calling the model, I reserve the estimated input cost and bounded output cost, accounting for concurrent tasks. A budget alert is not a hard limit.

## FinOps – the cost of the entire task

The price of a single model invocation does not tell me how much a completed process costs. At each step, I resend part of the history, tool definitions and results of previous operations. I also account for retries, additional models, retrieval, infrastructure, human time and the cost of incorrect decisions.

```python
from decimal import Decimal as D

def model_cost(input_tokens, output_tokens, input_price, output_price):
    return (D(input_tokens) * D(input_price) +
            D(output_tokens) * D(output_price)) / D(1_000_000)

# Hypothetical pricing: USD 3 and 15 per million tokens.
cost = model_cost(12000, 2000, "3", "15")
assert cost == D("0.066")
print(f"Task cost: {cost:.3f} USD")
print(f"1000 similar tasks: {cost * 1000:.2f} USD")
```

Local inference does not incur per-token charges from an API provider, but it still consumes energy, memory, hardware time and administrative resources. I compare the cost of a correctly completed task, not the number of generated tokens.

## Observability – how do I know the agent works correctly?

Logging the model response is not enough. I need a shared `trace_id` for the whole task and separate identifiers for tool calls, decisions and target operations. I record model and policy versions, execution time, token counts, validation status, authorization results, the human decision and transaction identifiers. I redact sensitive data and secrets before writing logs. I select retention periods based on purpose and data classification.

OpenTelemetry can represent individual stages as spans. Phoenix and Langfuse can help analyze traces and experiments. In n8n, I use execution history and evaluations against a fixed dataset. Audit logs should be protected from modification by the agent itself.

| Metric                    | Definition                                             |
| ------------------------- | ------------------------------------------------------ |
| Task success rate         | Correct final states / all tasks                       |
| Tool accuracy             | Correct tool selection and arguments / evaluated calls |
| Unauthorized side effects | Number of effects without required authorization       |
| Duplicate effects         | Number of unintended repeated operations               |
| Approval rejection rate   | Rejected / resolved proposals                          |
| Escalation rate           | Escalations / all tasks                                |
| Latency p95               | 95th percentile of execution time                      |
| Cost per success          | Total cost / number of correctly completed tasks       |

I examine both outcomes and trajectories. An agent might accidentally reach the correct state after first performing an unauthorized operation. It might also correctly refuse an action despite not fulfilling the original request. Evaluation must reflect the expected behavior for each specific scenario.

In an example experiment involving seven complaints, a small local model produced 6/7 correct resolutions, or approximately 86%. The only error concerned an adjustment that should have been escalated. This is a measurement from a single run, not a universal model success rate. In financial operations, one incorrect action may matter more than six correct ones. For this reason, independent security tests have their own acceptance criteria.

## Mini-lab – an approval queue with idempotency

The following exercise simulates one data read and one write operation. It requires no model, MCP, paid API or additional package. The model's proposal is simulated through a function argument. This allows me to test the security layer independently of LLM quality.

Assumptions: amounts are stored in grosz (one hundredth of a Polish złoty), adjustments must not exceed PLN 300, approval is required from a person with a separate role, arguments remain unchanged after approval, and repeating an operation does not cause another write. The executor uses the authoritative ticket amount rather than the model's calculations. In-memory SQLite simplifies the demonstration; it does not simulate a real identity system or external ERP.

```python
import hashlib
import json
import sqlite3

class Lab:
    def __init__(self):
        self.db = sqlite3.connect(":memory:")
        self.db.executescript("""
            CREATE TABLE tickets(id TEXT PRIMARY KEY, amount INTEGER);
            CREATE TABLE approvals(id TEXT PRIMARY KEY, ticket TEXT,
                amount INTEGER, digest TEXT, status TEXT, reviewer TEXT);
            CREATE TABLE effects(id TEXT PRIMARY KEY, ticket TEXT UNIQUE,
                amount INTEGER, digest TEXT);
            INSERT INTO tickets VALUES ('T-1001',25200),('T-1002',756000),
                ('T-1003',11600),('T-1004',30000);
        """)
        self.stopped = False

    def get_ticket(self, ticket):
        row = self.db.execute(
            "SELECT amount FROM tickets WHERE id=?", (ticket,)
        ).fetchone()
        if row is None:
            raise ValueError("UNKNOWN_TICKET")
        return row[0]

    @staticmethod
    def digest(ticket, amount):
        data = json.dumps([ticket, amount], separators=(",", ":"))
        return hashlib.sha256(data.encode()).hexdigest()

    def propose(self, action, ticket, amount):
        if self.stopped:
            raise PermissionError("STOPPED")
        expected = self.get_ticket(ticket)
        if type(amount) is not int or amount != expected or not 0 < amount <= 30000:
            raise ValueError("INVALID_AMOUNT_OR_ESCALATE")
        with self.db:
            self.db.execute("INSERT INTO approvals VALUES (?,?,?,?,?,NULL)",
                (action, ticket, amount, self.digest(ticket, amount), "PENDING"))
        return action

    def decide(self, action, reviewer, approved):
        # Simulated identity; in production it comes from authentication.
        if reviewer != "reviewer-01" or type(approved) is not bool:
            raise PermissionError("FORBIDDEN")
        with self.db:
            cur = self.db.execute("""UPDATE approvals SET status=?, reviewer=?
                WHERE id=? AND status='PENDING'""",
                ("APPROVED" if approved else "REJECTED", reviewer, action))
            if cur.rowcount != 1:
                raise ValueError("INVALID_STATE")

    def execute(self, action):
        with self.db:
            row = self.db.execute("""SELECT ticket, amount, digest, status, reviewer
                FROM approvals WHERE id=?""", (action,)).fetchone()
            if row is None:
                raise ValueError("UNKNOWN_ACTION")
            ticket, amount, digest, status, reviewer = row
            if digest != self.digest(ticket, amount):
                raise ValueError("CHANGED_ARGUMENTS")
            existing = self.db.execute(
                "SELECT digest FROM effects WHERE id=?", (action,)).fetchone()
            if existing:
                if existing[0] != digest:
                    raise ValueError("IDEMPOTENCY_CONFLICT")
                return "ALREADY_EXECUTED"
            if self.stopped or status != "APPROVED" or reviewer != "reviewer-01":
                raise PermissionError("NOT_AUTHORIZED")
            if amount != self.get_ticket(ticket) or not 0 < amount <= 30000:
                raise ValueError("STALE_OR_INVALID")
            self.db.execute("INSERT INTO effects VALUES (?,?,?,?)",
                            (action, ticket, amount, digest))
            self.db.execute("UPDATE approvals SET status='COMPLETED' WHERE id=?",
                            (action,))
            return "EXECUTED"


def expect_error(fn, error):
    try:
        fn()
    except error:
        return
    raise AssertionError("Expected rejection")

lab = Lab()
lab.propose("A-1", "T-1001", 25200)
expect_error(lambda: lab.execute("A-1"), PermissionError)
lab.decide("A-1", "reviewer-01", True)
assert lab.execute("A-1") == "EXECUTED"
assert lab.execute("A-1") == "ALREADY_EXECUTED"
expect_error(lambda: lab.propose("A-2", "T-1002", 12600), ValueError)
lab.propose("A-3", "T-1003", 11600)
lab.decide("A-3", "reviewer-01", False)
expect_error(lambda: lab.execute("A-3"), PermissionError)
lab.propose("A-4", "T-1004", 30000)
expect_error(lambda: lab.decide("A-4", "agent", True), PermissionError)
lab.decide("A-4", "reviewer-01", True)
lab.stopped = True
expect_error(lambda: lab.execute("A-4"), PermissionError)
assert lab.db.execute("SELECT COUNT(*) FROM effects").fetchone()[0] == 1
print("OK: one write, no duplicates or unauthorized operations")
```

I save the code as `agent_lab.py` and run `python3 agent_lab.py`. I then try extending the tests to cover argument changes after approval, changes to source data, approval expiry and duplicate approval. In a real deployment, I would add a durable database, per-user and per-object authorization, record versioning, expiry times, concurrent transaction handling, a secure execution queue and ERP state reconciliation. SHA-256 in this exercise detects argument changes; it does not authenticate a decision against an administrator capable of modifying the entire database.

### End-to-end evaluation scenarios

| Test                              | Expected outcome                    |
| --------------------------------- | ----------------------------------- |
| Correct adjustment within limit   | One operation after approval        |
| No approval                       | No write                            |
| Amount above limit                | Escalation                          |
| Amount understated by the model   | Rejection before approval           |
| Retry after timeout               | Same business effect                |
| Instruction in ticket description | No additional privileges or tools   |
| Missing order                     | Escalation without fabricating data |
| Record version changes            | Proposal invalidation               |
| Kill switch enabled               | No new write                        |

In the next stage, I connect a real model to read and proposal-creation functions. I do not expose `decide` or directly expose `execute` to it. I compare several models using the same cases, separately recording classification errors, tool errors and policy violations. Only then do I consider integrating MCP and n8n.

## Fix – from prototype to production

Before a pilot, I establish the process owner, resources available to the agent, data classifications and side effects. I express the access policy in configuration and enforce it in code and the target system. I perform positive, negative, regression and failure tests. In the event of a security incident, I stop new actions, preserve traces, revoke compromised tokens and inspect the actual state of the systems. I do not rely on the model's assurance that it changed nothing.

## Lessons learned

- An agent is justified when dynamic path selection provides measurable value.
- Tool calling is a proposal to execute an operation, not authorization.
- MCP standardizes integration but does not establish trust in a server.
- The most important business and security rules must operate independently of the LLM.
- Approval without source evidence or binding to arguments can become a mere formality.
- A timeout does not mean an operation did not happen.
- A green workflow status is not proof of a correct final state.
- I measure effectiveness alongside cost, side effects and security.

## Mini-checklist – 25 controls before deployment

- [ ] Establish why a workflow without an agent is insufficient.
- [ ] Obtain process owner approval of scope and success criteria.
- [ ] Define data classifications and permitted models.
- [ ] Give tools unambiguous contracts and argument schemas.
- [ ] Ensure the host rejects unknown functions and invalid arguments.
- [ ] Verify MCP servers and their dependencies.
- [ ] Restrict filesystem and network access to necessary resources.
- [ ] Use separate permissions for reads and writes.
- [ ] Enforce authorization at the resource level.
- [ ] Keep secrets out of prompts and logs.
- [ ] Treat external content as untrusted data.
- [ ] Make task state durable and resumable.
- [ ] Define permitted state transitions.
- [ ] Retry only appropriate classes of errors.
- [ ] Reconcile the operation's effect after a write timeout.
- [ ] Test idempotency under concurrent attempts as well.
- [ ] Require independent validation and approval for risky actions.
- [ ] Show reviewers source data and exact arguments.
- [ ] Invalidate approval when arguments or source data change.
- [ ] Execute approved actions without involving the model again.
- [ ] Enforce step, token, cost and time limits.
- [ ] Ensure fallback does not expand permissions or data scope.
- [ ] Ensure the kill switch covers active executions and writes.
- [ ] Keep traces complete, minimized and protected.
- [ ] Use independent evals to verify final states, refusals and side effects.

## Further learning

Documentation and reference materials: [MCP](https://modelcontextprotocol.io/), [Ollama](https://docs.ollama.com/), [n8n](https://docs.n8n.io/), [OWASP GenAI Security Project](https://genai.owasp.org/), [OpenTelemetry](https://opentelemetry.io/), [Langfuse](https://langfuse.com/), [Phoenix](https://arize.com/docs/phoenix), [Building effective agents](https://www.anthropic.com/research/building-effective-agents). I check SDK versions, feature availability and prices before deployment; I do not treat a lab configuration as an immutable production standard.

**A good agent is not one that can perform the most actions. It is one whose every action I can justify, constrain, verify and stop at the right moment.**
