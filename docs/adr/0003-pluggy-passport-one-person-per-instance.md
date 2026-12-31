# Pluggy Passport as provider, one person per instance

Bank access goes through Pluggy Passport (formerly Meu Pluggy), which is free for people reading their own data. Reading other people's data or commercial use requires a paid plan, so each instance serves a single holder with that holder's own credentials. Whoever clones the project creates their own access.

## Consequences

- money-first cannot be offered as a service to other people without changing the plan or the provider.
- The provider sits behind a port. Fictional data (demo) and OFX import are other adapters of the same port.
- Pluggy refreshes the data about once a day, so the app does not promise real time.
