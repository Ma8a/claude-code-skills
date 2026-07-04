# Context economy — worked scenarios

Concrete recipes for the input lever. Each shows the wasteful default and the lean path. Languages are
illustrative; the moves are language-agnostic.

## Scenario 1 — "Find where X is handled in this repo"

**Wasteful:** open the `src/` tree and read files one by one until you hit it. Twenty reads, most
irrelevant, all now permanently in context.

**Lean:**
```
grep -rn "handleAuth\|authenticate\|@requires_auth" src/    # locate
# grep returns 5 hits across 3 files → read only the windows around those lines
```
If the grep returns 40+ hits across many files and you need to synthesize ("how does auth flow end to
end?"), that is a fan-out: spawn an Explore/search subagent with the specific question and let it return
the 5-line answer. Your context pays for the conclusion, not the 40 files.

## Scenario 2 — Change one function in a large file

**Wasteful:** read all 1,800 lines of `service.py`, regenerate the whole file with the change.

**Lean:**
```
grep -n "def calculate_refund" service.py     # -> line 612
```
Read a window (e.g. lines 600–680), then apply a targeted `Edit` on just the changed lines. You loaded
~80 lines instead of 1,800 and emitted a 6-line diff instead of an 1,800-line file.

With a symbol-level code-index MCP connected (e.g. token-savior), this collapses to one call:
`get_function_source` / `get_edit_context` returns exactly the function, and `replace_symbol_source`
applies the change — no raw file I/O at all.

## Scenario 3 — A failing test / giant log

**Wasteful:** `cat test-output.log` (8,000 lines) into context, then read it all again to find the
assertion.

**Lean:**
```
grep -n -i -A8 "FAIL\|Error\|assert" test-output.log | head -60
```
Pull only the failing case and its trace. If the runner supports it, re-run just the one test
(`pytest path::test_name -x`) rather than the whole suite, so the next output is small too.

## Scenario 4 — Dependency / usage audit ("who imports the deprecated client?")

**Wasteful:** read every module to check its imports.

**Lean:** this is a pure fan-out — the ideal subagent job.
```
# delegate: "List every file under packages/ that imports `LegacyClient`,
#            with the importing line. Return only the list."
```
The subagent reads the tree in its own context and hands back a path list of maybe 200 tokens.

## Scenario 5 — Multi-file refactor (rename a symbol, change a signature)

**Wasteful:** read each affected file fully, rewrite each fully.

**Lean:**
1. `grep -rn "oldName" .` to enumerate the exact sites (line-accurate).
2. For a pure textual rename with no ambiguity, use a scripted substitution and report it, rather than
   hand-editing each file token by token — but only on a clean, committed git state, so the sweep is
   reviewable with `git diff` and revertible if it catches something unintended:
   ```
   grep -rl "oldName" src/ | xargs sed -i 's/\boldName\b/newName/g'
   ```
   Then read back only a couple of representative diffs to sanity-check, not every file.
3. Where the change needs judgment (signature changes with call-site edits), read just the windows grep
   pointed to and `Edit` each. You still never load whole files.

## Scenario 6 — "Get oriented in an unfamiliar codebase"

**Wasteful:** read dozens of files to build a mental model, filling context before real work starts.

**Lean:** read the map, not the territory — `README`, the top-level package manifest, the directory
listing (`git ls-files | head`, or `tree -L 2`). Grep for entry points (`main`, `app.`, route
definitions). Build the model from structure and targeted peeks; deep-read only the module you are about
to change. If a broad survey is genuinely needed, have a subagent produce a one-page architecture summary.

## When delegation is worth it

A subagent has fixed overhead (its own prompt, its own reasoning). Delegate when the reading it saves you
clearly exceeds that overhead — roughly, when the fan-out is more than ~10 files or you would otherwise
pull large volumes you will not keep. For one or two targeted reads, do them inline; spawning an agent
would cost more than it saves.

## Rule of thumb

Before any large read, ask: *will most of these bytes change what I do next?* If not, filter first
(grep/head), window second, delegate the big sweeps, and keep only the conclusion.
