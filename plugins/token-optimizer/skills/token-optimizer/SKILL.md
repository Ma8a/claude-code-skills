---
name: token-optimizer
description: >-
  Use for coding work in any programming language whenever a task touches large files, big repositories,
  long logs or stack traces, wide diffs, multi-file refactors, or a long-running session where the context
  window is filling up — and whenever the user says "save tokens", "reduce context", "this is burning too
  many tokens", "keep it lean", "the session is getting long", "we're near the context limit", or worries
  about cost. Consult at the START of heavy coding tasks, not only when the user explicitly complains
  about tokens. Applies with or without a code-index MCP (e.g. token-savior). Keywords: token budget,
  context economy, context window, cost, lean, verbose output.
metadata:
  version: 1.2.0
---

# Token Optimizer

A working discipline for getting the same result with far fewer tokens. It applies to any language and
any repo. The savings come from two levers — what you **load** (input) and what you **emit** (output) —
plus one non-negotiable guardrail.

## The guardrail: correctness first, then economy

Cheap tokens are worthless if the answer is wrong. Every technique here removes *waste* — bytes that did
not change the outcome. None of them licenses skipping code you actually need to read, dropping a test
that catches a real bug, or guessing at an API instead of checking it. If you are unsure whether a read
is necessary, it probably is — do it. Optimize the 80% that is genuinely redundant, not the 20% that is
load-bearing. When economy and correctness conflict, correctness wins and you say so.

A useful mental model: **thinking is cheap, I/O is expensive.** Reasoning hard about *which* three files
matter costs a few hundred tokens; blindly reading thirty files costs tens of thousands. Spend on
judgment, save on transport.

## Lever 1 — Input economy (what you load into context)

Every file you read, every log you cat, every doc you fetch stays in context for the rest of the session
and is re-billed on every subsequent turn. Loading is not free even if you "only look once." Follow the
escalation ladder and stop at the first rung that answers the question.

**The escalation ladder — climb only as far as you must:**

1. **Locate before you look.** `glob`/`grep` for the symbol, string, or filename first. A grep that
   returns 6 line numbers is a few dozen tokens; the files behind them may be thousands.
2. **Read the region, not the file.** Once grep gives you line numbers, read with an offset/limit window
   around them (e.g. the function, not its 2,000-line module). Whole-file reads are for files you will
   genuinely touch end to end.
3. **Read the whole file** only when you will edit across it or its structure matters throughout.
4. **Delegate the fan-out to a subagent** when answering means sweeping *many* files or naming
   conventions. This is the single biggest lever — see below.

