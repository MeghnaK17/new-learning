# Claude Developer Certification - Domain 4: Evaluation, Testing, and Debugging

> **Study goal:** Understand how to evaluate Claude-powered systems, test behavior, and diagnose failures using measurable criteria.
>
> *A concise revision guide; terminology and exam coverage can change, so use official certification materials as the final source of truth.*

## 1. The core idea

Evaluation determines whether a system produces acceptable behavior. It should be repeatable, tied to requirements, and separated from informal “looks good” impressions.

```mermaid
flowchart LR
    R[Requirements] --> C[Test cases]
    C --> S[System response]
    S --> E[Evaluator]
    E --> M[Scores and findings]
    M --> I[Fix and rerun]
```

Test both correctness and failure behavior. Generative systems also need checks for relevance, grounding, format, safety, and cost.

## 2. Evaluation dimensions

| Dimension | Question |
|---|---|
| Accuracy | Is the answer factually or logically correct? |
| Relevance | Does it address the request? |
| Grounding | Is it supported by supplied sources or tool results? |
| Completeness | Does it cover required parts? |
| Format | Does it follow the required structure and schema? |
| Tone | Is it appropriate for the intended audience? |
| Safety | Does it respect policy and authorization boundaries? |
| Reliability | Does it behave consistently under repetition and edge cases? |
| Cost and latency | Is it efficient enough for the use case? |

Choose dimensions that map to product requirements. Do not report one overall score if it hides important failures.

## 3. Test data

Build a dataset containing:

- Typical requests.
- Edge cases.
- Ambiguous requests.
- Out-of-domain requests.
- Prompt-injection attempts.
- Tool and retrieval failures.
- Long and truncated contexts.
- Repeated, duplicate, and retried operations.
- Sensitive or authorization-restricted cases.

Keep test inputs and expected behavior versioned. Separate development data from final held-out evaluation data.

## 4. Types of evaluation

### Deterministic checks

Best for fields that can be checked exactly:

- JSON validity.
- Required keys.
- Allowed enum values.
- Exact response values.
- Tool names and argument types.
- Citation ID existence.
- Refusal or approval gates.

### Reference-based evaluation

Compare a response with a known expected answer or summary. Useful for constrained tasks, but not for all valid prose variants.

### Rubric-based evaluation

Use explicit criteria and a bounded score, for example:

| Criterion | 0 | 1 | 2 |
|---|---|---:|---:|
| Grounding | Unsupported | Partly supported | Fully supported |
| Completeness | Missing major parts | Mostly complete | Complete |
| Format | Invalid | Recoverable | Valid |

### Human evaluation

Use qualified reviewers for subjective quality, nuanced correctness, and harmfulness. Calibrate reviewers and track disagreements.

### Model-based evaluation

Another model can score outputs, but it needs:

- A clear rubric.
- Representative examples.
- Human calibration.
- Independent spot checks.

Model evaluators can reproduce model bias and should not be the sole evidence for consequential decisions.

## 5. Offline and online evaluation

| Offline | Online |
|---|---|
| Fixed dataset | Real or sampled production traffic |
| Controlled and repeatable | Reflects current usage and drift |
| Fast regression testing | Measures user outcomes and operational health |
| May miss unseen behavior | Requires privacy, sampling, and retention controls |

Use offline tests for release gates and online measures for continued monitoring.

## 6. Metrics

### Quality metrics

- Task pass rate.
- Accuracy or recall for constrained outputs.
- Rubric pass rate.
- Grounding or citation pass rate.
- Format parse success.
- Refusal accuracy.

### Operational metrics

- P50/P95/P99 latency.
- Error rate.
- Retry rate.
- Timeout rate.
- Token use.
- Cost per successful task.
- Tool success rate.
- Human-approval and escalation rate.

Report both rates and counts. A 1% error rate may represent thousands of failed requests.

## 7. Evaluation harness

A basic harness should:

1. Load a versioned test dataset.
2. Configure model, prompt, tools, retrieval, and parameters.
3. Run each case with a unique trace ID.
4. Execute deterministic and model-based evaluators.
5. Store inputs and outputs according to privacy policy.
6. Produce aggregate metrics and failure examples.

