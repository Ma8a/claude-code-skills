# Zig playbook

## Golden rules

- No hidden control flow, no hidden allocation: every function that allocates takes an `Allocator` parameter — pass it, don't stash it globally.
- Error unions are the model: `try` propagates, `catch` handles; ignoring an error doesn't compile, and `catch unreachable` is a claim you must be able to prove.
- `defer` cleanup immediately after acquisition; `errdefer` to undo partial initialization on the error path.
- Release mode is a safety decision: Debug/ReleaseSafe check bounds and overflow; ReleaseFast turns those into UB. Ship ReleaseSafe unless measured.
- Zig is pre-1.0: pin the exact compiler version; minor releases break code deliberately.

## 1. Idioms and style

`TitleCase` types, `camelCase` functions, `snake_case` variables/fields; `zig fmt` settles the rest (canonical, non-configurable). Explicit allocator flow: `fn parse(allocator: std.mem.Allocator, input: []const u8) ![]Token`; choose deliberately — GeneralPurposeAllocator/DebugAllocator in development, `ArenaAllocator` for phase-scoped bulk frees, `FixedBufferAllocator` for no-heap paths. Optionals `?T` unwrap with `orelse` or `if (x) |v|`; error unions `!T`. Slices (`[]T`, `[]const u8`) over raw pointers; strings are just `[]const u8` bytes. Tagged unions + exhaustive `switch` for state machines. `comptime` for generics (`fn List(comptime T: type) type`) instead of macros or codegen. `unreachable` documents proven-impossible branches — an assertion, not a shrug.

## 2. Toolchain

`zig` is compiler, build system, package manager, and C/C++ cross-compiler in one: `zig build`, `zig build test`, `zig fmt`, `zig cc`. The build is a Zig program (`build.zig`); dependencies are URL-fetched and hash-pinned in `build.zig.zon`. Tests live beside the code in `test` blocks and run with `zig test file.zig` / `zig build test`. **ZLS** for editor support; `zig ast-check`/a compile-only build step for fast feedback. Verify: `zig fmt --check . && zig build test`. Build modes — `Debug` (default), `ReleaseSafe`, `ReleaseFast`, `ReleaseSmall` — know which one you're testing, because semantics differ.

## 3. Error handling

Fallible functions return error unions: `fn read(path: []const u8) ![]u8` (inferred error set) or explicit `error{NotFound, AccessDenied}!T`. `try` propagates; `catch |err| switch (err) { ... }` handles exhaustively — the compiler checks coverage of the error set. `errdefer` releases partial state only on error exit — the pattern for multi-step initialization. Errors are values without payloads: attach context through out-parameters or a diagnostics struct passed in. `@panic`/`unreachable` are for unrecoverable programmer errors, never expected failure — and `catch unreachable` on a reachable error is UB in ReleaseFast, not a crash you'll see.

## 4. Footguns

- **Version churn**: pre-1.0 minors rewrite std APIs (the 0.15 `std.Io` reader/writer overhaul being the famous one) — code from an older Zig may simply not compile. Check `minimum_zig_version` and the release notes.
- **Allocator lifetime**: returning memory from an `ArenaAllocator` that gets `deinit`'d — instant dangling slice. The allocator's lifetime bounds the data's.
- **Missing `free`/`deinit`**: every allocation needs its `defer`; `std.testing.allocator` fails tests on leaks — that's the point.
- **ReleaseFast UB**: bounds and overflow checks vanish — a passing Debug build proves nothing about a fast build on hostile input.
- **Overflow semantics**: `+` panics on overflow in safe modes; wrapping is spelled `+%`, saturating `+|`; `@intCast` asserts the value fits — range-check first.
- **Pointers into growing containers**: `ArrayList.append` may reallocate — held pointers/slices into it are invalidated.
- **`undefined` is real UB when read** — initialize, or prove every path writes first.
- **Comptime vs runtime**: types and array lengths need comptime-known values; a runtime value there is a confusing compile error.
- **Sentinel-terminated slices**: C interop wants `[:0]const u8`; a plain `[]const u8` is not null-terminated.
- **Shadowing and unused values are compile errors** — acknowledge deliberately with `_ = x;`, don't fight it.
- **Old async examples**: `async`/`await` was removed from the language pending redesign — don't copy pre-0.11 async code.

## 5. Testing

`test "parses empty input" { ... }` blocks beside the implementation; `std.testing.expect`, `expectEqual`, `expectEqualStrings`, `expectError(error.Overflow, f(...))`. **Always allocate from `std.testing.allocator`** — it fails the test on leaks and double-frees, which is half of C-class bug hunting for free. `std.testing.FailingAllocator`/`checkAllAllocationFailures` exercise the OOM paths. The built-in fuzzer (`zig build test --fuzz`, 0.14+) belongs on every parser. `comptime` blocks with asserts test compile-time logic. Test in the release mode you ship, not only Debug — safe-mode panics won't be there to save ReleaseFast.

## 6. Security

Safety is a build-mode property: bounds and overflow checks vanish in ReleaseFast, so ship ReleaseSafe for anything touching untrusted input unless a profile justifies otherwise. Validate lengths before indexing or allocating; cap sizes from input; `@intCast` only after an explicit range check. Fuzz every parser and run its tests under `std.testing.allocator`. C interop reimports C's risks — validate at that boundary and prefer Zig-native implementations. Format strings are comptime — no printf-style injection by design. Use `std.crypto` (including its constant-time comparison for secrets); never roll your own. Dependencies are URL-fetched and hash-pinned in `build.zig.zon` — the hash guards integrity, not intent; review what you pin.

## 7. Versions

Pre-1.0, the version gates everything: **0.11** shipped the package manager (`build.zig.zon`); **0.12–0.13** matured it; **0.14** (2025) brought the built-in fuzzer, labeled `switch` continue, and incremental-compilation progress; **0.15** (2025) made the self-hosted x86 backend the Debug default and reworked `std.Io` readers/writers — breaking most I/O code; 0.16-dev rolls on toward 2026. There is no cross-version source compatibility promise until 1.0: read the release notes on every bump, pin the toolchain (zigup/mise, CI on the same version), set `minimum_zig_version` in `build.zig.zon`, and match dependencies to the compiler. Most "Zig won't compile" reports are version mismatches.

## 8. Pre-handoff checklist

- [ ] `zig fmt --check` clean; `zig build test` green under `std.testing.allocator` — zero leaks
- [ ] Every error handled or propagated; no `catch unreachable` on reachable failures; `errdefer` covers partial init
- [ ] Casts and arithmetic on untrusted values range-checked (`@intCast` after validation; `+%` only where wrapping is meant)
- [ ] No pointers held across container growth; allocator lifetimes outlive their allocations
- [ ] Parsers fuzzed; OOM paths exercised where allocation failure matters
- [ ] Build mode deliberate — ReleaseSafe on untrusted-input surfaces; tested in the shipped mode
- [ ] Compiles on the pinned Zig version; `minimum_zig_version` set; release notes read before any bump
