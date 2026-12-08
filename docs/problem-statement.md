# Problem Statement · Accounting Software

## Workflow constraint

Manual edits to posted amounts can break the trial balance and make an earlier report impossible to reproduce.

The key handoff is **bookkeeper → approver → auditor**. The system must preserve enough context after each transition for the next operator to validate what happened.

## Where failure matters

Rounding drift, unlocked period, unbalanced journal, public ledger export can affect authoritative records or operator trust. In a role play, ask users to perform a recovery scenario before approving the interaction design.

## Acceptance outcome

A finance reviewer can pick a period and trace the trial balance back to posted entries and reversals.
