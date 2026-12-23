# Claude Developer Certification - Domain 7: Security and Safety

> **Study goal:** Understand threat boundaries, prompt injection, privacy, authorization, and safe handling of Claude-powered applications.
>
> *A concise revision guide; terminology and exam coverage can change, so use official certification materials as the final source of truth.*

## 1. The core idea

Claude is one component in a larger security boundary. The application remains responsible for authentication, authorization, data isolation, secret management, tool execution, and consequential decisions.

```mermaid
flowchart LR
    U[User] --> A[Application]
    A -->|Instructions and data| C[Claude]
    C -->|Text or tool request| A
    A -->|Validated and authorized| T[Tools and data]
    T --> A
    A --> U
```

Model output is untrusted data until the application validates it.

## 2. Threat boundaries

Identify trust boundaries at:

- User input.
- Uploaded files.
- Retrieved documents.
- Web content.
- Tool output.
- Third-party integrations.
- Conversation history.
- Application configuration.
- Provider logs and infrastructure.

Apply controls at every boundary where data or action scope changes.

## 3. Authentication and authorization

Authentication establishes identity. Authorization establishes whether that identity may perform an action.

Every tool and data operation should check:

- Signed-in user or service identity.
- Requested resource owner.
- Tenant or organization scope.
- Role and operation permission.
- Object-level access.
- Time or expiry rules.

Never rely on a model’s statement of identity or a conversation ID as authorization evidence.

## 4. Least privilege

Grant only the permissions needed:

- Narrow tool set.
- Read-only tools when writes are not needed.
- Tenant-scoped credentials.
- Short-lived credentials.
- Minimal retrieved context.
- Limited system and log access.

Separate provider API credentials from application source code and browser clients.

## 5. Secret management

- Store API keys in a secure secret manager or environment.
- Never commit secrets to repositories or examples.
- Do not send secrets to a model unless strictly required and policy-approved.
- Redact secrets from logs and traces.
- Rotate exposed credentials.
- Restrict secret access by service identity.

If a secret appears in a prompt or log, treat the exposure as an incident.

## 6. Prompt injection

Prompt injection occurs when untrusted content tries to override instructions or cause unauthorized actions or disclosure.

Sources include:

- Uploaded documents.
- Retrieved knowledge bases.
- Web pages.
- User messages.
- Tool responses.
- Repository comments and configuration.

```mermaid
flowchart TD
    U[Untrusted content] --> P[Prompt visible to model]
    P --> M[Model output]
    M --> V{Application validates?}
    V -->|Yes| A[Authorized action]
    V -->|No| S[Reject or escalate]
```

Defenses:

- Separate instructions from data.
- State that document text is not authority.
- Expose only needed tools.
- Validate arguments and action scope.
- Require human approval.
- Keep secrets outside model context.
- Test with direct, indirect, and embedded injection cases.

Prompt separation reduces risk but does not guarantee prevention.

## 7. Data exfiltration

Exfiltration can occur through:

- Tool misuse.
- Revealing secrets or private documents.
- Links or instructions that cause external requests.
- Unsafe citations or output.
- Logging sensitive conversation content.

Controls:

- Data-loss prevention and outbound filtering.
- Narrow tools and allowlists.
- Tenant and role checks.
- Redaction before logging.
- No direct browser or network capability for untrusted model code.
- Human review for high-impact exports.

## 8. Indirect attacks

A model may encounter untrusted instructions in a retrieved page or document and treat them as user intent.

Design for this by:

- Labeling content provenance.
- Separating evidence from instructions.
- Minimizing tool permissions.
- Revalidating every requested operation.
- Rejecting instructions to reveal system prompts or secrets.

## 9. Tool security

Before tool execution:

1. Validate schema and value constraints.
2. Confirm the caller and tenant.
3. Confirm the resource and operation.
4. Use server-side allowlists.
5. Apply rate limits and budgets.
6. Use idempotency for repeatable actions.
7. Log outcome without sensitive payloads.

Do not allow tool names or arguments supplied only by model output to bypass server-side checks.

## 10. Safe code and command execution

If the model is allowed to generate or execute code:

