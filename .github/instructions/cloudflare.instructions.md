---
applyTo: "**/*.{json,toml}"
---

# Cloudflare frontend instructions

- Configure approved DNS, TLS, redirects, caching, compression, WAF/rate limits, bot controls, and origin protection.
- Keep origin authorization and application security independent from Cloudflare controls.
- Set cache keys and purge rules explicitly; do not cache personalized or authenticated responses unless validated.
- Test SPA routing/fallback and asset cache behavior.
- Avoid routing secrets or backend APIs through unintended public paths.
- Document DNS, certificate, ruleset/WAF, and rollback ownership.
- Verify origin allowlists/restrictions and rate limits do not become the only access control.

## Cloudflare production conventions

- Configure and review DNS, TLS, redirects, cache keys/purge, compression, WAF, bot/rate controls, and origin restrictions in maintained IaC/configuration.
- Do not cache authenticated/personalized responses unless identity and cache-key behavior are explicitly validated.
- Use origin authentication/authorization independent of Cloudflare controls; restrict direct origin access.
- Define CSP/security headers and SPA fallback behavior consistently with application/API routes.
- Test fail-open/fail-closed behavior for WAF/rate/bot controls and establish rollout/rollback ownership.
- Do not expose management tokens/secrets in repository, logs, browser code, or public responses.
