---
applyTo: ".gitlab-ci.yml,.gitlab/**/*.{yml,yaml}"
---

# GitLab CI/CD instructions

- Keep CI deterministic and repository-defined.
- Separate build, test, security, package, and deploy stages when repository complexity warrants it.
- Use least-privilege CI identities and masked/protected variables; never echo secrets.
- Pin or control toolchains and container images and use lockfiles/manifests.
- Run targeted tests/builds and appropriate security/dependency/container checks before promotion.
- Promote immutable digests/tags rather than mutable `latest` artifacts.
- Use environment approvals/protection for sensitive deployments.
- Record release artifact identity and deployment evidence.

## GitLab production conventions

- Pin relevant runner/toolchain/image versions and lock resolved dependencies; separate cached from trusted build inputs.
- Use protected/masked variables and least-privilege project/deploy identities; never print expanded secrets.
- Require code/test/security/container policy gates before promotion and environment approval for production.
- Use immutable artifact digests/release IDs and provenance/attestation where supported.
- Separate credentials and environment configuration per stage/environment; no broad shared production tokens.
- Fail pipelines on required unresolved findings or document an owner/expiry-approved exception.
- Record artifact, commit, pipeline, approver, environment, and deployment evidence.
