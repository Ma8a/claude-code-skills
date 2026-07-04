# Swift playbook

## Golden rules

- Optionals model absence — unwrap with `if let`/`guard let`/`??`; never force-unwrap `!` outside tests or a proven non-nil.
- Value types (`struct`/`enum`) by default; reach for `class` only when you need reference identity or inheritance.
- `let` over `var`; mutate deliberately. Immutability is the default posture.
- Handle errors with `do`/`try`/`catch` and typed `throws`; don't `try!` a real failure away.
- Confirm the Swift version and concurrency mode — Swift 6 enforces data-race safety at compile time.

## 1. Idioms and style

`lowerCamelCase` for funcs/vars/enum cases, `UpperCamelCase` for types. Follow the Swift API Design Guidelines — a call site should read like a phrase, with argument labels that flow (`move(from:to:)`). `struct`/`enum` with associated values for models; `enum` for closed state, switched exhaustively. Protocol-oriented design with protocol extensions for default implementations. `guard` for early exit and unwrapping. Optionals via `?.`, `??`, `if let x`, `guard let x else { return }`. Value semantics; `mutating` methods on structs. `map`/`filter`/`reduce`/`compactMap` over manual loops. `Codable` for serialization. Choose `some` vs `any` protocol types knowingly. `defer` for scope-exit cleanup.

## 2. Toolchain

**Swift Package Manager** (`Package.swift`, `swift build`/`swift test`) for cross-platform and libraries; **Xcode** for Apple apps. Format and lint with **SwiftFormat** and **SwiftLint**. Test with **XCTest** or the newer **Swift Testing** (`@Test`, `#expect`, introduced 2024). Profile with Instruments on Apple platforms. Verify: `swiftlint && swift test` (or Xcode's test action). Manage versions with the bundled toolchain or `swiftly`.

## 3. Error handling

Typed error handling: `throws`/`try`/`catch`, with errors conforming to the `Error` protocol (usually an `enum` of cases). `try?` turns a failure into `nil` (an optional); `try!` traps — use it only when failure is genuinely impossible. `Result<Success, Failure>` for stored outcomes and some async boundaries. `defer` runs on every scope exit, including a throw, for cleanup. For programmer errors use `assert` (stripped in release), `precondition` (kept in release), or `fatalError`. Don't `try!` anything that can actually fail, and don't `catch` just to discard.

## 4. Footguns

- **Force-unwrap `!`** on a `nil` optional crashes; `as!` and `try!` likewise. Unwrap safely.
- **Retain cycles**: two classes referencing each other strongly, or a closure capturing `self`, leak. Use `[weak self]`/`unowned` in escaping closures.
- **Implicitly unwrapped optionals (`T!`)** crash on nil access — a legacy of Obj-C interop; avoid declaring them.
- **Value-copy surprises**: mutating a `struct` copy doesn't touch the original (usually intended — but not if you expected reference semantics).
- **Array subscript traps out of range** (no optional returned); check bounds or use `first`/`indices`.
- **Integer overflow traps by default** (unlike C) — use `&+`/`&-`/`&*` only when wrapping is intended.
- **Floating-point `==`** and NaN comparisons.
- **String isn't `Int`-indexed**: indices are `String.Index`, and `.count` counts grapheme clusters, not UTF-16 units — `str[3]` doesn't compile.
- **Escaping closures capturing mutable state** across concurrency boundaries.
- **Actor reentrancy**: awaiting inside an actor method can let other work interleave — don't assume invariants hold across an `await`.
- **Objective-C bridging** converts some failures into `nil`/`NSError` you must check.

## 5. Testing

Swift Testing (`import Testing`, `@Test func`, `#expect(...)`, `#require(...)`, parameterized `@Test(arguments:)`) or XCTest (`XCTestCase`, `XCTAssert*`, and `XCTUnwrap` instead of `!`). Async tests with `async`/`await`. Cover the error path with `#expect(throws:)` / `XCTAssertThrowsError`. Prefer testing value types (trivial to construct) and inject dependencies through protocols so you can fake them. Keep UI tests few (slow, flaky). Snapshot tests for views if the repo already uses them.

## 6. Security

Validate all external input. Parameterize SQL — SQLite/GRDB use bound parameters; never string-format a query. Store secrets in the **Keychain**, not `UserDefaults` or source. Use `URLSession` over HTTPS with App Transport Security on; pin certificates for sensitive APIs. Be careful with `WKWebView` JavaScript bridges and untrusted content. Don't log tokens or PII. Decode untrusted data with `Codable` and explicit keys, and cap sizes first. Use **CryptoKit** for cryptography; don't roll your own.

## 7. Versions

Check the toolchain (`swift --version`) and the package's `swift-tools-version`. Milestones: async/await, actors, and structured concurrency (**5.5**); `Sendable` and data-race checking introduced then tightened; **Swift 6** (2024) turns on **complete data-race safety** as compile errors (opt-in per module via the language mode) — expect a migration; **6.2** (2025) softened the on-ramp with "approachable concurrency" (`@MainActor`-by-default option). The current release is **6.4** (WWDC 2026). On Apple platforms, availability matters: `@available` gates OS-version APIs, and using a newer API without a guard fails to compile or crashes on older systems. Confirm the deployment target.

## 8. Pre-handoff checklist

- [ ] SwiftLint clean; `swift test` / Xcode tests green
- [ ] No force-unwrap `!`/`try!`/`as!` on anything that can fail (outside tests)
- [ ] Optionals unwrapped safely; `guard` for preconditions and early exit
- [ ] No retain cycles; `[weak self]` in escaping closures
- [ ] Value types by default; overflow handled (`&+` only when wrapping is intended)
- [ ] Secrets in Keychain; input validated; SQL parameterized
- [ ] Concurrency clean under the module's Swift 6 language mode; availability guarded
