# Clojure playbook

## Golden rules

- It's all data: model with maps, vectors, sets, and namespaced keywords; functions transform data — reach for `defrecord`/protocols only when polymorphism earns it.
- Immutability is the default; the few places state must change go through explicit references (`atom`, `swap!`) with pure update functions.
- Laziness plus side effects is the classic trap — realize deliberately (`doseq`/`run!`/`doall`), never rely on a lazy seq "happening".
- Develop in the REPL, but truth lives in files: everything you did interactively must be reproducible from source.
- Know the target — JVM Clojure, ClojureScript, or Babashka — the host, libraries, and startup story differ.

## 1. Idioms and style

`kebab-case` names, `PascalCase` records/protocols, namespaced keywords (`::id`, `:order/status`) as the schema-in-the-keys. Destructure in arg vectors (`[{:keys [id name]}]`). Thread pipelines: `->` (thread-first, objects/maps), `->>` (thread-last, seqs), `as->` when position varies. Small `let` blocks; pure core, side effects at the edges. The sequence library is the language — `map`/`filter`/`reduce`/`into`/`transduce`; `for` is a comprehension, not a loop. Prefer data over functions over macros — write a macro only when a function can't work. Validate boundaries with **spec** or **malli** (data-shaped contracts, generative-test-ready). `deps.edn` projects; aliases for dev/test tooling.

## 2. Toolchain

**Clojure CLI + deps.edn** (tools.deps) is the modern default; Leiningen (`project.clj`) is common in older repos — match. Build with **tools.build**; run a REPL via nREPL with CIDER/Calva/Cursive. Lint with **clj-kondo** (superb static analysis — wire it into the editor and CI); format with **cljfmt**/cljstyle. Test with `clojure.test` plus the **kaocha** runner; property tests with **test.check**. **Babashka** (`bb`) for shell-speed scripting in (a large subset of) Clojure. Verify: `clj-kondo --lint src test && cljfmt check && clojure -X:test` (or `bb test` / kaocha equivalent).

## 3. Error handling

JVM exceptions underneath; idiomatic Clojure throws `ex-info` — an exception carrying a data map: `(throw (ex-info "order not found" {:order/id id, :error/code :not-found}))`, read back with `ex-data`. Catch narrowly; branch on `ex-data` codes rather than exception class taxonomies. Expected failure in data-oriented codebases is often a result map (`{:ok value}` / `{:error reason}` or the anomalies convention) — follow the house style. `finally` for cleanup; `with-open` for resources. In `core.async` `go` blocks, uncaught exceptions vanish with the thread — catch inside and convey errors as channel values. Validate inputs at boundaries with spec/malli and instrument during dev/tests.

## 4. Footguns

- **Laziness + side effects**: `(map save! rows)` saves nothing until realized — and REPL printing realizes it, hiding the bug. Effects take `doseq`/`run!`; realize with `doall` only when you need the values.
- **Holding the head**: binding a huge lazy seq to a local while consuming it retains every element — OOM by bookkeeping.
- **nil punning cuts both ways**: `nil` flows harmlessly through seq fns, then explodes at a Java interop call three namespaces later. Check at the boundary where nil becomes illegal.
- **`contains?` checks keys, not values**: `(contains? [:a :b] 1)` is true (index 1 exists). Value search is `some #{x}`.
- **`conj` position varies**: front for lists, back for vectors — generic code over "some collection" surprises.
- **Integer overflow throws** (`ArithmeticException`) rather than wrapping; `+'` auto-promotes to BigInt when intended.
- **Keywords vs strings as keys**: JSON round-trips produce string keys unless told otherwise — `(:name m)` silently returns nil on `{"name" ...}`.
- **Reflection on interop**: untyped Java calls fall back to reflection — correct but slow; `(set! *warn-on-reflection* true)` and add type hints on hot paths.
- **REPL state drift**: removed functions linger in the running image — works in the REPL, breaks from scratch. Restart-and-reload before declaring done.
- **`recur` or stack overflow**: no TCO; self-recursion uses `recur` (or `loop`), deep recursion over data uses `reduce`/iteration.
- **Dynamic vars and laziness**: a lazy seq realized outside `(binding ...)` sees the wrong value — force realization inside, or don't mix them.

## 5. Testing

`clojure.test`: `deftest`/`is`/`testing`, run by **kaocha** (watch mode, focus, plugins). **test.check** property tests pair naturally with spec/malli generators — state invariants and round-trips (`(= x (parse (unparse x)))`) and let shrinking find the minimal failing case. `with-redefs` stubs collaborators at test time (your seam — don't redef library internals). Data-first design pays off here: most logic tests are pure `(= expected (f input))` with no fixtures. Instrument spec'd functions in the test profile to catch contract violations. REPL exploration is not a test — promote what you learned into `deftest` before moving on.

## 6. Security

JVM baseline: parameterize SQL (next.jdbc uses `["... WHERE id = ?" id]` vectors — never string-build), no Java native deserialization of untrusted bytes. **Never `read-string` on untrusted input** — `#=` evaluates code; use `clojure.edn/read-string` for EDN data (and still cap input sizes). No `eval` or dynamic `requiring-resolve` on user-controlled names. HTML escaping: hiccup escapes by default in modern versions — audit any `raw`; Selmer autoescapes. Secrets via env/aero config, never in EDN committed to the repo. Scan deps (nvd-clojure / clj-watson) — CVEs arrive via Java transitive dependencies, and `clj -Stree` shows where from.

## 7. Versions

Clojure moves slowly and compatibly by design — code from a decade ago mostly still runs. Milestones: **1.9** spec; **1.10** `ex-info` ergonomics, prepl, better error messages; **1.11** `parse-long`/`parse-double`, `update-vals`/`update-keys`, `iteration`; **1.12** (2024) — Java interop leap (method values `String/toUpperCase` as fns, `add-lib` for REPL-time deps, functional interface coercion). By 2026 the 1.12.x line is current; the JVM version matters mostly for interop and performance. **ClojureScript** versions separately (JS host quirks apply — no ratios, floats only); **Babashka** implements a large-but-not-total subset — check `bb` compatibility before assuming a library works there.

## 8. Pre-handoff checklist

- [ ] clj-kondo clean; cljfmt applied; kaocha suite green from a cold start (not just the warm REPL)
- [ ] No side effects buried in lazy seqs; realization explicit; no head-holding on large seqs
- [ ] nil flow checked at Java/interop boundaries; string-vs-keyword keys consistent at JSON edges
- [ ] Boundaries validated with spec/malli; property tests on invariant-heavy logic
- [ ] No `read-string`/`eval` on untrusted input; EDN reader used for data; SQL parameterized
- [ ] Reflection warnings clean on hot paths; `recur` where recursion runs deep
- [ ] Runs on the declared target (JVM/CLJS/Babashka) and Clojure version
