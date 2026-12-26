# Agent operating guide

This repository is intended to support human-and-agent software development. Treat the guidance in this file and `.github/` as the source of repository conventions.

## Before editing

- Discover the project structure and commands from manifests, README files, build configuration, and existing tests.
- Use the most specific instructions available.
- For ambiguous or multi-approach decisions, stop and ask for the required user choice rather than silently choosing.
- When the repository is empty or newly initialized, do not invent an application stack; select one only when the user specifies or existing code requires it.

## Completion standard

A change is complete only when:

- the requested behavior is implemented;
- directly affected tests are added or updated;
- targeted validation is run;
- generated or modified files are consistent with repository conventions; and
- the result, validation, assumptions, and risks are reported clearly.

## Production-change review

For production-affecting work, account for acceptance criteria, backward compatibility, data migration, rollback or forward-fix procedure, security/privacy impact, observability, ownership, release monitoring, and dependencies. Threat-model or architecture records should be added to existing project documentation when project code exists and a new trust boundary or material decision warrants it.

## Stack operating assumptions

- Backend: Java 25 and Spring Boot 4.x.
- Frontend: Angular 21 deployed behind Cloudflare.
- Data: PostgreSQL.
- Build and delivery: GitLab CI/CD and Docker.
- Runtime: Kubernetes, with OCI for backend deployment (OKE/container-oriented unless narrower repository configuration says otherwise).
- Validate patch-level compatibility and supported versions before upgrading or generating lock/manifests.
- Use measurable performance goals, reusable boundaries, secure defaults, and environment-specific configuration.
