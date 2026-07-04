# Output economy — concise code and answers

The output lever, with before/after. The goal is to delete ceremony, never substance.

## Edits: diff, don't reprint

**Before** (≈400 tokens): "Here's the updated file:" followed by the entire 200-line module with one line
changed.

**After** (≈30 tokens): an `Edit` that replaces the single changed line, plus one sentence: "Changed the
timeout from 30s to 60s in `fetchUser`." The reader sees exactly what moved; nothing else is re-emitted or
at risk of corruption.

Reserve full-file output for genuinely new files or rewrites where most lines change.

## Don't echo the existing

- Don't reprint a file immediately after reading it "so we can see it" — the read already showed it.
- Don't paste the user's error/message back before responding — refer to it ("the `NullPointer` in
  line 88 …").
- Don't repeat a large block from context to point at one part of it — quote the one line.

## Answer first, frame last

**Before:** "Great question! So, when it comes to what you're asking about the difference between `let`
and `const`, there are a few things to consider. Let me walk through them…"

**After:** "`const` can't be reassigned; `let` can. Both are block-scoped. Use `const` by default, `let`
only when you reassign."

Lead with the payload. If a summary helps, one line at the end — not a paragraph re-narrating the steps
the user just watched you take.

## Concise code

- No comments that restate the code (`i++ // increment i`). Comment the *why*, not the *what*, and only
  where it isn't obvious.
- Don't include unused scaffolding, defensive branches for impossible cases, or "example usage" blocks
  unless asked.
- Prefer the direct construct over the verbose one when both are clear (a comprehension/`map` over a
  hand-rolled loop where idiomatic).
- When asked for a snippet, give the snippet — not a full runnable program around it, unless requested.

## Show minimal surrounding context

**Before:** paste the whole 40-line function to highlight a 2-line fix.

**After:** show the 2 changed lines with 1–2 lines of anchor each, or just the `Edit`. "Within
`parseConfig`, these two lines now guard against a missing key."

## Explanations: match depth to the ask

A "why did this break?" wants the cause and the fix, not a tutorial on the language feature. A "explain
this thoroughly" wants depth — give it. Read the request; don't default to maximal.

## What NOT to cut

Economy is about redundancy, not omission. Keep: the actual reasoning a decision needs, edge cases and
caveats that change what the user should do, security/correctness warnings, and the "why" behind a
non-obvious choice. If cutting a sentence would make the answer wrong, incomplete, or misleading, keep it.
A terse answer that omits a critical caveat is not optimized — it's broken.

## Quick test

Reread your draft and ask of each sentence: *if I delete this, does the user lose information they need?*
If no, delete it. If yes, keep it. That single pass removes most output bloat without touching substance.
