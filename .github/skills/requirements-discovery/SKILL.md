---
name: requirements-discovery
description: Brainstorm, clarify, grade, categorize, and document application requirements before implementation.
---

# Requirements discovery

Use this skill before architecture or implementation when the request is not already at an accepted requirements gate.

1. Restate the intended outcome and brainstorm relevant approaches/questions.
2. Ask focused clarifying questions for unresolved ambiguity; group related questions and explain why each is material.
3. Resolve or explicitly defer each ambiguity. Separate facts, assumptions, decisions, and open questions.
4. Define acceptance criteria, positive/negative flows, edge cases, non-goals, constraints, dependencies, affected roles/users, data, security/privacy, performance/scale, compatibility, and delivery needs.
5. Compare the requirement with relevant competitors, analogous products/features, internal prior implementations, or approved examples.
   - Identify the closest comparable options; do not invent or assume current competitor behavior.
   - Use only repository evidence and user-provided/organization-approved sources for factual claims.
   - For live market/vendor claims, state that current external verification is required unless the user or runtime provides an approved source.
   - Compare against objective criteria derived from the requirement: outcome/fit, UX, capability, performance, scalability, security/privacy, accessibility, integration, operations, cost/licensing, maintainability, and migration/lock-in as applicable.
   - Separate facts, inferences, assumptions, and unknowns; cite source/location and date for external or time-sensitive claims.
   - Avoid copying proprietary UI/code/assets or presenting imitation as differentiation.
   - Produce a short comparison matrix and recommend one option with rationale, tradeoffs, rejected alternatives, and open unknowns.
6. Categorize as feature, bug, refactor, security, documentation, infrastructure, or incident/remediation.
7. Assign readiness grade A-D and confidence:
   - A: sufficiently clear for implementation;
   - B: minor explicit assumptions accepted by the owner;
   - C: material unknowns remain;
   - D: conflicting/missing core requirements.
8. Present the requirement summary, comparison/recommendation, and gate. Do not proceed to code for C/D or unresolved core ambiguity unless the user explicitly approves named assumptions.
9. Record the canonical requirement summary and comparison in the repository's existing requirements/project-document location; create dedicated documents only if none exists and the scope warrants it.
10. Return a compact brief for the orchestrator: category, grade/confidence, acceptance criteria, edges, constraints, assumptions/open decisions, compared options/recommendation, affected areas, and documentation locations.
