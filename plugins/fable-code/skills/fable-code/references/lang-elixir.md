# Elixir playbook

## Golden rules

- Let it crash — but supervised: unexpected errors kill the process and the supervisor restarts it clean. Don't wrap everything in defensive `rescue`.
- Pattern match in function heads; `{:ok, value}` / `{:error, reason}` tagged tuples are the interface contract.
- Data is immutable; every "change" is a transformation — pipe (`|>`) data through functions.
- Never create atoms from untrusted input — atoms are never garbage-collected.
- Confirm the Elixir/OTP pair and framework versions (Phoenix, LiveView) before using new features.

## 1. Idioms and style

`snake_case` functions/variables, `PascalCase` modules; predicates end in `?`, raising variants in `!` (`File.read!`). Pattern matching over conditionals: multiple function heads with guards (`when is_binary(x)`) beat a `cond` ladder. `with` chains happy-path matches and routes mismatches to `else`. Pipelines `|>` thread the first argument; keep them linear — a branch mid-pipe wants a named function. Structs (`%User{}`) for shaped data; behaviours for contracts; protocols for polymorphism. Processes are for runtime concerns (concurrency, state, fault isolation); modules and functions organize code — don't spawn a GenServer to "organize". Keyword lists for options, maps for data. `Enum` for eager, `Stream` for lazy/large.

## 2. Toolchain

**mix** does everything: `mix deps.get`, `mix compile`, `mix test`, `mix format`. Dependencies from Hex in `mix.exs`, `mix.lock` committed. Lint with **Credo** (`mix credo --strict`); Dialyzer via **dialyxir** plus `@spec`s (slow first PLT build, incremental after); the built-in gradual type system checks more with each release. Verify: `mix format --check-formatted && mix credo --strict && mix test`. `iex -S mix` for a project REPL; `mix phx.server` for Phoenix. Hygiene: `mix hex.audit` (retired packages), `mix deps.audit` (known CVEs), **Sobelow** for Phoenix security scanning.

## 3. Error handling

Expected failure returns a tagged tuple — `{:ok, result}` / `{:error, reason}` — and callers match on it; `!` variants raise for when failure is a bug. Chain with `with ... <- ..., do: ..., else: ...`. `try/rescue` is rare and boundary-only (wrapping a raising library); rescuing broadly to keep a process alive defeats the model — an unexpected crash should propagate to the supervisor for a clean restart ("let it crash" is a recovery strategy, not negligence). `raise ArgumentError` for programmer errors. GenServer callbacks return shapes (`{:reply, ...}`, `{:noreply, ...}`) — don't rescue inside them to fake health.

## 4. Footguns

- **Atoms are forever**: `String.to_atom(user_input)` exhausts the atom table — a DoS. `String.to_existing_atom/1` or keep strings.
- **Charlists vs strings**: `~c"abc"` (list of codepoints) and `"abc"` (UTF-8 binary) are different types that never match; Erlang APIs often want charlists.
- **Rebinding isn't mutation**: a closure captures the value at definition; `x = 2` later doesn't change it. The pin `^x` in a match asserts instead of rebinding.
- **`==` vs `===`**: `1 == 1.0` is true, `1 === 1.0` is false — mind numeric keys and guards.
- **`length/1` is O(n)** (linked lists) — `Enum.empty?/1` or match `[]` to test emptiness.
- **GenServer bottlenecks**: a slow `handle_call` backs up every caller (5s default timeout); long work belongs in `Task`s or a queue, not the server loop.
- **Trapping/rescuing everything** hides crashes the supervisor should see; never blanket-`rescue` in a worker.
- **Map update `%{m | k: v}` raises** when `k` is absent (deliberate — but it surprises); `Map.put/3` inserts.
- **`++` is O(left operand)**: don't build lists by appending in a loop — prepend and `Enum.reverse/1`. String concat is `<>`.
- **`Enum` materializes**: on unbounded or huge input use `Stream` and terminate with `Stream.run/1` or an eager final step.
- **Compile-time vs runtime config**: `Application.compile_env` bakes values into the build; env for releases belongs in `config/runtime.exs`.

## 5. Testing

**ExUnit** built in: `use ExUnit.Case, async: true` runs files in parallel — keep them free of shared side effects (Ecto's SQL sandbox makes DB tests async-safe). Assertions pattern-match: `assert {:ok, %User{age: 30}} = Accounts.create(attrs)` — the match is the assertion. Doctests (`doctest MyModule`) execute the examples in `@doc` — free regression coverage, keep them honest. **Mox** for mocks: define a behaviour, swap implementations per test — explicit contracts, no monkey-patching. `start_supervised!/1` for process fixtures ExUnit tears down cleanly. **StreamData** for property tests. Test the `{:error, _}` branches, and crash/restart behavior where supervision is the feature.

## 6. Security

Never `String.to_atom/1`, `Code.eval_string/1`, or `:erlang.binary_to_term/1` on untrusted input (atom exhaustion / code execution / unsafe terms — `Plug.Crypto.non_executable_binary_to_term/2` if you must decode terms). Ecto parameterizes queries; the `fragment/1` escape hatch must not interpolate user data into SQL — bind it. Phoenix HEEx templates escape by default; `raw/1` is the XSS hatch — never feed it untrusted data. Validate at the boundary with Ecto changesets (embedded schemas work for non-DB data too). Secrets come from env via `config/runtime.exs`, never compile-time config in the repo. Run `mix deps.audit`, `mix hex.audit`, and **Sobelow** in CI.

## 7. Versions

Elixir couples to Erlang/OTP — `elixir --version` shows both; check the compatibility matrix and `mix.exs`'s `elixir:` requirement. Milestones: **1.12** `Mix.install` for scripts; **1.14** `dbg/1`; **1.17** first set-theoretic type checks (patterns), `Duration`; **1.18** (Dec 2024) type checking of function calls and a built-in `JSON` module; releases every ~6 months keep widening the gradual type system (inference of untyped code through 1.19/1.20 in 2025–2026). OTP 26–28 pair with this era. **Phoenix 1.7+** (verified routes `~p`), **LiveView 1.0** stable since late 2024. A `JSON` call on pre-1.18 or `~p` on old Phoenix won't compile — confirm first.

## 8. Pre-handoff checklist

- [ ] `mix format --check-formatted`, `mix credo --strict`, `mix test` all green
- [ ] Tagged tuples matched everywhere — no `{:error, _}` silently discarded
- [ ] No `to_atom`/`eval_string`/`binary_to_term` on untrusted input
- [ ] Async tests side-effect-free (SQL sandbox); doctests accurate
- [ ] Supervision owns crash recovery — no blanket `rescue` faking health
- [ ] Ecto params bound (fragments included); HEEx escaping intact; Sobelow + deps.audit run
- [ ] Features within the Elixir/OTP/Phoenix versions declared in mix.exs
