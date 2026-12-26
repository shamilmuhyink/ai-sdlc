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
5. Categorize as feature, bug, refactor, security, documentation, infrastructure, or incident/remediation.
6. Assign readiness grade A-D and confidence:
   - A: sufficiently clear for implementation;
   - B: minor explicit assumptions accepted by the owner;
   - C: material unknowns remain;
   - D: conflicting/missing core requirements.
7. Present the requirement summary and gate. Do not proceed to code for C/D or unresolved core ambiguity unless the user explicitly approves named assumptions.
8. Record the canonical requirement summary in the repository's existing requirements/project-document location; create a dedicated document only if none exists and the scope warrants it.
9. Return a compact brief for the orchestrator: category, grade/confidence, acceptance criteria, edges, constraints, assumptions/open decisions, affected areas, and documentation locations.
