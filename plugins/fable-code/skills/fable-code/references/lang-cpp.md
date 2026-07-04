# C++ playbook

## Golden rules

- RAII for every resource: acquire in a constructor, release in a destructor. No naked `new`/`delete`, no manual `free`.
- Own with smart pointers — `unique_ptr` by default, `shared_ptr` only when ownership is genuinely shared. Raw pointers are non-owning views.
- Build with `-Wall -Wextra -Werror` and test under sanitizers (ASan + UBSan). They catch what your eyes won't.
- Undefined behavior is not "works on my machine" — out-of-bounds, use-after-free, signed overflow, and data races are UB the optimizer will exploit. Never rely on observed behavior.
- Confirm the standard (`-std=c++NN`) and actual compiler support before using a recent feature.

## 1. Idioms and style

Follow the C++ Core Guidelines; keep to the project's naming and hold it. Value semantics by default: pass large read-only inputs by `const&`, cheap or sink parameters by value then `std::move`. **Rule of Zero** — let RAII member types manage resources so the compiler generates the special members; if you must write one of destructor/copy/move, declare all five (`=default`/`=delete` the rest). `auto` for verbose or obvious types (but know it strips `&`/`const`). Range-based `for`, `<algorithm>` and `<ranges>` over hand-rolled loops. `std::` containers (`vector` first, then `unordered_map`, etc.). `enum class`, not plain `enum`. `nullptr`, not `NULL`/`0`. `std::optional`/`std::expected`/`std::variant` for absence, errors, and sum types. `constexpr`/`const` wherever it holds.

## 2. Toolchain

Compilers: GCC, Clang, MSVC. Build with **CMake** (the de facto standard): `cmake -B build && cmake --build build`. Manage dependencies with **vcpkg** or **Conan**. Format with **clang-format**; lint with **clang-tidy** plus compiler warnings (`-Wall -Wextra -Wpedantic`, errors in CI). Sanitizers are the highest-value tool: `-fsanitize=address,undefined` for the test build, `-fsanitize=thread` for concurrency; `valgrind` as an alternative on Linux. Test with **GoogleTest** or **Catch2**, orchestrated by CTest. Verify: a warning-clean build plus the suite green under ASan+UBSan.

## 3. Error handling

Exceptions for exceptional cases and constructor failures (a constructor can't return a code); `std::optional` or `std::expected<T, E>` (C++23) for expected, routine failure. RAII guarantees cleanup on the exception path — no `finally`, no leaks, provided you own resources via smart pointers and containers. Throw types deriving from `std::exception`. Mark genuinely non-throwing functions `noexcept` (move constructors especially — containers rely on it). Never let an exception cross a C ABI boundary. Know the codebase's policy: many projects build `-fno-exceptions`, in which case it's error codes / `expected` throughout — match that.

## 4. Footguns

- **Dangling reference/pointer/view**: returning a reference to a local, or a `string_view`/iterator into a temporary that has already died. Lifetime is yours to track.
- **Use-after-free / double-free**: owning via smart pointers avoids most; owning raw pointers invite it.
- **Iterator/pointer invalidation**: `vector::push_back` may reallocate and invalidate every iterator and pointer into it; erasing invalidates too. Re-acquire after mutation.
- **Signed integer overflow is UB** (unsigned wraps). Mixed signed/unsigned comparison is a classic bug — enable `-Wsign-compare`.
- **Uninitialized variables**: reading one is UB. Brace-initialize (`int n{};`).
- **`std::move` is a cast, not a move** — using a moved-from object beyond a valid-but-unspecified state is a bug.
- **Object slicing**: assigning a derived object to a base by value silently drops the derived part.
- **`auto` drops `&`/`const`**: `auto x = vec[0]` copies; write `auto&` / `const auto&` to bind.
- **Data races** on shared state without a `mutex`/`atomic` are UB — TSan finds them.
- **Static initialization order fiasco** across translation units; **ODR** violations from inconsistent inline definitions.

## 5. Testing

GoogleTest (`TEST`, `TEST_F`, `EXPECT_*`/`ASSERT_*`) or Catch2 (`TEST_CASE`/`SECTION`). Run the entire suite under ASan+UBSan — a passing test under sanitizers is worth ten without them. Test the special members of any resource-owning type (copy, move, self-assignment), boundary conditions, and whatever exception-safety guarantee you promise (basic vs strong). GoogleMock for pure-virtual seams. Google Benchmark for microbenchmarks. Don't ship a green suite that never ran instrumented.

## 6. Security

In C++ the memory-safety bugs *are* the security surface: buffer overflows, use-after-free, and integer overflow feeding an allocation size. Prefer `std::string`/`std::vector`/`std::span` over C arrays and pointer arithmetic; bounds-check indices that come from outside (`.at()` or an explicit check). Never `gets`, `strcpy`, `sprintf`, or `system()` on untrusted input — use bounded, safer forms. Validate input and cap sizes before allocating. Compile with hardening: `_FORTIFY_SOURCE=2/3`, stack protector, `-D_GLIBCXX_ASSERTIONS`, PIE/ASLR. Fuzz parsers with libFuzzer. Check integer overflow before `n * size` allocations. Parameterize SQL.

## 7. Versions

Check `-std=` and consult cppreference's compiler-support table — no compiler implements every feature of the newest standard immediately. Standards: **C++11** (move semantics, `auto`, lambdas, smart pointers, `nullptr`), **14**, **17** (`optional`, `variant`, `string_view`, structured bindings, `if constexpr`, `<filesystem>`, parallel algorithms), **20** (concepts, ranges, coroutines, modules, `<span>`, `<=>`), **23** (`std::expected`, `std::mdspan`, `std::print`, more ranges). **C++26** is firming up around 2026. Support lags: `std::expected` needs a recent libstdc++/libc++, and modules build support is still uneven — confirm your toolchain has a feature before depending on it.

## 8. Pre-handoff checklist

- [ ] Builds warning-clean with `-Wall -Wextra` (warnings as errors in CI)
- [ ] Suite passes under AddressSanitizer + UBSan (and TSan if threaded)
- [ ] Every resource RAII-owned; no naked `new`/`delete`; smart pointers express ownership
- [ ] No dangling references/views; iterator invalidation checked after any container mutation
- [ ] No signed overflow, uninitialized reads, or use-after-move
- [ ] External input bounds-checked and size-capped; no unsafe C string functions on it
- [ ] Feature set within the target `-std=` and the compiler's actual support
