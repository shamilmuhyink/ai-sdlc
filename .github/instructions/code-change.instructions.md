---
applyTo: "**/*.{js,jsx,mjs,cjs,ts,tsx,py,go,rs,java,cs,rb,php}"
---

# Code-change instructions

- Read nearby implementations and tests before editing.
- Follow existing naming, formatting, error handling, and module boundaries.
- Preserve type safety and public contracts.
- Prefer existing helpers and abstractions over duplicate logic.
- Keep functions and changes focused; avoid speculative abstractions.
- Add focused tests for changed behavior and meaningful edge cases.
- Do not suppress or broadly catch errors unless the repository's established pattern requires it.
