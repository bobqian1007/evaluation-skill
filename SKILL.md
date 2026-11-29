---
name: evaluation-skill
description: Benchmark an OpenSpec agent or algorithm change. Replay captured production traffic against baseline and candidate in a test environment, include supplemental local datasets, and report regressions.
---

# Evaluate agent and algorithm changes

Use the change passed by [verification-skill](../verification-skill/SKILL.md). If invoked directly, use its change resolution, initialization, and evaluation readiness checks. Write artifacts under the selected change's `evaluation/` directory. Consult the verification technology notes at `knowledge/technology/verification.md` in the owning control worktree for dataset locations, access, and runner guidance.

## Plan the benchmark

Read the requirements, technical design, and affected component's existing benchmarks. In `evaluation-plan.md`, record:

- The agent or algorithm and behavior under evaluation, baseline and candidate revisions or deployments, test target, and runner or evaluator configuration.
- The approved production-traffic capture source, sample window, selection rules, relevant slices, and immutable dataset ID or version. Document any transformation, redaction, or replay input mapping through the runbook. Register user-provided local datasets with their versions and expected outputs or scoring criteria as supplemental coverage.
- The metric definitions and direction, tolerance or acceptance thresholds, minimum coverage, and comparison method. Use applicable measures of quality or task success and operational performance such as latency, errors, or cost. Set thresholds before execution. For variable outputs, document the repeat count, seed when supported, judge or rubric version, and aggregation method.

## Run the comparison

Replay the same versioned inputs against baseline and candidate in the designated test environment. Match the harness, fixtures, evaluation settings, and conditions except for the intended change. Use documented test dependencies or stubs for side-effecting tools. Treat captured requests and responses as inputs to the runner. Run supplemental local datasets with the same paired comparison and retain per-dataset results.

If traffic, access, a comparable baseline, or an acceptance criterion is missing, record the gap and continue any independent preparation or supplemental evaluation that is ready. Required production-traffic replay remains outstanding until comparable evidence is available.

## Report the outcome

In `evaluation-report.md`, record the run date and IDs, revisions, dataset versions, actual commands or run steps, sample counts and exclusions, and links to permitted evidence. Report baseline and candidate values, deltas and thresholds per metric and relevant slice. Cite representative regressions by case ID and note uncertainty or comparability limits. Keep raw traffic and sensitive results in the approved store.

Use `Pass` when comparable required runs meet the predefined criteria, `Fail` when comparable evidence establishes a regression outside the criteria, and `Blocked` when missing or incomparable evidence prevents a verdict. Use `Pending` while preparing an unexecuted benchmark. Include missing required coverage even if another result already establishes a failure.
