# Open problems

These are research questions, not assertions that existing solutions are absent.

| Problem | Question | Candidate experiment |
| --- | --- | --- |
| Discovery | How does an agent find relevant context? | Compare manifest and runtime discovery |
| Semantics | Does meaning survive conversion? | Round-trip typed records |
| Synchronization | How are concurrent edits reconciled? | Simulate conflicting writes |
| Provenance | Can sources and revisions be retained? | Trace an exported record |
| Consent | How does revocation affect downstream copies? | Revoke access and inspect caches |
| Quality | Can stale or contradictory facts be identified? | Introduce conflicting dated facts |
| Evaluation | Does context improve cross-agent task performance? | Compare controlled task runs |

Prioritize reproducible experiments with synthetic data and publish failures alongside successes.
