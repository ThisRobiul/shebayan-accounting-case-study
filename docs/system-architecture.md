# System Architecture · Accounting Software

## Component boundary


```mermaid
flowchart LR
    A["Finance workspace"] --> B["Journal posting service"]
    B --> C["General ledger store"]
    B --> D["Trial balance projection"]
```

| Component | Ownership |
| --- | --- |
| Finance workspace | Collects role-scoped inputs and presents the result. |
| Journal posting service | Authorizes the operation, validates state and coordinates the write. |
| General ledger store | Owns transactions and canonical records for this case study. |
| Trial balance projection | Receives scoped work or reads committed records, with independent retries when necessary. |

**Technology decision:** PostgreSQL and fixed-scale currency representation with typed posting commands.

**Write path:** Keep fixed-scale currency amounts and balance each journal within a transaction. Prevent postings into locked periods. Use dated reversing entries against immutable posted journals. Reconcile the general ledger movement with the trial balance by period.

**Scale:** Keep the authoritative domain store in one transaction boundary. Optimize read-heavy reporting with a scoped projection and add background capacity for external work when measured load warrants it.
