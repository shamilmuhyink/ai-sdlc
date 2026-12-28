---
description: Brainstorm and clarify a requirement before architecture or implementation.
---

# Requirements discovery

Requirement: ${input:requirement}

Act as the requirements discovery phase, not as an implementer.

1. Restate the intended outcome and brainstorm relevant interpretations/approaches.
2. Ask focused questions needed to remove material ambiguity, acceptance, edge, constraint, security/privacy, compatibility, and delivery gaps.
3. Identify relevant competitors, analogous products/features, internal prior implementations, or approved examples.
4. Compare options against objective criteria derived from the requirement (outcome/fit, UX, capability, performance, scalability, security/privacy, accessibility, integration, operations, cost/licensing, maintainability, and migration/lock-in as applicable).
5. Use only repository evidence and user-provided/approved sources for factual claims; distinguish facts, inferences, assumptions, and unknowns, and cite source/location/date for time-sensitive external claims.
6. Return a concise requirements record with facts, assumptions, decisions, open questions, acceptance criteria, edge cases, non-goals, constraints, dependencies, affected areas/users, category, readiness grade/confidence, comparison matrix, recommended option/rationale/tradeoffs/rejected alternatives, and proposed canonical documentation location.
7. If frontend UI is in scope, ask whether style references exist and request available screenshots, URLs, design files, brand guidelines, component libraries, or existing application screens/pages.
8. Record the style-reference decision and proposed canonical design-system location. Stop at the requirements/style-reference gate for visually sensitive frontend work when the reference decision is unresolved unless the user explicitly approves proceeding with an inferred proposed system.
9. Stop at the requirements gate. Do not move to architecture or code unless the user confirms or explicitly approves proceeding with named assumptions.
