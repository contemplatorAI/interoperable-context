# Security and privacy

Portable context crosses trust boundaries. This guide is proposed implementation guidance, not a compliance standard.

| Risk | Control |
| --- | --- |
| Excessive disclosure | Data minimization and scoped authorization |
| Prompt injection | Treat retrieved content as untrusted; separate instructions from data |
| Credential leakage | Exclude secrets; use secure credential references |
| Stale or poisoned records | Validate provenance, versions and integrity |
| Unauthorized writes | Enforce server-side authorization and conflict checks |
| Unintended side effects | Confirm sensitive actions and use idempotency where appropriate |
| Revocation gaps | Stop future access; document retention and downstream deletion limits |

Before sharing, identify the owner, recipient, purpose, permitted fields and retention policy. Log access without unnecessarily duplicating sensitive content. Never assume a portable record grants authority to execute an action. Test denied access and revocation as well as successful transfers.

See [portability checklist](portability-checklist.md).
