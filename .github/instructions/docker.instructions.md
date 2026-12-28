---
applyTo: "**/{Dockerfile,Dockerfile.*,*.dockerfile}"
---

# Docker instructions

- Use supported, minimal base images and multi-stage builds.
- Run application processes as non-root and use a read-only root filesystem where compatible.
- Keep build contexts and image layers small; exclude secrets and unnecessary files.
- Make builds reproducible and control toolchain/base-image versions.
- Never copy credentials or `.env` secrets into build context/images.
- Use OCI labels and organization-required metadata.
- Generate/retain SBOM and vulnerability evidence using approved tooling.
- Define health behavior and expected environment/configuration.

## Docker production conventions

- Pin supported digest/base/image and toolchain versions appropriate to the repository's policy.
- Separate dependency restore/build/runtime stages; copy only runtime-required artifacts.
- Run with a non-root UID/GID, minimal capabilities, and read-only root filesystem where compatible.
- Declare ports, health behavior, resource expectations, and required runtime configuration in maintained manifests/documentation.
- Do not copy credentials, `.env`, keys, build secrets, source-control metadata, or cache contents into final stages.
- Use multi-platform/build provenance settings only if the release process requires and supports them.
- Keep logs on stdout/stderr and do not build telemetry or secrets into the image.
- If a file-based daily rotating logger is required, provision a dedicated least-privilege mounted path/volume, ownership/permissions, and log/disk quota; do not write application logs to an ephemeral container layer.
- Do not bake rotation/archive policy or environment-specific paths into the image unless they are defaults overridden through configuration.
- Container health/monitoring must account for logging sink failure/disk pressure where file sinks are operationally required.
- Scan and sign/attest artifacts using approved organization tooling; retain immutable release evidence.
