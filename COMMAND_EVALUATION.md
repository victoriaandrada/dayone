# Command Evaluation: Repeatability Test (3x Per Command)

Date: 2026-07-14

## Scope

Combination used in all runs:

- employee: Ada Lovelace
- email: ada@example.com
- profile: backend-dev
- project: payments-platform

Commands tested (each executed 3 times):

1. python -m agent.app --employee "Ada Lovelace" --email ada@example.com --profile backend-dev --project payments-platform
2. AWS_PROFILE=bedrock-workshop-iam python -m agent.strands_agent --employee "Ada Lovelace" --email ada@example.com --profile backend-dev --project payments-platform

Execution note:

- Runs were executed inside .venv with dependencies installed.
- Comparison here is within the same command across repeated runs.

## Results by Run

### Command 1: agent.app

| Run | Exit code | Stdout lines | Stderr lines | Stdout SHA-256 |
|---|---:|---:|---:|---|
| 1 | 0 | 105 | 0 | c782dbb766c09d9f5c0ea5c90572134ff8240db93bd07c237c4b722bdbd45eb4 |
| 2 | 0 | 105 | 0 | c782dbb766c09d9f5c0ea5c90572134ff8240db93bd07c237c4b722bdbd45eb4 |
| 3 | 0 | 105 | 0 | c782dbb766c09d9f5c0ea5c90572134ff8240db93bd07c237c4b722bdbd45eb4 |

Repeatability conclusion for command 1:

- Fully stable in this test (identical output across all 3 runs).

### Command 2: strands_agent with AWS_PROFILE

| Run | Exit code | Stdout lines | Stderr lines | Stdout SHA-256 |
|---|---:|---:|---:|---|
| 1 | 0 | 94 | 0 | 1cc6fc9ea7574b289514e558781156bdb09493b42635f51fd6d732652726f6e9 |
| 2 | 0 | 228 | 0 | 5743279ea083c2321d08fe393bcf0a97c8738e68d13024c5c888ecb8010ef475 |
| 3 | 0 | 72 | 0 | 5cb3e28a484b6dac85c33111ed8a132fe1ca9fba3c5a1b37995d3bf804ebcf8f |

Repeatability conclusion for command 2:

- Operationally stable (always exit code 0, no stderr).
- Text output is not byte-identical across runs (different lengths and hashes).
- Variability is mainly in narration/formatting style from the LLM path.

## Same-Command Comparison Summary

1. agent.app: deterministic output in this scenario (3/3 identical).
2. strands_agent: non-deterministic text rendering in this scenario (3/3 different), but all runs succeeded and produced onboarding content.
3. For strict repeatability checks, compare normalized content or structured fields, not raw full text, when testing strands_agent.

## Normalized Concept Table (strands_agent Run 1 vs 2 vs 3)

Legend:

- Present = concept appears clearly in the run.
- Variant = same concept appears with different wording/format/detail.

| Concept | Run 1 | Run 2 | Run 3 | Notes |
|---|---|---|---|---|
| Tool orchestration steps (load_profile, load_project, generate_onboarding_plan) | Present | Present | Present | Same workflow in all runs. |
| Onboarding objective for Ada + backend-dev + payments-platform | Present | Present | Present | Same target context. |
| Day 1 checklist concept | Present | Present | Present | Formatting differs (bullets/checkbox/numbered). |
| Week 1 checklist concept | Present | Present | Present | Same tasks, style varies. |
| First task recommendations | Present | Present | Variant | Run 3 is more summary-style than explicit "Suggested first tasks" section. |
| Repository set (payments-api, payments-worker, payments-infra) | Present | Present | Present | Same repo identities in all runs. |
| Repository clone/bootstrap command details | Variant | Present | Variant | Run 2 includes full command blocks; Runs 1 and 3 summarize. |
| Permissions model (AWS + repo + CI/CD) | Present | Present | Present | Same permission intent; labels differ (Expected Permissions vs Permissions Setup). |
| Risk/safety guardrails (no initial prod write, approval needed) | Present | Present | Present | Same policy meaning with wording differences. |
| Documentation links section | Variant | Present | Variant | Run 2 explicitly lists docs section; others imply/document less explicitly. |
| Project business goal section | Variant | Present | Variant | Most explicit in Run 2. |
| Architecture summary section | Variant | Present | Variant | Most explicit in Run 2. |
| Next-steps call to action | Variant | Present | Variant | Run 2 gives explicit next-steps paragraph. |
| Offer to mark steps done via write tool | Variant | Present | Variant | Explicit in Run 2 only. |

Normalized conclusion:

1. Semantic core is stable across all 3 runs.
2. Variability is primarily presentation-level (tone, sectioning, granularity).
3. Runs differ most in depth, not in core onboarding meaning.

## Artifacts

Raw artifacts for this repeatability test:

