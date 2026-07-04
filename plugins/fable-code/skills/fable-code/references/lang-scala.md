# Scala playbook

## Golden rules

- Immutable first: `val`, immutable collections, case classes. `var` and mutable state are local optimizations, never API.
- Model the domain with ADTs — `sealed` hierarchies (or Scala 3 `enum`) matched exhaustively; make illegal states unrepresentable.
- Expected failure is a value: `Option`/`Either`/`Try` — never `null`, never `.get`.
- Catch `NonFatal(e)`, never `Throwable` — a broad catch swallows OutOfMemoryError and interrupts.
- Confirm Scala 2.13 vs 3 first: syntax and idioms differ, and the Spark ecosystem still pins 2.12/2.13.

## 1. Idioms and style

`camelCase` members, `PascalCase` types. Case classes for data (free `equals`/`hashCode`/`copy`); `sealed trait` + cases (or Scala 3 `enum`) for sum types, pattern-matched exhaustively — treat a missing-case warning as an error. For-comprehensions to sequence `Option`/`Either`/`Future` instead of nested `flatMap`. Collection pipelines (`map`/`filter`/`foldLeft`) over index loops. Scala 3: `given`/`using` for term inference, `extension` methods, top-level definitions, optional indentation syntax — match the repo's choice. Restraint with symbolic operators and implicit conversions; clever is not idiomatic. Effect-system repos (cats-effect `IO`, ZIO) treat side effects as values — follow the house paradigm and don't mix raw `Future` into it.

## 2. Toolchain

**sbt** is the default build (`build.sbt`); mill and **scala-cli** (scripts, small projects) also appear. Format with **scalafmt** (`sbt scalafmtCheckAll`); lint/rewrite with **scalafix**; enable the warnings that matter (`-Wunused`, exhaustivity) and make them fatal in CI. Test with **MUnit** or **ScalaTest**, properties with **ScalaCheck**. **Metals** is the LSP; Coursier (`cs`) installs the tooling. Verify: `sbt scalafmtCheckAll test` (plus `scalafixAll --check` where configured).

## 3. Error handling

Expected failure is a value: `Option` for absence, `Either[DomainError, A]` with a `sealed` error ADT for business failure, `Try` to capture exceptions at boundaries. Compose with `map`/`flatMap`/for-comprehensions — the first `Left`/`Failure` short-circuits. Never `.get`; use `getOrElse`, `fold`, or a match. When you must catch, `case NonFatal(e)` — catching `Throwable` swallows fatal JVM errors and `InterruptedException`. Effect systems carry errors in the type (`IO.raiseError`, ZIO's `E` channel) — use their combinators (`attempt`, `handleErrorWith`), not try/catch around effect values.

## 4. Footguns

- **`.get` on `Option`/`Try`/`Either`** and `.head` on an empty collection throw — Scala's null. Match or default instead.
- **Catching `Throwable`** (or broad `Exception`) eats OOM and interrupts; use `NonFatal`.
- **`Future` is eager and needs an `ExecutionContext`**: it starts at creation, and blocking inside one starves the pool — `blocking { }` or a dedicated pool.
- **Java interop returns `null`** — wrap at the boundary immediately: `Option(javaApi.find(x))`.
- **`==` on `Array`** is reference equality (JVM array): use `.sameElements` or convert to `Seq`.
- **Type erasure**: `case xs: List[Int]` cannot check the element type at runtime — it matches any `List`.
- **`return` inside a lambda** throws `NonLocalReturnControl` and doesn't mean what it looks like — restructure.
- **Implicit/given resolution surprises**: an unexpected instance in scope changes behavior silently — keep instances in companion objects, avoid wildcard imports of instances.
- **Iterators and `LazyList`**: iterators are one-shot; memoized lazy structures can retain the entire stream in memory.
- **Scala 2 vs 3 split**: `implicit` vs `given`/`using`, braces vs indentation, `enum` — snippets from one dialect don't compile in the other.
- **Underscore overload**: `_` means many things; a misplaced one turns intended application into a wildcard or an eta-expansion.

## 5. Testing

**MUnit** (assertions with clues) or **ScalaTest** — match the repo. **ScalaCheck** property tests (`forAll`) earn their keep on ADTs and laws (round-trips, invariants); shrinking hands you minimal counterexamples. Prefer passing fakes — plain implementations of your own traits — over mocking frameworks; functional design makes dependencies constructor arguments (mockito-scala only at unavoidable seams). testcontainers-scala for real DB/broker integration. Effect systems: use their test kits (`munit-cats-effect`, ZIO Test with `TestClock` — virtual time instead of `Thread.sleep`). Keep exhaustivity warnings fatal in test code too.

## 6. Security

JVM rules apply. Parameterize SQL: doobie/Slick/Quill interpolators (`sql"... WHERE id = $id"`) bind values safely — but string concatenation into a query is still injection; never concatenate. Never Java-native-deserialize untrusted bytes (`ObjectInputStream`) — use JSON/protobuf with explicit schemas (circe, play-json). Validate at the boundary and parse into types (smart constructors, refinement libraries) so invalid data can't exist downstream. Secrets in env/secret managers, not `application.conf` in the repo; don't log tokens (mask credential fields in case classes). Audit dependencies (sbt-dependency-check / your CI's CVE scanner; Scala Steward keeps versions moving).

## 7. Versions

Check `scalaVersion` in `build.sbt`. **2.12** survives mainly for older Spark; **2.13** is the maintained 2.x line; **Scala 3** (2021) is a different surface: `enum`, `given`/`using`, extension methods, union/intersection types, `inline`, optional indentation, a new macro system incompatible with 2.x macros. **3.3.x is the LTS line**; later 3.x minors roll forward (well past 3.3 by 2026 — check). Scala 3 can consume most 2.13 artifacts (`CrossVersion.for3Use2_13`), not the reverse. **Spark repos**: stay on the Spark-supported Scala version and idiom — no Scala 3 syntax there. Confirm the dialect before writing `enum` or extension methods.

## 8. Pre-handoff checklist

- [ ] `scalafmtCheckAll` clean; compiles with zero exhaustivity/unused warnings; tests green
- [ ] No `.get`/`.head` on possibly-empty values; no `null` crossing your API (interop wrapped in `Option`)
- [ ] Errors modeled as `Either`/sealed ADT or the effect's error channel; catches use `NonFatal`
- [ ] Sealed matches exhaustive — no `case _` silently swallowing future variants
- [ ] No blocking inside `Future`/effects without a dedicated scheduler
- [ ] SQL via binding interpolators; no native deserialization; secrets and tokens out of repo and logs
- [ ] Dialect matches the build: 2.13 vs 3, and Spark's pinned version respected
