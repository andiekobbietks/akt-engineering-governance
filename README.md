# AKT Engineering Governance & Software Release Lifecycle (EGSRL)

**A reusable engineering operating standard for Andrea Kwabena Technologies (AKT).**

EGSRL defines how AKT-originated and AKT-maintained software is designed, changed, reviewed, tested, released, deployed, operated and retired. It combines practical GitHub governance and CI/CD controls with ITIL 4-aligned Change Enablement, Release Management and Deployment Management.

> This repository is a governance framework and starter implementation, not a certification, legal opinion, proof of copyright ownership, or guarantee that a release is secure. Each project must adopt and tailor it, record exceptions, and obtain legal review where appropriate.

## Operating lifecycle

1. **Discover**: record the problem, intended users, acceptance criteria, risks and ownership context.
2. **Design**: document significant decisions in Architecture Decision Records (ADRs), including security, privacy, data and third-party dependencies.
3. **Change**: work on a short-lived branch; use a pull request linked to an issue; keep changes reviewable.
4. **Verify**: run automated tests, static checks, dependency and licence inventory, secret scanning, and security checks appropriate to the project.
5. **Approve**: review risk and evidence; obtain required approvals; record the decision. CI success is not approval.
6. **Release**: use SemVer, a protected version tag, changelog, release notes, SBOM, licence evidence and build provenance.
7. **Deploy**: deploy a known immutable artifact through controlled environments; record operator, time, target, version and outcome.
8. **Operate**: monitor, support, handle incidents, preserve evidence, and maintain rollback or recovery procedures.
9. **Retire**: communicate end-of-life, preserve required records, revoke credentials and securely dispose of data and infrastructure.

## ITIL 4 alignment

| Practice | EGSRL implementation | Not the same as |
|---|---|---|
| Change Enablement | Risk assessment, authorization, scheduling, change record and emergency path | A successful CI job |
| Release Management | Planning, packaging, versioning and making a release available | Deploying code to production |
| Deployment Management | Moving components into test/staging/production environments | Publishing a GitHub release |
| Service Configuration Management | Versioned configuration, dependency and environment records | A README alone |
| Incident Management | Incident record, impact, communications, recovery and review | A release rollback by itself |

## SemVer policy

Use `MAJOR.MINOR.PATCH` for public APIs and documented compatibility contracts:

- `MAJOR`: incompatible public API or behaviour change.
- `MINOR`: backward-compatible functionality.
- `PATCH`: backward-compatible defect or security fix.
- Pre-releases: `1.4.0-alpha.1`, `1.4.0-beta.1`, `1.4.0-rc.1`.
- Build metadata may be used for identification but does not affect precedence.

Do not infer compatibility from the size of a code diff. Document the public contract and migration impact. For applications without a stable public API, define what compatibility means in `docs/RELEASE-POLICY.md` before adopting SemVer.

## Repository adoption

1. Copy the applicable workflow and policy files into the target project.
2. Tailor language/runtime commands in `.github/workflows/ci.yml` and `.github/workflows/release.yml`.
3. Set repository rulesets: require PRs, required checks, conversation resolution, no force-push to protected branches, and restrict release-tag creation.
4. Add real maintainers to `CODEOWNERS`; do not invent identities.
5. Complete `docs/PROJECT-ADOPTION.md`, `docs/IP-AND-THIRD-PARTY-REGISTER.md`, and the release policy.
6. Run the workflows on a test repository before relying on them for production releases.

## Included controls

- Pull request and issue templates, ADR and change-record templates.
- CI quality gate with configurable project commands.
- Release workflow for `vMAJOR.MINOR.PATCH` tags, changelog validation, SBOM generation and licence evidence.
- Release artifact generation without uploading source diffs or full source archives by default.
- IP provenance and third-party component register templates.
- Deployment, rollback, incident and post-implementation review templates.

## Security and IP boundaries

- Never commit credentials, private keys, customer data, production exports or secrets.
- Do not upload raw source diffs, proprietary source bundles, environment files, or unredacted logs as routine CI artifacts.
- Treat SBOMs, dependency trees and scan reports as potentially sensitive metadata. Restrict artifact access and retention according to project classification.
- A public repository makes its contents public. A private repository does not make every collaborator or GitHub-hosted artifact confidential by default.
- Record upstream origin, licence, notices, modifications and inbound/outbound contributions. Preserve required notices.
- Copyright and contractual ownership are separate questions. Record authorship, employment/contractor status, assignments, licences and contributor agreements. Obtain signed written assignments where required; do not assume payment alone transfers copyright.

## Framework structure

- `docs/` - lifecycle policy, release policy, IP and adoption guidance.
- `templates/` - operational records to copy per project/release.
- `policies/` - baseline controls and decision criteria.
- `.github/workflows/` - starter CI and release automation.
- `.github/` - PR/issue templates and ownership template.

## Licence

The framework source is licensed under Apache License 2.0. See `LICENSE`. Project adopters remain responsible for checking compatibility with their own software and third-party components.
