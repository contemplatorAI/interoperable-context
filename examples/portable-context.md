# Portable context record

The following JSON is an illustrative, non-standard record using synthetic data. It is not an MCP message or an official schema.

```json
{
  "id": "decision-001",
  "category": "memory",
  "title": "Use accessible form labels",
  "content": "Every form input must have a visible label.",
  "source": "project-design-review",
  "version": 1,
  "scope": "example-project",
  "sharing": "authorized-project-agents"
}
```

An agent retrieves this record only after authorization, checks its version and provenance, and applies it when relevant. An update should reference the previous version and be rejected or reconciled if that version is stale.

The sharing field is descriptive: real access control must be enforced by the service, not by trusting a JSON field supplied by a client.
