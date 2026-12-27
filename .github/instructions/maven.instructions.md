---
applyTo: "**/{pom.xml,*.pom.xml,maven.config,.mvn/**,src/main/**,src/test/**,**/*.java}"
---

# Maven instructions

When Maven builds/packages or runs Flyway, also apply [Flyway migration instructions](flyway.instructions.md) and [PostgreSQL instructions](postgres.instructions.md).

This instruction governs Maven project, dependency, plugin, lifecycle, reproducibility, testing, packaging, and release practice. Where Maven guidance differs from language/framework guidance, follow repository-level architecture decisions and use Maven conventions unless an explicit exception is documented.

## Maven model and POM discipline

- Keep POMs declarative, minimal, readable, and owned by one clear purpose: parent/aggregator, application, library, or platform/support module.
- Define `groupId`, `artifactId`, `packaging`, Java release, and module/release metadata explicitly.
- Use parent POMs for deliberate shared standards; avoid turning parent POMs into a dependency dump or hidden application behavior.
- Use `<dependencyManagement>` for versions shared across modules and `<pluginManagement>` for shared plugin standards, but keep application needs in module POMs.
- Keep parent/child module relationships, `relativePath`, `modules`, and artifact names stable and buildable from a clean checkout.
- Separate parent/aggregator concerns from deployable artifacts where module topology requires it.
- Avoid duplicate plugin/dependency declarations, redundant properties, and POM-only behavior that cannot be reproduced in CI.
- Do not encode secrets, credentials, environment-private endpoints, or mutable local-machine paths in POMs or profiles.

## Dependency management

- Prefer minimal direct dependencies and remove unused dependencies/plugins.
- Use an approved BOM/platform only when it materially enforces supported version alignment.
- Pin or centrally manage versions; avoid relying on unspecified/`LATEST`/snapshot resolution for production builds unless explicitly approved.
- Resolve conflicts deliberately; inspect effective POM/dependency trees and document non-obvious exclusions or nearest/conflict choices.
- Avoid dependency cycles and unnecessary compile-time coupling; keep test dependencies in test scope.
- Prefer standard scopes (`compile`, `provided`, `runtime`, `test`) and never use `systemScope` or repository-local JAR paths.
- Run repository-approved dependency and vulnerability checks; address or document exceptions with owner, rationale, scope, and expiry.
- Review license compatibility, supported status, transitive exposure, and supply-chain trust for new dependencies.

## Lifecycle, plugins, and reproducibility

- Use Maven phases/goals in the repository-supported lifecycle; do not require unexplained imperative shell/build side effects.
- Configure compiler, Surefire/Failsafe, formatting/static analysis, packaging, SBOM/security, and deployment plugins with an explicit supported JDK/Maven/plugin matrix.
- Pin plugin versions and toolchain behavior; use Maven Wrapper and/or repository-controlled Maven distributions for reproducibility.
- Separate unit-test and integration-test execution according to repository policy and plugin support.
- Use `maven.compiler.release` or repository-approved equivalent for the selected JDK; verify Spring/framework/plugin compatibility.
- Fail required build gates consistently in CI and local builds; do not rely only on IDE or developer-machine behavior.
- Keep plugin configuration understandable and close to its owning POM/profile; avoid opaque inherited/proprietary behavior.
- Do not mutate/overwrite source or checked-in resources during build unless a documented/generated-source workflow requires and controls it.

## Maven builds and validation

- Use Maven Wrapper when present.
- Run the narrowest relevant Maven phase/test selector, then broader relevant checks.
- Use `-D...` overrides only for documented, reproducible alternatives; do not rely on undocumented developer environment variables.
- Inspect effective POM/dependency/plugin behavior when diagnosing inherited or profile-specific builds.
- Keep CI and local Maven commands consistent; CI may add required gates but should not invent a separate build model.
- Retain or report exact Maven command, JDK/Maven version, profile, module, outcome, and relevant failures.
- Do not claim an unrun Maven check passed.

## Testing and packaging

- Keep unit and integration test dependencies and execution in repository-approved scopes/plugins.
- Use Surefire for unit tests and Failsafe or a documented equivalent for integration tests where repository policy requires separation.
- Configure test JVM/parallelism/resource limits deliberately and avoid timing-dependent/flaky tests.
- Package deployable artifacts deterministically and include required provenance/release metadata.
- Promote immutable Maven artifacts or release identifiers rather than mutable `latest`/ad hoc local builds.
- Do not put secrets or environment-private test data in test resources or committed fixtures.

## Profiles, environments, and secrets

- Use Maven profiles only for meaningful build variants; prefer Spring/application environment configuration for runtime behavior.
- Keep profile activation explicit and auditable; avoid OS/user/name-based or developer-machine-sensitive activation.
- Document profile purpose and expected lifecycle; do not create profiles for every environment unless repository release policy requires it.
- Obtain secrets from approved CI/runtime secret mechanisms or injected environment variables; never print or persist expanded secrets.
- Keep public build-time configuration separate from runtime secrets and deployment credentials.

## Standard layout reference

- Maven standard source layout is `src/main/java`, `src/main/resources`, `src/test/java`, and `src/test/resources` unless a repository/plugin explicitly defines and documents an alternative.
- Maven build output is normally `target/`; never commit it.
- Keep POM/module layout, source roots, wrapper files, resources, and generated output consistent with Maven conventions.
- Maven directories define build/source placement, not Java package architecture.

