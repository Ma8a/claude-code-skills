# Bash playbook

## Golden rules

- Start every script with `set -euo pipefail`. Without it, failures pass silently and half-run scripts corrupt state.
- Quote every expansion: `"$var"`, `"$@"`. An unquoted variable is a word-splitting/globbing bug waiting for a space or `*`.
- Run **shellcheck** on every script. It catches the mistakes you're about to make; there is no excuse to skip it.
- If it needs arrays, functions returning data, or real error handling, consider whether Python is the better tool.
- Check `bash` vs POSIX `sh` — features like arrays and `[[ ]]` aren't in `sh`.

## 1. Idioms and style

`#!/usr/bin/env bash` shebang. `lower_snake` for variables, `UPPER_SNAKE` for exported/env. `[[ ]]` for tests (not `[ ]`) — safer, supports `&&`, `=~`, no word-splitting. `$(...)` for command substitution, never backticks. `local` for all function variables. Prefer built-ins and parameter expansion (`${var:-default}`, `${var%suffix}`, `${var//find/replace}`) over spawning `sed`/`awk`/`cut` for trivial string work. `main "$@"` pattern for anything non-trivial. Fail with a message to stderr and a non-zero exit.

## 2. Toolchain

Lint with **shellcheck** (`shellcheck script.sh`) — the single most valuable tool; wire it into CI. Format with **shfmt** (`shfmt -w -i 2`). Test with **bats** (Bash Automated Testing System) for anything reused. Check syntax without running: `bash -n script.sh`. Trace execution: `bash -x script.sh` or `set -x` around a section. Verify: `shellcheck script.sh && bash -n script.sh`.

## 3. Error handling

`set -e` (exit on error), `set -u` (error on unset variable), `set -o pipefail` (a pipeline fails if any stage fails, not just the last). Together: `set -euo pipefail`. Know `set -e`'s blind spots: it does NOT trigger inside `if`/`&&`/`||` conditions or in command-substitution in some contexts, and a failing command whose exit code you check is fine. Use `trap 'cleanup' EXIT` to always clean up temp files. Check critical commands explicitly: `cmd || { echo "cmd failed" >&2; exit 1; }`. `mktemp` for temp files, removed in the trap.

## 4. Footguns

- **Unquoted variables**: `rm $file` with `file="a b"` deletes `a` and `b`. Always `"$file"`.
- **`set -e` surprises**: doesn't fire in `if`, in a function called in a condition, or (classically) `local x=$(false)` masks the failure — declare then assign.
- **Word splitting and globbing** on unquoted expansions; `"$@"` (quoted) vs `$*` matters for argument passing.
- **`[ $x = y ]`** breaks when `$x` is empty or has spaces; use `[[ $x == y ]]`.
- **Parsing `ls`**: never `for f in $(ls)`. Use a glob `for f in *.txt` or `find ... -print0 | while IFS= read -r -d ''`.
- **`read` without `-r`** mangles backslashes; always `read -r`.
- **Integer-only arithmetic**: bash has no floats. Use `awk`/`bc` for decimals.
- **`cd` without checking**: `cd /some/dir` that fails then runs destructive commands in the wrong directory. `cd /dir || exit`.
- **Subshell variable loss**: `... | while read` runs in a subshell; variables set inside don't persist. Use process substitution `while read ...; do ...; done < <(cmd)`.
- **`$?` checked too late**: any command in between resets it. Capture immediately.
- **Signal/exit code confusion**: exit codes are 0–255; `130` = Ctrl-C, `127` = command not found.

## 5. Testing

**bats**: each test is `@test "description" { run some_cmd; [ "$status" -eq 0 ]; [ "$output" = "expected" ]; }`. Structure scripts so logic lives in functions you can source and call in isolation, keeping side effects behind a `main` guard (`[[ "${BASH_SOURCE[0]}" == "${0}" ]] && main "$@"`). Test the failure paths (bad args, missing file) and exit codes, not just the happy path. For quick checks, assert on output and `$?` in a scratch run.

## 6. Security

Quote everything to prevent word-splitting-based injection. NEVER `eval` on any input you don't fully control. Never build a command string from user input — pass arguments as an array. Validate and sanitize arguments; reject unexpected characters for anything that reaches a filename or command. `mktemp` for temp files (predictable `/tmp/name` is a symlink-attack/race vector). Don't put secrets on the command line (visible in `ps`); pass via env or a file. Set a restrictive `umask` and `IFS` when it matters. Beware `curl | bash` — you're executing an unverified remote script.

## 7. Versions

Confirm the interpreter. `#!/bin/sh` is POSIX sh (often dash on Debian/Ubuntu) — **no** arrays, no `[[ ]]`, no `local` guaranteed, no `${var^^}`. `#!/usr/bin/env bash` gets Bash features but the version varies: **macOS ships Bash 3.2** (2007, license reasons) so associative arrays (`declare -A`, Bash 4+), `mapfile`/`readarray`, and `${var,,}`/`${var^^}` case conversion are missing there. If the script must run on macOS and Linux, target Bash 3.2 or require a newer Bash explicitly. Test on the actual target shell; "works on my Linux" is not "works in `sh` on Alpine".

## 8. Pre-handoff checklist

- [ ] `set -euo pipefail` present; `trap` cleanup for temp files
- [ ] `shellcheck` clean; `bash -n` parses
- [ ] Every expansion quoted; `"$@"` for arguments
- [ ] No parsing `ls`; `read -r`; no `eval` on external input
- [ ] Critical `cd`/commands checked; failures exit non-zero with a stderr message
- [ ] No secrets on the command line
- [ ] Runs on the target shell/version (sh vs bash, macOS Bash 3.2)
