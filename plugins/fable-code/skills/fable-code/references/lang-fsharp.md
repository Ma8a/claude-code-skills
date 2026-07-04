# F# playbook

## Golden rules

- Make illegal states unrepresentable: discriminated unions + records model the domain; single-case DUs wrap primitives so a `UserId` can't be a `ProductId`.
- Expected failure is `Result`/`Option`, threaded with `bind`/computation expressions — exceptions live at the .NET interop boundary.
- Compilation order is design: files compile top-down in `.fsproj` order and dependencies point one way — the acyclic architecture is enforced, use it.
- Treat incomplete-match warnings as errors — exhaustiveness is the type system doing your code review.
- Confirm the .NET SDK and F# version; F# ships with the SDK and the .NET target gates the libraries.

## 1. Idioms and style

`camelCase` let-bound values/functions, `PascalCase` types/modules/members. Records for shapes (`{ Name: string; Age: int }`, updated via `with`); discriminated unions for alternatives, matched exhaustively; single-case DUs (`type Email = Email of string`) with smart constructors for validated domain primitives. **Units of measure** (`float<m>`, `decimal<usd>`) catch unit bugs at compile time — use them for any physics/money math. Pipelines `|>` and composition `>>`; small functions, modules over classes. `Option`/`Result` with their module functions (`Option.map`, `Result.bind`) or CE syntax. Mutability is explicit and rare (`let mutable`, `<-`). Interop: F# functional core, C#-friendly edge (records/DUs may need adapters for C# consumers).

## 2. Toolchain

The `dotnet` CLI, same as C#: `dotnet build`, `dotnet test`, `dotnet run`; NuGet for packages (Paket in some repos — match). Format with **Fantomas** (the community-standard formatter); lint with **FSharpLint**; analyzers exist but the compiler's own warnings do the heavy lifting — turn on warnings-as-errors including incomplete matches. Test with **Expecto** (tests-as-values) or xUnit/NUnit + FsUnit; property tests with **FsCheck**. `dotnet fsi` for interactive scripts (`.fsx`) — the REPL workflow is first-class. Verify: `dotnet build -warnaserror && dotnet test` plus `fantomas --check .`.

## 3. Error handling

Model expected failure in the return type: `Result<'T, 'Error>` with a DU for the error cases — then railway-oriented composition (`Result.bind` chains, or a `result { }` computation expression) keeps the happy path linear and the failure path typed. `Option` for absence — and never `.Value` on either (`Option.get` on `None` throws; that's the null you were escaping). Exceptions remain the .NET reality: catch at the interop boundary and convert to `Result` there; `try/with` matches on exception patterns. `failwith`/`invalidArg` for genuine invariant violations. Async: `task { }`/`async { }` CEs carry exceptions to the awaiter — handle at the composition root, not scattered.

## 4. Footguns

- **File order matters**: `.fsproj` compile order is dependency order — you cannot reference a type defined "below" you. Newcomers fight it; it's the architecture linter.
- **`.Value`/`Option.get` on `None`** throws — the whole point was not to do this. `Option.defaultValue`, pattern match, or redesign.
- **Interop nulls**: F# types aren't nullable, but every C# library can hand you `null` — wrap at the edge with `Option.ofObj`/`Option.ofNullable` or it detonates deep inside pure code.
- **Incomplete matches are warnings by default** — a new DU case silently falls through until you promote warnings (25) to errors.
- **Equality is structural** on records/DUs/lists (deep comparison — semantic win, perf cost on big graphs); reference types from C# still compare by reference. Know which you're holding.
- **Partial application typos type-check**: forget an argument and you've made a function value, not a call — the error surfaces elsewhere as "expected 'a -> 'b". Read the inferred type.
- **`async` vs `task`**: F# `async` is cold (runs when started), .NET `task` is hot (already running) — mixing them without `Async.AwaitTask`/`StartAsTask` causes double-runs or never-runs.
- **Units of measure are erased** at runtime — serialization/reflection sees raw numbers; re-validate at deserialization boundaries.
- **Indentation is syntax**: the offside rule makes misaligned code a compile error with a sometimes-cryptic message; keep Fantomas in charge.
- **DU serialization**: System.Text.Json needs help for unions (FSharp.SystemTextJson) — default settings produce surprises at API boundaries.

## 5. Testing

**Expecto**: tests are values (`testList`/`testCase`), composed and filtered like any data — or xUnit/NUnit + FsUnit if the repo says so. **FsCheck** property tests shine here: records and DUs generate well, so state invariants and round-trips (`deserialize (serialize x) = x`) instead of example zoos. Prefer passing functions as fakes over mock frameworks — higher-order functions are the DI container. Test error paths as values: assert on the `Error` case precisely, not just "it failed". The compiler removes whole test categories (null checks, missing cases) — spend the budget on domain logic and boundary validation instead.

## 6. Security

.NET baseline applies: parameterized SQL (Dapper/EF/Donald parameters — never interpolate), no `BinaryFormatter`, validate input at the boundary. F# adds a structural advantage — parse, don't validate: accept raw input only into unvalidated types, convert once through smart constructors into domain types that cannot hold bad data, and let the rest of the program trust its types. Wrap interop nulls immediately (`Option.ofObj`) so "null-safe by construction" stays true. Secrets via user-secrets/env/Key Vault, not source. Audit with `dotnet list package --vulnerable --include-transitive`. Serializers configured explicitly for DUs so malformed unions fail closed at the edge.

## 7. Versions

F# ships with the .NET SDK: **F# 8** with .NET 8 (LTS, Nov 2023 — `_.Property` shorthand lambdas, nested record updates, `while!`); **F# 9** with .NET 9 (Nov 2024 — nullable-reference-type interop, partial active patterns); **F# 10** with .NET 10 (LTS, Nov 2025). Earlier milestones: 5.0 string interpolation and `open type`; 6.0 built-in `task { }`; 7.0 simplified SRTP. Check `global.json`/`<TargetFramework>` — language features gate on the SDK, libraries on the target framework. Legacy .NET Framework F# projects exist; treat them like the C# playbook treats 4.x — a different world, confirm before assuming modern APIs.

## 8. Pre-handoff checklist

- [ ] `dotnet build` clean with warnings-as-errors (incomplete matches included); Fantomas check passes; tests green
- [ ] Illegal states unrepresentable: DUs over flags, single-case DUs over naked primitives, units of measure on unit-bearing math
- [ ] No `.Value`/`Option.get`/`Result` unwraps on possibly-empty values
- [ ] Interop nulls wrapped at the boundary; DU serialization configured and round-trip tested
- [ ] Expected failures typed as `Result` with a DU error; exceptions confined to boundaries
- [ ] FsCheck properties on invariant-heavy logic; error cases asserted precisely
- [ ] File compile order tells the architecture story; features within the SDK/target versions
