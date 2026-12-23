# Emerging context portability proposals

## Reviewed documentation

[OpenCheckpoint v0.1](https://opencheckpoint.org/specification/) defines a task-scoped checkpoint document for handoffs. It separates task snapshots from persistent memory and does not prescribe transport or storage. Its [interoperability guides](https://opencheckpoint.org/interop/) discuss carrying checkpoints through MCP and A2A.

## Research candidates

The following links were identified during preliminary discovery; their specifications, maturity and implementation claims still need independent review.

| Candidate | Research focus |
| --- | --- |
| [Portable Agent Memory](https://arxiv.org/abs/2605.11032) | Memory transfer |
| [Open Agent Context Standard](https://pypi.org/project/oacs/) | Context packages |
| [CTX](https://github.com/satoricorp/ctx) | Portable context artifacts |
| [OpenContext](https://github.com/melandlabs/opencontext) | Context graphs |
| [Open Context / CSTP](https://open-context.dev/) | Distributed context |

Compare schema, licensing, governance, transport, authorization, versioning, adoption and round-trip fidelity before proposing a new format. Listing is not endorsement or certification.
