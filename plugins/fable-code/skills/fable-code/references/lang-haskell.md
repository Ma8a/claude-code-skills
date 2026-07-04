# Haskell playbook

## Golden rules

- Make illegal states unrepresentable: model with precise ADTs, then let totality do the defending.
- No partial functions on reachable paths — `head`, `fromJust`, `read`, and incomplete patterns are runtime crashes wearing type signatures.
- Pure core, `IO` at the edges. Effects visible in types is the language's whole bargain — keep it.
- Laziness is a default, not a detail: know where thunks accumulate (`foldl'`, bang patterns, `StrictData`) or ship a space leak.
- Confirm the GHC version, language edition, and extensions before writing — the dialect varies per project.

## 1. Idioms and style

`camelCase` values, `PascalCase` types/constructors. `data` for ADTs, `newtype` for zero-cost wrappers that carry meaning (`UserId`, not a naked `Int`). Pattern match exhaustively — compile with `-Wall` and treat incomplete-pattern warnings as errors. `Maybe`/`Either e` for absence/failure; the standard classes (`Functor`/`Applicative`/`Monad`/`Traversable`) over bespoke plumbing — `traverse` is the workhorse. Composition and modest point-free style; if it takes three `flip`s, name the function instead. **Text** for text, **ByteString** for bytes — `String` is a linked list and doesn't belong on production paths. Qualified imports (`import qualified Data.Map.Strict as Map`). hlint runs on everything; its suggestions are usually right.

## 2. Toolchain

**GHC**, built with **cabal** (`cabal.project`) or **Stack** (`stack.yaml`, Stackage-pinned) — match the repo. Editor support via **HLS** (Haskell Language Server). Format with **ormolu**/**fourmolu**; lint with **hlint**. Test with **Hspec** or **tasty**, properties with **QuickCheck**. The fast loop is REPL-driven: `cabal repl`/`ghci` with `:reload`. Verify: `cabal build --enable-tests && cabal test && hlint src` (or the `stack` equivalents), compiled with `-Wall -Wincomplete-uni-patterns -Wincomplete-record-updates` (and `-Werror` in CI).

## 3. Error handling

Expected failure lives in types: `Maybe` (absence), `Either e` (failure with a reason), `ExceptT`/`MonadError` in app stacks. Parse, don't validate — convert raw input into a type that cannot hold bad data, once, at the boundary. Runtime exceptions exist in `IO` (`Control.Exception`): catch specific types (`try`, `catch`), and acquire/release with `bracket`/`finally` — they are async-exception-safe where hand-rolled cleanup isn't. `error`/`undefined` mark genuinely unreachable code only. Replace partial lookups with total ones: `listToMaybe`, `Map.lookup`, `readMaybe`. An exception thrown from pure code surfaces wherever the thunk is forced — far from its cause; one more reason to keep errors in types.

## 4. Footguns

- **Space leaks**: lazy accumulation — `foldl` over a big list builds a mountain of thunks; use `foldl'`, bang patterns on accumulators, `StrictData` for record fields.
- **Partial functions**: `head []`, `fromJust Nothing`, `read "oops"` crash at runtime. Total alternatives exist for all of them.
- **Partial record selectors on sum types**: a field accessor defined for one constructor crashes on the others — avoid records-in-sums.
- **`Int` is fixed-width and overflows silently**; `Integer` is unbounded. Choose deliberately — numeric defaulting may choose for you.
- **Bangs and `seq` force only WHNF** — the outer constructor, not the insides; `deepseq`/`force` for full evaluation.
- **`read` is partial** — `readMaybe`, always.
- **Orphan instances** (defined in neither the class's nor the type's module) break coherence for downstream users — newtype instead.
- **`OverloadedStrings` ambiguity**: polymorphic literals occasionally need type annotations; the error messages point far from the literal.
- **Extension soup**: with `GADTs`, `TypeFamilies`, `DataKinds` the file is effectively another language — read the pragmas and `default-extensions` before assuming plain Haskell.
- **Lazy IO** (`Prelude.readFile`) holds handles open and interleaves effects unpredictably — strict Text/ByteString IO or a streaming library.
- **`unsafePerformIO`** breaks the pure/effect boundary; any use needs a documented safety argument.

## 5. Testing

The pure core is trivially testable — inputs and outputs, no mocks; keep the `IO` shell thin and integration-test it separately. **QuickCheck properties are the superpower**: state invariants (`decode . encode ≡ id`, idempotence, ordering) and let shrinking find the minimal counterexample; write `Gen`/`Arbitrary` instances for domain types. **Hspec** (`describe`/`it`/`shouldBe`) or **tasty** to organize; golden tests (`tasty-golden`) for serialization; doctest keeps examples honest. Property-test the laws of any typeclass instance you define (Functor/Monoid laws) — QuickCheck states them naturally.

## 6. Security

Types kill classes of bugs, not logic flaws. Parse untrusted input with real parsers (aeson for JSON, megaparsec for formats) into precise types at the boundary; cap sizes before decoding (decompression bombs, unbounded lists, attacker-sized `Integer`s). Parameterize SQL — `postgresql-simple` `?` placeholders, persistent/esqueleto build queries safely; never concatenate query strings. Don't `read` untrusted data. Constant-time comparison for secrets; use maintained crypto (crypton) and never roll your own. Audit against the Haskell Security Advisory Database (cabal-audit tooling). Any `unsafePerformIO`/`unsafeCoerce` in a diff is a review flag with a burden of proof.

## 7. Versions

Check `ghc --version`, the language edition (`GHC2021` default on modern GHC; `GHC2024` from 9.10; `Haskell2010` in older code), the extension list (cabal `default-extensions` + file pragmas), and the Stackage resolver where used — it pins a coherent package set. GHC 9.x milestones: 9.2 record dot syntax, 9.6 a stable modern baseline, 9.10 the GHC2024 edition, 9.12 (late 2024) and onward — by 2026 the current line is past 9.12, and `base` couples to GHC, so a compiler upgrade is a dependency event. Features gate on extensions more than versions — a file using `DataKinds` needs the pragma on any GHC. Respect a library's `tested-with` matrix rather than assuming your local compiler.

## 8. Pre-handoff checklist

- [ ] Builds warning-clean under `-Wall` (+ `-Werror` in CI); hlint clean; formatter applied
- [ ] Tests and QuickCheck properties green; laws tested for new instances
- [ ] No partial functions (`head`/`fromJust`/`read`/incomplete matches) on reachable paths
- [ ] Strictness where data accumulates (`foldl'`, bangs, `StrictData`); no lazy-IO handle leaks
- [ ] Resources via `bracket`; specific exception types caught, no blanket `SomeException` handlers
- [ ] Input parsed into precise types at the boundary; sizes capped; SQL parameterized
- [ ] Matches the project's GHC, language edition, extensions, and resolver
