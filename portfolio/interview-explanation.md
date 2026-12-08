# Interview walkthrough

Open with the user handoff: bookkeeper → approver → auditor. Explain the consequence of failure using this scenario: Manual edits to posted amounts can break the trial balance and make an earlier report impossible to reproduce.

Describe how the service and datastore protect the primary write. Keep fixed-scale currency amounts and balance each journal within a transaction. Prevent postings into locked periods. Use dated reversing entries against immutable posted journals. Reconcile the general ledger movement with the trial balance by period.

Explain the trade-off. Derive postings from transaction evidence. Materialize read models for reports while keeping complete source-to-journal traceability.

Close with the acceptance criteria and the evidence boundary. A finance reviewer can pick a period and trace the trial balance back to posted entries and reversals. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.
