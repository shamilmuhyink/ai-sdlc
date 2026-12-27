# AI-SDLC

## Point of beginning

For every application/project task:

1. Begin with [SDLC Orchestrator](.github/agents/sdlc-orchestrator.agent.md).
2. Requirements discovery: brainstorm, ask focused clarifying questions, resolve ambiguities, and establish acceptance criteria, edge cases, constraints, dependencies, and non-goals.
3. Requirements documentation: record scope, acceptance criteria, edge cases, assumptions, dependencies, open decisions, affected areas, confidence/quality grade, and category (feature, bug, refactor, security, documentation, infrastructure, or incident/remediation).
4. Architecture and implementation: use the Architect only when material design/tradeoffs exist; Developer implementation must follow clean-code, reuse, performance measurement, compatibility, and repository conventions.
5. Review: Reviewer and Security Reviewer perform focused, independent passes as warranted.
6. Test: Tester verifies acceptance criteria and critical, negative, boundary, authorization, failure, compatibility, performance, and recovery cases appropriate to the change.
7. Delivery: provide changed files, exact validation evidence, documentation, release/rollback/forward-fix, ownership, monitoring, security residual risks, and known limitations.

The repeatable entry for phase one is [requirements discovery prompt](.github/prompts/requirements-discovery.prompt.md); discovery uses [requirements-discovery skill](.github/skills/requirements-discovery/SKILL.md).

The repository currently has workspace guidance rather than application code. Confirm application structure and patch-level framework/platform support before implementation.

Do not start architecture or code until requirements discovery reaches a documented gate, or the user explicitly approves proceeding with named assumptions. The orchestrator should choose only the specialists needed and avoid rereading unrelated instructions.

## Documentation ownership

Application and project work must leave durable, repository-relative documentation sufficient for another engineer or agent to understand and operate it:

- purpose, scope, ownership, prerequisites, and setup;
- architecture, component boundaries, trust boundaries, and dependencies;
- public/internal contracts, configuration, data models, migrations, and compatibility;
- build, test, release, rollback/forward-fix, monitoring, and runbook procedures;
- security/privacy decisions, threat assumptions, exceptions, and residual risks;
- performance budgets/measurements and operational capacity assumptions where relevant.

Update existing documentation with the change. Create a small dedicated document only when no existing location is appropriate. Keep generated and hand-maintained artifacts clearly identified. Link related documents rather than duplicating content. Documentation is complete only when commands/configuration are verified against repository manifests or explicitly marked as organization-owned inputs.

## Instruction index

Repository-wide:

- [Repository instructions](.github/copilot-instructions.md)
- [Agent guide](AGENTS.md)
- [Clean-code instructions](.github/instructions/clean-code.instructions.md)
- [Production-grade cross-stack instructions](.github/instructions/production-grade.instructions.md)
- [Backend development practices](.github/instructions/backend-development.instructions.md)
- [Frontend development practices](.github/instructions/frontend-development.instructions.md)
- [Deployment practices](.github/instructions/deployment-practices.instructions.md)
- [Code-change instructions](.github/instructions/code-change.instructions.md)
- [Test instructions](.github/instructions/tests.instructions.md)
- [Documentation instructions](.github/instructions/documentation.instructions.md)

Technology-specific; read only matching files:

- [Java 25](.github/instructions/java25.instructions.md)
- [Maven](.github/instructions/maven.instructions.md)
- [Spring Boot 4.x](.github/instructions/springboot4.instructions.md)
- [Angular 21](.github/instructions/angular.instructions.md)
- [PostgreSQL](.github/instructions/postgres.instructions.md)
- [Flyway migrations](.github/instructions/flyway.instructions.md)
- [GitLab](.github/instructions/gitlab.instructions.md)
- [Docker](.github/instructions/docker.instructions.md)
- [Kubernetes](.github/instructions/kubernetes.instructions.md)
- [OCI](.github/instructions/oci.instructions.md)
- [Cloudflare](.github/instructions/cloudflare.instructions.md)

Target stack: Java 25 / Spring Boot 4.x, Angular 21, PostgreSQL, GitLab, Docker, Kubernetes, OCI backend deployment, and Cloudflare frontend delivery. OCI is assumed to mean OCI container/Kubernetes deployment unless repository configuration identifies a narrower service.

For Spring enterprise applications, [Spring Boot 4.x instructions](.github/instructions/springboot4.instructions.md) include a generic modular-monolith repository pattern adapted from application/configuration, shared, infrastructure, business-module, resources, Flyway migration, and mirrored-test areas. It is an example, not a mandatory exact tree or package name.
