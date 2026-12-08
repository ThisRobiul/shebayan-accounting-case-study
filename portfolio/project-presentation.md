# Architecture presentation

1. Introduce small business bookkeepers, accountants and finance reviewers and the workflow issue. Manual edits to posted amounts can break the trial balance and make an earlier report impossible to reproduce.
2. Show the workflow: Draft balanced journal lines → Validate accounts and open period → Post immutable lines → Reverse or report by period.
3. Walk through [the component boundary](../docs/system-architecture.md) and [the data model](../docs/database-design.md).
4. Discuss the main trade-off. Derive postings from transaction evidence. Materialize read models for reports while keeping complete source-to-journal traceability.
5. Demonstrate a failure scenario: Accountant posts while period is closing.
6. Close with the current status and [roadmap](../docs/roadmap.md).
