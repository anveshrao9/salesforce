# Application architecture

## Decision matrix
| Need | Starting point | Trade-off |
|---|---|---|
| Update triggering record | Before-save Flow | Avoid unnecessary DML |
| Related records and simple orchestration | After-save Flow | Watch recursion and transaction limits |
| Complex bulk logic | Apex | Requires tests and engineering ownership |
| Reusable complex logic from Flow | Invocable Apex | Define bulk input/output contract |
| Deferred work | Queueable Apex | Monitor failures and async limits |
| Large record processing | Batch Apex | Partial failures and scope tuning |

```mermaid
flowchart TD
 A[Trigger or Flow] --> B[Service]
 B --> C[Domain rules]
 B --> D[Selector]
 D --> E[(Salesforce data)]
```
Keep entry points thin; centralize business rules and queries where reuse justifies it. Avoid introducing layers solely for convention. Establish explicit automation ordering, idempotent updates and bulk-safe queries. Sharing declarations do not replace CRUD/FLS enforcement.

## Acceptance tests
Test single and bulk transactions, unchanged records, permission failures, recursion, partial failures and limit consumption. Inventory existing automation before migration; compare old and new outcomes before retiring legacy processes.
