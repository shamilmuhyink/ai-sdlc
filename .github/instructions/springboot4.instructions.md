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
- Java package architecture is independent of Maven folders: for a traditional Spring application, prefer a technical-layer layout organized under the base package unless the repository is explicitly using feature/domain/module boundaries.
- Use the following generic layout as an adaptable example, not as a mandatory exact tree or package name:

  ```text
  <root>/
    pom.xml
    Dockerfile
    src/main/java/<base-package>/
      <Application>.java
      controller/
      service/
        impl/
      repository/
      entity/
      dto/
        request/
        response/
      mapper/
      config/
      shared/
        exception/
        response/
        validation/
        util/
      exception/
      infrastructure/
        persistence/
        messaging/
        cache/
        external/
    src/main/resources/
      application.yml
      application-{environment}.yml
      db/migration/
    src/test/java/<base-package>/
      controller/
      service/
      repository/
  ```

- Adapt root names, base package, layer names, and depth to the project. The example is a traditional Spring single-module package layout; do not create empty/speculative packages or files to resemble it.
- Prefer packages for `controller`, `service`, `repository`, `entity`, `dto`, `mapper`, `config`, `shared`, and `exception` when those responsibilities exist and improve discovery.
- Keep `service.impl` only when an implementation interface contract provides a real compatibility/testability/ownership need; otherwise put use-case implementations directly in `service` or repository-selected package.
- Keep controllers thin and place orchestration/business use cases in services; repository interfaces/adapters may remain in `repository` or persistence-specific subpackages.
- Keep DTO/request/response types transport-facing; do not expose entities or persistence representations directly.
- Keep mappers explicit and independently understandable; do not centralize unrelated mappings in generic utility packages.
- Put configuration in `config`; reusable cross-cutting concerns in `shared` or an explicitly documented shared package, not in broad `util`, `common`, or `data` dumping grounds.
- Put platform integrations (persistence, messaging, cache, external clients) in documented subpackages under `infrastructure` or repository-selected persistence/adapters packages.
- Do not mix this traditional layout with a modular-monolith or feature-module layout unless the repository has a documented migration/ownership reason.
- If the repository is multi-module Maven, Maven modules should represent independent build/release/runtime boundaries; package layout inside each module may remain traditional, but do not add Maven modules solely to mirror technical folders.
- Architecture tests may enforce dependency boundaries where the traditional layout is prone to cycles or bypassed service/repository contracts.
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
- Use Spring Boot's supported logging backend/configuration (commonly Logback/SLF4J) and structured JSON when repository policy requires centralized machine-readable ingestion.
- Configure daily time-based file rotation, archive pattern/timezone, max history, total-size cap, compression, and permissions in environment-specific logging configuration; do not implement ad hoc file rotation in business code.
- Prefer stdout/stderr in Kubernetes/OCI and approved cluster collection; configure file sinks only for documented local/air-gapped/audit needs.
- Use MDC/correlation/trace propagation for request/job/dependency context and keep sensitive fields out of MDC/message/template arguments.
- Provide logging startup validation and graceful handling of unwritable/disk-full sinks according to service policy; do not silently lose required security/audit events.
- Keep security/audit event logging centrally routed/owned and independent of best-effort application file sink behavior.
- Test logging configuration in packaged/container startup and verify daily rollover/retention without relying only on unit tests.
- Define explicit request/response/error DTOs and OpenAPI/API contracts; use RFC/problem-style or repository-standard errors consistently.
- Centralize exception/problem mapping, security failures, tracing/correlation, and audit/security-event emission.
- Use typed configuration properties with startup validation; never bind secrets into logs or public metadata.
- Configure RestClient/WebClient/HTTP, database, and executor pools with explicit connect/read/write/total timeouts.
- Configure actuator exposure and security explicitly; do not expose sensitive endpoints or environment details.
- Apply request limits and protect high-cost endpoints with repository-approved rate limiting/backpressure.
- Keep transaction scope and propagation intentional; external calls and long serialization work should not occur inside critical transactions.
- Cover authentication, authorization/tenant ownership, validation, problem responses, idempotency, and failure/retry behavior in tests.
