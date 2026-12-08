# Testing · Accounting Software

## Proposed acceptance matrix

| Layer | Scenario | Expected outcome |
| --- | --- | --- |
| Unit | Apply domain rule at valid, minimum and invalid values | A finance reviewer can pick a period and trace the trial balance back to posted entries and reversals. |
| Integration | Accountant posts while period is closing | Denied. No protected state changes. |
| API | one side positive and the other zero per line; balance journal on posting; period check serialized with close | Bookkeeper posts without approval rights |
| UI | Navigate the primary flow at 390px with keyboard and visible feedback | Controls remain reachable and outcomes are announced. |
| E2E | Draft balanced journal lines → Validate accounts and open period → Post immutable lines → Reverse or report by period | One authorized state transition wins |
| Concurrency | Race posting against period close | The domain constraint remains true and the rejected operation leaves no partial state. |
| Recovery | Stop the worker after commit and replay after restart | Effects are retried without duplicate records. |
| UAT | Operator reviews final record and history | Business owner signs off against acceptance statement. |

### Domain checks

- Reject unbalanced journal.
- Race posting against period close.
- Post a partial receivable settlement.
- Reconcile trial balance across a reversal.

### Evidence

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. The portfolio audit covers documentation and the portfolio website. The matrix above is a plan for product acceptance.
