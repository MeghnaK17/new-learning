# Claude Developer Certification - Domain 8: Tools and MCP

> **Study goal:** Understand tool-use design, MCP architecture, authorization, and reliable integration of external capabilities.
>
> *A concise revision guide; terminology and exam coverage can change, so use official certification materials as the final source of truth.*

## 1. The core idea

A tool is an application capability the model can request. Claude decides which tool call to propose; the application validates, authorizes, executes, and reports the actual result.

```mermaid
flowchart LR
    C[Claude] -->|Tool use request| A[Application tool runner]
    A -->|Validate and authorize| S[External service]
    S -->|Actual result or error| A
    A -->|Tool result| C
    C -->|Final answer or next request| U[User]
```

Tool descriptions guide model selection, but server-side policy remains the authority.

## 2. Tool components

| Component | Purpose |
|---|---|
| Name | Stable identifier used by the model |
| Description | Explains when and why to use the tool |
| Input schema | Defines accepted argument names and types |
| Validator | Checks values beyond schema type |
| Authorization | Confirms user and tenant permissions |
| Executor | Performs the real operation |
| Result schema | Defines tool-result shape or error contract |

Keep names and descriptions specific enough to distinguish similar tools.

## 3. Tool definition example

```json
{
  "name": "get_order_status",
  "description": "Get the status of one order visible to the signed-in user.",
  "input_schema": {
    "type": "object",
    "properties": {
      "order_id": {
        "type": "string",
        "pattern": "^A-[0-9]+$"
      }
    },
    "required": ["order_id"],
    "additionalProperties": false
  }
}
```

Schema validation is only the first layer. The executor must still verify ownership and tenant scope.

## 4. Tool lifecycle

```mermaid
sequenceDiagram
    participant C as Claude
    participant R as Tool runner
    participant S as Service
    C-->>R: Tool use request
    R->>R: Validate arguments
    R->>R: Enforce authorization
    alt Allowed
        R->>S: Execute operation
        S-->>R: Result or error
        R-->>C: Actual tool result
    else Invalid or denied
        R-->>C: Safe error
    end
```

A denial should be reported as a tool error or a normal application outcome. It should not leak a private resource or authorization secret.

## 5. Tool design principles

- Give each tool one clear purpose.
- Expose the smallest needed set.
- Describe inputs and outputs precisely.
- Avoid ambiguous names such as `get_data`.
- Use stable identifiers.
- Return structured, useful results.
- Include safe, actionable errors.
- Keep side effects explicit.
- Separate read, write, and administrative tools.
- Consider human approval for consequential operations.

## 6. Read versus write tools

| Read tool | Write tool |
|---|---|
| Fetch status or search records | Send, update, delete, or deploy |
| Usually lower impact | Often consequential |
| Still requires tenant authorization | Requires approval or audit policy |
| Can return partial or stale data | Must handle idempotency and partial failures |

Even read tools can expose sensitive data and need strict scope.

## 7. Tool selection and disambiguation

Claude chooses tools based on descriptions and context. Improve selection with:

- Narrow, action-specific names.
- “Use when” guidance.
- Explicit exclusions.
- Examples for ambiguous cases.
- Distinct schemas.
- Routing or classification for large tool sets.

Do not expose hundreds of overlapping tools without grouping or dynamic discovery.

## 8. Tool calls and transactions

A tool request is not a completed transaction.

Track:

- Tool request ID.
- Service operation ID.
- Idempotency or deduplication key.
- User and tenant.
- Requested scope.
- Actual result and error.

For retries, reuse an operation key or deduplicate server-side. Never retry non-idempotent actions blindly.

## 9. MCP architecture

The Model Context Protocol (MCP) defines a standard way for hosts and clients to communicate with MCP servers that expose tools and resources.

```mermaid
flowchart LR
    U[User] --> H[Host application]
    H --> C[MCP client]
    C -->|Discover and invoke| S[MCP server]
    S --> D[Tools or data services]
    D --> S
    S --> C
    C --> H
```

| MCP role | Responsibility |
|---|---|
| Host | Coordinates model, user experience, and MCP connections |
| Client | Establishes and manages server sessions |
| Server | Publishes tools and resources |

MCP standardizes integration patterns. It does not replace identity, authorization, or validation.

