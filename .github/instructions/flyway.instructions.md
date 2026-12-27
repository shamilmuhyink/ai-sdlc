---
applyTo: "**/*.{sql,java,properties,yml,yaml}"
---

# Flyway migration instructions

Use Flyway as the PostgreSQL schema/data-migration mechanism. Combine this guide with PostgreSQL, Spring Boot 4.x, Maven, Docker, Kubernetes, and OCI instructions when migrations execute in application/deployment workflows.

## Repository and naming conventions

- Store migrations in the repository-selected Flyway location, commonly `src/main/resources/db/migration` for an application-managed schema.
- Separate baseline/production and test-specific migrations clearly; do not use test-only schema behavior as production migration logic unless it is intentional and environment-neutral.
- Use the repository-approved Flyway naming convention (for example `V1__create_account.sql`) and never rename or edit an applied migration.
- Keep one migration focused on one coherent schema/data change and avoid unrelated changes in one file.
- Use repeatable migrations only for intentionally repeatable objects and define them/document them separately from versioned migrations.
- Commit migration checksum changes only by intentional policy; an applied checksum mismatch is a release incident or controlled recovery case, not an excuse to edit history.

## PostgreSQL and SQL design

- Write PostgreSQL-compatible, transactional SQL where PostgreSQL/Flyway execution semantics make it safe.
- Define constraints, keys, defaults, enums/types, indexes, grants/RLS/policies, and comments according to the data model and ownership policy.
- Use migrations for forward schema/data changes; avoid relying on application startup to silently create or repair schema.
- Keep destructive changes explicit, reversible/forward-fixable where practical, and reviewed for table locks, long scans, backup/restore, and availability impact.
- For large PostgreSQL tables, prefer expand/migrate/contract or staged online patterns instead of long-locking/full-table operations.
- Avoid application-specific secrets or sensitive production data in migrations, fixtures, logs, and comments.
- Parameterization does not apply to migration DDL/seed SQL in the same way; use fixed schema/object names and repository-reviewed migration logic.

## Compatibility and rollout

- Prefer backward-compatible migrations for rolling deployments: add, migrate, dual-read/write, then remove only after application compatibility is verified.
- Do not drop columns/tables/functions/constraints that deployed application versions may require until a deprecation/rollout gate is complete.
- Define required application/database version compatibility and document forward-fix/rollback behavior.
- Account for Flyway lock, concurrent migration execution, transaction, timeout, and Pod/job/release concurrency behavior.
- Never let multiple application replicas independently perform ad hoc unsynchronized schema changes unless deployment policy and Flyway locking make that safe.
- Decide whether migration execution belongs in startup, release/job/init container, or a separate deployment step; document ownership and failure behavior.

## Configuration and security

- Use typed, environment-specific Flyway configuration and approved secret injection for database credentials.
- Grant migration identity only the schema/data privileges required for migration operations; separate least-privilege runtime application credentials where policy requires.
- Do not commit passwords, JDBC URLs containing credentials, private keys, or sensitive environment values.
- Configure JDBC/Flyway connection timeout, network/TLS, default schema, locations, baseline policy, validation, and clean-policy explicitly.
- `Flyway.clean` must be denied outside explicitly protected disposable/test environments; do not expose clean or destructive override to normal release profiles.
- Use baseline-on-migrate only when an approved baseline/import process is documented; avoid silently adopting unrelated production schemas.

## Validation and testing

- Test migrations from an empty schema and a representative prior version; test upgrade and rollback/forward-fix procedures appropriate to the change.
- Test PostgreSQL lock/runtime/size characteristics for critical migrations using production-like scale or representative load.
- Run migration validation/checksum/clean-policy gates in CI before promotion where supported.
- Verify application + migration compatibility in staged/rolling environments.
- Capture Flyway version, schema history, target, execution duration, and outcome in release evidence without sensitive SQL/data.

## Operations

- Define migration failure handling: stop deployment, retain evidence, classify partial application vs. data/schema impact, and execute an approved forward-fix or rollback.
- Do not edit or delete applied migration files/history rows to make a checksum or validation failure disappear.
- Protect schema history and migration identity; restrict manual schema history changes to break-glass/organization-approved recovery.
- Include migration duration/timeout, lock contention, disk/data growth, and recovery monitoring in release and runbook documentation.
- Coordinate Flyway migrations with application rolling strategy, PostgreSQL maintenance, backup/restore, and downstream job ownership.

## Cross-repository guidance

- PostgreSQL instructions own database/query/constraint principles.
- Maven instructions govern dependency/plugin/build integration and whether Flyway is managed as an application or release dependency.
- Spring Boot 4.x instructions govern Spring/Flyway configuration and startup versus release-job behavior.
- Docker, Kubernetes, GitLab, and OCI instructions govern packaging and execution of migration jobs/steps and release gates.
