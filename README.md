# AI-native SDLC workspace reference

Reference for this source workspace, not for copying as an application project README.

## Portable workspace entry

Distribute `.github/` and [AGENTS.md](AGENTS.md) as appropriate:

- application projects keep their own `README.md`;
- AI-SDLC operations live in `AGENTS.md`;
- repository-wide guidance lives in `.github/copilot-instructions.md`;
- scoped guidance lives in `.github/instructions/`;
- agents, skills, and prompts live under `.github/agents/`, `.github/skills/`, and `.github/prompts/`.

AGENTS.md is the operational entry point; this README explains the source workspace.

## Using the SDLC

1. Start with [AGENTS.md](AGENTS.md); use [SDLC Orchestrator](.github/agents/sdlc-orchestrator.agent.md) for uncertain/multi-step work.
2. Discover/document requirements, category, acceptance/edges, assumptions/dependencies, evidence/recommendation, grade/confidence, and canonical docs.
3. Require the requirements gate before architecture/code unless named assumptions are approved.
4. For frontend UI, obtain style references or approval for an inferred system, then derive the design system before feature UI.
5. Route to the minimum specialists; require implementation, tests, review, documentation, and delivery evidence.

Requirements entry: [prompt](.github/prompts/requirements-discovery.prompt.md) and [skill](.github/skills/requirements-discovery/SKILL.md).

## Agent model

- SDLC Orchestrator: gates and sequences specialists.
- Architect: tradeoffs and Mermaid architecture.
- Developer: scoped implementation.
- Tester: test design/execution.
- Reviewer: independent code review.
- Security Reviewer: focused security/privacy review.

Custom-agent handoffs are platform capabilities, not guaranteed autonomous subagent execution.

Keep briefs compact: objective, grade/category, acceptance/edges, constraints/assumptions, affected locations, applicable instructions/docs, required output, and validation evidence.

## Instruction index

Repository-wide:
[Repository instructions](.github/copilot-instructions.md), [Agent guide](AGENTS.md), [clean code](.github/instructions/clean-code.instructions.md), [production grade](.github/instructions/production-grade.instructions.md), [backend](.github/instructions/backend-development.instructions.md), [frontend](.github/instructions/frontend-development.instructions.md), [deployment](.github/instructions/deployment-practices.instructions.md), [code change](.github/instructions/code-change.instructions.md), [tests](.github/instructions/tests.instructions.md), [documentation](.github/instructions/documentation.instructions.md).

Technology:
[Java 25](.github/instructions/java25.instructions.md), [Maven](.github/instructions/maven.instructions.md), [Spring Boot 4.x](.github/instructions/springboot4.instructions.md), [Angular 21](.github/instructions/angular.instructions.md), [PostgreSQL](.github/instructions/postgres.instructions.md), [Flyway](.github/instructions/flyway.instructions.md), [GitLab](.github/instructions/gitlab.instructions.md), [Docker](.github/instructions/docker.instructions.md), [Kubernetes](.github/instructions/kubernetes.instructions.md), [OCI](.github/instructions/oci.instructions.md), [Cloudflare](.github/instructions/cloudflare.instructions.md).

## Target and conventions

Java 25/Spring Boot 4.x/Maven/Flyway/PostgreSQL, Angular 21/Cloudflare, GitLab/Docker/Kubernetes, OCI backend. Verify patch/vendor/platform support; OCI means container/Kubernetes unless configured narrower.

- Read only applicable instructions.
- Prefer canonical documentation over duplicates.
- Keep project README and project docs project-owned.
- Structured logs/stdout-stderr are preferred; approved file rotation requires explicit retention, timezone, compression, permissions, disk/mount, failure, and test policy.
- Traditional Spring technical-layer structure is an adaptable example; Maven layout is governed by Maven instructions.
- Keep comprehensive, canonical requirements and architecture records in separate per-requirement subfolders, for example `docs/requirements/<requirement-id>/` and `docs/architecture/<requirement-id>/` or repository-approved equivalents; link between them and avoid duplicate facts.

## Distribution

AGENTS.md, `.github/`, and reusable assets travel subject to host/runtime support. Resolve organization policies, reporting channels, infrastructure inputs, compliance, patch versions, and secret management before distribution. Do not claim certification or runtime capability without verification.
