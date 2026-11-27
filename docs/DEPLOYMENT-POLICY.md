# Deployment Management policy

1. Promote the same immutable artifact between environments; do not rebuild separately for production.
2. Keep environment configuration separate from application artifacts and keep secrets in an approved secret manager.
3. Require environment-specific authorization for production deployment.
4. Capture artifact digest, version, source commit, target, deployment identity, timestamps and result.
5. Verify health checks and user journeys after deployment; define automatic stop/rollback criteria where appropriate.
6. Use backward-compatible expand/migrate/contract database changes where feasible.
7. Maintain tested restore and recovery procedures for stateful services.
8. Record deployment failures, rollback actions and post-implementation findings.