**Subagent delegation — the big win.** When a question requires reading 20+ files ("where is auth
enforced across the codebase?", "which modules import the deprecated client?"), spawn a search/Explore
subagent. It burns those tokens in *its own* context and returns a compact conclusion — a list of paths,
a short finding — which is all that lands in your context. You pay for the answer, not the haystack.
Delegate the reading; keep the conclusion. Once you have delegated a search, do not also run it yourself.

**Use a code-index MCP when one is connected.** If a symbol-level index (e.g. the `token-savior` MCP) is
available, prefer it over raw file I/O: `find_symbol` / `get_function_source` / `get_edit_context` replace
grep-plus-windowed-read with one call that returns only the symbol you need; `replace_symbol_source`
applies an edit without ever loading the whole file; `get_changed_symbols` + `find_impacted_test_files`
scope review and test runs to what actually changed. Same ladder, tool-assisted — fall back to
grep/windowed reads when no index is connected.

**Don't re-read what you just wrote or already have.** After a successful `Edit`/`Write`, the new content
is known — the tool would have errored if it were stale. Re-reading "to be sure" duplicates the file in
context for zero information. Likewise, never re-fetch a doc or re-read a file that is already earlier in
the conversation.

**Tame large tool outputs at the source.** Don't `cat` a 5,000-line log or dump an entire `npm ls`. Pipe
through `grep`/`head`/`tail`/`wc`, filter to the error, request the failing test only. Ask the command
for less rather than reading everything it can produce. `git diff --stat` before `git diff`; `grep -c`
before `grep`.

For worked examples per scenario (huge repo, giant log, dependency audit, multi-file refactor), read
`references/context-economy.md`.

## Lever 2 — Output economy (what you emit)

Output tokens are generated one at a time and are usually the most expensive per token. Most bloat here
is ceremony, not content.

**Edit with diffs, not full-file reprints.** Changing 4 lines of a 400-line file? Emit the 4-line edit,
not the whole rewritten file. The `Edit` tool exists for exactly this — it is both cheaper and safer than
regenerating a file you might subtly corrupt. Reserve full-file output for new files or near-total
rewrites.

**Never echo what the user or the tool already has.** Don't reprint a file you just read to "confirm" it,
don't paste back the user's input, don't restate a long error verbatim before fixing it. Refer to it.

**Answer first, trim the frame.** Lead with the result — the fix, the value, the decision. Cut the
"Great question!", the recap of what was asked, the multi-paragraph summary of what you just did. In code,
skip narrating every line and skip comments that restate the code; let it speak. A one-line "what changed
and why" beats a paragraph.

**Don't reproduce unchanged context.** When showing a fix, show the changed hunk with minimal surrounding
lines, not the entire surrounding function.

For concise-code and concise-answer patterns with before/after examples, read
`references/output-economy.md`.

## Lever 3 — Session economy (the long run)

Levers 1 and 2 cut the cost of a single turn. Lever 3 cuts the cost of a long *session*, where the whole
conversation is re-sent and re-billed on every turn and is eventually summarized (compacted) once it grows
too large. The saving here compounds: a file loaded at turn 3 is still being paid for at turn 50.

**Appending is cheap; re-loading is doubly wasteful.** The platform caches a stable prefix of the
conversation and re-reads it at a fraction of the price of fresh input, so a context that only *grows*
stays cheap turn over turn. Re-reading a file you already loaded is the worst move: it duplicates the file
lower in context (Lever 1) *and* adds bytes below the cached prefix that you already paid to cache above.
This is the deeper reason the post-edit "re-read to be sure" is banned — the edit already succeeded and the
file is already cached.

**Write durable state out of the chat.** Anything you must not lose to a compaction — the plan, the
definition of done, decisions and why, the handful of paths/symbols that matter — belongs in a file,
scratchpad, or memory, not only in the conversation. Then a summary can drop the volatile detail and you
reload one compact artifact instead of re-deriving state by re-exploring the repo. A few hundred tokens
written once beats re-grepping the codebase after every compaction.

**Don't hoard early, and don't wrap up early.** Everything loaded early is re-billed on every later turn
and pulls the compaction boundary closer — front-load only what stays relevant and delegate one-off sweeps
to subagents so the haystack never enters your context. And when the window fills, keep working: durable
notes are the alternative to stopping to summarize or suggesting a fresh session. State on disk, not a
hand-off, is what keeps a long run productive.

For compaction-survival, cache-aware habits, and cross-session checkpointing, read
`references/session-economy.md`.

## Pre-flight checklists

Before a **read**: Do I already have this? Can grep answer it instead? Do I need the whole file or a
window? Is this a fan-out that a subagent should own?

Before an **emit**: Can this be a diff? Am I echoing something already present? Is there a preamble or
recap I can delete without losing information? Does the code carry comments that just restate it?

In a **long run**: Is what I need already in context or my notes (so I don't re-read)? Have I written the
plan, decisions, and key paths somewhere a compaction can't drop them?

## Model note — Fable 5 and Opus 4.8

Both are strong reasoners; this skill does **not** ask them to think less. It asks them to move fewer
bytes. On Fable 5, lean hard on subagent delegation and tight planning — it plans multi-step retrieval
well, so a few hundred tokens of "decide what to read" reliably saves tens of thousands of blind reading.
On Opus 4.8, the same ladder applies; it also tends to over-explain in prose, so the output-economy rules
(answer first, no recap) pay off most there. Neither model should trade a correct read for a cheap guess —
the guardrail is model-independent.

## Anti-patterns (and the fix)

- Reading a directory of files to "get oriented" → grep for the one symbol you need; or send a subagent.
- Whole-file read to change one function → grep to the function, windowed read, `Edit`.
- Reprinting a 300-line file after a small edit → emit only the diff.
- `cat`-ing a full log to find one error → `grep -n -A5 -i error` on it.
- Re-reading a file post-edit to verify → trust the tool result; the edit succeeded or it errored.
- Restating the task and recapping every step in the reply → answer first, one-line summary at most.
- Fetching the same doc twice across a session → reuse what's already in context.

## Definition of done

You applied the ladder (searched before reading, windowed where possible, delegated the fan-outs), you
edited with diffs and emitted no echoes, and — crucially — you can point to nothing important that you
skipped to save tokens. Lean *and* correct, not lean instead of correct.
