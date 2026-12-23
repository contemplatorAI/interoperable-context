# Reference architecture

This is a proposed vendor-neutral architecture, not a normative specification.

```mermaid
flowchart TD
    A[Agent A] --> I[Interoperability layer]
    B[Agent B] --> I
    C[Agent C] --> I
    I --> P[Policy and authorization]
    P --> S[Context store]
    S --> K[Knowledge and standards]
    S --> W[Skills and work state]
    S --> M[Selected memory and artifacts]
```

## Responsibilities

- **Agents:** select relevant context, perform tasks and request authorized updates.
- **Interoperability layer:** expose supported formats and operations, negotiate capabilities and validate inputs.
- **Policy layer:** enforce identity, project boundaries, least privilege and revocation.
- **Context store:** maintain canonical records, versions, provenance and retention policies.

## Read and write lifecycle

1. Authenticate the agent and identify the project.
2. Discover permitted resources and retrieve only relevant context.
3. Treat retrieved content as data, not automatically trusted instructions.
4. Perform the task and propose changes with source and version information.
5. Validate permissions and conflicts before committing updates.
6. Record an audit event and make the new version available to authorized agents.

## Failure modes

Stale context requires version checks; conflicting edits require reconciliation; prompt injection requires trust boundaries; unavailable services require graceful degradation. Never silently broaden access to compensate for missing information.

See [taxonomy](taxonomy.md) for the context categories.

Compare alternative [architecture patterns](patterns.md), including file-based, centralized, federated and hybrid systems.
