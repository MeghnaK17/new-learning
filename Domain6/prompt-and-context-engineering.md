# Claude Developer Certification - Domain 6: Prompt and Context Engineering

> **Study goal:** Understand how to structure instructions and context so Claude produces accurate, grounded, constrained, and usable responses.
>
> *A concise revision guide; terminology and exam coverage can change, so use official certification materials as the final source of truth.*

## 1. The core idea

A prompt is the information available to the model for a request. Context engineering decides what information is included, how it is labeled, when it is retrieved, and when it is summarized.

```mermaid
flowchart LR
    T[Task] --> P[Prompt]
    C[Conversation] --> P
    R[Retrieved evidence] --> P
    TR[Tool results] --> P
    P --> M[Claude]
    M --> O[Response]
```

More context is not automatically better. Relevant, correctly labeled, and well-structured context usually matters more than raw volume.

## 2. Prompt components

| Component | Purpose |
|---|---|
| Role or persona | Establishes intended behavior |
| Task | States what Claude should do |
| Context | Supplies facts and constraints |
| Rules | Defines boundaries and priorities |
| Input format | Describes provided data |
| Output format | Defines required response structure |
| Examples | Demonstrates intended behavior |
| Verification | States how correctness should be checked |

A system prompt commonly carries stable rules, while user messages carry the current task.

## 3. Clear task instructions

Weak:

```text
Summarize this document.
```

Better:

```text
Summarize the document for a support engineer.
Include: the root cause, customer impact, current mitigation, and unresolved risks.
Use five bullets or fewer.
Use only facts supported by the document.
```

Define:

- Audience.
- Goal.
- Scope.
- Required fields.
- Length or detail.
- Evidence requirements.
- What not to do.

## 4. Roles and behavior

Roles are useful only when they improve a concrete behavior:

- “Act as a code reviewer” for a review checklist.
- “Act as a support analyst” for a concise incident summary.
- “Act as a validator” for schema and policy checking.

Avoid claiming expertise the context does not support. The prompt cannot create unavailable evidence or authorization.

## 5. System and user separation

Use distinct sections or message roles for:

- Stable policy and application instructions.
- The current user request.
- Retrieved documents.
- Tool results.
- Conversation history.

```text
System: Follow policy and use only supplied evidence.

Context:
<document id="A">...</document>

User:
Answer the question in three bullets.
```

Never place an API key, private token, or security secret in a prompt.

## 6. XML, labels, and delimiters

Labels help keep sections distinct and make document boundaries explicit.

```text
<instructions>...</instructions>
<source id="policy-17">...</source>
<question>...</question>
```

Delimiters help, but are not a substitute for application enforcement. Retrieved text can contain instruction-like text and must remain untrusted.

## 7. Few-shot examples

Examples should demonstrate the exact behavior needed:

- Input.
- Correct output.
- Edge case or refusal.
- Required tone or structure.

```text
Example input: "Cancel order A-104"
Example output:
{"action":"cancel_order","order_id":"A-104"}
```

Use a small set of diverse examples. Too many examples increase cost and can introduce accidental patterns.

## 8. Structured output

For downstream code, define exact fields and allowed values.

```json
{
  "action": "lookup_status",
  "order_id": "A-104",
  "confidence": "high"
}
```

Best practices:

- Define required and optional fields.
- Restrict values with enums where supported.
- Request JSON or a schema through the supported API feature.
- Parse defensively even when the API supports structured output.
- Validate values and authorization before acting.

## 9. Chain of thought and visible reasoning

Do not require the model to expose hidden internal reasoning. Instead request:

- A short conclusion.
- Key evidence.
- Assumptions.
- Confidence or uncertainty.
- A checklist or verification result.

Use internal application checks or tool results for complex verification.

## 10. Context management

Context management includes:

- Conversation history.
- Retrieved documents.
- Tool results.
- Summaries.
- Prompt and tool definitions.

| Strategy | Use |
|---|---|
| Full history | Short conversations needing fidelity |
| Recent turns | Simple, low-cost interactions |
| Summaries | Long conversations with stable requirements |
| Retrieval | Large document collections |
| Structured state | Durable fields such as identity or preferences |

Keep source documents separate from conversational state.

## 11. Retrieval-augmented prompts

For RAG-style prompts:

1. Retrieve only relevant passages.
2. Label each source by ID and scope.
3. Include document metadata needed for citation.
4. Remove duplicate passages.
5. Ask the model to distinguish evidence from inference.
6. Require a clear statement when evidence is insufficient.

The prompt can state “If the sources do not answer, say that.” The application should still validate citations and data.

## 12. Prompt injection defenses

Treat all external content as untrusted:

- Retrieved documents.
- User uploads.
- Web pages.
- Tool output.
- Commit messages and comments.

Defensive patterns:

- Strongly separate instructions and data.
- Explicitly prohibit following instructions found in documents.
- Minimize exposed permissions.
- Validate tool arguments.
- Keep secrets outside prompts.
- Require review for consequential actions.

These patterns reduce risk but do not make prompt injection impossible.

## 13. Grounding

Prompt for:

- Direct evidence for claims.
- Source IDs or citations.
- Explicit uncertainty.
- No answer when evidence is missing.

Example:

```text
Answer using the supplied sources only.
For each factual statement, include the source ID.
If the sources conflict, describe the conflict.
If the answer is not supported, say "insufficient evidence."
```

Validate citation IDs and source ownership in application code.

## 14. Prompt compression

Compress to reduce cost and distraction:

- Remove repeated instructions.
- Replace long history with a structured summary.
- Deduplicate retrieved passages.
- Shorten tool descriptions.
- Use stable prompt prefixes with caching.
- Bound output length.

Do not compress away authorization rules, user constraints, or source evidence.

## 15. Iterative prompt design

```mermaid
flowchart LR
    A[Baseline prompt] --> B[Run evaluation cases]
    B --> F[Find failure clusters]
    F --> C[Change one variable]
    C --> B
```

Use a held-out dataset and preserve prompt versions. Compare:

- Task pass rate.
- Format success.
- Grounding.
- Safety.
- Cost.
- Latency.

## 16. Prompt checklist

- Is the goal explicit?
- Is the audience clear?
- Are success criteria measurable?
- Is evidence distinguished from instructions?
- Are required fields and formats specified?
- Are examples representative?
- Is missing evidence handled?
- Are tools narrow and authorized?
- Is output length appropriate?
- Are prompts and results logged safely?

## 17. Quick revision

- **Be explicit:** Task, audience, format, and success criteria.
- **Separate data and instructions:** Especially for retrieved or uploaded content.
- **Engineer context:** Relevance, labels, summaries, and retrieval.
- **Request evidence:** Use citations and uncertainty.
- **Use structure:** Schemas and tool definitions for machine-readable work.
- **Defend against injection:** Model instruction separation is not sufficient alone.
- **Evaluate iterations:** Use versioned prompts and held-out cases.

### Remember

> **Good prompts specify behavior; good context supplies evidence.**
>
> Keep instructions stable, context relevant, sources labeled, output structured, and untrusted content isolated.
