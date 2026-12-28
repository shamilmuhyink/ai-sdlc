---
applyTo: "**/*.{yaml,yml}"
---

# Kubernetes instructions

- Apply namespaces, workload identity, RBAC, NetworkPolicy, Pod Security, resource requests/limits, probes, PDB, and disruption assumptions appropriate to policy.
- Define liveness/readiness/startup probes around actual application behavior.
- Use approved secret/configuration services; do not commit secrets.
- Define HPA/scaling constraints and validate under load.
- Account for cold start, warm pools, downstream limits, and graceful shutdown.
- Support staged rollout, health gates, rollback/forward-fix, and immutable artifact promotion.
- Use NetworkPolicies and egress controls appropriate to the environment.
- Emit structured, actionable telemetry with correlation IDs and no sensitive values.

## Kubernetes production conventions

- Separate base and environment overlays/manifests with validated schema and reviewed defaults.
- Set resource requests/limits, PDB/disruption assumptions, replicas, scaling, termination grace, and pod disruption behavior deliberately.
- Configure startup, readiness, and liveness probes to distinguish dependency overload, startup, and process health.
- Use least-privilege service accounts/RBAC and constrained workload/pod security settings.
- Obtain secrets from approved OCI/Kubernetes secret mechanisms; never commit plaintext or echo values.
- Apply NetworkPolicies and restrictive ingress/egress appropriate to OCI/OKE and downstream dependencies.
- Use immutable digests and release metadata; do not deploy mutable `latest`.
- Define HPA/custom metrics, quotas, capacity, and failure behavior; test pod churn/dependency outages.
- Emit structured logs and correlation/trace IDs to the approved collector without sensitive fields.
- Prefer pod stdout/stderr log collection; use a file sink only for a documented approved need and mount a dedicated least-privilege volume rather than the container root/filesystem.
- Configure log disk/mount capacity, ownership/permissions, rotation/retention/cleanup, node/POD eviction impact, and central-collector behavior for file sinks.
- Logging backend failures/disk pressure must be observable and aligned with alert/runbook policy.
