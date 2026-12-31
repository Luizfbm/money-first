# Provider credentials and original data encrypted by the app

The app encrypts the provider's credentials and original responses before they reach Postgres, with a key kept outside the database. Those responses carry the CPF and account of third parties, such as whoever sent the holder a Pix, so a leaked dump or backup must not expose them. Entries, balances and categories stay in plain text, because the app filters and adds them up in SQL.

## Consequences

- Losing the key means losing the original responses and connecting the banks again. The ledger survives.
- The key needs its own backup, apart from the database backup.
- Original responses cannot be queried by content in SQL.
