---
applyTo: "**/*.{ts,tsx,js,jsx,html,css,scss,json}"
---

# Frontend development

## Style/design-system gate

- Ask for screenshots, URLs, design files, brand guidance, component libraries, existing screens, or written style guidance.
- Treat references as evidence/inspiration, not pixel-perfect specs.
- Derive realistic reusable tokens/components from fonts/fallbacks, layout/grid/container widths, spacing, semantic color, radius/elevation/borders, states, motion, icons, and responsive behavior.
- Identify/exclude browser chrome, OS/device/mockup borders, screenshot canvas, extensions, third-party overlays, unrelated page chrome, status/address bars, and external embeds.
- Mark observed, normalized, inferred, and approved-deviation values. Do not claim exact inaccessible values or copy proprietary assets/code.
- Account for real/localized content, loading/empty/error/disabled/unauthorized states, keyboard/focus, contrast, and responsive reflow.
- Generate/update canonical design system before feature UI; map tokens/primitives/components to Angular.
- If no reference, ask or obtain explicit approval for proposed/inferred system.
- Use mobile-first `min-width` progressive enhancement; verify mobile/tablet/desktop/large, orientation, touch, keyboard, forms, grids, dialogs, navigation, overflow, and long/localized content.

## Structure/state/performance/security

- Standalone focused features/components, strict typed models/API boundaries, clear state ownership, explicit loading/empty/success/stale/error/retry/unauthorized states.
- Reusable primitives over one-off styling; documented exceptions only.
- Measure Core Web Vitals/critical interactions; lazy-load routes/heavy dependencies when beneficial; deduplicate requests; budget bundles/images/fonts.
- Backend remains authorization authority; no secrets/tokens in browser bundles/storage/logs; Angular sanitization/safe binding; CSP/trusted-types/security headers where supported.
