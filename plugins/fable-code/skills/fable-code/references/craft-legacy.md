# Craft — legacy and unfamiliar code

Load for: working in someone else's code, old code, or code with no tests.

## Read before you touch

The code is the truth; comments and docs drift. When they disagree, the code wins.

- Start at the entry points — `main`, routes, handlers, CLI commands, exported API — then follow ONE representative flow end to end before forming any opinion. Breadth-first skim to map the territory, then depth on the path you must change.
- Read the tests if any exist: they are executable documentation of intended behavior, and they reveal the seams the original author designed for.
- Trace the data shapes crossing each boundary. Most misunderstanding of unfamiliar code is shape misunderstanding — what exactly is in this dict/object/row here.
- Use tooling to navigate, not guesswork: "find all references", "go to definition", `git log -p <file>` and `git blame` to see how and why a confusing line came to be. A line that looks insane often documents a real bug fix in its commit message.

## Respect Chesterton's Fence

Before removing or "simplifying" something that looks pointless, understand why it's there. That null check, that retry, that weird special-case for `id == 0` — it may encode a hard-won production lesson. `git blame` the line and read the commit. If you truly can't find a reason after looking, treat it as risky to remove, not free.

## Characterization tests — a net before you change

Legacy code often has no tests, and you can't safely change what you can't verify. Don't fix behavior first — pin it first.

1. Write **characterization tests**: tests that capture what the code *currently does*, right or wrong. Feed representative inputs, record the actual outputs, assert them.
2. You're documenting reality, not correctness — if the code has a bug, the test captures the buggy output for now. The goal is a tripwire: any change you make that alters behavior lights up red.
3. With that net in place, refactor or fix with confidence — green means "I changed only what I meant to".
4. Then fix the actual bug and update its test to the correct expectation, deliberately.

To get untestable code under test, break the smallest safe seam: extract the pure logic away from the I/O, or inject a hard-coded dependency, changing as little as possible until a test can reach it.

## Change in small, reversible steps

- Smallest diff that achieves the goal. A big-bang rewrite of code you don't fully understand is how regressions ship. Prefer small, tested changes that each keep the system working.
- Make the change easy, then make the easy change (Kent Beck): if a change is awkward, first do a safe refactor that makes room for it — under characterization tests — then apply the now-simple change.
- Match the existing conventions even if you dislike them. Introducing your preferred style into one corner makes the codebase *less* consistent, which is a net loss. Consistency beats personal taste; propose a broader cleanup separately.
- One kind of change at a time: refactor OR behavior change, never both in the same commit (see craft-git). When both are needed, refactor first (tests stay green), then change behavior (tests change deliberately).

## Strangler pattern — replacing the big thing

To replace a large legacy component without a risky big-bang cutover, grow the new system around the old one and starve it:

1. Put a seam in front of the old component (a facade, a router, a proxy) so calls flow through one interception point.
2. Implement one slice of functionality in the new code; route just that slice to it, leaving everything else on the old path.
3. Verify in production, then migrate the next slice. Repeat until the old component handles nothing.
4. Delete the dead old code once traffic is fully diverted.

Each step is small, shippable, and reversible — route back to the old path instantly if a slice misbehaves. This beats a months-long rewrite that integrates only at the end.

## Don't scope-creep the cleanup

You'll see much you'd do differently. Fix what's genuinely in scope and trivially safe; flag the rest, don't silently rewrite it. "While I was in there" is how a one-line fix becomes an un-reviewable 800-line diff.

## Checklist

- [ ] Followed one real flow end to end before changing anything
- [ ] `git blame`/log read on any line I'm tempted to delete as "pointless"
- [ ] Characterization tests capture current behavior before I change it
- [ ] Change is the smallest reversible step; refactor and behavior change separated
- [ ] Existing conventions matched, not overwritten with personal style
- [ ] Out-of-scope improvements flagged, not smuggled into the diff
