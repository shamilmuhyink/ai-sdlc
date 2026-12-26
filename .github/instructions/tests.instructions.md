---
applyTo: "**/*{test,spec}*.{js,jsx,mjs,cjs,ts,tsx,py,go,rs,java,cs,rb,php}"
---

# Test instructions

- Test observable behavior, not implementation constants or trivial accessors.
- Cover the requested behavior and important failure or boundary cases.
- Prefer the repository's existing test framework and fixtures.
- Keep tests deterministic and isolated.
- Do not write tests that merely restate an implementation.
