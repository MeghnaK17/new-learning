# Claude Developer Certification - Domain 2: Application & Integration

> **Study goal:** Understand how to connect Claude to applications, services, and data through API and SDK patterns that are safe, observable, and reliable.
>
> *A concise revision guide; terminology and exam coverage can change, so use official certification materials as the final source of truth.*

## 1. The core idea

Claude is a model service. An application owns the user interface, authentication, authorization, business logic, data access, and tool execution.

```mermaid
flowchart LR
    U[User] --> A[Your application]
    A -->|Prompt and context| C[Claude API]
    C -->|Text, tool request, or stream| A
    A -->|Only authorized tool calls| T[Tools and data services]
    T --> A
    A --> U
```

Keep sensitive credentials and authorization decisions in the application. A model request does not grant Claude access to any resource.

## 2. Integration building blocks

| Building block | Responsibility |
|---|---|
| **API or SDK** | Sends messages and receives model responses |
| **System prompt** | Sets stable instructions and operating constraints |
| **Messages** | Supplies conversation context and user/assistant turns |
| **Tools** | Describe application capabilities Claude can request |
| **Tool runner** | Validates, authorizes, executes, and records tool calls |
| **Application backend** | Enforces identity, permissions, data access, and business rules |
| **Observability** | Records request outcomes, latency, errors, cost, and safety signals |

The API can be called directly, or an official SDK can provide typed request and response handling. SDK choice does not move authorization or data-validation responsibility away from the application.

## 3. A basic Messages API request

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-model-id",
    max_tokens=1024,
    system="Answer concisely using only the supplied context.",
    messages=[
        {"role": "user", "content": "Summarize the incident in one paragraph."}
    ],
)

print(response.content[0].text)
```

Required concepts to recognize:

- **Model**: Selects the Claude model and capability tier.
- **Messages**: Alternating conversational context, normally user and assistant turns.
- **`max_tokens`**: Limits output generation.
- **System prompt**: High-priority application instructions separate from conversation history.
- **Stop reason**: Indicates whether generation ended naturally, reached a limit, used a tool, or stopped for another reason.

> A placeholder model ID is used in the example. Applications should use a supported model ID from the current platform documentation.

## 4. Conversation state

Claude APIs are generally stateless: send the relevant conversation history with each request. The application decides what to retain, summarize, or retrieve.

```mermaid
flowchart TD
    C[Conversation store] --> P[Prepare context]
    P --> R[Retrieval and summaries]
    R --> M[Messages request]
    M --> O[Append response]
    O --> C
```

| Approach | Benefit | Trade-off |
|---|---|---|
| Full history | Maximum fidelity | Grows cost and context usage |
| Recent turns | Simple and low latency | May lose older requirements |
| Summarized history | Preserves long-term context | Summary can omit detail |
| Retrieved context | Keeps relevant data on demand | Retrieval quality matters |
| Session state + source documents | Separates durable state from evidence | More implementation complexity |

Use an application-owned conversation identifier and user authorization checks. Never assume that a session ID proves ownership.

## 5. System prompts and prompt separation

Use separate fields or clearly labeled sections for:

- Stable application instructions.
- The current user request.
- Retrieved documents or tool results.
- Privileged configuration or security requirements.

```text
System: follow policy, refuse prohibited requests, and cite supplied sources.

Context: [untrusted retrieved document]

