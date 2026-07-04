# GraphQL playbook

## Golden rules

- The schema is the contract: design it deliberately, evolve it additively, and let breaking-change detection guard it in CI.
- Every list-returning resolver batches its lookups (DataLoader pattern) or you ship N+1 to production.
- The client controls the query shape — depth, breadth, and aliases are attack surface; limit cost, not just rate.
- Nullability is design: a thrown resolver error nulls out ancestors up to the nearest nullable field. Place `!` where you mean it.
- Deprecate, never break: `@deprecated(reason:)` plus field-usage metrics decide when removal is safe.

## 1. Idioms and style

`camelCase` fields/arguments, `PascalCase` types, `SCREAMING_SNAKE` enum values. Model the domain graph, not your database tables — clients ask for what they need; don't mirror columns. Pagination via the connection pattern (`edges`/`node`/`pageInfo`, cursor-based) for anything unbounded. Mutations take one `input` object and return a payload type that includes the changed entity plus `userErrors` — expected domain failures belong in the schema, not the top-level `errors` array. Interfaces and unions for polymorphism; custom scalars (`DateTime`, `EmailAddress`) over stringly-typed fields; the raw `JSON` scalar is a typed-API bankruptcy declaration — quarantine it. Schema-first (SDL) vs code-first — match the repo. Nullable by default, non-null where the data model guarantees it.

## 2. Toolchain

SDL + your server library (Apollo Server/graphql-js, gqlgen, async-graphql, Strawberry, Absinthe — per language). **GraphQL Code Generator** produces typed clients/servers from the schema — types drift is a build failure, use it. Lint schema and operations with graphql-eslint; **graphql-inspector** (or rover/hive with a schema registry) diffs schemas and fails CI on breaking changes. Persisted/trusted documents for production clients. Verify: schema lint + breaking-change diff + typed codegen build + tests. Introspection powers the tooling in dev; treat it as a switch you own in prod.

## 3. Error handling

Two channels, use both deliberately. **Expected domain failures** (validation, permissions on a field, business rules) are schema data: `userErrors { field, code, message }` in mutation payloads, or result unions (`Order | OrderNotFound`). **Exceptional failures** go to the top-level `errors` array with a machine-readable `extensions.code` — and get masked in production (internal messages and stack traces are reconnaissance). Non-null propagation is part of error design: an error in a `!` field nulls its parent chain until a nullable ancestor absorbs it — one bad item in `[Item!]!` kills the whole list; `[Item]!` degrades gracefully. Partial data + errors is a legitimate response — clients must handle both being present.

## 4. Footguns

- **N+1 resolvers**: a list of 100 posts each resolving `author` fires 100 queries. Batch per request with DataLoader (also dedupes); verify with query logs, not hope.
- **Non-null cascade**: `!` on a flaky field turns one downstream hiccup into a null response for everything. Non-null is a promise about availability, not just shape.
- **Unbounded queries**: no pagination, no depth limit, no cost limit — a nested `friends { friends { friends } }` or a 10k-alias query is a self-service DoS.
- **Alias amplification**: the same expensive field requested 500 times under different aliases multiplies cost inside one request — rate limiting by request count misses it entirely.
- **Introspection open in prod** hands attackers the map. Disable or gate it — or better, allow only persisted documents.
- **`null` vs absent in updates**: an omitted input field means "don't touch"; an explicit `null` means "clear it". Conflate them and updates silently erase data.
- **Enum evolution**: a new enum value breaks old clients that switch exhaustively — additive only if consumers were built to tolerate unknowns.
- **Caching mismatch**: everything is a POST to one endpoint — HTTP caches do nothing. Persisted queries + GET, cache hints, or client normalized caches.
- **Authorization at the gate only**: the graph reaches everything from anywhere — check per object/field in resolvers or the data layer (IDOR applies node by node).
- **Resolver fan-out without lookahead**: fetching full entities to serve one field; use projection/lookahead where the library offers it.

## 5. Testing

Execute operations directly against the schema in-process (no HTTP needed) with fixture data sources — assert on `data` AND `errors` together, since partial responses are real responses. Snapshot the schema and run breaking-change detection in CI (graphql-inspector/rover) — that's the contract test. Unit-test resolvers with their loaders faked; integration-test the batching itself (assert query counts — the N+1 regression test). Test null-bubbling: force a resolver error and assert what survives. Test cost limits with a pathological query. Generated types keep client and server in lockstep — a codegen build failure is a test failure.

## 6. Security

Query cost analysis + depth limits + alias/batching caps — compute cost before executing, reject over-budget (rate limit by cost, not requests). Persisted/allowlisted documents for public-facing APIs: clients send an id, not arbitrary query text. Introspection off or authenticated in prod. Authorization per object and field in resolvers/data layer — "logged in" is not "may see this node"; test IDOR through the graph's back doors (a `node(id:)` lookup bypassing your list filters). Mask internal errors (`extensions` carries a code, not a stack trace). Validate and size-cap variables and uploads; timeout resolvers so one slow field can't hold the request hostage. Standard injection rules apply inside resolvers — GraphQL sanitizes nothing on its own.

## 7. Versions

GraphQL evolves by spec edition plus ecosystem: the **October 2021** spec is the stable baseline; incremental delivery (`@defer`/`@stream`) and `@oneOf` inputs matured through drafts with uneven library support into 2025–2026 — confirm your server library's support before designing around them. GraphQL-over-HTTP standardization firmed up transport rules (status codes, `application/graphql-response+json`). Federation (composing subgraphs) is its own versioned ecosystem (v2 directives) — a federated schema has extra rules (`@key`, entity resolution). Check the server library's changelog, not just the spec.

## 8. Pre-handoff checklist

- [ ] Schema lint clean; breaking-change diff green in CI; deprecations carry reasons
- [ ] Every list resolver batched — N+1 verified absent via query counts, not assumption
- [ ] All unbounded fields paginated (cursor connections); depth/cost/alias limits configured
- [ ] Nullability deliberate — error-bubbling blast radius considered per `!`
- [ ] Mutations: input objects, payloads with `userErrors`; null-vs-absent semantics correct
- [ ] AuthZ per object/field; introspection gated; internal errors masked; persisted docs where public
- [ ] Operations tested for `data`+`errors` together; codegen types build clean
