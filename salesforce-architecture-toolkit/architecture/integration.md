# Integration architecture and Hyperforce readiness

| Pattern | Use when | Failure handling |
|---|---|---|
| Synchronous REST | Caller needs immediate result | Bounded timeout; clear error contract |
| Queueable callout | Work can finish later | Persist status; controlled retries |
| Platform events / CDC | Consumers need decoupling | Replay handling and deduplication |
| Bulk API | Large data transfers | Reconcile failed rows |

Use Named Credentials and External Credentials for outbound authentication. Map principals to least-privilege permission sets. Never store tokens in Apex or custom labels. Define correlation IDs, idempotency keys, timeout budgets and retry ownership. Retry transient failures only, with bounded backoff; do not retry authorization failures blindly.

## Hyperforce readiness
Inventory inbound/outbound endpoints, DNS dependencies, network allowlists, certificates and hardcoded instance URLs. Confirm supported connectivity with each partner. Validate authentication, routing, TLS and representative payloads in a nonproduction environment. Record owners, rollback options and monitoring thresholds. Reconcile messages across cutover; avoid duplicate writes during replay.

## Verification
Mock successful, malformed, unauthorized, rate-limited and unavailable responses. Test real connectivity separately with approved synthetic data.
