# Workflows · Accounting Software

## Primary flow

1. Draft balanced journal lines.
2. Validate accounts and open period.
3. Post immutable lines.
4. Reverse or report by period.

### Business process

```mermaid
flowchart TD
    S0["Draft balanced journal lines"] --> S1
    S1["Validate accounts and open period"] --> S2
    S2["Post immutable lines"] --> S3
    S3["Reverse or report by period"]
```

### Request and retry

```mermaid
sequenceDiagram
    actor U as Accountant
    participant A as Journal posting service
    participant S as General ledger store
    U->>A: POST /v1/journals
    A->>S: Check scope, key and current state
    alt First valid write
        S-->>A: Commit and return POSTED
    else Same key and payload
        S-->>A: Return recorded result
    else Version or payload conflict
        S-->>A: Reject update
    end
    A-->>U: Record, replay or conflict
```

### Domain lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Validated
    Validated --> Posted
    Posted --> Reversed
    Draft --> Rejected
    Validated --> Rejected
```

Closed period is a separate lock on the posting date; reversal requires another open period and an explicit link to the original journal.
