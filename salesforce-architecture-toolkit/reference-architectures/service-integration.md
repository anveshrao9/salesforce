# Reference architecture: external case status synchronization

Hypothetical scenario: service agents need external fulfillment status on Salesforce cases without blocking case creation.

```mermaid
sequenceDiagram
 participant U as Agent
 participant S as Salesforce
 participant Q as Async worker
 participant X as External service
 U->>S: Create case
 S->>Q: Schedule status request
 Q->>X: Authenticated request with correlation ID
 X-->>Q: Status or error
 Q->>S: Update status and outcome
```

Choose asynchronous processing because the agent does not require an immediate external response. Use an External Credential-backed Named Credential, a durable request record or equivalent tracking mechanism, and a unique correlation key. Bulk case creation must not enqueue one job per record; design bounded batches around callout and async limits. Persist sanitized outcomes and retry only transient errors with a maximum attempt count. Prevent stale responses from overwriting newer status using a version or timestamp check.

Alternative: synchronous callout when immediate confirmation is mandatory; event-based integration when several independent consumers need updates. Trade-offs include eventual consistency, monitoring overhead and replay complexity.

## Validation matrix
| Scenario | Expected result |
|---|---|
| Successful response | Case status updated once |
| Duplicate response | No duplicate side effect |
| Older response | Newer status preserved |
| 429 or temporary 503 | Bounded retry scheduled |
| 401 or invalid payload | Failure recorded and escalated |
| Bulk case creation | Work stays within transaction limits |
| Unauthorized user | No access to restricted case data |

This is a design reference, not deployable code. Confirm external API semantics and org limits before implementation.
