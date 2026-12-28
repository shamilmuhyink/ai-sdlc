---
applyTo: "**/*.{java,gradle,kts}"
---

# Java 25 instructions

- Verify the selected Java 25 patch/JDK vendor and Spring Boot 4.x support before adoption.
- Prefer clear, strongly typed code and immutable value objects where they improve correctness.
- Use modern JDK APIs only when they are supported by the selected runtime and improve clarity/performance.
- Design blocking I/O, virtual-thread, and structured-concurrency choices explicitly; measure before optimizing.
- Do not assume virtual threads replace bounded pools, backpressure, or downstream limits.
- Use try-with-resources and correct lifecycle/cancellation handling.
- Keep public APIs and contracts explicit; avoid leaking framework or persistence types.
- Write focused unit/integration tests and avoid timing-dependent tests.

## Repository structure

- Follow [Maven instructions](maven.instructions.md) for build/module and `src/main`/`src/test` layout; Java instructions must not override Maven's standard folder structure.
- Use Maven source/resource roots and standard build output locations; do not create competing custom source roots.
- For traditional Spring applications, use [Spring Boot 4.x repository structure guidance](springboot4.instructions.md) for the generic technical-layer pattern: root application/configuration, controller/service/repository/entity/dto/mapper/config packages, shared cross-cutting code, infrastructure/platform integrations, and mirrored tests.
- Treat that layout as an adaptable example rather than exact mandatory names or one package for every project. Avoid empty/speculative packages.
- Prefer one public top-level concept per source file and keep package-private implementation helpers close to their owner.
- Use repository/framework package boundaries for Java code organization; do not substitute Maven folders for architectural boundaries.
- Use stable business/module boundaries instead of broad generic technical packages; put genuinely cross-module code in a documented shared area.
- Split large domains into packages only when the package boundary represents an ownership/module concept, not to hide oversized classes.
- Keep file/class names aligned and avoid multiple unrelated public types in one file.
- Name packages from stable business/domain boundaries, not transient teams or implementation technologies.
- Reconcile package/file layout with existing project conventions before introducing a second architecture pattern.

## Standard dependency direction

- Domain code must not depend on Spring, transport, persistence adapters, or deployment/framework packages unless the repository explicitly uses a framework-integrated model.
- Application/use-case code may depend on domain abstractions and ports, not concrete adapters.
- Adapters may depend on application/domain contracts and framework/runtime APIs.
- Configuration/composition may wire concrete implementations at an application entry point; business packages must not perform global composition.
- Avoid circular packages, package-private leaks across modules, and `domain -> application -> domain` dependency cycles.
- Add a module/package boundary only when it enforces ownership or independent build/test/release behavior; do not create packages for organizational symmetry alone.

## Class and file organization

- Order a class consistently: constants/static factories, fields, constructors, public operations, protected/package operations if needed, private operations.
- Keep constructors narrow and prefer constructor injection; do not create mutable "setup" phases.
- Keep one reason for change per type; split orchestration, mapping, validation, persistence, and transport concerns instead of growing service/controller classes.
- Prefer small, explicit types over boolean parameter flags and oversized option maps.
- Put records/value objects near their owning domain/application package and define them as transport DTOs or domain values according to their contract.
- Move cross-cutting concerns to named services/interceptors/aspects/filters rather than duplicating logic in unrelated classes.
- Keep exception types/domain errors near the invariant or use-case that owns them; transport mapping belongs at the adapter boundary.

## Java production conventions

- Use checked I/O/resource boundaries and try-with-resources; propagate cancellation and interruption correctly.
- Prefer records/value objects for stable immutable transport/domain values where framework compatibility permits.
- Validate external inputs and make null/optional/concurrency behavior explicit.
- Use typed exceptions/problem mapping rather than leaking SQL/framework/security internals.
- Configure executors/thread pools/backpressure explicitly; do not rely on unbounded `commonPool` work or unbounded queues for critical I/O.
- Use structured concurrency only with supported runtimes/libraries and explicit timeout/cancellation/resource ownership.
- Use SLF4J/MDC or the repository-supported structured logging layer; include correlation/trace context and redact sensitive fields.
- Use the selected logging framework's supported appenders/rolling policies; implement daily rotation in configuration rather than application or utility code.
- Define daily archive naming/timezone, history, total-size, compression, permissions, and failure/disk-full behavior in logging configuration.
- Prefer stdout/stderr for container/Kubernetes runtime logs; file appenders require an approved mount/policy and are not a substitute for central collection.
- Ensure logger configuration is stable across packaged, test, and runtime environments and does not expose sensitive values in MDC, placeholders, or exception formatting.
- Log stable operation/error codes and outcome; do not log secrets or full payloads.
- Enforce format/static analysis/nullness conventions selected by the repository.
- Measure allocation, GC, startup, request latency, and pool saturation for critical paths.
