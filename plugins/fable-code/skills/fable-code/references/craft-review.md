# Craft — reviewing your own code

Load for: finishing a change before handing it over. The gate between "I think it works" and "the user sees it".

## Read the diff, not the code

Before anything else, look at the actual diff (`git diff`, or the staged diff `git diff --cached`). Reviewing the diff — not your memory of what you meant to do — is what catches the leftovers. Go hunk by hunk and ask of each: is this line supposed to be here?

This single habit catches the most common self-inflicted embarrassments:
- Debug prints, `console.log`, `dbg!`, commented-out experiments, a temporary `raise "HERE"`.
- A hardcoded path, a local IP, a test API key, a `sleep`, a bumped timeout you meant to restore.
- An accidental deletion — a line or block removed while editing nearby.
- Unrelated changes: a reformat of a whole file, an auto-import you didn't mean, a version bump that snuck in. Keep the diff to the change; scope creep hides bugs from the next reviewer.
- A whole file committed by accident (`.env`, a data dump, `node_modules`).

## Re-verify against the request

Re-read the original requirement line by line and check each against what the diff actually does. Not "I built something reasonable" — "I built the thing asked for, including the part mentioned once in the middle". Implicit requirements count: if they asked to add a field, the migration, the validation, the serializer, and the test all need to exist.

## Run the failure paths, not just the happy path

You already ran the happy path — that's how you got here. The review pass is for the ugly cases:
- Empty input, missing file, null/None, wrong type, zero, negative, huge, duplicate, unicode, concurrent.
- The error branches you wrote: force them to fire and confirm the message is useful and the failure is safe.
- Boundaries: off-by-one lives at first/last/one-past-the-end.

## The self-review checklist

- [ ] **Ran it** — with realistic input, including one failure path (or stated exactly why not and what was checked instead)
- [ ] **Diff re-read** hunk by hunk — no debug output, no secrets, no accidental deletions, no unrelated churn
- [ ] **Requirements swept** — every explicit and implicit ask is in the diff
- [ ] **Errors handled** — expected failures caught with useful messages; unexpected ones fail loud, not silent
- [ ] **Edge cases** — at least empty/null/boundary exercised
- [ ] **Security floor** — no injection surface, no secret, input validated (craft-security)
- [ ] **Names and style** match the surrounding code, not personal taste
- [ ] **Callers updated** — searched for every caller of a changed signature; none left broken (grep, don't assume)
- [ ] **Tests** — new behavior covered; relevant existing suite run; result reported, not hoped
- [ ] **Dead code and TODOs** — removed or justified; no half-finished stubs left silently

## Common self-review misses (scan for these specifically)

- Changed a function signature or return shape but updated only some call sites.
- Renamed a thing in one file; the string reference elsewhere still points at the old name.
- Off-by-one in a slice/range/loop bound.
- Resource not closed (file, connection, lock) on the error path — use the language's scope-bound cleanup (`with`, `defer`, `using`, RAII).
- Async: a promise/future not awaited; an exception swallowed by a fire-and-forget task.
- Assumed a collection is non-empty, sorted, or unique without ensuring it.
- Logged or returned something containing a secret or full PII.
- Comparison/format that breaks under a different locale, timezone, or encoding.

## Report honestly

State what changed, why, what you tested, and — explicitly — what you did NOT test. "Should work" is banned; replace it with what you ran and what it output. If something is unverified (couldn't execute in this environment), say so and say how the user can verify it. Flag adjacent issues you noticed but left out of scope; never silently ignore, never silently expand scope.