## 10. MCP servers

A good MCP server:

- Publishes a small, clear capability surface.
- Uses stable names and schema definitions.
- Authenticates callers.
- Authorizes every operation.
- Returns structured results and safe errors.
- Limits resource usage and output size.
- Avoids exposing secrets.
- Logs correlation IDs and outcomes.

Server configuration and available tools may change. Clients should handle discovery and capability changes.

## 11. MCP resources

Resources expose readable application data or documents. They differ from tools:

| Resource | Tool |
|---|---|
| Read-oriented data or context | An action or operation |
| Identified by URI or resource ID | Identified by tool name |
| May require templating or parameters | Has input arguments |
| Often used for retrieval | May have side effects |

Resources remain untrusted data and must respect tenant and privacy boundaries.

## 12. MCP prompts

An MCP server can expose prompt templates or workflows. These should:

- Be versioned.
- Be reviewed before use.
- Separate untrusted inputs.
- Not embed secrets.
- Not bypass authorization.
- Report required tool permissions.

Prompt templates are recommendations or application context, not authority.

## 13. MCP transports and sessions

Transport and session behavior vary across MCP implementations. The host or client must:

- Authenticate the server.
- Protect credentials.
- Bound connection lifetime.
- Handle disconnects and retries.
- Prevent cross-session data leakage.
- Confirm server capabilities before invocation.

Use approved, maintained implementations and network controls.

## 14. MCP security

MCP increases the number of tools and integration boundaries.

Controls include:

- Explicit server allowlists.
- Server authentication and certificate validation.
- User and tenant-scoped credentials.
- Minimum server permissions.
- Input and output validation.
- Local or network sandboxing.
- Human approval for write operations.
- Auditing of tool and resource access.
- Prompt-injection defenses for server data.

A remote server should not receive data that the current caller is not authorized to disclose.

## 15. Tool errors

Tool errors should distinguish:

- Invalid arguments.
- Missing authorization.
- Resource not found.
- Service unavailable.
- Conflict or duplicate operation.
- Timeout or partial result.
- Internal server failure.

Return safe detail to the model and preserve internal detail in application logs.

Example result:

```json
{
  "ok": false,
  "error": {
    "code": "not_authorized",
    "message": "You cannot access this order."
  }
}
```

## 16. Reliability

For tool loops:

- Set maximum tool calls and elapsed time.
- Deduplicate repeated requests.
- Back off on transient failures.
- Cache only safe, stable read results.
- Validate stale or partial results.
- Stop if the tool status is unknown.
- Escalate to a human for ambiguous consequential operations.

Use idempotency keys for sends, payments, deletions, deployments, and other duplicate-sensitive actions.

## 17. Tool testing

Test tools for:

- Missing and extra properties.
- Wrong data types.
- Invalid identifiers.
- Cross-tenant access.
- Empty, stale, and partial results.
- Timeout and retry behavior.
- Duplicate requests.
- Permission changes.
- Human-approval cancellation.
- Malformed MCP discovery or schemas.
- Prompt-injection text in tool output.

Mock external services in unit tests and use a small staging suite for real integration behavior.

## 18. Tool and MCP observability

Record:

- Tool or resource name.
- MCP server identity.
- Request and correlation ID.
- Authenticated subject and tenant.
- Argument keys or redacted summaries.
- Authorization decision.
- Execution duration.
- Success, error code, and retry count.
- Model stop reason and escalation.

Do not log passwords, full documents, API keys, or unnecessary personal data.

## 19. Quick revision

- **Tool request is not execution:** The application validates and performs the action.
- **Descriptions guide selection:** Schemas and server checks enforce behavior.
- **Least privilege:** Narrow tools and strict object authorization.
- **Writes need safeguards:** Approval, idempotency, audit trails, and rollback.
- **MCP is a trust boundary:** Standardization does not remove security duties.
- **Tool data is untrusted:** Validate and isolate resources and output.
- **Bound the loop:** Step limits, timeouts, retries, and fallback.
- **Test adversarial cases:** Injection, cross-tenant access, malformed data, and duplicates.

### Remember

> **Tools extend capabilities; MCP standardizes access.**
>
> The application or server must validate every argument, enforce authorization, execute safely, return the real outcome, and remain observable.
