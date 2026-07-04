# C# playbook

## Golden rules

- Enable nullable reference types (`<Nullable>enable</Nullable>`). The compiler will flag the NREs for you.
- `async` all the way down. Blocking on async (`.Result`/`.Wait()`) deadlocks — never do it.
- Dispose everything disposable with `using`. Leaks and locked files come from skipping it.
- Prefer immutable: `record`, `readonly`, `init`-only setters. Mutable shared state is the concurrency trap.
- Confirm the target framework (`.NET` version) and C# `LangVersion` before using new syntax.

## 1. Idioms and style

`PascalCase` for types/methods/properties, `camelCase` for locals/params, `_camelCase` for private fields, `I`-prefixed interfaces. Use properties, not public fields. `var` when the type is obvious. Records for immutable data and value equality. Pattern matching and `switch` expressions. LINQ for transformations (`.Where().Select().ToList()`) — but materialize once and beware repeated deferred execution. Expression-bodied members for one-liners. `nameof` instead of string literals. Null-handling operators: `?.`, `??`, `??=`. Prefer `IEnumerable`/`IReadOnlyList` in signatures over concrete `List`.

## 2. Toolchain

The `dotnet` CLI is everything: `dotnet build`, `dotnet test`, `dotnet run`, `dotnet format`. Projects are SDK-style `.csproj`; dependencies via NuGet (`dotnet add package`), lockfile with `<RestorePackagesWithLockFile>`. Test with **xUnit** (most common), NUnit, or MSTest, + **FluentAssertions** + **Moq**/NSubstitute. Analyzers ship in-box (`<EnableNETAnalyzers>`, `<AnalysisLevel>`); StyleCop optional. Verify: `dotnet format --verify-no-changes && dotnet test`. Roslyn analyzers catch a lot at build time — treat warnings as errors in CI (`<TreatWarningsAsErrors>`).

## 3. Error handling

Throw specific exceptions; catch specific ones; filter with `when` (`catch (SqlException e) when (e.Number == 2601)`). Preserve stack traces: re-throw with bare `throw;`, never `throw e;` (which resets the trace). `using`/`using var` for `IDisposable`, `await using` for `IAsyncDisposable`. Don't catch `Exception` broadly except at a top-level boundary that logs. Use `ArgumentNullException.ThrowIfNull(x)` and guard clauses at method entry.

## 4. Footguns

- **`async void`**: fire-and-forget with no awaitable and unobservable exceptions that crash the process. Only ever for event handlers; otherwise `async Task`.
- **Sync-over-async deadlock**: `.Result`/`.Wait()`/`.GetAwaiter().GetResult()` on the UI/ASP.NET context deadlocks. Always `await`.
- **`==` on strings vs objects**: `string` overloads `==` to value-compare, but a generic `T` won't. Use `.Equals`/`EqualityComparer`. Watch reference vs value semantics.
- **Struct copy semantics**: structs are value types — assigning or passing copies them; mutating a copy does nothing to the original. Prefer readonly structs.
- **LINQ deferred execution**: the query runs each time you enumerate. Enumerating twice hits the DB twice; a `Where` over a changing source re-evaluates. `.ToList()` to snapshot.
- **`IEnumerable` multiple enumeration**: same trap — materialize once.
- **`DateTime` vs `DateTimeOffset` / `.Kind`**: naive `DateTime` loses timezone; comparisons across Kinds are bugs. Prefer `DateTimeOffset`.
- **Captured loop variable** in closures (pre-C# 5 `foreach` fixed; still watch `for`).
- **`decimal` for money**, not `double`/`float`.
- **Nullable value types**: `int?` unboxing/`.Value` on null throws.
- **Default `GetHashCode`/`Equals` on structs** uses reflection and is slow/surprising — override for structs used as keys.

## 5. Testing

xUnit: `[Fact]` for single cases, `[Theory]` + `[InlineData]`/`[MemberData]` for table-driven. Constructor for setup, `IDisposable`/`IAsyncLifetime` for teardown. `await Assert.ThrowsAsync<T>` for async failure paths. FluentAssertions (`result.Should().Be(...)`) for readable failures. Moq for interfaces you own. Test async by awaiting; never `.Result` in tests either. For EF Core, prefer a real provider (Testcontainers/SQLite) over mocking `DbContext`.

## 6. Security

Parameterize SQL (`SqlParameter` / Dapper params / EF LINQ) — never string-concatenate. Never `BinaryFormatter` (removed/dangerous — arbitrary code execution on untrusted data); use `System.Text.Json`. Validate input with DataAnnotations/FluentValidation. Store secrets in user-secrets/Key Vault/env, not `appsettings.json` in source. Use `System.Security.Cryptography` primitives; don't roll crypto. Audit packages: `dotnet list package --vulnerable --include-transitive`. Beware unsafe deserialization settings (`TypeNameHandling.All` in Newtonsoft is an RCE vector).

## 7. Versions

Check the target framework (`<TargetFramework>` — e.g. `net8.0`, `net10.0`) and `<LangVersion>`. LTS: **.NET 8** (Nov 2023) and **.NET 10** (Nov 2025); .NET 9 was STS. C# ships with the SDK — C# 12 with .NET 8, **C# 14 with .NET 10** (field-backed properties with the `field` keyword, extension members, null-conditional assignment, partial constructors). Milestones: nullable reference types (C# 8), records (9), file-scoped namespaces and global usings (10), required members and raw string literals (11), primary constructors and collection expressions (12). Legacy **.NET Framework 4.x** (Windows-only) differs from modern .NET — know which you're in. A C# 12 feature on a `net6.0` target may not compile — confirm.

## 8. Pre-handoff checklist

- [ ] `dotnet build` warning-clean; `dotnet format` verified; `dotnet test` green
- [ ] Nullable enabled; no unhandled null warnings suppressed blindly
- [ ] `async Task` (not `async void`); everything awaited; no `.Result`/`.Wait()`
- [ ] Disposables in `using`; `throw;` used for re-throw
- [ ] `decimal` for money; `DateTimeOffset` for instants
- [ ] Parameterized SQL; no `BinaryFormatter`; secrets out of source
- [ ] Syntax within the target framework and LangVersion
