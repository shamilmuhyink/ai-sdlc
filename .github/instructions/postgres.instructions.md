---
applyTo: "**/*.{sql,java,properties,yml,yaml}"
---

# PostgreSQL instructions

These rules apply to PostgreSQL schemas, migrations, and database access.

Schema and data migrations using Flyway must follow [Flyway migration instructions](flyway.instructions.md). PostgreSQL and Flyway guidance should be applied together for SQL, locking, rollout, credentials, and recovery.

- Model constraints and invariants in the database where they protect integrity across applications.
- Use migrations; make deployment-compatible changes and document destructive/locking operations.
- Parameterize queries and avoid dynamic SQL unless allow-listed, tested, and justified.
- Prevent N+1 and unbounded result sets; prefer pagination and server-side filtering/projection.
- Design indexes from real access patterns and cardinality; verify with `EXPLAIN (ANALYZE, BUFFERS)` for critical queries.
- Account for transaction isolation, contention, idempotency, retry safety, and duplicate delivery.
- Keep transactions short and avoid external calls or expensive application work inside transactions.
- Configure pool size, statement timeout, lock timeout, and connection lifecycle deliberately.
- Protect credentials, backups, and restore procedures; never put secrets or dump-sensitive data in source/logs.
- Plan for migrations, forward-fix/rollback, maintenance windows, and production lock impact.

## PostgreSQL and Flyway

- Keep PostgreSQL invariant/query/index guidance consistent with migration design.
- Use Flyway for versioned schema/data changes; do not have application startup silently mutate PostgreSQL schemas outside the repository-approved migration mechanism.
- Coordinate migration execution, schema-history ownership, Flyway credentials, application runtime credentials, and rollback/forward-fix in deployment documentation.

## PostgreSQL production conventions

- Use migrations and constraints with explicit locking/backward-compatibility analysis; test destructive and long-running migrations against production-like scale.
- Use parameterized typed queries or repository APIs; never concatenate untrusted identifiers or values.
- Define connection, statement, lock, and idle timeout policies and bounded pools.
- Prevent unbounded reads and N+1 behavior; use server-side filtering, projection, keyset/cursor pagination where appropriate.
- Verify critical indexes and plans with representative data and `EXPLAIN (ANALYZE, BUFFERS)`; record expected scan/index/lock characteristics.
- Document transaction isolation, retry/duplicate/idempotency behavior, and optimistic/pessimistic concurrency choices.
- Do not log credentials, full sensitive rows, or dump contents; use approved audit/retention controls.
- Protect backups/restores and test recovery objectives; restrict dump/restore and migration identities.
