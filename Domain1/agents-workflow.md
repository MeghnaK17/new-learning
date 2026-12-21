# Claude Developer Certification — Domain 1: Agents & Workflows

> **Study goal:** Understand how Claude-powered systems reason, use tools, and complete multi-step work—and how to choose a reliable workflow for a task.
>
> *A concise revision guide; terminology and exam coverage can change, so use official certification materials as the final source of truth.*

## 1. The core idea

A language model responds to context. An **agent** uses a model in a loop: it observes the task, chooses an action (often a tool), sees the result, and continues until it can answer or must stop.

```mermaid
flowchart LR
    U[User request] --> C[Context and instructions]
    C --> M[Claude decides next step]
    M -->|Answer| R[Final response]
    M -->|Tool request| T[Application runs tool]
    T --> O[Tool result]
    O --> M
```

**Example:** “Find the failing test and fix it.” Claude can inspect test output, read relevant code, propose an edit, run tests, and report what changed. The application—not Claude itself—executes tools and returns their results.

## 2. Agent building blocks

| Part | What it does | Example |
|---|---|---|
| **Model** | Interprets context and selects a response or action | Claude |
| **Instructions** | Set the role, rules, and desired output | “Make the smallest safe change; run relevant tests.” |
| **Context** | Supplies the current task and useful information | User request, files, prior tool results |
| **Tools** | Let the agent request outside actions or data | Search code, query an API, run a test |
| **Tool runner** | Validates and executes a requested tool call | Application checks arguments, invokes test runner |
| **Control loop** | Sends results back and decides whether to continue | Repeat until done, blocked, or out of steps |
| **Guardrails** | Limit risky, invalid, or out-of-scope actions | Require approval before deployments |

### Typical interaction

```mermaid
sequenceDiagram
    participant U as User
    participant A as App / Agent loop
    participant C as Claude
    participant T as Tool
    U->>A: Request
    A->>C: Instructions + context
    C-->>A: Tool request with arguments
    A->>A: Validate permissions and arguments
    A->>T: Execute allowed action
    T-->>A: Result or error
    A->>C: Result added to context
    C-->>A: Next action or final answer
    A-->>U: Response
```

Tool calls are **requests**, not proof that an action succeeded. The application should execute them, return the actual result, and handle errors. Claude may then choose another action or explain the outcome.

## 3. Workflows vs. agents

A **workflow** is a mostly predefined sequence. An **agent** has more freedom to choose its next steps based on what it observes.

| Prefer a workflow when… | Prefer an agent when… |
|---|---|
| Steps are known and repeatable | The path depends on discoveries |
| Predictability and easy testing matter | The task needs judgment or exploration |
| You want tight limits on cost and actions | The agent needs to select among tools |

**Rule of thumb:** Start with the simplest workflow that works. Add agent autonomy only when the task genuinely needs it.

## 4. Common workflow patterns

These patterns can be combined. A **tool** is an available action; a **workflow pattern** is how the steps are organized.

| Pattern | Shape | Good fit |
|---|---|---|
| **Prompt chaining** | Step A → Step B → Step C | Extract requirements, then draft, then review |
| **Routing** | Classify → choose a specialist path | Send billing questions to billing logic, bugs to debugging |
| **Parallelization** | A + B + C → combine results | Review independent files or gather several sources |
| **Orchestrator–workers** | Coordinator → delegated subtasks → synthesis | Break a large migration into independent components |
| **Evaluator–optimizer** | Draft → evaluate → revise | Improve an answer against a rubric |
| **Agent loop** | Decide → tool → observe → decide | Investigate an unfamiliar test failure |

### Example: support assistant

```mermaid
flowchart TD
    Q[Incoming question] --> R{Classify intent}
    R -->|Order status| O[Look up order]
    R -->|Policy question| P[Retrieve approved policy]
    R -->|Sensitive or unclear| H[Ask a person]
    O --> V[Check result and permissions]
    P --> V
    V --> A[Respond with source or next step]
```

Routing keeps routine cases efficient, while a human path handles ambiguity or sensitive decisions.

## 5. Tools: connecting Claude to an application

A tool should have a clear **name**, **purpose**, and **input schema**. Claude chooses whether to request it; the application is responsible for validation, authorization, execution, and returning a useful result.

```json
{
  "name": "get_order_status",
  "description": "Return the status of an order the current user may access.",
  "input_schema": {
    "type": "object",
    "properties": { "order_id": { "type": "string" } },
    "required": ["order_id"]
  }
}
```

**Good tool design:** narrow purpose · explicit inputs · predictable output · useful error messages · least privilege.

**Real-world example:** For “Where is order A-104?”, Claude may request `get_order_status`. The server must still confirm that the signed-in user can access A-104 before returning its status.

> **Important:** A model-generated tool request is untrusted input. Validate types and values, enforce user permissions in the application, and require human approval for consequential actions such as sending money, deleting data, or deploying code.

## 6. A practical agent loop

```text
while steps remain:
    response = ask_model(instructions, conversation, available_tools)

    if response is a final answer:
        return response

    for each requested tool call:
        validate schema and authorization
        result = execute tool safely
        add tool result (or error) to conversation

return a safe stopping message
```

A robust implementation also handles timeouts, tool failures, duplicate requests, and output limits. Set a step/time budget so the agent cannot loop forever. For actions that may be retried, design tools to avoid unintended duplicate effects.

## 7. Make agents reliable

- **Be specific:** Define the task, constraints, and what “done” means.
- **Give relevant context:** Provide only the information needed for the current decision.
- **Constrain tools:** Expose the smallest useful set and permissions.
- **Check results:** Treat tool output as evidence; verify important outcomes.
- **Bound autonomy:** Set step limits and use approval gates for risky actions.
- **Plan for failure:** Handle invalid arguments, empty results, and unavailable tools.
- **Evaluate:** Test normal cases, edge cases, and unsafe requests; measure correctness and cost.

## 8. Quick revision: key distinctions

- **Model response vs. tool execution:** Claude requests; the application executes and reports back.
- **Workflow vs. agent:** A workflow follows a designed path; an agent chooses among next steps dynamically.
- **Tool vs. workflow:** A tool is one capability; a workflow organizes capabilities into a process.
- **More autonomy ≠ better:** Autonomy adds flexibility, but also cost, latency, and risk.
- **Human-in-the-loop:** A person reviews or approves decisions that need accountability or carry significant consequences.

### Remember

> **Context in → decision → (optional) tool → result back → repeat or finish.**
>
> Keep the loop bounded, tools narrow, permissions enforced by the application, and outcomes verifiable.
