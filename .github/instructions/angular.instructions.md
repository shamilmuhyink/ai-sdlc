---
applyTo: "**/*.{ts,tsx,js,jsx,html,css,scss,json}"
---

# Angular 21

## Reference/design system

- Ask for style references before visual implementation; stop for unresolved visual/brand decision or obtain approval for inferred system.
- References are evidence/inspiration, not exact pixel-perfect build specs.
- Create/update design system before feature UI: font families/weights/sizes/line heights, semantic color, spacing scale, layout/grid/container widths, radius/elevation/borders, breakpoints, icons/imagery, components/primitives, states/motion, accessibility, responsive rules, Angular mapping.
- Exclude browser/device/mockup framing and unrelated external chrome/embeds.
- Normalize observed measurements; mark observed/normalized/inferred/approved deviations. Do not copy proprietary artwork/logos/code or claim exact inaccessible values.
- Account for real/localized content, loading/empty/error/disabled/unauthorized, keyboard/focus, contrast, and reflow.
- All feature UI uses approved tokens/primitives; one-off styling needs documented exception.
- Mobile-first `min-width`; verify mobile/tablet/desktop/large, orientation, touch, keyboard, navigation, forms, grids, dialogs, images, overflow, and long/localized content.

## Architecture/performance/testing

- Standalone components, clear feature boundaries, typed models/templates/HTTP, route guards/interceptors explicit/testable.
- Prefer signals/OnPush where they simplify change detection; avoid unnecessary subscriptions/mutable shared state.
- Measure Core Web Vitals/critical interactions; lazy-load routes/heavy dependencies, deduplicate requests, budget bundle/payload/images/fonts.
- Test reusable components/services and critical flows: loading/empty/error/stale/retry/authorization, accessibility/keyboard/responsive behavior.
