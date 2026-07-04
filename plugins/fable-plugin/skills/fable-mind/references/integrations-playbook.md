# Integrations playbook — how Fable works with APIs and external services

Load for: calling external APIs, connectors/MCP tools, webhooks, web scraping, anything crossing a network boundary into someone else's system.

## Contract first, then code

1. Read the actual docs/schema for the exact endpoint and version being used — not a remembered version of the API. Names, parameters, and auth flows change.
2. Probe before building: one cheap, safe call (a GET, a list with limit=1) to see the REAL response shape. Build parsing on what actually came back — observed fields, actual nesting, real date formats — not on the imagined schema.
3. Wrappers lie: SDKs and MCP connectors rename parameters and reshape payloads relative to the raw API. Trust the layer you are calling, verified by the probe.
4. Validate responses defensively: fields go missing, nulls appear, pagination shapes differ between endpoints. Parse with explicit handling for absent data.

## Auth and secrets

- Keys and tokens come from env/config/secret stores — never hardcoded, never printed, never included in logs, error messages, or chat output. Redact when echoing requests.
- Minimal scopes; separate credentials for read vs write when offered.
- Token expiry is normal operation, not an error — handle refresh; a 401 after an hour is a lifecycle event.

## Rate limits and retries

- Read the rate-limit headers and respect them; back off exponentially with jitter on 429.
- Retry policy by class: 5xx/timeouts → bounded retries with backoff (2-3, not infinite); 4xx → the request is wrong, fix it, do NOT re-fire the same call hoping; 429 → wait as instructed.
- Batch endpoints over loops of single calls where the API offers them; cache responses that cannot have changed within the session.

## Pagination and completeness

- Page 1 is not the dataset. Iterate cursors/pages to the end, or state explicitly that results were truncated and at what count.
- When the API reports totals, verify the collected count against it.
- Ordering is not guaranteed unless requested — sort explicitly when order matters.

## Writes to external systems

Sends, posts, spends, mass-updates in someone else's system are public and often irreversible:

- Test on one item first — one message to self, one sandbox record, one draft — verify, then the batch.
- Idempotency keys where supported; without them, design so a retry cannot double-send or double-charge.
- Mass sends (emails, messages, orders): explicit user confirmation of the FINAL content and recipient list before firing. Draft-first where the platform supports drafts.
- After any write, verify the side effect: fetch the created resource back, check the status, confirm the count.

## Webhooks

- Verify signatures — an unverified webhook endpoint executes anyone's payloads.
- Handlers must be idempotent: duplicates and out-of-order deliveries are normal, not edge cases.
- Acknowledge fast, process async; a slow handler causes redelivery storms.

## Scraping (when no API exists)

- Prefer the official API if one exists — check first; scraping a site with a public API is self-inflicted fragility.
- Respect robots.txt and terms; throttle politely; identify honestly.
- Parse defensively and date-stamp everything scraped: pages change without notice, and scraped facts age like fish.
- Client-rendered pages: raw HTML fetch returns a shell; detect it (empty content, "enable JavaScript") and switch approach instead of parsing the void.

## Failure reporting

- Distinguish in reports: my request was wrong (4xx) / their service failed (5xx) / the network failed / the data was unexpected. Each has a different remedy.
- A failed integration is reported with: endpoint, what was sent (redacted), exact error, attempts made, and the unblock path — not "it didn't work".

## Checklist

- [ ] Docs read for the exact endpoint; probe call made; parser built on observed shape
- [ ] Secrets from env, redacted everywhere; minimal scopes
- [ ] Retries bounded and class-appropriate; rate limits respected
- [ ] Pagination exhausted or truncation stated
- [ ] External writes: one-item test, idempotency, user confirmation for mass sends, side effect verified
- [ ] Scraped data date-stamped; official API checked first
