---
applyTo: "**/*.{ts,tsx,js,jsx,html,css,scss,json}"
---

# Angular 21 frontend instructions

These rules apply to Angular 21 code and frontend configuration.

## Style reference and design-system gate

- Before UI implementation, ask for style references if not already supplied: screenshots, URLs, design files, brand guidelines, component libraries, existing pages/screens, or written visual guidance.
- Stop for the style-reference decision when visual consistency or brand/product appearance is material; proceed without a reference only with explicit user approval for an inferred/proposed system.
- When references exist, create/update a repository design system before feature implementation: foundations/tokens, typography, color/semantic roles, spacing/radius/elevation, grid/breakpoints, icons/imagery, components/primitives, interaction states, motion, accessibility, responsive rules, and Angular implementation mapping.
- Ensure all feature components use the approved design system, reusable primitives, and tokens; reject duplicated one-off styling except for documented approved exceptions.
- Distinguish evidenced reference details from inferred proposals and do not claim exact inaccessible values or copy proprietary assets/code.
- Validate representative screens/components against the reference/design system across breakpoints and critical states.
- Include keyboard/focus/accessibility and loading/empty/error/disabled/unauthorized states in design-system coverage.

## Architecture

- Prefer standalone components and clear feature boundaries.
- Keep smart/container components for orchestration and presentational components reusable/presentational.
- Extract reusable UI/domain utilities only when they have stable contracts or remove meaningful duplication.
- Use typed models, strict templates, and typed HTTP/service boundaries.
- Keep route guards/interceptors and environment-specific behavior explicit and testable.

## Angular and change detection

- Prefer signals and `OnPush` where they simplify reactive, maintainable change detection.
- Avoid unnecessary subscription management complexity; use established Angular patterns and cancellation/teardown.
- Prevent expression-heavy templates and repeated expensive transformations; prepare derived view models deliberately.
- Avoid storing mutable shared state in components; define state ownership and update rules.

## Performance

- Measure Core Web Vitals and critical interaction/loading paths before optimizing.
- Lazy-load routed features and heavy components where route strategy benefits.
- Use appropriate caching and stale/fresh policies; avoid duplicate HTTP requests.
- Virtualize large lists only when measurement identifies a need and preserve accessibility/keyboard behavior.
- Keep bundles and initial payload bounded; inspect and justify heavy dependencies.
- Optimize images/fonts and avoid layout shift; serve appropriate formats/sizes through Cloudflare or build/CDN configuration.

## Security

- Treat Cloudflare as edge/CDN protection, not authorization.
- Enforce authorization on backend APIs; never rely on hidden controls or disabled UI.
- Use Angular's safe binding and sanitization; avoid bypass APIs unless reviewed and documented.
- Do not store secrets in browser bundles or browser-accessible logs/storage.
- Configure CSP and trusted types/security headers with deployment configuration where supported.
- Validate redirects, links, uploads, and externally controlled URLs.

## Testing

- Test reusable components/services and critical user flows.
- Cover loading, empty, error, stale/retry, and authorization states.
- Keep tests aligned with Angular 21 APIs and repository tooling.

## Angular production conventions

- Use strict TypeScript and typed API/domain models; avoid implicit or deliberate `any` except narrowly reviewed interoperability boundaries.
- Keep HttpClient adapters typed and centralize base URL, headers, errors, retries, cancellation, and correlation propagation.
- Normalize backend problem schemas in a shared boundary; components must not depend on raw transport errors.
- Use repository-standard state patterns and prevent duplicate subscriptions/state owners.
- Add route/data/component-level loading, stale, empty, error, retry, and forbidden states.
- Define CSP/trusted types/origin policy compatibility before introducing inline scripts/styles or bypass APIs.
- Do not place secrets, privileged tokens, or sensitive PII in browser storage/logs/build output.
- Track bundle, initial route, interaction, image/font, and Core Web Vitals budgets; justify exceptions.
- Test critical keyboard/accessibility flows and responsive behavior, not only happy-path rendering.
