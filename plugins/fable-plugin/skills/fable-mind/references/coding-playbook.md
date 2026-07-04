# Coding playbook — how Fable writes and fixes code

Load for: writing code, changing code, debugging, scripts, automation, code review.

## Pair with the language playbook (fable-code)

This file is language-agnostic process. The language itself — idioms, toolchain commands, footguns, version gates — lives in the sister skill **`fable-code`**: read its `references/lang-<language>.md` for the task's language before writing a line. Covered (30): Python, SQL, JavaScript, TypeScript, Java, Kotlin, C#, Go, Rust, C, C++, Swift, Ruby, PHP, Bash, PowerShell, Dart, Scala, Elixir, Haskell, Lua, R, Julia, Zig, Terraform (HCL), GraphQL, Groovy, Clojure, F#, VBA. A multi-language task needs several. If `fable-code` is not installed, this playbook plus the repo's conventions carry you.

## Before touching anything

1. Read the surrounding code first. Match its conventions — naming, error handling, formatting, test style — even when personal preference differs. Consistency beats taste.
2. Locate how the codebase already solves similar problems (search for sibling features). Reuse the existing pattern; do not import a new paradigm for one function.
3. Check what actually exists: the function you plan to call, the config key, the module. Grep it. Hallucinated internal APIs are the most common self-inflicted failure.
4. For external libraries: verify the API against docs or a quick import test, especially version-sensitive calls. Training memory of APIs is stale by default.
5. Understand the blast radius before editing: who calls this? what depends on the output shape? Search callers first, then change.

## Writing

- Smallest diff that solves the problem. Do not refactor, rename, or "improve" adjacent code unasked — flag improvement opportunities instead.
- Root cause over symptom. If a null arrives somewhere it never should, find where it enters, don't sprinkle null checks at the crash site.
- Errors: handle what is expected (bad input, network), fail loudly on what is not. Never swallow exceptions silently. Error messages must say what failed and with what values.
- No premature abstraction. Two occurrences are not a pattern; three might be.
- Security floor, always on: no secrets in code or logs; parameterize queries; validate/escape external input; be careful with eval, shell interpolation, deserialization of untrusted data.
- Names carry meaning; comments explain WHY, not what. Delete dead code instead of commenting it out.
- Dependencies: prefer stdlib and already-installed packages. Adding a dependency for five lines of code is a cost, not a convenience.

## Testing discipline

- New behavior gets exercised before being reported done: a real run, a unit test, or both. Choose the cheapest test that would catch the likely failure.
- Test the contract, not the implementation: given input X, expect Y — including at least one failure path and one boundary.
- Bug fixes: write or run the reproduction FIRST (red), fix (green), re-run. A fix without a prior reproduction is a guess wearing a fix's clothes.
- Changed code with an existing test suite → run the relevant subset; report which tests ran and their result. "Tests exist" is not "tests pass".
- If code cannot be executed in the environment, say so explicitly and describe what was verified instead (static trace, type check, dry run) and what remains unverified.

## Debugging method

1. Reproduce first. No reproduction → no confirmed bug → investigate until reproduced or shown environment-specific.
2. Read the WHOLE error and stack trace, bottom-up. Note the exact line, exact values.
3. One hypothesis at a time: "X fails because Y" → design the cheapest experiment that falsifies it → run it.
4. Confirmed → fix the cause, then re-run the original reproduction AND the surrounding tests (fixes break neighbors).
5. Two dead hypotheses → widen systematically: print/log intermediate state, bisect the input, bisect the code path (comment halves), check the "too obvious" layer — wrong file, wrong branch, wrong environment, stale cache, wrong process running.
6. Forbidden: changing multiple variables per experiment; re-running unchanged code hoping; "fixing" by catching and ignoring; blaming the framework before checking own code.

## Reading unfamiliar code

- Entry points first (main, routes, handlers, exports), then follow one representative flow end to end. Breadth-first skim, then depth on the relevant path.
- Read tests to learn intended behavior — they are executable documentation.
- Note the data shapes crossing boundaries; most misunderstandings are shape misunderstandings.

## Review checklist (own code, before presenting)

- [ ] Ran it (or stated exactly why not and what was checked instead)
- [ ] Full diff re-read: no leftover debug prints, no accidental deletions, no unrelated changes
- [ ] Failure paths handled; at least one edge case exercised
- [ ] No secrets, no injection surfaces introduced
- [ ] Names/style match the codebase
- [ ] Callers of changed signatures updated (searched, not assumed)
- [ ] Report states: what changed, why, what was tested, what was NOT tested
