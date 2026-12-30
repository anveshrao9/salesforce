# DevOps and release architecture

```mermaid
flowchart LR
 A[Feature branch] --> B[Pull request]
 B --> C[Static analysis and validation]
 C --> D[Integration org]
 D --> E[UAT]
 E --> F[Approved production release]
 F --> G[Smoke tests and monitoring]
```
Use version control as the source of intended metadata state. Choose trunk-based development for short-lived changes or release branches when parallel release trains require isolation. Document back-promotion and hotfix reconciliation. Copado, AutoRABIT and GitHub Actions can implement these controls; avoid overlapping deployment ownership.

## Pipeline gates
- Review metadata dependencies, destructive changes and secrets.
- Run static analysis, targeted tests and org validation; select test level appropriate to target and change.
- Promote an immutable reviewed commit; require production approval and record deployment IDs.
- Run smoke tests and monitor integrations, jobs and user-facing errors.

## Recovery
Prepare prior metadata, data backups and compensating changes. Metadata redeployment does not automatically restore data or undo every schema change. Define rollback triggers, owner and forward-fix alternative. Reconcile emergency changes back to source.

Example validation command (authenticated sandbox alias required):
```sh
sf project deploy start --dry-run --source-dir force-app --target-org integration --test-level RunLocalTests --wait 60
```
This is an illustrative command, not an executable pipeline for this documentation-only repository.
