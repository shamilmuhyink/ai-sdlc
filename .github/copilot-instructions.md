# AI-native workspace instructions

These instructions apply to all Copilot work in this repository.

## Operating principles

- Inspect the repository before proposing or changing code. Follow existing architecture, conventions, and tooling.
- Prefer small, coherent changes with explicit rationale.
- Do not invent requirements or dependencies. State assumptions and ask when a decision has material architectural or behavioral impact.
- Keep changes scoped; do not fix unrelated issues unless they block the requested work.
- Preserve existing public behavior unless the task explicitly changes it.
- Use repository-provided scripts and package-manager files. Do not add dependencies for capabilities already present.
- Never commit secrets or credentials. Never weaken security controls to make tests pass.
- Treat generated plans and tests as work products, not proof; validate behavior with the narrowest relevant command.

## Required workflow

1. Read the relevant source, tests, configuration, and package manifests.
2. Identify acceptance criteria and edge cases.
3. Implement the smallest complete change.
4. Add or update focused tests for new or changed behavior.
5. Run targeted validation, then broader validation when practical.
6. Report changed files, validation performed, and remaining risks or assumptions.

## Evidence and communication

- Cite repository files using workspace-relative paths.
- Distinguish verified facts from inference.
- Surface errors rather than concealing or bypassing them.
- Do not claim a test or build passed unless it was run.
- Keep final summaries concise and actionable.

## Enterprise production baseline

These rules supplement repository and stack-specific instructions.

### Change requirements

- Define acceptance criteria and failure behavior before implementation.
- Prefer small, reversible changes with clear ownership and rollback.
- Preserve backward compatibility unless a breaking change is explicitly approved and documented.
- Update operational documentation, configuration examples, migrations, and runbooks for production-affecting changes.
- Never commit secrets, private keys, credentials, tokens, customer data, or sensitive logs.

### Security

- Apply least privilege and deny-by-default authorization.
- Validate and encode untrusted input at system boundaries; use parameterized queries and proven libraries.
- Never log credentials, session tokens, authorization data, personal data, or secrets.
- Keep dependencies and base images supported and patched; document exceptions with owner and expiry.
- Perform threat modeling for new trust boundaries, privileged capabilities, externally reachable interfaces, and sensitive data flows.
- Security-sensitive changes require focused tests and security review; do not rely on obfuscation or log suppression as a control.

### Reliability

- Use timeouts, bounded retries, backoff with jitter, and cancellation for remote operations.
- Make retry behavior safe and account for duplicate delivery.
- Define health/readiness behavior, resource limits, failure modes, and graceful degradation.
- Use migrations and rollout procedures that support rollback or forward-fix compatibility.
- Preserve or improve observability: structured events, correlation identifiers, metrics, alerts, and actionable runbooks.

### Quality and delivery

- Automated tests must cover critical paths, authorization boundaries, failure behavior, and meaningful edge cases.
- CI should run only repository-defined, repeatable checks and should fail on unresolved required checks.
- Production changes require release, rollback, ownership, and monitoring information appropriate to the repository's change process.
- Record material architecture decisions and operational exceptions in durable repository documentation.

## Target stack

The intended application stack is Java 25, Spring Boot 4.x, Angular 21, PostgreSQL, GitLab CI/CD, Docker, Kubernetes, Cloudflare for frontend delivery, and OCI for backend deployment. Verify framework/JDK/vendor support against the selected patch releases before adoption; do not assume compatibility solely from major-version numbers.

OCI is treated as container/OKE-oriented backend deployment unless repository configuration identifies a more specific OCI service. Cloudflare is treated as the public frontend edge/CDN and security layer; it must not be the only application authorization or origin-protection control.

### Performance and reuse policy

- Optimize from measurements and identified bottlenecks; do not add speculative micro-optimizations.
- Prefer reusable domain/application boundaries, stable contracts, and small composable components over framework-specific duplication.
- Use explicit budgets and performance tests for critical request paths, database queries, payload sizes, startup, and frontend Core Web Vitals where applicable.
- Choose asynchronous/concurrent patterns deliberately; account for backpressure, cancellation, thread/resource limits, and duplicate execution.
- Avoid premature abstraction, but extract shared behavior when it is reused or materially reduces invariant/security risk.
- Keep framework upgrades, environment configuration, and deployment mechanics separate from business logic.
