# Craft — observability

Load for: adding logging or metrics, wiring tracing, diagnosing production behavior — anything about knowing what the code did when nobody was watching.

## Write for the 3 a.m. reader

Every log line will be read in the worst hour by someone with no context. The test of an event: can the reader tell **what happened, to which entity, and what to do next** without opening the source? "Error occurred" fails all three; `payment_capture_failed order_id=91 amount=49.99 reason=card_expired will_retry_in=300s` passes all three.

## Structured events, honest levels

- Emit key-value/JSON events, not prose — fields are queryable, sentences aren't. One event per line; stable field names (`user_id` everywhere, not three spellings across services).
- Levels mean things: `error` = a human should act; `warn` = surprising but self-healed; `info` = state changes worth an audit trail (started, migrated, config loaded); `debug` = development detail, off in prod. An error nobody will act on belongs at warn — alarm fatigue is how real errors get ignored.
- Log each failure **once, at the layer with context**. Catch-log-rethrow at every level turns one failure into five stack traces and a guessing game about which is original. Below the handling boundary, propagate silently; at it, log fully.
- No logging in hot loops without sampling or rate limits — logging is I/O with a price.

## What must never be logged

Secrets, tokens, passwords, full card/account numbers, session cookies, raw request/response bodies that may contain any of these, and PII beyond policy. Redact at the logging seam — a serializer that masks known-sensitive fields — not by hoping every call site remembers (see craft-security). Log ids, not payloads; prefixes or hashes when you only need correlation. Query strings count: URLs get logged everywhere.

## Correlation — the thread through the maze

Generate a request/correlation id at the edge (or adopt the incoming one — W3C `traceparent` over HTTP) and attach it to every log line, queue message, and downstream call; async work carries it too (job id, message id). Without it, concurrent traffic turns logs into confetti. Attach it once via a context-scoped logger (MDC, contextvars, AsyncLocal — the language playbook names it), not by threading a parameter through fifty signatures.

## Metrics — the aggregate truth

- Instrument every entry point with the service triad: **rate, errors, duration** (RED); resources get utilization and saturation (pool occupancy, queue depth — the leading indicators of the next incident).
- Latency as histograms and percentiles (p95/p99), never averages alone — the mean hides the pain the users feel.
- Cardinality is the tax: a label with unbounded values (user id, full URL) explodes the metrics store. Labels take small bounded sets; ids go in logs and traces, not labels.
- Count the business events too (`orders_placed`, `payments_failed`) — the graph that pages you should be one the business recognizes.

## Traces

Distributed tracing (OpenTelemetry is the default vocabulary) shows where a request's time went across services: spans around meaningful units — handler, DB call, external call — carrying the same correlation id. No tracing infrastructure? Even timing the three main phases of a request and logging them beats guessing which half is slow.

## Diagnosability is a feature you write

When you write an error path, write its evidence in the same breath: what will this log when it fires, and is that enough to act on? After any production debugging session, the missing log line or metric that would have made it trivial goes into the same PR as the fix — observability accretes from real incidents or not at all.

## Checklist

- [ ] Events structured; fields stable; message answers what / which entity / what next
- [ ] Levels honest (`error` = action needed); each failure logged once, at the layer with context
- [ ] No secrets or PII in logs or URLs; redaction enforced at the seam, not per call site
- [ ] Correlation id propagated end to end, including queues and background jobs
- [ ] RED metrics on entry points; latency as percentiles; label cardinality bounded
- [ ] Hot paths sampled or rate-limited, not spammed
- [ ] The failure path just written (or fixed) is diagnosable from its logs alone
