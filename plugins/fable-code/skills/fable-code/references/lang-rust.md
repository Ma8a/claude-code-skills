# Rust playbook

## Golden rules

- Fight the borrow checker by fixing your design, not by reaching for `clone()` and `unwrap()` everywhere.
- `Result` for recoverable errors, `panic!` only for bugs/invariants. Libraries return `Result`; they don't panic on bad input.
- No `unwrap()`/`expect()` in library or production paths without a proof the value is present.
- `unsafe` is a last resort with an invariant comment explaining why it's sound. Most code needs none.
- Confirm the edition and toolchain (`rustc --version`, `Cargo.toml` `edition`) before using recent syntax.

## 1. Idioms and style

`snake_case` for functions/variables, `PascalCase` for types/traits, `SCREAMING_SNAKE` for consts. Let the compiler and Clippy teach you — they're unusually good. Prefer iterators and combinators (`.iter().map().filter().collect()`) over index loops. Model with the type system: `enum` for sum types, exhaustive `match`, newtypes for units. `Option<T>` for absence (no null), `Result<T, E>` for fallibility. Borrow (`&T`) by default; own only when needed; `clone()` deliberately, not to silence errors. Implement standard traits (`Debug`, `Clone`, `From`, `Iterator`) rather than bespoke methods. Return `impl Trait`; accept generics with trait bounds.

## 2. Toolchain

**Cargo** is everything: `cargo build`, `cargo test`, `cargo run`, `cargo add`. Format with **rustfmt** (`cargo fmt`), lint with **Clippy** (`cargo clippy -- -D warnings` — treat lints as errors). `Cargo.lock` committed for binaries. Verify in one line: `cargo fmt --check && cargo clippy -- -D warnings && cargo test`. `cargo check` for a fast type-check without codegen. Docs: `cargo doc --open`. Audit: `cargo audit`. Clippy's suggestions are almost always right — apply them rather than allow-ing them.

## 3. Error handling

`Result<T, E>` with the `?` operator to propagate. Libraries: define typed errors, commonly with **thiserror**; applications: **anyhow** (or `eyre`) for ergonomic context (`.context("loading config")?`). `panic!`/`unwrap`/`expect` signal *bugs*, not expected failures — a panic unwinds and (by default) aborts the thread. Convert errors with `From`/`?`. Don't stringly-type errors; the type tells the caller what can go wrong. `Option` has the same `?` support.

## 4. Footguns

- **`unwrap()`/`expect()` panics**: fine in tests and prototypes, a landmine in production. Handle the `None`/`Err`.
- **Move vs borrow**: passing a non-`Copy` value moves it; using it afterward won't compile. Borrow or clone deliberately.
- **Borrow-checker fights** usually mean a real aliasing/lifetime problem — restructure (split borrows, narrow scopes, index instead of hold a reference) rather than `clone()`-spamming.
- **`Rc<RefCell<T>>` overuse**: reaching for interior mutability to dodge the borrow checker moves borrow errors to *runtime* panics (`already borrowed`). Prefer clearer ownership.
- **Integer overflow**: panics in debug, **wraps silently in release**. Use `checked_`/`wrapping_`/`saturating_` methods when it matters.
- **`String` vs `&str`, `Vec<T>` vs `&[T]`**: accept the borrowed slice type in params; return owned.
- **Blocking in async**: calling blocking I/O or `std::thread::sleep` inside an async task stalls the executor. Use the runtime's async equivalents.
- **`.clone()` to silence the compiler** hides an ownership design you should fix; it's also a silent perf cost in hot paths.
- **Shadowing** can be intentional and idiomatic, but accidental shadowing hides bugs.
- **Trait coherence / orphan rule**: you can't impl a foreign trait for a foreign type — newtype-wrap it.
- **Holding a lock across `.await`** can deadlock; drop guards before awaiting.

## 5. Testing

`#[test]` functions and a `#[cfg(test)] mod tests`. Unit tests live in the same file (can test private items); integration tests in `tests/`. `assert_eq!`/`assert!`, `#[should_panic(expected = "...")]` for panic paths, `-> Result<(), E>` test signatures to use `?`. Doc-tests: examples in `///` comments are compiled and run by `cargo test` — keep them correct. `cargo test` runs everything. Property testing with `proptest`/`quickcheck` for invariant-heavy code; `criterion` for benchmarks. Prefer testing the public API and the error variants.

## 6. Security

Rust removes memory-safety bugs in safe code — but not logic bugs, and `unsafe` reintroduces the risk (audit every block, document its invariant). Parameterize SQL (sqlx/diesel do; raw doesn't). Validate external input. `cargo audit` / `cargo deny` for vulnerable and unmaintained dependencies and license policy. Avoid `unwrap` on attacker-influenced input (a panic is a DoS). Be careful with `serde` untagged/`deny_unknown_fields` when parsing untrusted data; cap sizes before deserializing. Integer overflow in release wraps — validate arithmetic on untrusted values.

## 7. Versions

Check `rustc --version` and `Cargo.toml` `edition` and any `rust-version` (MSRV) before using new syntax. **Editions**: 2015, 2018 (uniform paths, `?` in more places), 2021 (disjoint closure captures, `IntoIterator` for arrays), **2024** (stabilized in Rust 1.85, Feb 2025 — the largest edition; RPIT lifetime capture and other changes). Editions are opt-in per crate and interoperate, so a 2024-edition crate can depend on 2018 ones. `async fn` in traits, GATs, and `let ... else` landed in specific releases — if a project pins an older MSRV, newer syntax won't build. Confirm before using.

## 8. Pre-handoff checklist

- [ ] `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test` all green
- [ ] No `unwrap`/`expect` on fallible production paths
- [ ] Errors typed and propagated with `?`; context added where useful
- [ ] No `clone()` spam papering over an ownership problem
- [ ] Any `unsafe` block justified with a soundness comment
- [ ] Overflow-sensitive arithmetic uses checked/saturating methods
- [ ] Syntax within the crate's edition and MSRV
