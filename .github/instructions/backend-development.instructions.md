---
applyTo: "**/*.{java,kt,kts,gradle,sql,properties,yml,yaml}"
---

# Backend development practices

## Boundaries

- Prefer domain/application/adapter/configuration boundaries with one-way dependencies.
- Keep transport and persistence adapters thin; expose use cases and explicit contracts.
- Use constructor injection, immutable data/configuration where practical, and typed configuration.
- Do not leak JPA entities, database schemas, framework exceptions, or transport DTOs into the domain.
- Put use-case orchestration in application services and business invariants in domain code.

## APIs

- Use versioning, stable resource/action names, and explicit OpenAPI/API descriptions.
- Use typed request/response/error schemas; validate inputs at ingress and enforce invariants at use-case boundaries.
- Separate commands/queries and use pagination/filter/sort contracts that cannot create unbounded responses.
- Return consistent problem/error schemas and not internal stack traces or sensitive values.
- Protect endpoints with explicit authentication and authorization; enforce tenant/resource ownership at use-case and data layers.

## Persistence

- Use parameterized repository/data-access APIs and migrations.
- Prevent N+1/unbounded reads, paginate, project only required fields, and verify critical SQL/query plans.
- Keep transactions short and external calls outside transaction boundaries where safe.
- Account for isolation, lock contention, optimistic concurrency, duplicate delivery, idempotency, and retry safety.

## Resilience and performance

- Set client/server/database timeouts and cancellation propagation.
- Use bounded concurrency, pools, backpressure, and retry budgets with jitter; retry only safe operations.
- Measure critical request, query, serialization, startup, and dependency paths.
- Cache only with explicit ownership, bounded size/TTL, invalidation, and failure behavior.
