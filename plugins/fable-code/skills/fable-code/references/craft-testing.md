# Craft — testing

Load for: writing or changing tests, deciding what deserves a test, choosing test doubles.

## The pyramid, in proportions

Many fast unit tests, fewer integration tests, a thin cap of end-to-end tests.

- **Unit**: one function/module, no I/O, milliseconds. The bulk of your tests.
- **Integration**: real collaborators wired together (module + real DB, two services) — catches the wiring and shape mismatches units mock away.
- **E2E**: the whole system through its real entry point. Slow and flaky-prone, so cover only critical user journeys, not every branch.

Inverting the pyramid (mostly E2E) buys slow, flaky suites that fail without pointing at a cause. If a behavior can be pinned by a unit test, pin it there.

## What to test — and what not to

Test:
- Business logic and calculations — the code that would cost real money if wrong.
- Boundaries and edge cases: empty, zero, one, many, max, negative, null/None, wrong type, duplicate, out-of-order.
- Every bug you fix (regression test — see below).
- The contract of a public API: given input X, observe output/effect Y.

Do NOT test:
- The language, the framework, or the standard library. Do not test that a getter returns what you set.
- Private implementation detail. Tests keyed to internals break on every refactor and are deleted in frustration; that is a test suite that failed at its job.
- Trivial glue with no logic, purely for a coverage number. Coverage is a smoke detector, not a goal: 100% of trivial code proves nothing, and one untested gnarly branch is the real risk.

## Test the contract, not the implementation

Assert on observable behavior — return value, emitted event, state the caller can see — not on which private methods ran or in what order. A refactor that preserves behavior must keep tests green; if it doesn't, the tests were testing the wrong thing.

## Mocks vs stubs vs fakes — pick deliberately

- **Stub**: returns canned data so the code under test can run. Use for queries ("what does this return"). No assertion on the stub.
- **Mock**: a stub you also assert against — "was `send` called once with this payload". Use only for interactions that are the actual behavior under test (an email was sent, a charge was made). Asserting call-counts on everything is how you couple tests to implementation.
- **Fake**: a working lightweight implementation (in-memory repository, temp-dir filesystem). The most robust double — behaves like the real thing without the cost. Prefer fakes for repositories and clients you own.

Mock at the boundary you own (your repository interface), not deep inside a third-party library. Mocking a vendor SDK's internals bakes in assumptions the next SDK version breaks. Wrap the vendor in a thin seam and fake the seam.

Do not mock what you do not own directly; do not mock value objects (just construct them).

## Tests as documentation

A test name states a fact: `withdraw_more_than_balance_is_rejected`, not `test_withdraw_2`. The body reads Arrange-Act-Assert with the interesting input visible, not buried behind six helper calls. A newcomer should learn the intended behavior by reading the tests. One logical assertion per test; when it fails, the name alone should tell you what broke.

## Bug fixes are test-first, always

1. Write a test that reproduces the bug. Run it — watch it FAIL (red). A test you didn't watch fail may assert nothing.
2. Fix the code. Run it — watch it pass (green).
3. Keep the test. It is now a regression guard that stops this exact bug from returning.

A fix without a prior failing test is a guess. This is the one place TDD earns its keep unconditionally.

## Determinism

Flaky tests are worse than no tests — they train the team to ignore red. Kill nondeterminism at the source: inject the clock (never assert on real `now()`), seed randomness, avoid real sleeps (advance a fake clock), isolate shared state between tests, don't depend on map/dict iteration order or test execution order.

## Checklist

- [ ] Names state the behavior; failure message points at the cause
- [ ] Each new/changed behavior has a test, including one failure path and one boundary
- [ ] Fixed bug has a regression test that was seen to fail first
- [ ] Doubles are fakes/stubs unless the interaction itself is the behavior
- [ ] No test asserts on private internals or execution order
- [ ] Suite is deterministic: clock, randomness, and shared state controlled
- [ ] Relevant subset actually run; result reported, not assumed
