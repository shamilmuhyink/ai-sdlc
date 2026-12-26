---
applyTo: "**/*.{yaml,yml,json,tf}"
---

# OCI backend deployment instructions

- Confirm whether the target is OKE or another OCI runtime; do not assume OCI services from repository names alone.
- Use least-privilege OCI workload and registry identities.
- Apply approved compartment, tenancy, network, and IAM boundaries.
- Keep OCI configuration/environment-specific values outside application source unless approved.
- Protect registry credentials and OCI API keys/secrets using approved services.
- Support immutable image promotion and verifiable artifact identity.
- Define deployment rollback/forward-fix, health gates, and monitoring.
- Account for OCI quotas, node/pod limits, subnet/security-list/network security group constraints, and downstream service limits.

## OCI production conventions

- Select compartment, tenancy, region, identity domain/principal, OKE/container service, registry, and network resources explicitly.
- Use OCI IAM/workload identities and dynamic groups/service accounts rather than static broad credentials where supported.
- Keep OCI API keys/tokens out of source, build contexts, logs, and images; rotate and scope credentials.
- Configure private registry/network paths and approved artifact promotion/signature policy.
- Document OCI resource limits, quotas, DR/backups, node pools, subnet/NSG/security-list behavior, and failure domains.
- Tag/label release resources consistently and retain deployment/change evidence.
- Define health gates, rollback/forward-fix, alerts/runbooks, and post-release monitoring per environment.