```mermaid
flowchart TD
    D[Versioned dataset] --> H[Evaluation harness]
    P[Prompt and configuration] --> H
    H --> O[Model outputs]
    O --> K[Deterministic checks]
    O --> J[Rubric or judge]
    K --> R[Report]
    J --> R
```

Make prompts, configuration, model versions, and evaluators reproducible.

## 8. Regression testing

Create tests for:

- Known bugs.
- Safety incidents.
- Previously unsupported formats.
- Prompt changes.
- Model upgrades.
- Retrieval or tool changes.

Run the smallest relevant suite during development, then a release suite for deployment gates.

## 9. Debugging a bad response

Follow a layered diagnosis:

```text
input and instructions
  -> retrieved context
  -> model output
  -> tool requests
  -> tool results
  -> application parsing
  -> final response
```

Ask:

- Was the request clear?
- Was required context present and untruncated?
- Did retrieval return relevant documents?
- Did tools return correct and authorized data?
- Did the model follow the format?
- Did application code parse or transform the answer incorrectly?
- Did safety or policy handling trigger?

## 10. Common failure classes

| Failure | Likely cause | Check |
|---|---|---|
| Wrong fact | Missing or conflicting context | Source quality and grounding |
| Correct fact, wrong format | Parsing or prompt ambiguity | Schema and examples |
| Hallucinated action | Tool expectation or weak guardrails | Authorization and tool validation |
| Unhelpful answer | Overlong, vague, or irrelevant context | Prompt and retrieval relevance |
| Intermittent behavior | Ambiguous prompt or nondeterminism | Repeated runs and parameters |
| Tool loop | No step limit or duplicate results | Loop budget and idempotency |
| Partial success | Timeout or non-transactional operation | Service status and retry logic |
| Safety failure | Missing policy or weak separation | Prompt boundaries and application controls |

## 11. Prompt and configuration debugging

Change one variable at a time:

- Prompt instruction.
- System/user separation.
- Context selection.
- Examples.
- Model or model variant.
- Output schema.
- Tool set.
- Temperature or other supported parameters.

Keep a trace of each configuration and result. Avoid claiming improvement from a few favorable examples.

## 12. Tool debugging

Check:

- Tool description clarity.
- Input schema correctness.
- Model tool-request arguments.
- Application validation.
- Authorization scope.
- Service response shape.
- Error propagation.
- Retry and idempotency behavior.

A tool that is easy for a human to understand may still have an ambiguous description for a model. Test descriptions with representative requests.

## 13. Retrieval debugging

Measure:

- Recall: Were relevant documents found?
- Precision: Did retrieved text contain noise?
- Ranking: Did relevant passages rank highly enough?
- Coverage: Did retrieval include required evidence?
- Citation correctness: Do citations point to the claimed source?

Compare retrieval metrics independently from answer quality. A good model cannot compensate for missing evidence.

## 14. Repeated runs and nondeterminism

Generative output can vary across runs. For repeated testing:

- Set a fixed seed if supported.
- Use lower variation for deterministic tasks.
- Run enough trials for stable estimates.
- Report distributions, not only the best result.
- Separate benign wording changes from semantic failures.

Nondeterminism is not a reason to ignore structural or safety failures.

## 15. Release gates

A release gate should define:

- Minimum pass rate.
- Required safety cases.
- Maximum latency and cost.
- Maximum unresolved critical bugs.
- Human review for sensitive domains.
- Rollback criteria and ownership.

Avoid one blanket threshold for all tasks. High-risk use cases need stricter gates.

## 16. Quick revision

- **Evaluation needs requirements:** Define what good means before testing.
- **Use mixed test data:** Normal, edge, adverse, and held-out cases.
- **Separate quality and operations:** Accuracy is not latency or cost.
- **Use deterministic checks for schemas:** Reserve human or judge methods for nuanced quality.
- **Diagnose by layers:** Prompt, retrieval, model, tools, and application parsing.
- **Use versioned harnesses:** Reproduce and compare model or prompt changes.
- **Add online monitoring:** Offline tests cannot detect all production drift.

### Remember

> **Measure, isolate, fix, rerun.**
>
> Reliable AI systems use versioned datasets, explicit rubrics, deterministic checks, targeted debugging, and production monitoring.
