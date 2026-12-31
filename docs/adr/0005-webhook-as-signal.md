# Webhook as a signal, not as data

Synchronization starts from Pluggy's webhook, without periodic polling. Pluggy tries each delivery 3 times over a little more than 2 hours and then gives up, so an instance that is offline for longer loses the notification. For that reason the webhook only says "something changed": the app stores it, answers right away, and then reads everything since the last successful read of that connection.

## Consequences

- A lost notification heals on the next one, because the read starts from the last success and not from the payload.
- Transactions removed by the provider are found by comparing the window read with what is stored, since a lost removal notice does not come back.
- The app also reads once when it starts, to cover the time it was offline.
- A connection with no news for longer than expected is shown as outdated, with a button to read now.
- Repeated deliveries are harmless: they are deduplicated by `eventId`.
- If personal access turns out not to support webhooks, periodic reading replaces the trigger and the rest stays the same.
