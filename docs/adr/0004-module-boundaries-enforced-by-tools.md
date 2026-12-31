# Module boundaries enforced by tools, not by convention

In a monolith nothing stops one module from reaching into another, and boundaries that depend on discipline erode. Each boundary here is enforced by something that fails on its own:

- **Code**: a module's implementation lives in its own nested `internal/` directory, so the Go compiler rejects imports from other modules. Only the module's root package, with its interface and published events, is visible.
- **Data**: each module has its own Postgres schema and its own database role, with no permission on the other schemas. A join across modules fails in the database.
- **Direction**: CI checks the allowed dependencies between modules and fails on a new one.

## Modules

| Module | Owns | Never does |
| --- | --- | --- |
| Connections | bank access, original provider data | interpret a purchase |
| Reconciliation | entry identity, review queue | compute a balance |
| Ledger | double-entry records, balances | know what a category or a bill is |
| Cards | bills, closing cycles, installments | talk to the provider |
| Planning | categories, budget, recurring bills, free to spend | change the ledger |
| Access | login, sessions | touch financial data |

## How modules talk

- To ask for something to be done, call the other module's interface.
- To announce something that happened, publish an event through an outbox written in the same database transaction as the change.
- A module that needs another's data on its screens keeps its own copy, updated by events.
- The only shared code is `Money` and other types with no business rule.

## Consequences

- Some data is duplicated on purpose, and a copy can be a few seconds behind.
- A feature that crosses modules takes more code than a join would.
