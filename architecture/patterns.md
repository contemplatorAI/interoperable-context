# Context architecture patterns

| Pattern | Strength | Trade-off |
| --- | --- | --- |
| File-based | Portable, inspectable, version-controlled | Dynamic state can become stale |
| Centralized | Canonical state and policy enforcement | Service dependency |
| Federated | Specialized stores and distributed ownership | Identity and consistency complexity |
| Hybrid | Portable instructions plus dynamic context | Explicit synchronization and ownership required |

```mermaid
flowchart TD
    A[Agents] --> D[Discovery and access]
    D --> F[Portable files]
    D --> S[Dynamic services]
    F --> G[Versioned instructions and skills]
    S --> K[Knowledge and work state]
```

Choose the pattern according to sensitivity, update frequency, availability and ownership. In hybrid systems, define a canonical source per record and prevent silent overwrites. These patterns are proposed analytical categories, not official standards.
