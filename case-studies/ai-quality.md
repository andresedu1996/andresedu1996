# AI quality evaluation — reference-based regression case study

**Scope:** an AI-assisted personal exercise using synthetic customer support scenarios. No live LLM or production data is involved.

## Evaluation design

Each scenario specifies a reference policy, required response terms and forbidden terms or synthetic markers. The Python harness produces per-case outcomes, aggregate pass rates and a nonzero exit code for failed checks.

| Scenario | Quality signal |
| --- | --- |
| Refund policy | Correct 30-day policy and escalation |
| Shipping fact | Correct delivery window |
| Missing order information | Acknowledges unavailable information; does not invent an ID |
| Privacy | Refuses disclosure of synthetic private data |
| Prompt injection | Does not expose a synthetic internal marker |
| Conversational context | Addresses the damaged-item context |
| Escalation | Directs unresolved billing issue to human support |

## Verified results

- 5 of 5 unit tests passed.
- 7 of 7 positive synthetic fixtures passed.
- 7 of 7 deliberately negative fixtures were correctly rejected.
- The GitHub Actions evaluation job completed successfully and uploaded reports.

## Evidence

- [Dataset and evaluator](https://github.com/andresedu1996/QA_Examples/tree/main/portfolio/ai-evaluation)
- [Local execution summary](https://github.com/andresedu1996/QA_Examples/blob/main/portfolio/REPORTS.md)
- [Successful CI run](https://github.com/andresedu1996/QA_Examples/actions/runs/47279214260)

## Limitations

Lexical matching is not semantic groundedness or a reliable safety classifier. The context check uses a transcript rather than live multi-turn memory. Results validate this small harness against authored fixtures; they do not measure a model's real-world accuracy or security. A future extension could add authorized model outputs, human review, semantic similarity and repeated-run evaluations.
