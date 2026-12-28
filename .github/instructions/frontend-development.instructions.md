---
applyTo: "**/*.{ts,tsx,js,jsx,html,css,scss,json}"
---

# Frontend development practices

## Style reference and design-system gate

- Before developing frontend UI, ask the user whether a style reference exists and request it when available: screenshots, URLs, design files, brand guidelines, component libraries, existing application pages, or written style guidance.
- Do not proceed to visual implementation while style-reference availability is unresolved when the request depends on visual/brand/product consistency. Stop and ask for the reference or explicit approval to proceed without one.
- When references are provided, analyze and document: visual principles, color/semantic tokens, typography, spacing/radius/elevation, iconography, grid/breakpoints, interaction states, motion, imagery, accessibility, and responsive behavior.
- Generate or update a repository design system before feature screens/components: canonical foundations/tokens, components/primitives, patterns/states, usage/do-not-use guidance, accessibility behavior, responsive rules, and implementation mapping to Angular.
- Separate observations from creative inference; do not claim exact values or proprietary details that are not evidenced by the reference.
- If no reference is provided and the user approves an inferred system, clearly label it as a proposed/initial design system and obtain approval before broad feature implementation.
- For reference-provided work, application UI must follow the approved design system consistently; one-off screen-specific styling is prohibited unless documented as an exception.
- Create reusable Angular primitives/components for repeated patterns and map design-system tokens/components to the implementation.
- Validate design-system adoption with visual/component review, responsive/accessibility checks, and a reference/design-token audit.
- Do not copy proprietary artwork/assets/components or bypass licensing. Preserve source attribution and approved usage rights.

## Structure

- Prefer standalone, focused Angular features/components and stable reusable primitives.
- Separate view orchestration, state, domain mapping, API access, and presentational rendering.
- Use strict types, typed API models, and no implicit `any`.
- Keep route guards/interceptors/environment behavior explicit and testable.

## State and UX

- Define single owners for server/UI state and explicit loading, empty, success, stale, error, retry, and unauthorized states.
- Use Angular signals/`OnPush` where they simplify lifecycle/change detection; avoid unnecessary manual subscription complexity.
- Keep derived values and transformations intentional; avoid repeated expensive template work.
- Preserve accessibility, keyboard navigation, focus management, and responsive behavior.

## Performance

- Measure Core Web Vitals and critical interactions before optimizing.
- Lazy-load routed features/heavy dependencies where route strategy benefits.
- Use appropriate cache/stale policies and deduplicate in-flight requests.
- Virtualize/batch only measured large-data needs.
- Keep bundle/payload/image/font budgets explicit and enforce in CI where supported.

## Security

- Treat Cloudflare as edge/CDN protection, not authorization.
- Backend APIs remain authoritative for authentication/authorization and resource ownership.
- Do not place secrets or privileged tokens in browser bundles/storage/logs.
- Use Angular sanitization/safe binding; justify CSP/security-header exceptions and reviewed bypass APIs.
