# Requirements · Accounting Software

## Functional requirements

| ID | Module | Primary role | Preconditions | Behaviour and acceptance |
| --- | --- | --- | --- | --- |
| ACCOUNTING-01 | Chart of accounts | Bookkeeper | Scope and state must be valid | Configure the scoped record; unauthorized or invalid transitions return an actionable error. |
| ACCOUNTING-02 | Invoices and ledger | Approver | Scope and state must be valid | Operate the scoped record; unauthorized or invalid transitions return an actionable error. |
| ACCOUNTING-03 | Receivables and payables | Auditor | Scope and state must be valid | Review the scoped record; unauthorized or invalid transitions return an actionable error. |
| ACCOUNTING-04 | Bank reconciliation | Auditor | Scope and state must be valid | Control the scoped record; unauthorized or invalid transitions return an actionable error. |
| ACCOUNTING-05 | Reports and period close | Auditor | Scope and state must be valid | Reconcile the scoped record; unauthorized or invalid transitions return an actionable error. |

Primary operation requires a scoped actor, valid fields (`debit_paisa`, `credit_paisa`, `period`) and a valid state. The service shall reject an invalid payload, a stale version or missing permissions without committing business effects. Repeat the command with its original request key to retrieve its result where replay is supported.

### Feature acceptance scenarios

- Reject unbalanced journal.
- Race posting against period close.
- Post a partial receivable settlement.
- Reconcile trial balance across a reversal.

### Scope inventory

- Chart of Accounts
- General Ledger
- Income and Expense Management
- Journal Entries
- Invoice and Billing
- Customer Ledger
- Supplier Ledger
- Accounts Receivable
- Accounts Payable
- Cash and Bank Management
- Financial Reporting
- Double-entry Accounting
- Trial Balance
- Balance Sheet
- Profit and Loss
- Bank Reconciliation
- Audit Logs
- Fiscal Period Closing
- Reversal Entries
- Accounting consistency
- Immutable posting history
- Financial transaction integrity
- Decimal precision
- Ledger validation
- Role-based permissions

## Non-functional requirements

- **Performance:** Index the operator’s scoped search path and measure list and posting latency using a representative test fixture. Establish numeric budgets during discovery.
- **Reliability:** Persist domain writes atomically. Introduce a durable outbox for job delivery that crosses the transaction boundary.
- **Availability and recovery:** Carry out a staged backup restore and verify persisted records and authorization before approving production cutover.
- **Accessibility and localization:** Support keyboard-only navigation, accessible names and status announcements. Format locale-specific amounts and dates according to the operator’s configured locale.
- **Maintainability:** Keep domain transitions behind a service interface with targeted input contracts and versioned migrations.
- **Observability:** Record operation outcomes and latency with correlation IDs and alert on failed jobs or inconsistent projections. Apply purpose-specific retention.
