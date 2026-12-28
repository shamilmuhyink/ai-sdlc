# AI-native SDLC workspace reference

This repository documents how to use and distribute an AI-native SDLC workspace. It is not a project application README and should not be copied into application workspaces as the project README.

## Portable workspace entry

Copy or distribute the repository-local `.github/` configuration and [AGENTS.md](AGENTS.md) into target workspaces as appropriate. In an application repository:

- keep the project's own `README.md`;
- place AI-SDLC operating guidance in `AGENTS.md`;
- place repository-wide Copilot guidance in `.github/copilot-instructions.md`;
- place scoped guidance under `.github/instructions/`;
- place custom agents under `.github/agents/`;
- place reusable skills/prompts under `.github/skills/` and `.github/prompts/`.

AGENTS.md is the operational entry point for agents and developers. This README explains the source workspace, usage model, and distribution choices.

## Using the SDLC

1. Start with [AGENTS.md](AGENTS.md).
2. For uncertain or multi-step work, use [SDLC Orchestrator](.github/agents/sdlc-orchestrator.agent.md).
3. Use requirements discovery to brainstorm and clarify scope.
4. Record category, acceptance criteria, edge cases, assumptions, dependencies, readiness grade/confidence, and canonical documentation location.
5. Compare relevant competitors/analogous implementations against requirement-derived criteria using repository evidence and approved sources; distinguish facts from assumptions and cite time-sensitive claims.
6. Recommend an option with rationale, tradeoffs, rejected alternatives, and unknowns requiring verification.
7. Obtain the requirements gate before architecture or code unless the user explicitly approves named assumptions.
8. Route to the minimum necessary Architect, Developer, Tester, Reviewer, and/or Security Reviewer specialists.
9. Require implementation, tests, review, documentation, and delivery evidence.

The repeatable requirements entry is [requirements-discovery prompt](.github/prompts/requirements-discovery.prompt.md) and [requirements-discovery skill](.github/skills/requirements-discovery/SKILL.md).

## Agent/skill/prompt model

- **SDLC Orchestrator** selects and sequences specialists.
- **Architect** handles material tradeoffs and produces Mermaid architecture diagrams.
- **Developer** implements scoped changes.
- **Tester** designs/executes targeted validation.
- **Reviewer** performs independent implementation/diff review.
- **Security Reviewer** performs focused security/privacy review.

Custom-agent handoffs are platform/UI capabilities. They are not guaranteed to execute autonomously unless the host runtime supports subagent/task delegation and awaits results.

Keep specialist briefs compact: objective, category, grade/confidence, acceptance criteria, edges, constraints/assumptions, affected locations, applicable instructions, documentation location, required output, and validation evidence.

## Instruction index

Repository-wide:

- [Repository instructions](.github/copilot-instructions.md)
- [Agent operating guide](AGENTS.md)
- [Clean-code instructions](.github/instructions/clean-code.instructions.md)
- [Production-grade instructions](.github/instructions/production-grade.instructions.md)
- [Backend development practices](.github/instructions/backend-development.instructions.md)
- [Frontend development practices](.github/instructions/frontend-development.instructions.md)
- [Deployment practices](.github/instructions/deployment-practices.instructions.md)
- [Code-change instructions](.github/instructions/code-change.instructions.md)
- [Test instructions](.github/instructions/tests.instructions.md)
- [Documentation instructions](.github/instructions/documentation.instructions.md)

Technology-specific:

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

## Target stack

Java 25/Spring Boot 4.x, Angular 21, PostgreSQL/Flyway, GitLab, Docker, Kubernetes, OCI backend deployment, and Cloudflare frontend delivery. Verify selected patch/vendor/framework/platform support rather than assuming major-version compatibility. OCI is container/Kubernetes-oriented unless repository configuration identifies a narrower OCI service.

## Expected workspace conventions

- Read only applicable instructions.
- Prefer canonical repository documentation over duplicate documents.
- Update project documentation from project facts; do not use this README as project content.
- Use structured production logs and container stdout/stderr by default.
- Configure daily file rotation only for an approved need with explicit retention, timezone, compression, permissions, disk/mount, failure, and test policy.
- Traditional Spring technical-layer structure may be used as an adaptable example; Maven standard layout remains governed by Maven instructions.
- Document architecture with Mermaid diagrams unless text-only architecture is explicitly requested.

## Distribution/portability

AGENTS.md, `.github/`, and directly related reusable assets are intended to travel as AI-SDLC configuration subject to host/runtime support. Project README and project application documentation are not portable AI-SDLC assets and should remain project-owned.

Before distributing, resolve organization-specific policies, approved reporting channels, infrastructure inputs, compliance requirements, patch versions, and secret-management conventions. Do not claim certification or runtime/host capability without verification.
