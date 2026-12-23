# Context taxonomy

A proposed classification for portable AI context. Categories can overlap; classify records by their primary purpose.

| Category | Definition | Example |
| --- | --- | --- |
| Knowledge | Facts and reference material | Product documentation |
| Skills | Reusable procedures and capabilities | Release checklist workflow |
| Standards | Rules, constraints and instructions | Brand voice or coding conventions |
| Memory | Deliberately retained observations and decisions | Approved preference or decision record |
| Work state | Current objectives, tasks and progress | Open implementation task |
| Artifacts | Outputs produced or used during work | Design draft or report |

## Cross-cutting metadata

Each portable record should be able to express identity, category, source, version, timestamps, access scope and applicable retention or consent requirements. These are suggested concepts, not a required schema.

## Boundaries

Private conversation history, hidden reasoning, proprietary system instructions and platform-internal personalization are not assumed to be exportable. Users should explicitly control any selected memory they share. Credentials should be referenced through secure mechanisms rather than embedded in portable records.

## Open questions

How should categories map across products? How should contradictory instructions be resolved? Which metadata must survive export? How can consent and deletion propagate to downstream copies?

## Proposed extensions (v0.2)

- **Identity and preferences:** explicitly shared roles and preferences, not private authentication credentials.
- **Relationships:** links between entities, projects and people, subject to access and consent.

These extend the six initial categories. Permissions, provenance, scope, consent and versions remain cross-cutting metadata. This proposal has not been academically validated.
