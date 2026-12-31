# Hexagonal modular monolith in Go

money-first ships as a single Go binary split into modules, and each module isolates its domain behind ports and adapters. An instance serves one person on a small VPS, so separate services would add operating cost without solving a real problem. The complexity stays where the domain asks for it: bank reconciliation and the ledger.

## Considered options

- **Microservices with a broker**: rejected. There is no scale and no independent team to justify a network between modules.
- **Layered CRUD**: rejected. It mixes the financial rules with the provider's quirks, and there are many.
