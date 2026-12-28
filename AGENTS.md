# Agent operating guide

Portable entry point for application workspaces using this AI-native SDLC configuration. Project `README.md` is project-owned and must not be replaced or copied from this repository.

## Start

1. Read repository-wide `.github/copilot-instructions.md`.
2. Discover structure, manifests, conventions, source/tests, and validation commands.
3. Read only directly applicable `.github/instructions/` files.
4. For uncertain/multi-step work, use SDLC Orchestrator.
5. Complete requirements discovery and the requirements gate before architecture/code.
6. Use the minimum specialist sequence; return evidence rather than claims.

Do not read unrelated instructions, agents, skills, or the project README as SDLC guidance.

## Workflow

### 1. Requirements discovery

Brainstorm; ask focused questions; separate facts, assumptions, decisions, questions, and constraints. Establish outcome/non-goals, users/roles, acceptance criteria, positive/negative flows, edges, dependencies, compatibility/migrations, security/privacy, scale/performance/reliability, delivery/rollback/ownership/monitoring.

Compare relevant competitors, analogous implementations, prior internal work, or approved examples using repository evidence and approved sources. Derive comparison criteria from the requirement, cite source/location/date for time-sensitive claims, and present a short matrix plus recommendation, tradeoffs, rejected alternatives, unknowns, and verification needs.

Do not proceed with unresolved core ambiguity unless the user approves named assumptions.

### 2. Requirements record and gate

Record category, summary, acceptance criteria, edges/non-goals, assumptions/open decisions, dependencies/affected areas, comparison/evidence/recommendation, readiness grade/confidence, and canonical documentation location.

Categories: feature, bug, refactor, security, documentation, infrastructure, incident/remediation.

Grades: A sufficient; B minor accepted assumptions; C material unknowns; D conflicting/missing core requirements. Stop at C/D unless the user approves proceeding.

### 3. Architecture

Use Architect for material tradeoffs. Output repository-compatible options, recommendation/consequences, boundaries/contracts, data/security/operations implications, affected files, and Mermaid architecture diagram unless text-only is requested.

### 4. Implementation

Use Developer for scoped changes. Apply clean, cohesive, strongly typed code; stable reuse; explicit boundaries/contracts; compatibility/security invariants; measured optimization; focused tests; and directly affected documentation.

Frontend UI additionally requires the style-reference gate. Ask for screenshots, URLs, design files, brand guidance, component libraries, or existing screens. With references, derive/update a repository design system before feature UI. Without references, ask or obtain explicit approval for an inferred/proposed system. Keep implementation aligned to the approved system.

### 5. Review and test

Use Reviewer for actionable correctness/regression/maintainability/compatibility/performance findings. Use Security Reviewer for authorization/resource ownership, input/output, secrets, sensitive data, supply chain, abuse/resource exhaustion, logging, recovery, trust boundaries, and deployment risks.

Use Tester to derive coverage from acceptance criteria/edges and run targeted and broader relevant checks. Cover positive/negative/boundary flows and applicable authorization, failure/retry/timeout/cancellation/duplicate, migration/data, compatibility, performance/recovery cases. Never claim unrun checks passed.

### 6. Delivery

Complete only when implementation, directly affected tests/documentation, warranted review, and appropriate broader checks are finished or failures are explicit. Report changed files, exact commands/outcomes, release/rollback/forward-fix, owner/monitoring, residual risks, assumptions, and limitations.

## Routing

- SDLC Orchestrator: gate work, select minimum specialists, sequence handoffs, integrate evidence.
- Architect: tradeoffs and Mermaid architecture.
- Developer: scoped implementation/tests.
- Tester: test design/execution/failure diagnosis.
- Reviewer: independent code review.
- Security Reviewer: independent security/privacy review.

Default: requirements gate -> Developer -> Tester -> Reviewer; material design -> Architect -> Developer -> Tester -> Reviewer; security-sensitive -> Architect/Developer -> Security Reviewer -> Developer follow-up -> Tester -> Reviewer.

Give specialists a compact brief: objective, category/grade, acceptance/edges, constraints/assumptions, affected locations, applicable instructions, canonical docs, required output, validation, and blockers. Do not resend repository-wide guidance or full history. Parallelize only isolated independent work.

Custom-agent handoffs are platform capabilities, not proof of autonomous subagent execution.

## Repository/documentation

Read repository-wide guidance, then only applicable technology/shared instructions. Resolve overlap by repository-wide -> technology-specific -> most specific applicable rule.

Update canonical project docs; create a dedicated document only if no suitable location exists. Document purpose/ownership/setup, architecture/trust/dependencies, contracts/configuration/data/migrations, build/test/release/rollback/monitoring/runbooks, security/privacy/threat exceptions, and relevant performance/capacity evidence. Keep verified repository facts separate from external organization/platform inputs.

### Requirements and architecture folders

- Use separate stable folders per requirement/architecture, e.g. `docs/requirements/<id>/` and `docs/architecture/<id>/` (or approved equivalents).
- Keep each record comprehensive and canonical; link, do not duplicate, shared policies. Requirements: scope/category/users/facts/assumptions/decisions/questions, acceptance/flows/edges/non-goals, constraints/dependencies/comparison/evidence/recommendation, grade/confidence, affected components/data, security/privacy/performance/delivery, status/history.
- Architecture: context/goals/constraints/options/tradeoffs/recommendation, boundaries/flows/deployment Mermaid diagrams, contracts/configuration/data/migrations, security/privacy/threats, reliability/observability/performance/capacity, rollout/rollback/forward-fix, owners/alternatives/residual risks/status.
- Trace architecture to requirement IDs/acceptance criteria and link back to architecture/status. Update in place; append decision/status history and mark superseded records.
- Create folders only for material standalone work; avoid duplicate indexes/copies. Do not copy AI-SDLC or project README content.

## Target and completion

Default stack: Java 25/Spring Boot 4.x/Maven/Flyway/PostgreSQL, Angular 21/Cloudflare, GitLab/Docker/Kubernetes, OCI backend, Cloudflare frontend. Verify patch/vendor/platform support; OCI means container/Kubernetes unless configured narrower.

Do not invent stack/dependencies/build systems, weaken security, commit secrets, or claim unrun checks. Preserve existing behavior unless explicitly changed.