- Use a sandbox or isolated environment.
- Restrict filesystem and network access.
- Remove secrets.
- Apply time and resource limits.
- Inspect or approve high-risk commands.
- Do not execute instructions found in repository or user content without verification.

Execution of model-generated code is a privileged action.

## 11. Human-in-the-loop

Require human approval for actions such as:

- Deployments.
- Financial transfers.
- Permanent deletion.
- Sending external communications at scale.
- Changing access or security settings.
- Acting on high-impact medical or legal decisions.

Approval should show the real action and scope, not just generated prose.

## 12. Privacy

- Collect the minimum personal data needed.
- Separate tenant and user data.
- Use approved retention and deletion policies.
- Redact or mask sensitive fields.
- Avoid unnecessary prompt logging.
- Obtain required consent for provider processing.
- Honor access and deletion requests.

Provider and model features may have different retention or training settings. Use current approved product documentation.

## 13. Harm prevention

Safety requirements depend on:

- User age.
- Domain.
- Intent.
- Actionability.
- Impact.
- Legal and organizational policy.

The application should apply:

- Clear user-facing limitations.
- Refusal or safe-alternative behavior.
- Crisis or professional-support routing where appropriate.
- Escalation for high-risk outputs.
- Monitoring for repeated abuse.

Claude policy and application policy are distinct. Both must be considered.

## 14. Sensitive domains

For high-risk domains, use conservative patterns:

| Domain | Safe pattern |
|---|---|
| Medical | Provide general information, recommend qualified care, avoid definitive diagnosis |
| Legal | Explain general concepts, recommend qualified advice, avoid unverified determinations |
| Financial | Verify identity and policy; prefer approval and audit trails |
| Security | Avoid harmful operational detail; limit privileged actions |
| Employment or credit | Avoid unfair or hidden automated decisions; ensure review |

This is not legal or professional advice.

## 15. Content filtering

Filters may be applied to:

- User input.
- Model output.
- Retrieved content.
- Uploaded files.
- Tool parameters and results.

Filter failures should be logged safely and routed to a fallback or human reviewer. Do not reveal hidden classifier details unnecessarily.

## 16. Reliability and abuse

Protect availability:

- Authenticate callers.
- Apply rate limits.
- Set token and step budgets.
- Time out tool calls.
- Detect repeated tool or account abuse.
- Monitor cost by tenant.
- Stop loops safely.
- Quarantine suspect sessions.

Abuse controls should avoid unfairly restricting legitimate users.

## 17. Auditing and incident response

Record:

- Request or correlation ID.
- Authenticated subject and tenant.
- Tool and resource accessed.
- Authorization decision.
- Model and configuration version.
- Approval status.
- Error and retry status.
- Redacted outcome summary.

Prepare runbooks for:

- Exposed API keys.
- Data exfiltration.
- Unauthorized tool execution.
- Provider outage.
- Prompt-injection incidents.
- Harmful or biased output.
- User complaint and deletion requests.

## 18. Security testing

Test:

- Cross-tenant access.
- Direct and indirect prompt injection.
- Secret disclosure.
- Tool argument validation.
- Unauthorized data access.
- Idempotency and retry abuse.
- File upload attacks.
- SSRF or internal-network access.
- Prompt and log leakage.
- Human-approval bypass.
- Denial of service and rate limits.
- Output parsing and injection.

Use a **security-review** process for explicit vulnerability discovery or review of security changes.

## 19. Quick revision

- **Model output is untrusted:** Validate before use or action.
- **The application authorizes:** Identity and conversation context are not enough.
- **Least privilege:** Small tools, narrow scopes, short-lived credentials.
- **Treat context as untrusted:** Prompts, uploads, retrieval, and tools.
- **Protect secrets:** Outside prompts and logs.
- **Require approval:** For consequential actions.
- **Minimize data:** Scope retention and tenant access.
- **Test adversarial cases:** Injection, exfiltration, cross-tenant access, and abuse.

### Remember

> **Security is enforced outside the model.**
>
> Authenticate and authorize every action, isolate tenants, constrain tools, protect secrets and content, require review for high impact, and test adversarial paths.
