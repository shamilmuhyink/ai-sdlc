# Agent operating guide

Portable entry point for application workspaces. Project `README.md` is project-owned and must not be copied/replaced.

## Start

1. Read repository-wide `.github/copilot-instructions.md`.
2. Discover structure, manifests, conventions, source/tests, and validation commands.
3. Read only applicable `.github/instructions/`.
4. Use SDLC Orchestrator for uncertain/multi-step work.
5. Complete requirements discovery/gate before architecture/code.
6. Use minimum specialists and return evidence.

Do not read unrelated instructions, agents, skills, or project README as SDLC guidance.

## Workflow

### 1. Requirements

Brainstorm; ask focused questions; separate facts/assumptions/decisions/questions. Establish outcome/non-goals, roles, acceptance, positive/negative flows, edges, constraints/dependencies, compatibility/migrations, security/privacy, scale/performance/reliability, and delivery/rollback/ownership/monitoring.

Compare relevant competitors, analogous implementations, prior internal work, or approved examples using repository evidence/approved sources. Present short matrix, recommendation/rationale, tradeoffs, rejected alternatives, unknowns, and verification needs. Cite time-sensitive claims.

Stop unresolved core ambiguity unless the user approves named assumptions.

### 2. Requirements gate

Record category, summary, acceptance, edges/non-goals, assumptions/open decisions, dependencies/affected areas, comparison/evidence/recommendation, grade/confidence, and canonical docs.

Categories: feature, bug, refactor, security, documentation, infrastructure, incident/remediation.

Grades: A sufficient; B minor accepted assumptions; C material unknowns; D conflicting/missing core requirements. Stop C/D unless approved.

### 3. Architecture

Use Architect for material tradeoffs. Output options/recommendation/consequences, boundaries/contracts, data/security/operations implications, affected files, and Mermaid diagram unless text-only requested.

### 4. Implementation

Use Developer for scoped changes. Apply clean typed code, stable reuse, explicit contracts/boundaries, compatibility/security invariants, measured optimization, focused tests, and directly affected docs.

Frontend gate: ask for screenshots, URLs, design files, brand guidance, component libraries, or existing screens. Treat references as evidence/inspiration, not pixel-perfect specs. Derive realistic reusable tokens/components from font/layout/spacing/color/states/responsive behavior. Exclude browser/device/mockup/external framing. Account for real content/localization, loading/error/empty/disabled/unauthorized states, accessibility, responsive reflow. Do not copy proprietary assets/code or claim exact inaccessible values. With references, derive/update design system before UI; without references, ask or approve an inferred system. Mobile-first; verify mobile/tablet/desktop/large.

### 5. Review/test

Reviewer: correctness/regression/maintainability/compatibility/performance. Security Reviewer: authorization/resource ownership, input/output, secrets/data, supply chain, abuse/resource exhaustion, logging/recovery, trust boundaries/deployment.

Tester: derive coverage from acceptance/edges; cover positive/negative/boundary, authorization, failure/retry/timeout/cancellation/duplicate, migration/data, compatibility, performance/recovery. Never claim unrun checks.

### 6. Delivery

Complete implementation, directly affected tests/docs, warranted reviews, and appropriate broader checks or explicit failures. Report changed files, exact commands/outcomes, release/rollback/forward-fix, owner/monitoring, residual risks, assumptions, limitations.

## Routing

- Orchestrator: gate/select/sequence/integrate.
- Architect: tradeoffs/Mermaid.
- Developer: implementation/tests.
- Tester: test design/execution.
- Reviewer: independent review.
- Security Reviewer: independent security/privacy.

Default: gate -> Developer -> Tester -> Reviewer; material design -> Architect -> Developer -> Tester -> Reviewer; security-sensitive -> Architect/Developer -> Security Reviewer -> Developer follow-up -> Tester -> Reviewer.

Brief: objective, category/grade, acceptance/edges, constraints/assumptions, affected locations, applicable instructions/docs, required output, validation, blockers.

## Documentation

Update canonical project docs. Create dedicated document only if no suitable location exists. Requirements/architecture use separate stable folders e.g. `docs/requirements/<id>/`, `docs/architecture/<id>/`.

Requirements: scope/category/users/facts/assumptions/decisions/questions, acceptance/flows/edges/non-goals, constraints/dependencies/comparison/evidence/recommendation, grade/confidence, affected data/components, security/privacy/performance/delivery, status/history.

Architecture: context/goals/constraints/options/tradeoffs/recommendation, boundaries/flows/deployment Mermaid, contracts/config/data/migrations, security/privacy/threats, reliability/observability/performance/capacity, rollout/rollback/forward-fix, owners/alternatives/residual risks/status.

Trace architecture to requirement IDs/acceptance; link back. Update in place; append status/history. Do not copy AI-SDLC/project README.

## Target/completion

Stack: Java 25/Spring Boot 4.x/Maven/Flyway/PostgreSQL, Angular 21/Cloudflare, GitLab/Docker/Kubernetes, OCI backend. Verify patch/vendor/platform support; OCI means container/Kubernetes unless configured narrower.

Do not invent stack/dependencies/build systems, weaken security, commit secrets, or claim unrun checks. Preserve behavior unless explicitly changed.
