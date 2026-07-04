# Dart playbook

## Golden rules

- Sound null safety is the contract: keep types non-nullable by default and treat `!` as a code smell, not a tool.
- `final` by default, `const` where the value is compile-time constant — mutable state is opt-in, not the baseline.
- Every `Future` is awaited, returned, or explicitly `unawaited(...)` — a floating future is a silently lost error.
- In Flutter, never use a `BuildContext` after an `await` without checking `mounted`.
- Confirm the Dart SDK constraint and Flutter version before using new syntax — the language moves quarterly.

## 1. Idioms and style

Effective Dart conventions: `lowerCamelCase` for members/variables/constants, `UpperCamelCase` for types, `snake_case` for files and packages. Named parameters with `required` over long positional lists. Collection literals with collection-`if`, collection-`for`, and spreads (`[...a, if (x) b]`) instead of imperative building. Records `(int, String)` for lightweight multiple returns; pattern matching with `switch` expressions and destructuring; `sealed` classes for closed hierarchies switched exhaustively. Extension methods over utility classes. Expression bodies (`=>`) for one-liners. In Flutter: small `const` widgets over giant build methods, composition over inheritance.

## 2. Toolchain

The `dart` CLI (and `flutter` wrapping it): `dart pub get`, `dart format .`, `dart analyze`, `dart test` — Flutter projects use the `flutter` equivalents. Dependencies in `pubspec.yaml` with `pubspec.lock` committed for apps. Lints configured in `analysis_options.yaml` — include `package:lints/recommended.yaml` or `package:flutter_lints/flutter.yaml` and tighten from there. Verify in one line: `dart format --output=none --set-exit-if-changed . && dart analyze && dart test`. `dart fix --apply` automates safe migrations. pub.dev surfaces security advisories on `dart pub get`.

## 3. Error handling

`throw StateError("...")` or a domain exception; catch narrowly with `on FormatException catch (e)` — a bare `catch (e)` grabs everything, including `Error` types that signal bugs. `Error` vs `Exception` is a real distinction: `Error`s (`TypeError`, `StateError`) are programmer bugs — fix them, don't catch them in normal flow. `rethrow` preserves the stack; `try/finally` for cleanup. Async: `await` inside `try` catches like sync code; fire-and-forget needs `unawaited(f().catchError(...))` or the error vanishes into the zone. `Future.wait` fails fast unless `eagerError: false`; use it for parallel work, not sequential awaits.

## 4. Footguns

- **Floating futures**: calling an async function without `await`/`unawaited` loses errors and ordering. Enable the `unawaited_futures` lint.
- **`!` on a null value throws** at runtime — the escape hatch is a crash, not a fix. Promote with `if (x != null)` or use `?.`/`??`.
- **`late` read before assignment** throws `LateInitializationError`; `late` is a promise you must keep on every path.
- **BuildContext across async gaps** (Flutter): the widget may be disposed after `await` — check `mounted` (`use_build_context_synchronously` lint).
- **`/` always returns `double`**; integer division is `~/`. `5 / 2 == 2.5`, `5 ~/ 2 == 2`.
- **Web numbers are JS numbers**: compiled to JS, `int` is a float64 — values above 2^53 silently lose precision.
- **`==` doesn't deep-compare collections**: `[1] == [1]` is false. Use `listEquals`/`setEquals` or `package:collection`.
- **`const` vs `final`**: `final` is a runtime-immutable binding; `const` is a canonicalized compile-time value. A `final List` is still mutable inside.
- **Mutating a list while iterating** throws `ConcurrentModificationError` — copy first or collect changes.
- **Hot reload doesn't rerun `main()` or `initState`** — state changed there needs a hot restart; don't debug a ghost.
- **Streams are single-subscription by default** — a second `listen` throws; use `asBroadcastStream` deliberately, not reflexively.

## 5. Testing

`package:test`: `test()`, `group()`, `expect(actual, matcher)` with rich matchers, `setUp`/`tearDown`. Flutter: `testWidgets` with `WidgetTester` — `pumpWidget`, `pump` (one frame), `pumpAndSettle` (until animations settle), finders (`find.text`, `find.byType`) plus `findsOneWidget`-style matchers. Mock with **mocktail** (no codegen) or mockito at your own seams. Golden tests (`matchesGoldenFile`) for pixel regressions. `integration_test` on a real device/emulator for full flows. Async failure paths: `expectLater(fut, throwsA(isA<FormatException>()))`.

## 6. Security

Anything shipped in the app binary is extractable: no API keys or secrets in Dart code or assets — keep secrets server-side; store tokens in platform secure storage (Keychain/Keystore via `flutter_secure_storage`), never `SharedPreferences`. `--obfuscate` hinders reading; it is not protection. Parameterize SQL (`sqflite`/`drift` use `?` placeholders) — never interpolate. Validate everything from the network, deep links, platform channels, and WebView JavaScript bridges — all untrusted. Pin certificates for sensitive APIs. Keep `pubspec.lock` committed and heed pub.dev advisories on `dart pub get`.

## 7. Versions

Check `dart --version` and the `environment: sdk:` constraint in `pubspec.yaml` (Flutter pins Dart). Milestones: **2.12** sound null safety; **2.17** enhanced enums, super parameters; **3.0** (May 2023) — null safety mandatory, records, patterns, `sealed`/`base`/`final` class modifiers, `switch` expressions; **3.3** extension types (zero-cost wrappers); **3.4–3.6** wasm maturing, digit separators, pub workspaces; the macros experiment was **cancelled** in early 2025 — don't design around it; **3.8+** (2025–2026) null-aware collection elements and steady quarterly releases alongside Flutter. Records or patterns under a `>=2.x` SDK constraint won't compile — confirm the floor first.

## 8. Pre-handoff checklist

- [ ] `dart format` clean; `dart analyze` zero issues; `dart test`/`flutter test` green
- [ ] No `!` on values that can actually be null; every `late` provably assigned before read
- [ ] Every future awaited, returned, or explicitly `unawaited`
- [ ] No `BuildContext` used across an async gap without a `mounted` check
- [ ] Deep equality via `listEquals`/`package:collection`, not `==`
- [ ] No secrets in the bundle; tokens in secure storage; SQL parameterized; channel/link input validated
- [ ] Syntax within the `pubspec.yaml` SDK constraint (records/patterns need 3.x)
