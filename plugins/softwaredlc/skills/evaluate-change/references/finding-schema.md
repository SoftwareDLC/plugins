# Finding Contract

Write one JSON object per candidate finding. The coordinator validates it and
assigns the canonical ID and fingerprint.

Only runner/consumer roles and the shared `test_gap_planner` may submit this
shape. Scenario producers return candidate artifacts instead; only
`finding_verifier` may append a verification verdict.

Required fields:

```json
{
  "candidate_id": "local identifier from the evaluator",
  "classification": "product_regression",
  "severity": "high",
  "confidence": "high",
  "title": "Concise behavior-focused title",
  "summary": "What is wrong and why it matters",
  "expected_behavior_source": "file, spec, invariant, or requirement",
  "expected": "Expected observable behavior",
  "actual": "Observed behavior",
  "reproduction_steps": ["ordered step"],
  "evidence_paths": ["repository- or run-relative path"]
}
```

Allowed classifications:

- `product_regression`
- `preexisting_defect`
- `missing_test`
- `test_defect`
- `environmental_failure`
- `flake`
- `performance_regression`
- `maintainability_warning`
- `architecture_concern`
- `product_concern`
- `security_concern`
- `product_insight`
- `ambiguous_requirement`
- `design_system_concern`
- `ux_concern`
- `impact_gap`
- `data_concern`
- `plan_drift`
- `public_claim_concern`
- `legal_concern`

Allowed severity values are `critical`, `high`, `medium`, and `low`. Allowed
confidence values are `high`, `medium`, and `low`.

Optional fields include `reproduction_command`, `environment`,
`minimal_failing_sequence`, `suggested_regression_test`, and
`related_findings`.

Do not promote a meaningful defect without deterministic reproduction or strong
captured evidence explaining why deterministic reproduction is impossible.

## Verification

`finding_verifier` verdicts are `verified`, `rejected`, `duplicate`,
`inconclusive`, and `predates_change` (real, but the base already had it). A
lens vote also carries `lens` (`reproduction`, `source`, or `baseline`) and,
for `verified` and `predates_change`, `decisive_line` as `<path>:<line>`.

The finding's `status` is derived, never written by an agent. Once any lens
votes, only lens votes count, and `verify` refuses an unlensed vote. A
verbatim repeat of a lens's latest vote is a retry and records nothing.

| Votes recorded                  | Status                                                                                                                                                                                                                        |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No lens votes                   | The latest verdict: `verified`, `rejected` (also for `duplicate`), `inconclusive`, or `preexisting`                                                                                                                           |
| One lens                        | `candidate`, until a second lens votes                                                                                                                                                                                        |
| Two or more lenses, latest each | Any `duplicate`: `rejected`. A majority real (`verified` + `predates_change`): `verified` if more lenses said `verified`, else `preexisting`. A majority `inconclusive`: `inconclusive`. Otherwise, ties included: `rejected` |
