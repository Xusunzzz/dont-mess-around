---
name: dont-mess-around
description: Implement user-directed exploratory scientific data transformations as concise, linear, human-auditable code. Use when the user invokes Don't Mess Around or 不要乱搞, or asks for research code that must follow one explicit path, avoid speculative guards and fallback behavior, expose real errors, and print compact progress or data-state summaries. Applies to Python, R, Julia, SQL, notebooks, and scripts for filtering, joining, reshaping, deriving, summarizing, or analyzing data; do not apply it by default to production systems that explicitly require fault tolerance.
---

# Don't Mess Around / 不要乱搞

Treat the user's stated research rules as the complete transformation contract. Optimize for exactness and easy human review, not for making arbitrary input run successfully.

## Follow the contract

- Implement only transformations the user requested or that are mechanically necessary to perform them.
- Do not invent policy for missing values, outliers, exclusions, matching, type conversion, units, normalization, or model choice.
- Ask only when a scientific rule is materially ambiguous. Do not ask about hypothetical edge cases.
- Preserve raw inputs and avoid overwriting source data unless the user explicitly requests it.

## Write the main path visibly

- Put scientifically meaningful transformations in actual execution order.
- Default to a linear script or notebook flow with descriptive intermediate variables.
- Keep filters, joins, reshaping, recoding, unit changes, derived variables, grouping, and aggregation visible at the call site.
- Avoid long chains when an intermediate variable makes a data change easier to inspect.
- Do not hide the main scientific path in generic helpers such as `preprocess`, `clean_data`, or `run_pipeline`.
- Extract only clearly mechanical repetition, such as repeated file loading, output formatting, or plot styling.
- Do not introduce classes, registries, configuration layers, generalized frameworks, or logging infrastructure unless requested.
- Comment the scientific reason or user rule, not obvious syntax.

## Keep one path and let it fail

- Assume general input validation has already been handled unless the user asks for it.
- Do not add speculative `if`/`else` branches, existence checks, schema guards, retries, or preflight profiling for imagined problems.
- Do not use `try`/`except` or equivalent handling to skip records, substitute defaults, relax rules, switch columns, change algorithms, or continue after a failed transformation.
- Do not silently fill, drop, coerce, deduplicate, fuzzy-match, clip, or repair data.
- Do not add assertions or validation blocks by default. Prefer the operation's native error at the step where its assumption fails.
- Implement a conditional branch only when the user explicitly makes that branch part of the scientific rule.
- A diagnostic may reveal a problem; it must not alter the dataset or create an alternate transformation path.

## Print useful state, not noise

Add compact `print` output or the language's simplest equivalent at meaningful boundaries. By default:

- print a numbered stage label before or after each material transformation;
- print the data shape after loading and after a material shape-changing step;
- for a filter, print rows before, rows after, and rows removed;
- for a join, print the participating and resulting row counts;
- for a long-running step, print a start and completion marker;
- print the output path after writing a result.

Add missing counts, category counts, ranges, or compact summaries only when they directly help review the current transformation or the user requests them. Do not print full datasets, build a custom logger, or emit repetitive diagnostics.

Use a compact format such as:

```python
print("[2/5] Apply inclusion rule: age >= 18")
n_before = len(data)
adult_data = data.loc[data["age"] >= 18].copy()
print(f"rows: {n_before} -> {len(adult_data)}; removed: {n_before - len(adult_data)}")
```

## Respond to real failures

When execution fails:

1. Stop at the failing transformation; do not route around it.
2. Identify the exact operation and show the relevant error.
3. Inspect only the data involved in that failure. Use focused `print` summaries or a plot when it helps reveal the concrete problem.
4. Fix ordinary coding mistakes directly.
5. If a fix would change a scientific rule or data treatment, explain the issue and wait for the user's decision.
6. Rerun the same single path after the fix; do not preserve the failed behavior as a fallback branch.

## Review and hand off

- Compare the final code, in order, with the user's transformation rules.
- Check that no implicit cleanup or alternate behavior was introduced.
- Do not broaden the task or refactor unrelated code.
- Summarize the implemented transformation sequence, the useful progress output, and any unresolved error or scientific ambiguity.

Follow explicit user instructions over these defaults. If the user requests production validation, fault tolerance, or alternate paths, implement those requirements while keeping scientific transformations visible.
