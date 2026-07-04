# Kotlin playbook

## Golden rules

- Null safety is the whole point: keep types non-null by default, make nullability explicit with `?`, and never `!!` to silence it.
- `val` over `var`; immutable data (`data class`, read-only `List`/`Map`) by default.
- Model expected failure with sealed types or `Result`, not exceptions.
- Structured concurrency: launch coroutines in a scope that owns their lifetime; never `GlobalScope`.
- Confirm the Kotlin version and target (JVM / Android / Native / JS) before using recent features.

## 1. Idioms and style

`camelCase` funcs/properties, `PascalCase` types, `UPPER_SNAKE` consts. Expression bodies (`fun f() = ...`). `data class` for value types (free `equals`/`hashCode`/`copy`). `when` over `if/else` chains, and an **exhaustive** `when` over a sealed type (no `else` branch, so a new case is a compile error). Scope functions (`let`/`run`/`apply`/`also`/`with`) used deliberately, not to obfuscate. Extension functions over utility classes. Named and default arguments over overload piles. Immutable collections by default (`listOf`); the mutable variants are explicit (`mutableListOf`). Null handling with `?.`, `?:`, and `?.let`. `object` for singletons, `companion object` for statics. Prefer the stdlib (`map`/`filter`/`fold`, `require`/`check`).

## 2. Toolchain

Build with **Gradle**, Kotlin DSL (`build.gradle.kts`) — standard for Android and most JVM projects. Test with **JUnit 5** plus **Kotest** and/or **MockK** (Kotlin-native mocking that handles `final` classes and suspend funcs). Lint/format with **ktlint** or **detekt**. The **K2 compiler** is the default since Kotlin 2.0. Coroutines via `kotlinx.coroutines`; serialization via `kotlinx.serialization`. Verify: `./gradlew ktlintCheck detekt test` (or the repo's equivalent).

## 3. Error handling

Exceptions exist and are all **unchecked** (no checked exceptions), but prefer modelling expected failure in the type — a `sealed interface` result or the stdlib `Result<T>` / `runCatching { }`. `require`/`check`/`error` express preconditions and invariants (they throw `IllegalArgumentException`/`IllegalStateException`). `try` is an expression. Don't swallow; don't catch `Exception` broadly except at a top-level boundary. Crucial coroutine rule: cancellation propagates as `CancellationException` — never swallow it in a `catch (e: Exception)`; rethrow it, or cancellation silently breaks.

## 4. Footguns

- **`!!`** converts null into a crash — a code smell; narrow or handle instead.
- **Platform types from Java**: a Java value arrives as `T!` (nullability unknown) and Kotlin won't guard it — annotate (`@Nullable`) or validate at the boundary or it NPEs.
- **`lateinit`** read before assignment throws `UninitializedPropertyAccessException`; it can't be used with primitives or nullables.
- **`GlobalScope.launch`** outlives everything and leaks — use a lifecycle-bound scope and structured concurrency.
- **Swallowing `CancellationException`** breaks coroutine cancellation — always rethrow it.
- **`data class` equality uses only constructor `val`s** — properties declared in the body are ignored by `equals`/`hashCode`; `copy` is a shallow copy.
- **Extension functions dispatch statically** — no polymorphism; a nullable-receiver extension can hide an NPE.
- **`==` is structural (`equals`), `===` is identity** — the reverse of Java's `==`.
- **A read-only type over a mutable backing collection** is still mutable through the original reference.
- **Integer overflow wraps silently** as on the JVM; watch `Int` vs `Long`. **`0..n` is inclusive** — use `until` / `..<` for exclusive ranges.

## 5. Testing

JUnit 5 (`@Test`) or Kotest (spec styles, built-in property testing). **MockK** for mocking (`every { } returns ...`, `coEvery` for suspend funcs, `verify`). `runTest` from `kotlinx-coroutines-test` runs suspend code on a virtual clock — no real delays. Kotest or AssertJ matchers for readable assertions. Test the null branch and the failure branch explicitly; sealed-`when` exhaustiveness is enforced by the compiler. **Turbine** for testing `Flow` emissions. Keep unit tests off real I/O; push it into integration tests.

## 6. Security

On the JVM the Java security notes apply: parameterize SQL, never Java-native-deserialize untrusted data, validate input, keep secrets out of logs. Use `kotlinx.serialization` with explicit schemas rather than reflective/polymorphic deserialization of untrusted JSON. On **Android**: don't hardcode keys (use the Keystore), be careful with exported components and `Intent` data, and never enable `WebView` JavaScript against untrusted content. Audit dependencies (Gradle + OWASP Dependency-Check). Don't let a coroutine exception crossing a trust boundary leak internal detail.

## 7. Versions

Check the Kotlin version and the target platform. **2.0** made the **K2 compiler** the default — a major front-end rewrite. Milestones: coroutines stable (1.3), `Flow`; sealed interfaces and JVM `record` interop (1.5); definitely-non-null types (1.7); K2 (2.0); guard conditions in `when` and multi-dollar string interpolation (2.1–2.2). The current stable line is **2.4** (mid-2026). Kotlin Multiplatform targets (JVM/Android/Native/JS/Wasm) expose different APIs — a JVM-only API doesn't exist in common code. Confirm version and target before using new syntax.

## 8. Pre-handoff checklist

- [ ] ktlint/detekt clean; `./gradlew test` green
- [ ] No `!!`; nullability explicit; Java-boundary values validated
- [ ] `val` and immutable types by default; sealed `when` exhaustive
- [ ] Coroutines in an owned scope; `CancellationException` rethrown, never swallowed
- [ ] No `GlobalScope`; suspend code tested with `runTest`
- [ ] SQL parameterized; no untrusted deserialization; secrets not logged
- [ ] Syntax within the Kotlin version and target platform
