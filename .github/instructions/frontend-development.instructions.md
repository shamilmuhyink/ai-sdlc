---
applyTo: "**/*.{ts,tsx,js,jsx,html,css,scss,json}"
---

# Frontend development practices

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
