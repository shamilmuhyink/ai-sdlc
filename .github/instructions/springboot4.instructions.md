---
applyTo: "**/*.{java,properties,yml,yaml}"
---

# Spring Boot 4.x instructions

- Verify APIs, starters, dependencies, and patch-level compatibility against Spring Boot 4.x rather than older Boot conventions.
- Use clear package/module boundaries for domain, application/use-case, adapter, and configuration code.
- Keep controllers thin and put use-case and transactional behavior in application/domain services.
- Prefer constructor injection and typed configuration properties.
- Externalize environment-specific configuration and provide safe defaults.
- Centralize security, validation, problem responses, correlation, and observability concerns.
- Provide health/readiness and graceful shutdown behavior appropriate to Kubernetes.
- Keep transactions short; move external calls and expensive work outside transaction boundaries when safe.
- Use explicit timeouts, bounded retries/backoff, cancellation, duplicate protection, and idempotency.
- Use supported Spring test slices and focused integration tests; do not start unnecessary dependencies.

## Spring production conventions

- Keep controllers/resource handlers transport-focused; validate in ingress and delegate use cases to application services.
- Define explicit request/response/error DTOs and OpenAPI/API contracts; use RFC/problem-style or repository-standard errors consistently.
- Centralize exception/problem mapping, security failures, tracing/correlation, and audit/security-event emission.
- Use typed configuration properties with startup validation; never bind secrets into logs or public metadata.
- Configure RestClient/WebClient/HTTP, database, and executor pools with explicit connect/read/write/total timeouts.
- Configure actuator exposure and security explicitly; do not expose sensitive endpoints or environment details.
- Apply request limits and protect high-cost endpoints with repository-approved rate limiting/backpressure.
- Keep transaction scope and propagation intentional; external calls and long serialization work should not occur inside critical transactions.
- Cover authentication, authorization/tenant ownership, validation, problem responses, idempotency, and failure/retry behavior in tests.
