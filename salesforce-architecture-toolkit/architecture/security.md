# Security and identity architecture

Start with personas and data classification. Define object and field permissions separately from record visibility. Use restrictive organization-wide defaults where justified, then grant access through roles, sharing rules, teams or other supported mechanisms. Review external user licenses and sharing constraints separately.

## Profile-to-permission-set migration
1. Inventory effective permissions, including groups, licenses and profile-only settings.
2. Define task-based permission sets and persona-based groups; document muting and dependencies.
3. Pilot assignments and compare effective access for representative users.
4. Remove redundant grants in stages; retain required profile settings.
5. Validate joiner/mover/leaver automation and exception handling using User Access Policies where supported.

## OAuth governance
Inventory connected apps and external client apps, owners, scopes and usage. Review policies, revoke obsolete grants through approved change control, and monitor anomalous activity. Transaction Security policies depend on available event types and licensing; pilot before blocking traffic.

## Review evidence
Positive and negative access tests, external-user isolation, integration principal permissions, audit records and documented exceptions. In Apex use explicit sharing and user-mode operations where appropriate; test system-mode exceptions separately.
