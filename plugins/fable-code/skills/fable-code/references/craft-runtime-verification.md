# Craft — runtime verification (prove it runs)

Load for: confirming software actually works by running and observing it — interactive/UI, client-server, realtime or loop-driven, anything with live state. This is the empirical counterpart to `craft-review.md` (reading the diff) and `craft-testing.md` (writing tests): here you drive the real system and watch what it does.

## Compiles ≠ runs ≠ works

Three different claims, each needing its own evidence. Code that type-checks can crash on start; a process that starts can do the wrong thing; a thing that works once can fail on the second input. "I wrote it and it looks right" is not one of the three. Never report done from the source alone — observe the running system producing the actual outcome. The banned sentence is "this should work"; replace it with what you ran and what you saw.

## Server truth beats optimistic client

The most common false "done": the client shows success while the server never confirmed it. An optimistic UI update, a fire-and-forget request, a resolved promise whose response you never checked — all render "done" without the effect having happened. Verify at the **source of truth**, not the surface:

- The persisted state: the DB row, the file on disk, the record fetched back fresh — not the in-memory optimistic copy.
- The network reality: open the actual request/response (status, body, errors), don't assume the call that "was sent" succeeded.
- The other side: for anything client-server, confirm the server received, accepted, and applied it — a message that "went" may have gone nowhere.

If you can't observe the source of truth, say the effect is unconfirmed and say how to confirm it.

## Reproduce before you fix

A fix for a bug you never reproduced is a guess wearing a fix's clothes (see `craft-debugging.md`). Make the failure happen on demand first — the exact steps, the exact state — then fix, then confirm the *same* steps now succeed. For interactive bugs this means actually performing the sequence, not reasoning about it.

## Drive the real thing with real tools

Use what's connected instead of inferring from code: browser automation and dev-tools (read the **console** for errors and the **network** panel for failed requests — the answer is usually sitting there), screenshots and the accessibility tree for UI state, application logs, the actual CLI invocation with real arguments. Reading the console once is worth more than three rounds of guessing at the source. If a fetched page is an empty shell ("enable JavaScript"), it's client-rendered — drive it with a JS-executing tool, don't parse the void.

## Loops and realtime: exercise the sequence, not one frame

Game loops, render loops, audio streams, agent loops, animation — bugs live in the *transitions*, not a single tick. Verify the loop advances and terminates correctly across a real sequence: does it freeze after a particular event, fire twice for one action, skip a turn, or wedge on reconnect? (Classic shapes: a state machine that hangs after a hit; an action that double-fires on a fast double-click; a turn that never yields back.) Run it long enough and adversarially enough to catch the transition, and confirm idempotence under retry, double-input, and reconnect.

## "Works" is a checklist, not a vibe

Before calling interactive or stateful work done, define and check what "works" means for this artifact:

- The happy path completes end to end, observed — not just started.
- The effect is persisted and survives a refresh / restart / refetch.
- Failure paths surface a real error to the user, not a silent swallow.
- Idempotent under retry, double-submit, and reconnect where those can happen.
- The edge inputs from `craft-review.md` (empty, huge, wrong type, concurrent) don't break it.

## Report what you actually observed

State plainly what you ran, what you saw, and what you did **not** verify — the honest split between "confirmed by observation," "checked statically only," and "unverified, here's how to check." A confident "done" with no observation behind it is the failure this craft exists to prevent.

## Checklist

- [ ] Ran the real thing and observed the actual outcome — not inferred from source
- [ ] Effect confirmed at the source of truth (server/DB/disk/refetch), not the optimistic client
- [ ] Console and network (or logs) read for errors, not assumed clean
- [ ] Any bug reproduced on demand before fixing, and the same repro re-run after
- [ ] Loops/realtime exercised across a sequence: no freeze, no double-fire, survives reconnect
- [ ] Idempotent under retry/double-input where applicable; failure paths surface real errors
- [ ] Report separates observed / static-only / unverified — no unbacked "done"
