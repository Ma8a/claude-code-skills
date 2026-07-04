# Julia playbook

## Golden rules

- Design for multiple dispatch: generic functions with methods per type signature — not classes with methods, not `isa` ladders.
- Type stability is performance: a return type that depends on values, or untyped globals in hot code, silently costs 10–100×.
- Everything lives in a project environment: `Project.toml` + `Manifest.toml`, `Pkg.instantiate()` — never code against the global env.
- The `!` suffix is the mutation contract: `sort!` mutates, `sort` copies. Honor it in your own APIs.
- Confirm the Julia version (LTS vs current) before using new syntax or stdlib.

## 1. Idioms and style

`snake_case` functions/variables, `PascalCase` types/modules, `!` for mutating functions. Structs immutable by default (`mutable struct` is the exception); parametric types (`struct Point{T<:Real}`) over abstract-typed fields — a field typed `Real` boxes and kills performance; concrete or parametric fields don't. Multiple dispatch replaces OO patterns: define `area(::Circle)` and `area(::Square)`, don't write `if x isa Circle`. Broadcasting with the dot (`f.(xs)`, `xs .+ ys`) fuses into one loop. `nothing` + `Union{T, Nothing}` for absence (`isnothing`); `missing` for statistical missingness (three-valued logic — they are different things). `do` blocks scope resources: `open(path) do io ... end`. Put code in functions — top-level script code defeats the compiler. Arrays are column-major: first index varies fastest; iterate with `eachindex`/`axes`.

## 2. Toolchain

Built-in **Pkg**: `] activate .`, `add`, `instantiate`, `test`; `Project.toml` declares dependencies with `[compat]` bounds, `Manifest.toml` pins them exactly (commit it for apps and analyses). The standard dev loop is a long-lived REPL with **Revise.jl** reloading code live. Format with **JuliaFormatter**; static analysis with **JET.jl** (type errors, dispatch problems); **Aqua.jl** for package hygiene. Test with the **Test** stdlib via `] test`. Benchmark with **BenchmarkTools** (`@btime f($x)` — interpolate, or you measure global-variable dispatch); profile with `@profile` + ProfileView/PProf. Verify: `julia --project -e 'using Pkg; Pkg.test()'` plus a JuliaFormatter check.

## 3. Error handling

`throw` specific exceptions — `ArgumentError`, `DomainError`, `BoundsError`, or a custom `struct MyError <: Exception` — and `error("msg")` for a quick `ErrorException`. Catch narrowly: `catch e; e isa KeyError || rethrow(); ...` — a bare `catch` that keeps everything hides bugs, and `rethrow()` preserves the original. `finally` (or the `do`-block pattern) for cleanup. For expected absence in hot paths return `nothing`/`Union{T,Nothing}` — exceptions are slow in loops and `try` blocks impede optimization. `@assert` is for internal invariants and may be compiled out — never input validation.

## 4. Footguns

- **Type instability**: value-dependent return types (`x > 0 ? 1 : 1.0`), non-`const` globals in hot code, abstract-typed struct fields — all silently slow. Diagnose with `@code_warntype`/JET.
- **Slices copy**: `A[1:5, :]` allocates — `@view`/`@views` for windows into the array.
- **Binding vs copy**: `b = a` aliases; mutation through `b` changes `a`. `copy`/`deepcopy` when independence is intended.
- **Column-major order**: row-outer loops thrash cache; `eachindex(A)` beats hand-rolled index math.
- **Int64 overflow wraps silently**: `10^19` goes negative; use `big`/checked ops when inputs can be large.
- **`missing` propagates** through arithmetic and comparisons (three-valued logic): `x == missing` is `missing`, not `false` — use `ismissing`/`isequal`, `skipmissing`, `coalesce`.
- **String indexing is byte-based**: `s[2]` inside a multi-byte character throws `StringIndexError` — iterate over characters or use `eachindex`/`nextind`.
- **World age / stale methods** in long REPL sessions — Revise reduces it; restart when things get truly weird.
- **Type piracy**: adding methods to types you don't own silently breaks other packages — Aqua flags it.
- **`@assert` can be disabled** — real validation raises real exceptions.
- **Global-scope benchmarks lie**: measure functions with interpolated arguments (`@btime f($x)`), or you're timing dynamic dispatch.

## 5. Testing

**Test** stdlib: nestable `@testset`, `@test`, `@test_throws ArgumentError f(...)`; **`@inferred f(x)`** asserts type stability — the Julia-specific test that belongs on every hot-path function. `] test` runs `test/runtests.jl` in a clean environment. **Aqua.jl** as a test (`Aqua.test_all(MyPkg)`) catches method ambiguities, piracy, and stale dependencies; doctests via Documenter. Test with `missing`, `NaN`, empty arrays, and multiple numeric types where signatures accept `Real`. Where performance is a feature, benchmark regressions are tests too (BenchmarkTools with tracked baselines).

## 6. Security

`eval`/`Meta.parse` on untrusted input is code execution; `Serialization.deserialize` on untrusted bytes is unsafe by design — exchange JSON/Arrow/structured formats (JSON3) instead. Parameterize SQL through DBInterface (`DBInterface.execute(conn, "... WHERE id = ?", (id,))` — LibPQ/SQLite.jl/DuckDB bind parameters); string interpolation makes it dangerously easy to splice `$user_input` into a query — don't. Backtick commands don't spawn a shell (``run(`git clone $url`)`` passes argv safely) — but never invoke ``sh -c`` with interpolated input. Validate sizes before allocating from input. Secrets from `ENV`, never source or notebooks. Pin with the Manifest; verify package names against typosquats; track registry advisories and `] status --outdated`.

## 7. Versions

`julia --version` and `[compat]` in `Project.toml` decide what you may use. Post-1.0 stability holds. Milestones: **1.6** the former LTS; **1.9** package extensions, native code caching; **1.10** (Dec 2023) — the **current LTS**; **1.11** (Oct 2024) the `Memory` type and `public` keyword; **1.12** (Oct 2025) experimental `--trim` static compilation and further multithreading — the current stable line into 2026. Manifests are Julia-version-specific (a 1.11 manifest doesn't drive 1.10). Respect `[compat]` bounds — wide-open dependencies are how analyses rot. Check before using `public`, extensions, or new stdlib on an LTS target.

## 8. Pre-handoff checklist

- [ ] `Pkg.test()` green in the project environment; JuliaFormatter clean; Aqua passes (packages)
- [ ] Hot paths type-stable (`@inferred`/`@code_warntype`/JET clean); no non-`const` globals in them
- [ ] Views vs copies deliberate; mutation only through `!` APIs; no accidental aliasing
- [ ] `missing`/`NaN`/empty/overflow-prone inputs handled and tested
- [ ] No `eval`/`deserialize` on untrusted input; SQL parameterized; secrets via ENV
- [ ] `[compat]` bounds set for new dependencies; Manifest committed for reproducibility
- [ ] Syntax and stdlib within the project's Julia version (LTS vs current)