User: [untrusted user request]
```

Untrusted content should not be allowed to override system rules. Retrieval and tool output can contain instructions, but they are data unless the application explicitly promotes them.

## 6. Structured prompts and structured output

The integration can request a predictable response for downstream code.

```json
{
  "action": "cancel_order",
  "order_id": "A-104",
  "reason": "customer_request"
}
```

Good integration patterns include:

- Use JSON-shaped tool inputs and application-defined response schemas.
- Validate all model-produced fields.
- Reject or repair invalid values according to application policy.
- Do not execute an action only because the model emitted a matching string.
- Keep natural-language explanations separate from machine-controlled fields.

For model text that must match a schema, use supported structured-output or tool-based features if available for the chosen API and model. If the SDK or model does not guarantee structured output, parse defensively and handle failures.

## 7. Tools and integration

A tool definition describes one application capability. The application validates and performs the action.

```python
tools = [
    {
        "name": "get_order_status",
        "description": "Return the status of an order visible to the signed-in user.",
        "input_schema": {
            "type": "object",
            "properties": {"order_id": {"type": "string"}},
            "required": ["order_id"],
        },
    }
]
```

On a tool request:

1. Confirm the tool is allowed for this request.
2. Validate argument types and values.
3. Confirm the user and tenant are authorized.
4. Execute the tool or deny it safely.
5. Return the actual result or error to Claude.
6. Continue only if the loop is still within its limits.

```mermaid
sequenceDiagram
    participant C as Claude
    participant A as Application
    participant S as Service
    C-->>A: Tool use request
    A->>A: Schema and permission validation
    alt Authorized
        A->>S: Execute operation
        S-->>A: Result
        A-->>C: Tool result
    else Denied or invalid
        A-->>C: Safe error result
    end
```

Tool requests are not transactions. Add idempotency keys or deduplicate by application operation ID when an action may be retried.

## 8. MCP and external integrations

The **Model Context Protocol (MCP)** is a standardized way for applications to expose tools and data to MCP-compatible hosts and clients.

| MCP role | Typical responsibility |
|---|---|
| Host | Coordinates the model and user experience |
| Client | Maintains a connection to an MCP server |
| Server | Publishes tools and resources |

An MCP server should:

- Keep a narrow, well-described tool surface.
- Authenticate and authorize every operation.
- Validate inputs and tenant scope.
- Prevent secrets and sensitive metadata from entering prompts unnecessarily.
- Return useful errors without internal implementation details.

MCP does not replace application security controls. Hosting or exposing an MCP server adds another trust boundary.

## 9. Streaming

Streaming sends response events as output is generated instead of waiting for the entire response.

Use streaming when:

- A fast first token improves perceived latency.
- Long answers should appear progressively.
- The application must cancel generation or update UI state promptly.

```mermaid
flowchart LR
    R[Create streamed response] --> E[Receive events]
    E --> U[Update application UI]
    E --> T[Process tool or final events]
    T --> C[Complete or stop]
```

Do not assume partial text is a complete or safe answer. Buffer and validate when the stream may contain machine-readable content.

## 10. Prompt caching and context optimization

Available optimization features may cache reusable prompt prefixes or model state. Exact behavior and supported APIs vary by model and provider.

| Technique | Use |
|---|---|
| Stable system prompt | Place stable instructions in a repeatable prefix |
| Reusable documents | Reuse long, frequently supplied reference text |
| Prompt cache | Reduce repeated processing where supported |
| Conversation summary | Compress older conversational turns |
| Retrieval | Supply only relevant passages |
| Tight schemas | Reduce unnecessary output |

Caching does not make sensitive content safe. Apply access controls before reuse and avoid placing secrets in prompts.

## 11. Reliability patterns

### Bounded loop

Set limits for steps, elapsed time, token use, and total tool calls. If the limit is reached, stop safely and return a clear status.

### Retries

Retry:

- Network failures.
- Transient service errors.
- Calls safe to repeat.

Use backoff and a retry budget. Do not blindly retry non-idempotent actions or invalid requests.

### Timeouts

Configure both connection and response timeouts. A slow service can occupy server resources and block agents indefinitely.

### Fallbacks

Choose a fallback appropriate to the task: ask for clarification, route to a human, use a reduced workflow, or return a known limitation.

### Idempotency

For consequential operations, use an application operation ID or idempotency key so retries cannot duplicate sends, payments, deletions, or deployments.

## 12. Error handling

Design for:

- Invalid API parameters.
- Authentication and authorization failures.
- Rate limits.
- Service or network outages.
- Context length or output limits.
- Empty tool results.
- Malformed model output.
- Tool timeouts and partial failures.

Do not expose provider secrets or raw internal traces to users. Return a safe message, preserve a trace or correlation ID for support, and log enough detail for diagnosis.

```mermaid
flowchart TD
    E[Request fails] --> T{Known transient error?}
    T -->|Yes| R[Backoff and retry]
    T -->|No| V{Invalid input or policy?}
    V -->|Yes| I[Correct or explain safely]
    V -->|No| F[Fallback or human review]
