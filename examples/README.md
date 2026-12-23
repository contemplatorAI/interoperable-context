# Practical examples

These illustrative examples are not certified integrations.

## Shared product context

A founder maintains product requirements, brand rules and release procedures in a canonical workspace. An engineering agent reads the requirements and coding guidance; a marketing agent reads the approved product facts and brand rules. Each receives only the information relevant to its role.

See [portable context record](portable-context.md) for a concrete representation.

## Repository instructions

Place project-specific guidance in AGENTS.md and package repeatable workflows as skills. Test each target agent independently; support for discovery and execution can differ.

## Verification

For each integration, verify authentication, read access, write permissions, version conflicts, revocation and behavior when the context service is unavailable. Use synthetic data for initial tests.