- .tmp_eval_repeat/summary.tsv
- .tmp_eval_repeat/app_1.out
- .tmp_eval_repeat/app_2.out
- .tmp_eval_repeat/app_3.out
- .tmp_eval_repeat/strands_1.out
- .tmp_eval_repeat/strands_2.out
- .tmp_eval_repeat/strands_3.out

---

## Bug Finding: strands_agent output is duplicated within each run

Date found: 2026-07-15

### Observation

Every output file from the strands_agent command contains the plan content **printed twice**. The duplication is present in all 6 runs across both test batches (.tmp_eval_repeat and .tmp_eval_repeat2).

Evidence:

| File | Total lines | Unique lines | Duplication ratio |
|---|---:|---:|---:|
| .tmp_eval_repeat/strands_1.out | 94 | 40 | ~58% duplicate |
| .tmp_eval_repeat/strands_2.out | 228 | 79 | ~66% duplicate |
| .tmp_eval_repeat/strands_3.out | 72 | 33 | ~55% duplicate |
| .tmp_eval_repeat2/strands_1.out | 232 | 80 | ~66% duplicate |
| .tmp_eval_repeat2/strands_2.out | 232 | 80 | ~66% duplicate |
| .tmp_eval_repeat2/strands_3.out | 232 | 79 | ~66% duplicate |

The boundary between the two copies is identifiable: the last line of the first copy ends with the closing summary sentence and emoji, immediately followed (no newline) by the agent's preamble sentence starting the second copy.

### Root cause

In `agent/strands_agent.py`, `main()` contains:

```python
result = agent(prompt)
print(result)
```

The Strands SDK **streams the agent response live to stdout** as it runs (first copy). After the call returns, `print(result)` prints the full final result object **a second time** (second copy). The two copies differ slightly: the first includes the tool-call preamble lines (`Tool #1: load_profile`, etc.), the second starts directly at the plan body.

### Impact on previous test results

The output line counts and SHA-256 hashes recorded in the Results by Run tables above reflect the duplicated output. The actual unique plan content per run is roughly half the reported line count.

### Fix

Remove the `print(result)` call on line 202 of `agent/strands_agent.py`. The SDK already handles streaming output; the explicit print is redundant and causes the duplication.

---

## Batch 3 Repeatability Test (repeat3)

Date: 2026-07-15

### Metrics

| Run | Exit code | Total lines | Unique lines | Stderr lines | Stdout SHA-256 |
|---|---:|---:|---:|---:|---|
| 1 | 0 | 118 | 79 | 0 | b40e992c2f58f3508d39740de18319389259cc257af4c2e23fe5a354da43db17 |
| 2 | 0 | 118 | 79 | 0 | a7f3ed226244380320722456887a78ab662af90c15dac0bad9bc870b094cd384 |
| 3 | 0 | 118 | 79 | 0 | 6436d7c2a23d0d3831f31ad966194b33b42672d9464158a687a1f126d4a8fe97 |

Unique/total ratio is ~67% across all 3 runs, significantly less duplication than batch 2 (~34%). These outputs are effectively single copies of the plan.

### Concept Check

| Concept | Run 1 | Run 2 | Run 3 | Notes |
|---|---|---|---|---|
| Tool workflow (load_profile → load_project → generate_onboarding_plan) | Present | Present | Present | Identical in all 3. |
| Employee / profile / project identity | Present | Present | Present | Identical in all 3. |
| Project business goal | Present | Present | Present | Identical text all 3. |
| Architecture summary | Present | Present | Present | Identical text all 3. |
| Permissions (AWS + repo + CI/CD) | Present | Present | Present | Identical values all 3. |
| Repositories + clone commands | Present | Present | Present | Identical commands all 3. |
| Day 1 checklist | Present | Present | Present | Identical items all 3; same `[ ]` format. |
| Week 1 checklist | Present | Present | Present | Identical items all 3; same `[ ]` format. |
| Suggested first tasks | Present | Present | Present | Identical text all 3. |
| Documentation links | Present | Present | Present | Identical paths all 3. |
| Approvals required | Present | Present | Present | Same values; Run 3 adds ⚠️ emoji, Runs 1–2 do not. |
| Risk notes | Present | Present | Present | Same policy; Run 3 adds ⚠️ emoji, Runs 1–2 do not. |
| MVP status section | Present | Present | Present | Identical text all 3. |
| Closing/next-steps sentence | Variant | Variant | Variant | Different phrasing per run; only this line differs. |

### Batch 3 Conclusion

1. 13 of 14 concepts are present with identical text across all 3 runs.
2. The only variation is the one-line closing sentence appended after the structured plan body.
3. Compared to batch 1 (highly variable format) and batch 2 (heavy duplication), batch 3 shows the model can produce stable structured output when the response format converges.
4. The structured plan body is near-identical across runs; remaining hash differences are attributable to the closing sentence variation and minor emoji usage.

### Artifacts

- .tmp_eval_repeat3/summary.tsv
- .tmp_eval_repeat3/strands_1.out
- .tmp_eval_repeat3/strands_2.out
- .tmp_eval_repeat3/strands_3.out