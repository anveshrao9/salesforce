# Data migration and reconciliation

Define system of record, external IDs, field ownership and conflict resolution before building interfaces. Load parents before children; preserve legacy keys for reconciliation. Use bulk operations for large loads and test lock contention with realistic data skew.

## Migration sequence
Profile source data; map and transform; dry-run in a sandbox; capture a baseline; load in dependency order; reconcile counts, totals, relationships and rejected records; execute delta cutover; obtain business sign-off.

## Duplicate resolution
Use deterministic keys first and matching rules for candidates. Do not automatically merge ambiguous records. Define survivorship per field, preserve related records and audit source IDs. Test downstream synchronization so merged identifiers do not recreate duplicates.

## Recovery
Agree RPO/RTO, backup scope and retention. Test restores including relationships and access controls. Encrypt exports and restrict access. For warehouse feeds, track watermarks and deletes; reconcile Salesforce and warehouse counts by time window.
