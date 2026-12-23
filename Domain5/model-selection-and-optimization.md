# Claude Developer Certification - Domain 5: Model Selection and Optimization

> **Study goal:** Understand how to choose Claude models and optimize quality, latency, cost, and reliability.
>
> *A concise revision guide; terminology and official model names and capabilities can change.*

## 1. The core idea

Model selection is a requirement trade-off. The best model is not automatically the largest or most expensive one. Choose for the task, constraints, scale, and acceptable failure cost.

```mermaid
flowchart TD
    N[Task needs] --> Q{Quality required?}
    Q -->|High| C[Consider capable model]
    Q -->|Moderate| B[Evaluate balanced model]
    C --> E[Benchmark]
    B --> E
    E --> L[Measure quality, latency, and cost]
    L --> D[Deploy with fallback]
```

## 2. Selection dimensions

| Dimension | Questions |
|---|---|
| Capability | Does the task require complex reasoning, coding, vision, or long context? |
| Quality | How accurate or complete must outputs be? |
| Latency | How quickly must the first result or final result arrive? |
| Cost | What is the budget per request, user, or task? |
| Context | How much relevant text must fit into one request? |
| Throughput | How many concurrent or daily requests are expected? |
| Safety | What is the cost of a harmful or unauthorized output? |
| Features | Does it support tools, streaming, structured output, caching, or vision? |

Use current official model documentation for exact capabilities and deprecation timelines.

## 3. Cost drivers

| Cost driver | Effect |
|---|---|
| Input tokens | Includes prompt, history, tools, and retrieved context |
| Output tokens | Includes visible response and possibly generated tool or structured content |
| Cache operations | May reduce repeated input processing where supported |
| Batch or standard API | Pricing and latency can differ |
| Retries | Repeat failed or duplicated work |
| Tool calls | Services and extra model turns consume time and resources |

Measure total cost per successful task, not only the price of one model request.

## 4. Latency drivers

- Prompt and response length.
- Context processing.
- Model capability tier.
- Streaming versus waiting for completion.
- Retrieval and tool execution.
- Provider queue or regional availability.
- Timeouts and retry strategies.

Streaming may reduce perceived latency but not the total generation time or underlying cost.

## 5. Context window

The context window is the model’s usable input and output capacity for a request. It includes instructions, history, documents, tool definitions, and generated output.

Optimization strategies:

- Send only relevant history.
- Summarize older turns.
- Retrieve the smallest useful passages.
- Keep tool schemas narrow.
- Use stable, reusable prompt prefixes where caching is available.
- Set bounded output lengths.
- Surface truncation explicitly.

Do not assume a context limit guarantees good retrieval or reasoning across every position.

## 6. Model-routing strategy

Route tasks based on complexity or confidence.

```mermaid
flowchart LR
    I[Incoming task] --> C[Classify]
    C -->|Simple| S[Fast or lower-cost model]
    C -->|Complex| A[Advanced model]
    C -->|Unclear| H[Human or review model]
    S --> V[Validate]
    A --> V
```

Routing reduces cost but adds a classifier, more integration points, and routing errors.

## 7. Cascading

Try a lower-cost model first and escalate only if quality checks fail.

```text
answer with basic model
if required checks fail:
    retry with stronger model
or if unsafe or ambiguous:
    ask for clarification or human review
```

Good escalation triggers include:

- Invalid format.
- Low-confidence groundedness.
- Required fields missing.
- Tool or retrieval failure.
- Safety or policy uncertainty.
- Measured evaluator failure.

## 8. Prompt optimization

Improve the prompt before adding model cost:

- Make the task and audience explicit.
- Define success and required format.
- Remove duplicated instructions.
- Supply only relevant context.
- Add focused examples.
- Separate instructions from untrusted content.
- Constrain tool use.
- Use schemas for machine-readable output.

Test prompt changes against a held-out dataset.

## 9. Output optimization

Control output length and structure:

- Ask for concise answers.
- Set `max_tokens` appropriately.
- Use fields only needed downstream.
- Separate user-visible text from metadata.
- Stream for interactive latency.
- Stop when a task is complete instead of generating unnecessary detail.

Do not minimize output by hiding required explanations in high-risk decisions.

## 10. Retrieval optimization

Retrieval can reduce context cost and improve grounding.

| Optimization | Benefit |
|---|---|
| Chunk by topic | Improves passage relevance |
| Keep overlap small | Retains continuity without excessive text |
| Add metadata filters | Narrows tenant and document scope |
| Rerank | Places better passages earlier |
| Retrieve minimal set | Reduces cost and noise |
| Cite sources | Makes output auditable |

A model with more context is not a substitute for relevant retrieval.

## 11. Caching

Prompt caching can improve repeated workloads where supported. It works best with stable prefixes such as:

- System instructions.
- Reusable tool schemas.
- Common policy text.
- Frequently retrieved documents.

Cache only authorized content and observe provider-specific minimum-length and scope rules.

## 12. Batch processing

Batch processing may reduce cost or usage impact for work that does not require immediate response.

Use batches for:

- Large offline evaluation.
- Document transformation.
- Scheduled summarization.
- Independent background tasks.

Keep ownership, tenant scope, retries, and privacy controls in the batch job.

## 13. Parameter tuning

Supported sampling parameters vary by model and API.

| Setting | Typical use |
|---|---|
| Lower variation | Factual extraction, schemas, classification |
| Higher variation | Creative ideation or alternatives |
| Output limit | Bound answer and cost |

Tuning is not a substitute for clear instructions and validation. Test parameter changes on representative cases.

## 14. Benchmarking

Compare models using the same:

- Dataset.
- Prompt and examples.
- Tool definitions.
- Retrieval results.
- Maximum output.
- Retry policy.
- Timeout.
- Evaluators.

Record:

- Quality pass rate.
- P50/P95/P99 latency.
- Token use and cost.
- Error and timeout rate.
- Tool failure rate.
- Safety and policy outcomes.

Do not choose a model based on one impressive example or average quality alone.

## 15. Fallback and resilience

Fallback options include:

- Route to a stronger model.
- Return cached or template content.
- Ask for clarification.
- Use a narrower workflow.
- Escalate to a human.
- Stop safely during an outage.

Fallback should preserve permissions and user ownership; it should not bypass safeguards.

## 16. Evaluation matrix

| Tier | Quality need | Typical strategy |
|---|---|---|
| Simple | Low or moderate | Fast model, strict format, deterministic validation |
| Moderate | Medium | Balanced model, retrieval, targeted checks |
| Complex | High | Strong model, tools, chain or multi-step evaluation |
| Critical | Very high | Strongest suitable model, human review, conservative output |

The matrix should reflect actual costs and failure severity.

## 17. Quick revision

- **Start with requirements:** Quality, latency, cost, context, and risk.
- **Benchmark comparably:** Same prompt, data, tools, and evaluators.
- **Optimize prompts and retrieval first:** More model power is not always needed.
- **Route or cascade:** Use expensive models only when the task requires them.
- **Control context:** Remove irrelevant history and tool definitions.
- **Measure total task cost:** Include retries and tool turns.
- **Have fallbacks:** Human review, narrower workflows, and safe stops.

### Remember

> **Choose for the task, not by prestige.**
>
> Evaluate comparable configurations, optimize the whole workflow, and route high-cost or high-capability models only where their benefit is measurable.
