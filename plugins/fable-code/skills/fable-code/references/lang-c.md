# C playbook

## Golden rules

- Every `malloc` has exactly one `free` on every path; every resource has one owner. Leaks and double-frees live here.
- Check the return of everything that can fail — `malloc`, `fopen`, `read`, `snprintf`. C will not warn you.
- Bound every buffer operation. There is no bounds checking unless you write it; the overflow is the original sin.
- Undefined behavior is real and the optimizer exploits it: signed overflow, out-of-bounds access, use-after-free, uninitialized reads. Never "it worked once."
- Compile `-Wall -Wextra -Werror`, test under ASan/UBSan, and confirm the standard (`-std=cNN`).

## 1. Idioms and style

`snake_case`. Model a module as an opaque struct plus functions (`foo_create`/`foo_destroy`/`foo_do`). Report failure by returning an `int`/`enum` status and writing results through out-parameters, or return a pointer and use `NULL` for failure — pick one convention per module. `const`-correct pointer parameters. Allocate with `sizeof(*p)`, not `sizeof(struct T)`, so the type can't drift. `static` for file-local linkage. Initialize at declaration (`struct T t = {0};`). Fixed-width types from `<stdint.h>` (`uint32_t`) when width matters; `size_t` for sizes and indices. Keep functions small; use a single `goto cleanup` that unwinds in reverse acquisition order — the accepted C idiom, not a smell.

## 2. Toolchain

GCC or Clang. Build with Make or CMake. Turn warnings up: `-Wall -Wextra -Wpedantic -Werror`, and add `-Wconversion -Wshadow`. Sanitizers `-fsanitize=address,undefined`; `valgrind --leak-check=full` to catch leaks and invalid access. Static analysis with `clang-tidy`, `cppcheck`, `scan-build`, or GCC `-fanalyzer`. Format with `clang-format`. Test with **Unity**, **CMocka**, or **Criterion**. Verify: a warning-clean build, plus tests green under ASan+UBSan and clean under valgrind.

## 3. Error handling

No exceptions. Return codes and `errno`; check every one. Clean up with a single `goto cleanup` label that frees in reverse order of acquisition — idiomatic and readable in C. After freeing, set the pointer to `NULL` to prevent use-after-free and double-free. Propagate errors upward; don't `exit()` from library code — that steals the caller's decision. Log at the boundary, not deep in a helper. Never ignore `malloc`/`realloc` returning `NULL` — dereferencing it is a crash or worse.

## 4. Footguns

- **Buffer overflow**: `strcpy`, `strcat`, `sprintf`, `gets` write unbounded (`gets` is removed from C11 for cause). Use `snprintf` with a size and explicit length checks.
- **Use-after-free / double-free / dangling pointer**: free once, then `NULL` it.
- **Uninitialized memory**: `malloc` doesn't zero (`calloc` does); reading uninitialized memory is UB.
- **Off-by-one and the null terminator**: a C string needs room for `\0`; `strncpy` may leave it unterminated.
- **Integer overflow in size math**: `malloc(count * size)` can wrap to a small allocation; check before multiplying.
- **Signed overflow is UB**; unsigned wraps. Implicit signed↔unsigned conversions bite — enable `-Wconversion`.
- **`sizeof` on a decayed array**: an array passed to a function is a pointer, so `sizeof arg` is the pointer size, not the array's.
- **Returning a pointer to a local** (stack) variable — dangling the instant the function returns.
- **`=` vs `==` in a condition**; unparenthesized macro arguments; format-string mismatches (`%d` vs `%ld`) which are UB (enable `-Wformat`).
- **Strict aliasing**: type-punning through incompatible pointer types is UB — use `memcpy` or a `union`.

## 5. Testing

Unity / CMocka / Criterion — assert on return codes and out-parameters. ALWAYS run under ASan+UBSan and valgrind; a green test without them proves little in C. Test the boundaries (empty, maximum, `NULL` inputs), the allocation-failure path (inject a failing allocator), and every error branch, not just the happy one. Fuzz any parser or untrusted-input path with libFuzzer or AFL++ — C parsers are where the CVEs are.

## 6. Security

C is the language of memory-corruption CVEs — treat every buffer, index, and length as attacker-controlled. Bounds-check before every copy; validate lengths from input before trusting them; size-cap before allocating. Never `system()`/`popen` with untrusted data; use `exec*` with an argument vector. Mind `snprintf`'s return value — it's the length it *wanted* to write, which can exceed the buffer. Compile with hardening: `_FORTIFY_SOURCE=3`, stack protector, PIE, RELRO. Use a constant-time comparison for secrets. Fuzz and static-analyze every parser.

## 7. Versions

Check `-std=`. **C89/C90**; **C99** (`//` comments, `<stdint.h>`, `<stdbool.h>`, designated initializers, mixed declarations, VLAs); **C11** (`_Static_assert`, `<threads.h>`, atomics, anonymous structs; `gets` removed); **C17** (a bugfix release); **C23** (`true`/`false`/`bool` as keywords, `nullptr`, `constexpr`, `typeof`, `#embed`, checked integer operations, `[[attributes]]`). Embedded and legacy targets often pin C89 or C99, and **MISRA C** restricts the language further (no dynamic allocation, no VLAs). VLAs became optional in C11 — avoid them on constrained targets. Confirm the target standard and compiler support before reaching for C23.

## 8. Pre-handoff checklist

- [ ] Builds clean with `-Wall -Wextra -Werror`; a static analyzer has run
- [ ] Tests pass under ASan+UBSan and valgrind — no leaks, no UB reported
- [ ] Every `malloc`/`fopen`/syscall return checked; one `free` per allocation on all paths
- [ ] All buffer operations bounded; sizes validated and overflow-checked before alloc/copy
- [ ] Freed pointers set to `NULL`; no use-after-free, no uninitialized reads
- [ ] No unsafe string functions or `system()` on untrusted input; parsers fuzzed
- [ ] Conforms to the target C standard (and MISRA if it applies)
