---
applyTo: "**/*.{java,kt,kts,gradle,properties,sql,ts,tsx,js,jsx,html,css,scss,json,yml,yaml,toml}"
---

# Production-grade cross-stack

## Logging

- Structured key/value or JSON via supported logger; include timestamp/severity/correlation/trace/service-operation/outcome and non-sensitive identifiers.
- Prefer stdout/stderr in containers. File sink only for approved need; configure daily rotation via backend with UTC/documented timezone, archive pattern, history, total-size, compression, permissions, mount/disk quota, failure/disk-pressure handling.
- Test rollover/archive/cleanup/restart/permissions. Central collection remains canonical unless approved local/air-gapped/audit sink.
- Never log secrets/tokens/full payloads/payment/high-risk personal data. Use safe audit/security events; no duplicate log/rethrow.

## API/schema/query/config

- Typed/versioned request/query/path/header/response schemas; ingress validation, size/length/range/enumeration/unknown-field policy.
- Canonical problem/error schema, stable codes/safe messages; never expose stack traces/internal hosts/SQL/secrets/persistence representations.
- Parameterized repository APIs/SQL; no untrusted concatenation. Paginate/project/filter server-side; prevent N+1/unbounded reads.
- Typed environment config/startup validation; secrets only approved injected mechanisms. Fail closed for invalid security config.

## Operations/testing

- Timeouts/cancellation/bounded concurrency/backpressure/retry+jitter; retry only safe operations; idempotency/duplicate handling.
- Structured metrics/traces/correlation; health/readiness/startup/shutdown; alerts/runbooks; avoid high-cardinality PII labels.
- Test critical paths, authorization, validation, failure/retry/timeout, idempotency/duplicate, migration/data, recovery, compatibility.
- Use production-like data safely and measurable budgets. Never claim performance/security checks passed unless executed.
