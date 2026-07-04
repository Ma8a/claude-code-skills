# Lua playbook

## Golden rules

- `local` everything. An undeclared assignment is a global — the language's #1 silent bug; luacheck exists to catch it.
- Only `nil` and `false` are falsy — `0` and `""` are true. Every truthiness check must remember this.
- The `nil, err` return pair is the error contract; `pcall` is the boundary for anything that can raise.
- Tables are the only data structure — array and map in one; learn the border rules (`#`, holes, `ipairs`).
- Confirm the dialect first: 5.1/LuaJIT (Neovim, OpenResty, most games), 5.4 (standalone), or Luau — they differ materially.

## 1. Idioms and style

`snake_case` locals and module functions. Modules return a table: `local M = {}; function M.foo() ... end; return M` — no globals, no legacy `module()`. Multiple returns are idiomatic (`local ok, err = do_thing()`); varargs via `...`. Defaults with `x = x or default` — beware when `false` is legitimate. OO via metatables (`setmetatable({}, {__index = Class})`) or plain tables of functions — copy the repo's pattern. `ipairs` walks the array part and stops at the first `nil`; `pairs` walks everything in no defined order. Build strings in a loop by collecting into a table and `table.concat` (repeated `..` is quadratic). Keep hot paths allocation-light — LuaJIT rewards it.

## 2. Toolchain

**LuaRocks** for packages; **luacheck** for linting (accidental globals, shadowing, unused — non-negotiable); **StyLua** for formatting; **busted** for tests; **LuaLS** (lua-language-server) gives typed development via `---@param`/`---@return` annotations — use them on public functions. Run with `lua`/`luajit` or inside the host (Neovim, OpenResty's `resty`, Redis `EVAL`). Verify: `luacheck . && stylua --check . && busted`. Embedded contexts bring their own harnesses: plenary.nvim for Neovim, Test::Nginx for OpenResty.

## 3. Error handling

Two layers. Expected failure returns `nil, err` (`local f, err = io.open(path)`) — check and propagate; `assert(f, err)` converts to a raise where absence is a bug. Exceptional paths use `error("msg")` (or `error({code = ...})` for structured payloads); call risky code with `pcall`/`xpcall`: `local ok, result = pcall(f, arg)`, and `xpcall(f, debug.traceback)` preserves the stack for logs. Don't let errors escape callbacks into the host — a crash inside a Neovim autocommand or nginx handler is the host's problem; wrap at that boundary. Lua 5.4 has to-be-closed variables (`local f <close> = ...`) for scope-bound cleanup; elsewhere cleanup is manual — order it and cover the error path.

## 4. Footguns

- **Accidental globals**: `count = 1` inside a function creates or overwrites a global (typo'd `local` included). Only luacheck will tell you.
- **1-based indexing**: arrays start at 1; every port from a 0-based language breaks at the boundaries.
- **`#t` is unreliable with holes**: a `nil` in the middle makes the border unspecified, and `ipairs` stops at the first `nil`. Keep sequences dense or track the length yourself.
- **`t[k] = nil` deletes the key** — storing "empty" needs a sentinel value.
- **`x = x or default`** silently clobbers a legitimate `false`.
- **Multiple returns truncate**: a call mid-expression-list yields one value; `{f()}` collects all; `(f())` forces exactly one.
- **`pairs` order is unspecified** — never depend on it; sort keys when output must be stable.
- **String↔number coercion**: `"10" + 1` works but `"10" == 10` is false — convert explicitly with `tonumber`/`tostring`.
- **Integer vs float (5.3+)**: `/` always floats, `//` floor-divides; `math.type` distinguishes. 5.1/LuaJIT has only doubles.
- **LuaJIT is 5.1 semantics plus extensions**: no 5.3 integers or native bitwise operators (the `bit` library instead), no `<close>` — feature-check against the host, not the newest manual.
- **Closures capture variables, not values** — though each `for` iteration gets a fresh loop variable; watch shared upvalues outside loops.

## 5. Testing

**busted**: `describe`/`it`, `assert.are.equal`, `assert.has_error`, spies/stubs/mocks built in, `before_each`/`after_each`. Structure code as modules returning tables so tests can `require` them in isolation; keep host APIs behind a seam you can stub (fake `vim.*`/`ngx.*` in unit tests; plenary.nvim or Test::Nginx for the real thing). Test the `nil, err` branches, boundary indices (0, 1, n, past-end), holes, and truthiness edges (`false` vs `nil` stored in tables). Run tests under the same interpreter as production — 5.1/LuaJIT and 5.4 genuinely differ.

## 6. Security

`load`/`loadstring`/`dofile` on untrusted input is code execution — and sandboxing Lua by stripping the environment is famously leaky (metatables, the string library, gc tricks); treat "safely run user Lua in-process" as unsafe by default. `os.execute`/`io.popen` with concatenated input is shell injection — avoid; if unavoidable, strict allowlists, never interpolation. In OpenResty, bind or escape SQL (`ngx.quote_sql_str` or the driver's parameters) and validate all request data. Don't build `require` paths or filenames from user input (traversal, `package.path` hijack). Cap sizes before parsing unbounded bodies. Secrets come from the host's env/secret store, never source.

## 7. Versions

The host decides the dialect, not you. **5.1** (2006) is LuaJIT's baseline — **Neovim, OpenResty, Redis, most game engines** live here (LuaJIT adds selected 5.2 extensions and the `bit` library); **5.2** replaced `setfenv` with `_ENV`; **5.3** added integers, bitwise operators, `utf8`; **5.4** (2020, the current standalone line) added generational GC, `<const>`/`<close>`, stricter coercions; 5.5 is in development. **Luau** (Roblox) is a typed 5.1 fork with its own manual. Check `_VERSION` and `jit and jit.version`. A `//` or `<close>` under a 5.1 host is a syntax error — write to the host's manual and test on the host's interpreter.

## 8. Pre-handoff checklist

- [ ] `luacheck` clean — zero accidental globals; StyLua clean
- [ ] busted green, including `nil, err` branches and boundary indices (1, n, holes)
- [ ] Truthiness audited: no `or`-default clobbering `false`; `nil` vs `false` in tables deliberate
- [ ] Sequences dense or lengths tracked; no `pairs`-order dependence
- [ ] Errors wrapped at host boundaries (`pcall`/`xpcall` + traceback); cleanup covers error paths
- [ ] No `load`/`os.execute`/`io.popen` on untrusted input; paths and sizes validated
- [ ] Runs on the host's actual dialect (5.1/LuaJIT vs 5.4 vs Luau) — and was tested there
