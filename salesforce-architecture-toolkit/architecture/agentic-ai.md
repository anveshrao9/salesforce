# Agentic AI architecture — exploratory pattern

Define a narrow business task, permitted data sources and action boundaries. Separate retrieval from actions. Use least-privilege identities and verify access at execution time. Require human approval for consequential writes. Treat retrieved content as untrusted; never allow it to override authorization or tool policies.

```mermaid
flowchart TD
 A[User request] --> B[Agent orchestration]
 B --> C[Authorized retrieval]
 B --> D[Policy and approval gate]
 D --> E[Scoped business action]
 E --> F[Audit and outcome]
```
Evaluate groundedness, unauthorized requests, prompt injection, incorrect actions, escalation and latency. Establish a disable mechanism and monitor failures. This is a conceptual design, not a deployed Agentforce implementation.
