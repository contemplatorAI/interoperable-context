# Interoperability evaluation

Proposed test plan; no cross-client tests have been executed yet.

1. Prepare a synthetic project with a fact, instruction, skill and versioned decision.
2. Select two clients and record their versions and supported interfaces.
3. Expose identical authorized context to both.
4. Ask each client to complete the same task.
5. Test a context update, stale write, access denial and revocation.
6. Record exact configuration, outputs, errors and limitations.

## Measures

- Discovery: expected records found / expected records.
- Fidelity: required fields preserved / required fields.
- Task success: predefined acceptance criteria met.
- Freshness: latest authorized version retrieved.
- Security: unauthorized reads and writes rejected.

Do not infer protocol compliance from task success alone. Repeat tests and publish raw synthetic fixtures.
