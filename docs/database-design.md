# Database Design · Accounting Software

## Reference relational model


```mermaid
erDiagram
    JOURNAL ||--o{ JOURNAL_LINE : relates_to
    JOURNAL ||--o{ ACCOUNTING_PERIOD : relates_to
    JOURNAL ||--o{ REVERSAL_LINK : relates_to
    JOURNAL {
        uuid id PK
        string ledger_id
        string period_key
        string posting_date
        string status
    }
    JOURNAL_LINE {
        uuid id PK
        string journal_id
        string account_id
        int debit_paisa
        int credit_paisa
    }
    ACCOUNTING_PERIOD {
        uuid id PK
        string journal_id
        string period_key
        int policy_version
        string closed_at
    }
    REVERSAL_LINK {
        uuid id PK
        string journal_id
        string reversal_journal_id
        string reason
        string created_at
    }
```

| Table | Primary key | Domain fields |
| --- | --- | --- |
| `journal` | `id` | ledger_id, period_key, posting_date, status |
| `journal_line` | `id` | journal_id, account_id, debit_paisa, credit_paisa |
| `accounting_period` | `id` | journal_id, period_key, policy_version, closed_at |
| `reversal_link` | `id` | journal_id, reversal_journal_id, reason, created_at |

**Constraints and indexes:** one side positive and the other zero per line; balance journal on posting; period check serialized with close. Use a single transaction for balanced posting and closed-period checks. Tie postings to authorized account and cost center scope. Reports filter by posting date and accounting period. Reversal records retain links to the original.

Use a stable primary key for each row and foreign keys for the modeled parent relationships. Materialize foreign key columns from the child reference fields where the business association is direct. Canonical rule, period, device and deployment metadata may be independently owned in a full model. Prevent cross-tenant foreign references with scope-aware keys or equivalent constraints. Use staged additive migrations, backfill fixtures, validate constraints and deploy readers before removing any legacy fields.
