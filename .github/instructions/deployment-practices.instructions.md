---
applyTo: "**/{Dockerfile,Dockerfile.*,*.dockerfile,.gitlab-ci.yml,*.yaml,*.yml,*.json,*.tf}"
---

# Deployment practices

## Build and release

- Treat builds as reproducible, immutable, and independently verifiable.
- Separate build/test/security/package/promotion/deploy responsibilities.
- Promote immutable digests or release identifiers; do not deploy mutable `latest`.
- Scan dependencies, containers, and artifacts with organization-approved tooling.
- Generate and retain SBOM/release evidence appropriate to policy.

## Runtime

- Use least privilege for identities, filesystems, networks, secrets, and registry access.
- Configure health/readiness/startup behavior, resources, scaling, disruption, and graceful shutdown deliberately.
- Externalize environment configuration and obtain secrets through approved secret services.
- Support staged rollout, health gates, rollback/forward-fix, and post-release monitoring.

## Edge and network

- Cloudflare is defense/edge/CDN, not the sole application authorization or origin control.
- Restrict origins and validate DNS/TLS/cache/WAF/rate-limit/routing configuration.
- Use least-privilege network paths, NetworkPolicies/security lists/groups, and explicit egress.

## Operations

- Emit structured logs/metrics/traces with correlation IDs and no sensitive values.
- Define alert ownership/runbooks and avoid alerts without operational response.
- Test/verify backup, restore, migration, recovery, capacity, and failure behavior appropriate to impact.
