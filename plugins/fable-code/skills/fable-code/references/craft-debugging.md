# Craft — debugging (tools and technique)

Load for: a bug, a stack trace, behavior that diverges from expectation. This is the tool practice; the debugging *discipline* (one hypothesis at a time, reproduce first) is in fable-mind.

## Get a reproduction you control

You cannot fix what you cannot trigger. Turn the report into the smallest input that reliably reproduces the failure — a failing test is the ideal form (it also becomes your regression guard). Shrink it: delete half the input, half the config, half the steps; if it still fails, keep shrinking. A one-line repro usually names the cause by itself.

If it only fails sometimes, hunt the hidden input: time, timezone, locale, random seed, uninitialized memory, iteration order, concurrency, network latency, leftover state from a previous run.

## Read the error like evidence

- Read the WHOLE message and the FULL stack trace, bottom to top. The deepest frame in your own code is usually the scene; frames below it are library plumbing.
- Quote exact line numbers and exact values. "A null somewhere" is not a diagnosis.
- For wrapped/chained exceptions, read to the root cause ("caused by"), not the top wrapper.
- Reproduce the error text verbatim in a search only after you've read it — often you won't need to.

## Use the debugger before scattering prints

A debugger inspects the whole frozen state at once; prints show one value at a time and litter the code.

- Set a breakpoint at the failing line, step **out** to find the bad caller and **into** to descend; inspect locals and the call stack at the break.
- Conditional breakpoints for loops/hot paths: break only when `id == 4173`, not on all 10k iterations.
- Watch expressions and "evaluate" let you probe hypotheses live without editing code.
- Catch "first-chance"/uncaught exceptions to stop exactly where a throw originates.
- Know your language's tool: `pdb`/`breakpoint()`, `node --inspect` + DevTools, IDE debuggers for JVM/.NET, `dlv` (Go), `rust-lldb`/`rust-gdb`. See the language playbook.

## When a debugger doesn't fit, log with intent

Async, distributed, timing-sensitive, or production bugs often resist a stepper. Then log deliberately:

- Print the value AND its identity: `f"user={user!r} id={id(user)}"` beats `print(user)`. Include the variable name; a bare value is noise.
- Log at boundaries — function entry/exit with args and return — to bisect which side of a call is wrong.
- Use levels (debug/info/warn/error) and structured fields, not `print` you'll forget to remove. Remove or gate temporary logs before handoff.
- Never log secrets or full PII while debugging.

## Bisection — halve the search space

- **In the input**: binary-search the data. 10k rows fail; does the first 5k? Narrow to the one offending row in ~14 steps.
- **In the code path**: disable/short-circuit half the pipeline; see which half carries the bug.
- **In history**: `git bisect start / bad / good <rev>` finds the exact commit that introduced a regression in log2(N) checkouts. Automate it: `git bisect run <test-command>` and walk away. Requires a reliable pass/fail test.
- **In dependencies**: pin the last-known-good version, then step versions to find the one that broke you.

## Check the "too obvious" layer

A stubborn bug is often not where you're looking:

- Wrong file, wrong branch, wrong environment, wrong virtualenv/node_modules.
- Stale build/cache; process not restarted; old container image; hot-reload didn't reload.
- Editing a copy that isn't the one running; server on a different port; env var not exported.
- The test asserts nothing / is skipped / the assertion is after an early return.

Confirm you are running the code you are editing (add a temporary `raise "HERE"` and see it fire) before theorizing further.

## Concurrency and heisenbugs

Reproduce under stress (loop it, add load, add artificial delay to widen the race). Add logging with thread/task IDs and timestamps. Suspect shared mutable state, missing awaits, unsynchronized access, check-then-act races. A bug that vanishes when you add a print is almost always a race — the print changed the timing.

## Checklist

- [ ] Minimal reliable reproduction exists (ideally a failing test)
- [ ] Whole stack trace read to root cause; exact line and values noted
- [ ] Confirmed the running code is the code being edited
- [ ] One hypothesis tested at a time; each experiment changed one thing
- [ ] Root cause fixed, not the crash site; reproduction now passes
- [ ] Temporary logs/breakpoints removed; regression test kept