```

## 13. Security and privacy

- Use server-side API credentials; never ship provider secrets to a browser or native client.
- Authenticate the caller and authorize every data and tool operation.
- Scope credentials and tools to the minimum needed.
- Separate tenant data and refuse cross-tenant access.
- Strip or redact secrets before logging or retrieval.
- Treat retrieved text, tool output, and uploaded files as untrusted.
- Require approval for consequential actions.
- Validate file types and sizes before processing uploads.
- Keep provider, application, and audit logs consistent with retention policy.

### Prompt injection

Prompt injection is an attempt to make model-visible text override instructions or reveal or alter data.

Defensive patterns:

- Clearly separate instructions, context, and retrieved content.
- Restrict tools and permissions.
- Validate and constrain tool arguments.
- Require human approval for dangerous operations.
- Treat model outputs as proposals, not authority.

## 14. Observability

Record:

- Correlation or request ID.
- Model and API version or configuration.
- Latency and token or usage metrics.
- Tool names and success or error status.
- Retry count and final stop reason.
- Policy and permission decisions.
- Prompt, response, or content versions subject to privacy policy.

Redact secrets and personal data. Sampling and retention policies should reflect cost and regulatory requirements.

Useful dashboards or alerts include:

- Error rate by provider or model.
- Retry and timeout rate.
- Tool failure rate.
- Context limit and truncation events.
- Latency percentiles.
- Cost per request or task.
- Human-approval and policy-denial rates.

## 15. Deployment patterns

| Pattern | When it fits |
|---|---|
| Direct server-to-API call | Simple, server-controlled integrations |
| API gateway or internal service | Centralized auth, quotas, and observability |
| Queue and worker | Long-running, retryable background tasks |
| Batch processing | Large independent requests with less strict latency |
| Streaming edge/backend | Interactive chat or visible generation |
| Tool service | Reusable and isolated application capabilities |

Keep provider calls out of a browser where API credentials or sensitive context could be exposed. For background jobs, preserve ownership and tenant context in the job payload.

## 16. Testing integrations

Test:

- Normal user and tool flows.
- Empty, duplicate, stale, or unauthorized tool results.
- Invalid JSON or missing required fields.
- Context truncation and long histories.
- Timeouts and transient provider failures.
- Retry and idempotency behavior.
- Cross-tenant and permission-denied cases.
- Prompt-injection and data-exfiltration attempts.
- Streaming interruption and partial output.
- Human approval, cancellation, and fallback paths.

Mock external services for deterministic unit tests. Use a small set of live or staging integration tests for provider behavior, not an exhaustive live call suite.

## 17. Quick revision: key distinctions

- **API credentials:** belong in the application backend, never in client code.
- **Conversation:** Claude is generally stateless; the application owns history and session state.
- **Model output:** is untrusted proposal text until the application validates it.
- **Tool request:** is a request to act; the application executes and reports the real result.
- **MCP:** standardizes exposure of tools and resources; it does not replace auth or validation.
- **Streaming:** improves latency but not completion, safety, or schema correctness.
- **Caching:** can improve repeated work but still requires access control and secret hygiene.
- **Retries:** need backoff and idempotency; not every error should be retried.
- **Observability:** should expose reliability and cost without leaking protected content.

### Remember

> **The application is the trust boundary.**
>
> Authenticate the caller, validate model output, authorize tools and data, bound retries and loops, return real service outcomes, and record enough evidence to operate safely.
