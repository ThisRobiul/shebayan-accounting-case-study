# Accounting Software

**Concept / Architecture Study** · Shebayan technology

Manual edits to posted amounts can break the trial balance and make an earlier report impossible to reproduce. **Post balanced, reversible journals.**

[Portfolio hub](https://github.com/ThisRobiul/shebayantechnology-software-portfolio)

![Accounting Software cover showing journal review and trial balance.](assets/cover.png)

## Product and scope

For small business bookkeepers, accountants and finance reviewers. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.

ডেবিট-ক্রেডিট মেলানো, বন্ধ হিসাবকাল সুরক্ষিত রাখা ও ভুল এন্ট্রি রিভার্স করার নকশা।



## Engineering decisions

- **Architecture:** Finance workspace → Journal posting service → General ledger store. PostgreSQL and fixed-scale currency representation with typed posting commands.
- **Consistency:** Use a single transaction for balanced posting and closed-period checks. Tie postings to authorized account and cost center scope. Reports filter by posting date and accounting period. Reversal records retain links to the original.
- **Trade-off:** Derive postings from transaction evidence. Materialize read models for reports while keeping complete source-to-journal traceability.

![Reference architecture for Accounting Software](assets/diagrams/architecture.png)

## Follow the workflow

1. Draft balanced journal lines.
2. Validate accounts and open period.
3. Post immutable lines.
4. Reverse or report by period.

Intended outcome: A finance reviewer can pick a period and trace the trial balance back to posted entries and reversals.

## Features and operating roles

- Chart of accounts
- Invoices and ledger
- Receivables and payables
- Bank reconciliation
- Reports and period close

Bookkeeper drafts journals. Approver posts and reverses. Controller closes periods. Auditor sees source evidence and posting history.

## Data, API and security

The core model covers `journal` and related records. The reference write route is `POST /v1/journals` with a scoped accountant. Keep fixed-scale currency amounts and balance each journal within a transaction. Prevent postings into locked periods. Use dated reversing entries against immutable posted journals. Reconcile the general ledger movement with the trial balance by period.

## UI, test strategy and deployment

[Workflow preview](docs/ui-ux-design.md) · [Proposed acceptance matrix](docs/testing.md) · [Deployment boundary](docs/deployment.md)

## Roadmap and limitations

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. Review prerequisites and next scope in the [roadmap](docs/roadmap.md).

## Technical documentation

[Overview](docs/overview.md) · [Problem Statement](docs/problem-statement.md) · [Requirements](docs/requirements.md) · [System Architecture](docs/system-architecture.md) · [Database Design](docs/database-design.md) · [Api Design](docs/api-design.md) · [Ui Ux Design](docs/ui-ux-design.md) · [User Roles](docs/user-roles.md) · [Workflows](docs/workflows.md) · [Security](docs/security.md) · [Testing](docs/testing.md) · [Deployment](docs/deployment.md) · [Technical Decisions](docs/technical-decisions.md) · [Roadmap](docs/roadmap.md) · [Limitations](docs/limitations.md)

## Portfolio and examples

[Examples](examples/sample-workflow.md) · [Reference OpenAPI](examples/openapi.json) · [Interview walkthrough](portfolio/interview-explanation.md) · [Architecture presentation](portfolio/project-presentation.md) · [LinkedIn post](portfolio/linkedin-post.md)

[Shebayan technology](https://shebayantechnology.com/) · [Robiul Islam](https://github.com/ThisRobiul)
