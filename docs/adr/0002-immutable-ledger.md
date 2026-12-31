# Immutable double-entry ledger

Every movement becomes a double-entry record that is never edited or deleted: a correction is a reversal followed by a new record. Screens read projections derived from the ledger. The provider changes, removes and recreates card transactions around a bill closing, and with editable records nobody could explain why a balance changed.

## Considered options

- **Event sourcing in every module**: rejected. The ledger already is a log, and the other modules gain nothing from replay.
- **A dedicated event store or framework**: rejected. An append-only Postgres table covers it.

## Consequences

- Any projection can be dropped and rebuilt from the ledger.
- The provider's original responses are kept, so reconciliation can run again after a rule changes.
- Writing takes more work than an `UPDATE`, even for a small correction.
