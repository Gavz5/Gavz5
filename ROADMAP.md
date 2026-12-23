# Portfolio development roadmap

The initial six independent case studies and interactive evidence explorer are available. Each release should add verifiable engineering evidence rather than activity for its own sake.

## Next planned improvements

| Priority | Deliverable | Acceptance criteria |
|---|---|---|
| 1 | Banking data quality | Compare two synthetic batches, test idempotent replay and concurrent input handling, document rule ownership and exception reconciliation. |
| 2 | Model risk validation | Add drift sensitivity experiment, uncertainty intervals and a monitoring runbook defining review thresholds and limitations. |
| 3 | Payments | Introduce documented many-to-one matching policy, unmatched balances by currency, and regression tests. |
| 4 | Privacy control assurance | Add documented review dates and owner workflow; report stale evidence separately from missing evidence. |
| 5 | Transaction monitoring | Compare rule configurations with labelled synthetic scenarios and record precision/recall trade-offs. |
| 6 | FP&A | Add sensitivity analysis for price, volume and costs with clearly documented assumptions. |

## Quality gates

- Runnable tests and reproducible demo output for every feature.
- No confidential employer, customer, research participant or institutional records.
- Distinguish assumptions and synthetic demonstrations from real-world deployment, empirical findings and legal or regulatory compliance.
- Track implementation work in repository issues and document meaningful changes as releases.
- Publish a technical walkthrough with each substantial improvement, invite peer review and address legitimate issues.

