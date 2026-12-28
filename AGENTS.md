# Agent operating guide

This file is the portable operating entry point for application workspaces using this AI-native SDLC configuration. Project `README.md` files are project documentation and must not be replaced or copied by this workspace guide.

## Start of work

1. Read this file and repository-wide Copilot instructions.
2. Discover repository structure, manifests, existing conventions, source/tests, and validation commands.
3. Select only directly applicable `.github/instructions/` files.
4. Use the SDLC Orchestrator for multi-step or uncertain work.
5. Complete requirements discovery and the requirements gate before architecture or implementation.
6. Use the smallest specialist sequence needed.
7. Return evidence, not claims: changed files, exact commands/outcomes, assumptions, risks, and remaining work.

Do not read unrelated technology instructions, agents, or skills. Do not use the project README as an AI-SDLC entry point; project README content is owned by the project.

## Repository routing

Read repository-wide guidance first:

- `.github/copilot-instructions.md`
- directly relevant instruction files under `.github/instructions/`

Technology routing:

- Backend language/framework/data: Java 25, Spring Boot 4.x, Maven, PostgreSQL, and Flyway.
- Frontend: Angular 21 and Cloudflare.
- Delivery: GitLab, Docker, Kubernetes, OCI, and deployment practices.
- Shared behavior: clean code, backend/frontend/development, code-change, test, documentation, and production-grade instructions.

When guidance overlaps, apply repository-wide rules, then the most specific applicable technology instruction. Resolve conflicts explicitly; do not silently choose.

## SDLC workflow

### 1. Requirements discovery

Start a requirements conversation. Brainstorm the intent, ask focused clarifying questions, and separate facts, assumptions, decisions, questions, and constraints.

Establish:

- intended outcome and non-goals;
- users/roles and affected areas;
- acceptance criteria;
- positive/negative flows and edge cases;
- dependencies, compatibility, and migration constraints;
- security/privacy and authorization needs;
- scale/performance/reliability expectations;
- delivery, rollback, ownership, and monitoring constraints.

Compare relevant competitors, analogous products/features, internal prior implementations, or approved examples. Use repository evidence and user-provided/organization-approved sources; do not invent current competitor behavior or copy proprietary implementations/assets. Compare objective criteria derived from the requirement and cite source/location/date for external or time-sensitive claims. Provide a short comparison matrix and recommend an option with rationale, tradeoffs, rejected alternatives, and unknowns requiring verification.

Do not proceed to architecture or implementation with unresolved core ambiguity unless the user explicitly approves named assumptions.

### 2. Requirements record and gate

Produce or update the canonical requirements/project record with:

- summary and category;
- acceptance criteria;
- edge cases and non-goals;
- assumptions, decisions, and open questions;
- dependencies and affected components;
- compared options, sources/evidence, recommendation/rationale/tradeoffs/rejected alternatives, and unknowns;
- readiness grade/confidence;
- documentation locations.

Categories: feature, bug, refactor, security, documentation, infrastructure, or incident/remediation.

Grades:

- A: sufficiently clear for implementation;
- B: minor explicit assumptions accepted by the owner;
- C: material unknowns remain;
- D: conflicting or missing core requirements.

Stop at C/D unless the user explicitly approves proceeding. Obtain confirmation or explicit approval for named assumptions.

### 3. Architecture

Use Architect for material design/tradeoff work. It should propose repository-compatible options and consequences, boundaries/contracts, data/security implications, operational concerns, affected files/components, and an architecture recommendation.

An architecture response/proposal must include a Mermaid architecture diagram unless the user explicitly requests text-only architecture.

### 4. Implementation

Use Developer for scoped code/configuration changes. Implement against the approved requirements gate and repository conventions:

- clean, cohesive, strongly typed code;
- stable reuse rather than speculative abstraction;
- explicit contracts and boundaries;
- compatibility and security invariants preserved;
- measured optimization rather than guessed micro-optimization;
- focused tests and directly affected documentation.

Do not silently expand scope or weaken controls.

### 5. Review

Use Reviewer for focused correctness, regression, maintainability, compatibility, performance, and repository-convention findings.

Use Security Reviewer for authentication/authorization, tenant/resource ownership, input/output handling, secrets, sensitive data, supply chain, abuse/resource exhaustion, logging, recovery, trust boundaries, and deployment risks.

Do not merge Reviewer and Security Reviewer responsibilities into implementation.

### 6. Test

Use Tester to derive coverage from acceptance criteria and approved edge cases. Cover relevant:

- positive/negative flows;
- boundaries and validation;
- authorization/tenant/resource ownership;
- failure, timeout, retry, cancellation, and duplicate processing;
- data integrity and migrations;
- compatibility;
- performance/recovery cases appropriate to impact.

Report exact commands and outcomes. Never claim unrun checks passed.

### 7. Delivery gate

A task is complete only when:

- implementation matches the approved acceptance criteria;
- directly affected tests and documentation are complete;
- targeted checks pass or failures are explicitly reported;
- broader relevant checks are run where practical;
- code and security review are complete where warranted;
- changed files and exact commands/outcomes are reported;
- release/rollback/forward-fix, owner, monitoring, residual risks, and known limitations are stated.

## Agent selection

- SDLC Orchestrator: identify and gate work, choose the minimum specialists, sequence handoffs, and synthesize evidence.
- Architect: material design/tradeoffs and architecture output/diagram.
- Developer: scoped implementation and focused tests.
- Tester: test analysis, execution, and failure diagnosis.
- Reviewer: independent implementation/diff review.
- Security Reviewer: independent security/privacy review.

Default sequences:

- small implementation: Developer -> Tester -> Reviewer;
- material design/change: Architect -> Developer -> Tester -> Reviewer;
- security-sensitive: Architect/Developer -> Security Reviewer -> Developer follow-up -> Tester -> Reviewer;
- diagnosis: Tester -> Developer -> Tester -> focused Review if warranted.

Parallelize only independent work and keep briefs isolated.

## Handoffs

Give a specialist a compact, bounded brief:

- objective;
- category;
- requirements grade/confidence;
- acceptance criteria;
- positive/negative flows and edges;
- constraints and accepted assumptions;
- affected files/components;
- applicable instructions;
- canonical documentation location;
- required output;
- validation/evidence requested;
- blocking decisions.

Do not resend repository-wide instructions or full conversation history.

Custom-agent handoffs are platform capabilities, not proof of autonomous delegation. Confirm whether the host UI/runtime can execute subagents and wait for them. If it cannot, present the handoff for controlled activation instead of claiming autonomous orchestration.

## Skills and prompts

Use repository-local skills for repeatable specialized work:

- requirements discovery;
- repository discovery;
- test design;
- code review;
- documentation.

Use prompts for repeatable entry, especially requirements discovery and SDLC orchestration. Prompts do not replace repository/discovery work.

## Documentation ownership

Application/project work must leave durable, repository-relative documentation sufficient for another engineer or agent:

- purpose, scope, ownership, prerequisites, and setup;
- architecture and Mermaid diagrams;
- component boundaries, trust boundaries, dependencies;
- contracts, configuration, data model, migrations, compatibility;
- build, test, release, rollback/forward-fix, monitoring, and runbooks;
- security/privacy decisions, threats, exceptions, residual risks;
- performance measurements/budgets and capacity assumptions.

Update canonical existing documentation. Create a dedicated document only when no suitable location exists. Use links instead of duplicate facts. Keep verified repository facts separate from organization/platform inputs unavailable in the workspace.

Project `README.md` belongs to the project and describes project-specific usage/setup. It should not be replaced or copied from this AI-SDLC repository.

## Before editing

- Discover project structure and commands from manifests, build configuration, source, tests, and project documentation.
- Use the most specific instructions available.
- Ask for required decisions with material architectural or behavioral impact.
- Do not invent an application stack, dependency, or build system.
- Preserve existing public behavior unless the requirement changes it.
- Never commit secrets or credentials.

## Production-change review

For production-affecting work, account for:

- acceptance criteria and failure behavior;
- backward compatibility and migrations;
- rollback/forward-fix procedure;
- security/privacy impact;
- observability and runbooks;
- ownership and release monitoring;
- dependencies and supply chain;
- resource, scaling, and performance constraints.

## Target stack

The default stack is Java 25/Spring Boot 4.x, Angular 21, PostgreSQL/Flyway, GitLab, Docker, Kubernetes, OCI for backend deployment, and Cloudflare for frontend delivery. Verify patch-level and vendor support; do not infer compatibility from major versions. OCI means container/Kubernetes-oriented deployment unless repository configuration identifies a narrower service.

## Completion standard

A change is complete only when requested behavior is implemented, directly affected tests and documentation are updated, targeted validation is run, broader relevant checks are run when practical, and the result/assumptions/risks are reported clearly. Do not claim success for unrun checks.
