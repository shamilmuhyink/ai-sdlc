---
applyTo: "**/*.{java,properties,yml,yaml}"
---

# Spring Boot 4.x instructions

When schema/data changes are managed with Flyway, apply [Flyway migration instructions](flyway.instructions.md) together with [PostgreSQL instructions](postgres.instructions.md). Migration execution and application startup must have an explicit release strategy.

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

## Spring repository structure

- Follow [Maven instructions](maven.instructions.md) for Maven module layout and `src/main`/`src/test` source/resource locations.
- Java package architecture is independent of Maven folders: for enterprise applications, prefer a feature/module-oriented modular-monolith layout when repository requirements support it.
- Use the following generic layout as an example, not as a mandatory package or module name:

  ```text
  <root>/
    pom.xml
    Dockerfile
    src/main/java/<base-package>/
      <Application>.java
      config/
      shared/
        exception/
        response/
        validation/
        util/
      infrastructure/
        persistence/
        messaging/
        cache/
        external/
      modules/
        <module-a>/
          api/
          application/
          domain/
          infrastructure/
        <module-b>/
          api/
          application/
          domain/
          infrastructure/
    src/main/resources/
      application.yml
      application-{environment}.yml
      db/migration/
    src/test/java/<base-package>/
      modules/
        <module-a>/
      architecture/
  ```

- Adapt root names, base package, module names, layer names, and depth to the project. Preserve the principle: application composition/configuration at the top level, reusable cross-cutting code in `shared`, platform integrations in `infrastructure`, and business capabilities in `modules`.
- Prefer no module package that combines unrelated domains or expands into a generic `common`, `util`, or `data` dumping ground. Put truly shared code in a small documented `shared` area and enforce ownership.
- Use `api`, `application`, `domain`, and `infrastructure` subareas where they clarify ownership; they may be omitted or combined when a smaller module is simpler, provided dependency direction and responsibility remain clear.
- Do not require every module to mirror every layer if it has no transport/persistence/complex use-case boundary.
- If the repository is a modular monolith, modules should communicate through application ports/events/contracts rather than reaching directly into another module's domain or persistence package unless an explicit in-process/shared-contract design is documented.
- If the repository is multi-module Maven rather than one Maven module, keep Maven module boundaries aligned with runtime/ownership boundaries and duplicate this package pattern only where it clarifies independent build/release units.
- Do not introduce nested technical package roots solely for the example: package shape must reflect the chosen bounded/module architecture and existing repository conventions.
- The shown layout is an enterprise example; do not create empty placeholder packages, unused modules, or speculative abstraction to make the tree resemble the example.
- Apply the repository's chosen package structure consistently: do not mix feature-oriented and arbitrary technical roots within one application unless an existing shared/platform module is documented.
- Place only the composition/application entry point at the module root or a documented `Application` package; avoid placing reusable business types beside the entry point.
- Controllers/resource handlers belong in a transport/web adapter package and must remain thin.
- Application use-case/service code belongs outside web/persistence adapters and depends on explicit ports/contracts.
- Persistence entities, mappers, repositories, and Spring Data declarations belong in persistence/adapters, not in domain/application public contracts.
- Request/response/problem DTOs belong to the transport adapter or a documented API contract package; do not reuse persistence entities or expose JPA state.
- Configuration properties and framework wiring belong in configuration/composition packages and must not become a hidden dependency for business code.
- Test packages mirror production packages and use descriptive `*Test`, `*IT`, or repository-approved naming.
- Integration-test fixtures/support belong in test source fixtures/support packages, not production source.
- Architecture tests should enforce intended module/package dependency boundaries and should be added when modules or shared/platform packages create meaningful maintenance risk.

## Spring file placement conventions

- One controller/resource handler, related mapper, or cohesive API contract group per file according to repository conventions; avoid mega-controllers and unrelated endpoint classes.
- Separate framework configuration, security configuration, exception/problem mapping, and observability/correlation configuration into named files.
- Use a dedicated configuration-properties record/class per owner or strongly related bounded set.
- Keep Flyway/Liquibase migrations in standard resource paths and never beside Java source as application logic.
- Keep environment defaults and profiles in standard configuration/resource locations; never add environment credentials to source control.
- Spring beans should be discoverable from a documented composition/configuration package and avoid component scanning overly broad or unrelated trees.
- Generated sources, build output, IDE metadata, local environment files, and secrets must not be committed or manually placed in source packages.
- Keep migrations, API specifications, architecture decisions, and operational configuration in canonical repository locations with links from code only when useful.

## Spring and Flyway

- Decide and document whether Flyway runs at Spring startup or from a separate release/migration job; prefer a controlled release step for larger or shared-database deployments.
- Centralize Flyway database/JDBC/TLS/schema/placeholder/baseline/clean/validation configuration and protect credentials through approved secret injection.
- Keep Flyway startup failure behavior aligned with application health/readiness and rollout policy.
- Prevent application credentials from being unnecessarily privileged for migration operations; separate identities where policy requires.
- Test application startup and Flyway migration behavior together, including empty schema, prior versions, migration failure, and rolling/forward-compatible deployment cases.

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
