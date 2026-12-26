---
applyTo: "**/*.{java,kt,kts,gradle,properties,sql,ts,tsx,js,jsx,html,css,scss,json,yml,yaml,toml}"
---

# Production-grade cross-stack practices

These rules complement language/platform instructions and are mandatory for production-facing changes.

## Logging

- Use structured key/value or JSON logging through a repository-supported logger.
- Include timestamp emitted by the runtime, severity, correlation/request/trace identifiers, service/component, operation/outcome, duration only when useful, and non-sensitive domain identifiers.
- Do not log credentials, authorization/session tokens, secrets, full request/response payloads, payment/health/high-risk personal data, or other sensitive values unless policy-approved and minimized.
- Do not log and rethrow the same exception at multiple layers; choose ownership and retain a cause/root context.
- Sample or rate-limit high-volume non-actionable logs; never suppress security or audit requirements.
- Emit security/audit events with actor, action, resource, outcome, correlation/request ID, timestamp, and policy-approved context.

## Request and response schemas

- Define versioned, typed request/query/path/header and response schemas.
- Validate required fields, formats, ranges, lengths, enumerations, unknown-field policy, and size limits at ingress.
- Use canonical, documented error/problem schemas with stable codes and safe messages.
- Never expose stack traces, internal hosts, SQL, secrets, or persistence/framework representations.
- Return pagination/filter/sort metadata consistently and bound page sizes/result counts.
- Keep API/client DTOs explicit and stable; do not blindly serialize domain/persistence objects.

## Querying and persistence

- Use parameterized/prepared queries or typed repository APIs; never concatenate untrusted SQL.
- Prevent unbounded reads and N+1 behavior; paginate, project, and filter server-side.
- Use migrations and constraints for integrity; verify critical plans/indexes from production-like data.
- Keep transactions short and explicitly define isolation/concurrency/duplicate/retry behavior.
- Use pools/timeouts/statement limits appropriate to workload and environment.

## Configuration and secrets

- Use typed, environment-specific configuration with validated startup behavior.
- Secrets must come from approved secret/configuration services or injected environment mechanisms; never commit or log them.
- Separate public build-time values from runtime secrets.
- Fail closed on invalid security/configuration values unless an approved compatibility default is explicit.

## Observability and operations

- Emit structured, actionable metrics and traces for critical operations and dependencies.
- Propagate and log correlation/trace IDs consistently.
- Define health/readiness, startup/shutdown, alert, and runbook behavior.
- Avoid cardinality explosions from IDs/user values/PII in metric names or labels.

## Testing and performance

- Test critical paths, authorization boundaries, validation, failure/retry/timeout, idempotency, duplicate delivery, and recovery.
- Use measurable budgets and production-like test data without exposing sensitive production data.
- Do not claim performance/security checks passed unless executed or explicitly identified as recommended/unrun.
