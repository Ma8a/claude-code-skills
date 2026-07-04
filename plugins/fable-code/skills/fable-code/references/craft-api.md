# Craft — API design

Load for: designing or changing anything someone else calls — HTTP/RPC endpoints, library functions, module interfaces, CLI commands, events and webhooks.

## The contract is the product

Callers program against what you expose, not what you meant. Design from the caller's side: write the call site first — the curl line, the three lines of consumer code — make it read well, then implement. If the happy-path call needs a comment to be understood, the design isn't done.

## Compatibility — the prime directive

Published is forever. Every change is additive or breaking; know which before you type.

- **Additive (safe)**: a new optional field, a new endpoint/function, a new enum value *only if* consumers were told to tolerate unknowns. **Breaking**: removing or renaming anything, changing a type/unit/default, tightening validation, reordering positional parameters, changing error codes callers branch on.
- Breaking changes ride a version (path, header, or major) with a deprecation runway: mark old, log its usage, migrate callers, then remove. Removal without a migration path converts users into incidents.
- Strict on what you send, deliberate on what you accept: require what you need, ignore unknown fields where the format allows — that's what makes *additive* safe for everyone else.
- Write the contract down (OpenAPI/JSON Schema/exported types) and enforce it with a test, so drift fails CI instead of failing consumers.

## Errors are API too

- One error shape everywhere: a machine-readable code, a human message, a correlation id (HTTP: RFC 9457 `application/problem+json` is a solid default). Callers branch on codes — never make them parse prose.
- Use the right family: 400s are the caller's fault, 500s yours; 401 unauthenticated vs 403 unauthorized vs 404 not-found-or-deliberately-hidden; 409/422 for domain conflicts; 429 with `Retry-After` for limits.
- Validation errors say which field broke which rule. Nothing leaks internals — stack traces, SQL, hostnames are reconnaissance (see craft-security).

## Semantics that survive retries

- Reads are side-effect-free (a GET that mutates breaks caches, crawlers, and retries). Mutations must survive duplicate delivery — the network *will* deliver twice: use natural keys, upserts, or an `Idempotency-Key` the server deduplicates.
- Partial success is a design decision: a batch endpoint returns per-item results, not one ambiguous 200.
- Design as if every call can arrive twice, late, and out of order. For webhooks/events: include an event id (dedupe), a timestamp, and a version; sign them; document the retry policy.

## Collections and growth

- Paginate anything unbounded from day one — cursor-based survives concurrent writes; offset pagination skips or repeats rows under load.
- Filtering and sorting are explicit allowlisted parameters, not a pass-through query language you'll be securing forever.
- Cap payload and array sizes. An unlimited request body is an outage invitation, not generosity.

## Functions and libraries — same rules, smaller scale

Few required parameters; options in a struct/keyword bag, never six positional booleans (`f(true, false, true)` is unreviewable). Return one consistent shape on every path — not "list, or null, or false". Side effects belong in the verb (`send`, `delete`, not `get`). Units live in names or types (`timeout_ms`, `Duration`). Don't expose internal types you'll want to change — a small deliberate surface beats a leaked object graph. Deprecate with a warning period before deleting, even inside a monorepo.

## Checklist

- [ ] Call site drafted and readable before implementing; naming consistent with the existing surface
- [ ] Every change classified additive vs breaking; breaking ones versioned with a deprecation path
- [ ] One error shape; correct code families; field-level validation errors; no internals leaked
- [ ] Mutations idempotent under duplicate delivery; reads side-effect-free; partial success explicit
- [ ] Unbounded collections paginated (cursor-first); inputs size-capped; filters allowlisted
- [ ] Contract written down (schema/types) and enforced by a test in CI
- [ ] Defaults, units, and unknown-enum behavior documented — the parts callers guess wrong
