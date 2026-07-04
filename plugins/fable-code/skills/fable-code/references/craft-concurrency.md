# Craft — concurrency and async

Load for: threads, async/await, goroutines/coroutines/tasks, shared state, locks, queues — anything that runs at the same time as anything else.

## The one mental model

Concurrency bugs are ordinary bugs multiplied by timing. Two questions decide most designs: **who owns this data** (exactly one writer, or synchronized access — name it), and **when does this task end** (every started task has an owner who awaits, cancels, or supervises it). If either answer takes more than a sentence, the design isn't done.

## Shared mutable state is the enemy

- Prefer not sharing: pass immutable values, copy at boundaries, or confine each piece of state to one thread/task/actor and communicate by message (channels, queues, mailboxes).
- If you must share, synchronize **every** access — reads too. A data race is undefined behavior in C/C++/Go and a heisenbug everywhere else.
- Check-then-act is a race even when both halves are safe: `if not exists: create` needs one atomic operation (upsert, compare-and-swap, a lock held across both), not two correct halves.
- Primitives don't compose: an atomic counter doesn't make the surrounding logic atomic; two thread-safe calls in sequence are not a thread-safe sequence.

## Locks

- Lock data, not code: name the invariant each mutex protects and keep everything it guards behind it. Keep critical sections tiny — no I/O, no callbacks, no allocation storms inside.
- Two locks acquired in different orders in two places is a deadlock waiting for load. Establish one global order or collapse to one lock.
- Never hold a lock across an `await`/yield/blocking call — it deadlocks or serializes the whole executor (the language playbook names the local variant).
- Prefer higher-level tools — concurrent collections, bounded queues, worker pools — over hand-rolled lock choreography.

## Async hygiene

- Every future/promise/task is awaited, returned, or deliberately detached **with an error handler and a stated reason**. Fire-and-forget without a handler is a silent failure channel.
- Don't block the event loop with sync I/O or CPU work — offload to a worker/thread pool. One blocking call in a hot handler stalls every request behind it.
- Bound the concurrency: spawning one task per element of user-controlled input is a self-inflicted DoS. Use a semaphore/pool and decide backpressure explicitly — block, drop, or reject, but on purpose.
- Cancellation is part of the contract: propagate the token/context, make long loops check it, clean up on the cancel path (`finally`/`defer`). A task that can't be cancelled is a leak with a stack.

## Timeouts and retries under concurrency

Every external await gets a timeout — without one, a slow dependency becomes a stuck fleet of tasks holding memory and connections. Retries multiply load exactly when the system is weakest: cap attempts, back off exponentially with jitter, and make the operation idempotent before retrying it (see craft-api). Distinguish "no answer" from "failed" — a timed-out write may have succeeded.

## Testing concurrent code

- Make the race reproducible before fixing it: hammer the operation in a tight parallel loop, add artificial delays at suspicious interleaving points, widen the window.
- Run the race detectors where the ecosystem has them (`go test -race`, TSan, loom-style model checkers) — a green suite without them proves little.
- Deterministic beats stressed: inject the executor and the clock so tests control interleaving and time (virtual clocks, test schedulers) instead of sleeping and hoping.
- A test that waits on a duration is flaky by construction — synchronize on events, latches, or completions, not `sleep`.

## Checklist

- [ ] Every piece of shared state has one named owner or one named lock; no unsynchronized access anywhere
- [ ] No check-then-act races; compound operations atomic end to end
- [ ] No lock held across await/blocking I/O; lock order documented wherever two locks exist
- [ ] Every spawned task awaited, supervised, or deliberately detached with error handling
- [ ] Concurrency bounded with explicit backpressure; every external await has a timeout
- [ ] Cancellation propagated and honored; cleanup runs on the cancel path
- [ ] Race detector / stress / virtual-time tests actually run — not just the single-threaded happy path
