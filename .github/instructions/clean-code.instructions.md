---
applyTo: "**/*.{java,kt,kts,gradle,properties,yml,yaml,json,sql,ts,tsx,js,jsx,html,css,scss}"
---

# Clean-code instructions

These rules apply to all implementation languages and configuration changed in this repository.

## Structure and naming

- Express intent through names for domains, operations, boundaries, errors, and invariants; avoid abbreviations and implementation leakage.
- Keep functions/procedures small, cohesive, and at one level of abstraction.
- Prefer explicit control flow and minimal mutable state.
- Separate domain/application concerns from framework, I/O, persistence, transport, and deployment concerns.
- Extract shared behavior only when contracts are stable or reuse removes meaningful invariant/security risk.
- Avoid speculative abstraction, generic "utils," boolean-parameter overloads, and framework-wide base classes.
- Keep public APIs narrow, stable, typed, and backward-compatible.

## Reliability and correctness

- Fail explicitly with typed/domain or problem-specific errors; do not swallow, replace, or stringify root failures.
- Validate at boundaries and enforce invariants closer to domain/application operations.
- Account for null/optional values, concurrency, cancellation, partial failure, retries, duplicates, idempotency, and timeout behavior.
- Make side effects visible; keep transactions and request scopes short.
- Treat errors, logs, metrics, and traces as observable product behavior.
- Do not optimize before measuring; document measured budgets and avoid complexity without evidence.

## Reviewable changes

- Preserve established repository patterns unless a documented improvement is in scope.
- Keep diffs focused and coherent; do not mix refactoring with behavior changes unless required.
- Add focused tests for changed behavior and meaningful edge/failure cases.
- Update directly affected contracts and documentation.
- Run targeted checks and broader relevant checks where practical.
