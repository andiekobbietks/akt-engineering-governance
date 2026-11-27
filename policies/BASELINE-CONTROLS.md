# Baseline repository controls

## Required for production repositories

- Default branch protected by a ruleset; changes via pull request.
- Required CI checks and at least one independent review where staffing permits.
- Resolve review conversations before merge; restrict force pushes and deletion of protected branches.
- Least-privilege workflow permissions; set `persist-credentials: false` on checkout unless authenticated Git operations are required.
- Pin third-party actions to verified full commit SHAs for production-critical workflows; automate review of action updates.
- Dependabot or equivalent for dependency and GitHub Actions updates.
- Secret scanning and push protection where available; never store secrets in repository variables unless necessary.
- Release tags restricted to authorized maintainers and treated as immutable.
- Artifact and workflow-log retention classified; do not upload proprietary source diffs by default.
- Periodic access review, dependency review, backup/restore test and incident exercise.

## Workflow trust

Treat pull-request code, issue text, commit messages, package scripts and generated files as untrusted. Do not expose privileged secrets to workflows running untrusted fork code. Avoid `pull_request_target` for executing untrusted code. Use minimal permissions and separate build/test from privileged signing or publishing jobs.

## Exceptions

Record the control, reason, risk, compensating control, approver, owner and expiry/review date. An exception is not permanent by default.
