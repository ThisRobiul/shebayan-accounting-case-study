# Technical Decisions · Accounting Software

## Decision record

**Workflow:** Post balanced, reversible journals.

Keep fixed-scale currency amounts and balance each journal within a transaction. Prevent postings into locked periods. Use dated reversing entries against immutable posted journals. Reconcile the general ledger movement with the trial balance by period.

**Trade-off:** Derive postings from transaction evidence. Materialize read models for reports while keeping complete source-to-journal traceability.

**Technology:** PostgreSQL and fixed-scale currency representation with typed posting commands.

**Revisit trigger:** Reconsider the design when acceptance shows that it cannot debits and credits remain balanced after reversible corrections, or when measured throughput or regulatory requirements justify a different model.
