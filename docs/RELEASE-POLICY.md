# Release policy

## 1. Purpose and scope

This policy governs versioned software releases and changes to deployed services. Each adopting project must define its product boundary, supported platforms, public interfaces, service criticality and release owner.

## 2. Versioning

Use Semantic Versioning 2.0.0 where a stable public API or compatibility contract exists. The public contract may include APIs, CLI flags, configuration formats, data schemas, network protocols, plugin interfaces and documented behaviour. Record deviations for applications without a stable public API.

- MAJOR: incompatible public contract change; include migration guidance.
- MINOR: backward-compatible capability.
- PATCH: backward-compatible defect/security correction.
- Pre-release: alpha, beta and release-candidate identifiers.

Never reuse a published version or move an immutable release tag. If an artifact is defective, withdraw or mark it yanked and publish a new version.

## 3. Release entry criteria

Before approval, confirm:

- PRs are merged through the protected target branch and required checks pass.
- Required human review and change authorization are recorded.
- Tests, security checks and compatibility checks meet the project's defined thresholds.
- Changelog and release notes describe changes, known issues and migration steps.
- SBOM and third-party licence/copyright evidence are generated and reviewed.
- Secrets and sensitive information are not present in release assets or logs.
- Deployment, monitoring, support and rollback plans are ready.
- Version, source commit and artifact digest are traceable.

## 4. Approval and separation of duties

The change owner prepares the release. A maintainer or authorized approver reviews evidence and risk. For high-impact production changes, use a separate approver from the implementer where staffing permits. A passing workflow is evidence, not authorization. Emergency changes may use an expedited route, but must be recorded and reviewed retrospectively.

## 5. Release artifact integrity

Build from a known commit in a controlled workflow. Record version, commit SHA, workflow run, artifact names and SHA-256 digests. Prefer immutable artifacts and attestations/signatures supported by the project's threat model. Do not rebuild different bytes under the same version. Store SBOMs and notices alongside the release in access-controlled locations.

## 6. Deployment

Promote the same tested artifact through environments. Record target environment, artifact digest, configuration reference (not secret values), operator/automation identity, start/end time, outcome and verification. Use progressive delivery or maintenance windows appropriate to risk.

## 7. Rollback and recovery

Define rollback triggers, decision authority, maximum tolerated impact, data compatibility constraints, recovery steps and verification. Database migrations must specify whether they are reversible, forward-fix-only, or require restore. A code rollback is not sufficient if data/schema changes are irreversible.

## 8. Post-release

Verify service health, key user journeys, telemetry, security alerts and support readiness. Record incidents, defects and lessons. Update known errors, runbooks, configuration records and support documentation.

## 9. Release record retention

Retain release approval, change record, source commit, test evidence, SBOM, licence review, artifact digest, deployment record and rollback outcome according to contractual, regulatory and organizational retention requirements. Default CI artifact retention is not a records-retention policy.

## 10. Release naming example

`v1.4.2` is a patch release. `v2.0.0-rc.1` is a release candidate. A release tag must point to the exact reviewed commit and must not be moved after publication.
