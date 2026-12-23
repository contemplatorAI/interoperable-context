# Standards and protocols

These technologies address complementary parts of context interoperability. Their presence does not imply universal client support or compatibility.

| Technology | Role | Primary resource |
| --- | --- | --- |
| MCP | Connect agents to tools, resources and prompts through a common protocol | [Model Context Protocol](https://modelcontextprotocol.io/) |
| AGENTS.md | Repository-level instructions for coding agents | [AGENTS.md](https://agents.md/) |
| Agent Skills | Package reusable instructions and supporting resources | [Agent Skills](https://agentskills.io/) |
| Agent Plugins | Package integrations and capabilities; portability depends on the host and format | [Interoperable Context initiative](https://interoperable-context.org/) |

## Integration guidance

Use MCP for runtime access, AGENTS.md for repository guidance and skills for repeatable workflows. Treat plugin compatibility as implementation-specific until verified. A protocol alone does not establish authorization, semantic equivalence, or safe handling of untrusted content.

## Evaluation checklist

- Which data and operations are supported?
- How are identity, permissions and revocation handled?
- Can context be exported without losing provenance?
- Which clients implement the relevant version?
- What happens when a capability is unavailable?

See [architecture](../architecture/README.md) for a conceptual integration model.

## Additional standard

[A2A](https://a2a-protocol.org/) addresses communication and delegation between agents. See the [comparison](comparison.md) for boundaries between standards and the [Agent Plugins specification](https://agent-plugins.org/specification) for plugin packaging.

See [emerging proposals](emerging.md) for additional portability formats under investigation.
