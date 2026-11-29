# Repository instructions

## GitHub Actions

- Run routine lint, type checks, tests, and builds locally using this repository's documented commands. Verify docs-only changes locally.
- Reserve GitHub Actions for critical jobs such as required merge checks, security checks that protect production, releases, production deployments, and backups. Before adding or expanding a workflow, document what it protects and why local verification or an existing job is insufficient.
- Keep critical workflows lean. Use one automatic trigger per purpose where possible, cancel superseded check runs, and skip irrelevant changes where compatible with required checks. Use manual dispatch for occasional jobs that need a hosted runner. Rerun a failed job only after addressing the failure or identifying it as transient.
- Keep required checks and production safeguards in place. Before changing their triggers or removing a job, check branch protection, deployment dependencies, and required status check names.
