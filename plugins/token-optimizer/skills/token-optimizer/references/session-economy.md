# Session economy — the long run

Levers 1 and 2 optimize a single turn. This file optimizes a *session* long enough to be re-billed many
times and eventually compacted. Two mechanisms drive the cost: **repeated billing** of the whole context
every turn, and **caching** that makes a stable prefix cheap to re-read.

## The context is re-billed every turn

Every message, file, and log in the conversation is re-sent to the model on every subsequent turn until
the session is compacted. A file read once at turn 3 is still being paid for at turn 50. This is why
Lever 1's "load less, load late, delegate the sweep" compounds: the saving is not one-time, it is
per-turn for the rest of the session. The corollary: a big blind read early is far more expensive than
the same read late, because it rides along on every turn in between.

## Caching: append, don't churn

The platform caches a stable prefix of the conversation and re-reads it at a fraction of the price of
fresh input. The habits that keep the discount:

- **Append, don't restate.** New content extends the cached prefix cheaply. Re-pasting or re-reading
  earlier content adds *uncached* bytes lower down — full price for information already cached above.
- **A re-read is doubly wasteful.** It duplicates the file in context (Lever 1) *and* forgoes the cache
  (this lever). The post-edit "let me re-read to be sure" is the canonical offender: the edit tool already
  confirmed the change, and the file is already cached above.
- **Keep the setup stable.** Tools, system context, and the early plan are the cached foundation;
  thrashing them invalidates the discount for everything after.

Exact cache pricing and lifetime are set by the platform and change over time — do not hard-code numbers.
The durable point is the *shape*: a prefix that only grows is cheap; a context you keep re-loading is not.

## Compaction: write durable state OUT of the chat

When a session grows too large, its middle is summarized and the verbatim detail is gone. Anything you
cannot afford to lose must live where a summary can't drop it:

- The **plan** and the **definition of done**.
- **Decisions and their rationale** — so they are not relitigated after the summary.
- The **few paths, symbols, or commands** that matter — so you don't re-grep the repo to find them again.

Write these to a file, scratchpad, or memory *as you go*, not at the end. After a compaction you reload
one compact artifact instead of re-deriving the state by re-exploring — which would re-spend exactly the
tokens this skill exists to save. The habit is cheap insurance: the note costs a few hundred tokens; the
re-exploration it prevents costs tens of thousands.

## Cross-session checkpointing

For work spanning multiple sessions, a short durable note — what's done, what's next, the key paths and
gotchas — costs a few hundred tokens to write once and saves re-exploring the codebase from a cold start
next time. It is the session-scale version of "locate before you look": consult your own notes before
re-reading the world. Update the note rather than duplicating it; delete what turns out wrong.

## Don't let a full window wrap you up early

As the window fills, the pull — especially on long autonomous runs — is to stop and summarize, propose a
fresh session, or trim your own work. Managing context with these levers is what lets you *keep going*
instead. Durable notes on disk are the alternative to a hand-off: the run stays productive because its
state is safe, not because the turn ended. Continue unless genuinely blocked or the work is done.

## Quick tests

- Before each turn's reads: *is anything I need already in context or in my notes?* Reuse it; don't reload.
- Periodically: *if this session were summarized right now, what would I lose?* Whatever the answer, write
  it down before that happens.
