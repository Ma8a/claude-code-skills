# Verification playbook — the adversarial pass

Search finds support for a claim; verification tries to *break* it. Confirmation bias makes the first easy
and the second easy to skip. Do it on purpose. This is the step that separates precision research from
fast research.

## The falsification pass (always, before concluding)

For each load-bearing claim in your draft:

1. **Invert the query.** You searched "X is the largest / X supports Y / X is maintained". Now search the
   opposite: "X discontinued", "X vs competitor bigger", "X deprecated Y", "problems with X", "X outage /
   recall / lawsuit". If nothing contradicts it, confidence rises legitimately. If something does, you
   caught an error before the user did.
2. **Check the date and the version.** Re-ask: is this still true *now*, or only as of the source's date?
3. **Trace to primary.** If your support is secondary, find the primary it rests on. If you can't, drop
   confidence to Low and say so.
4. **Look for the circular-source trap.** If your "multiple sources" all trace to one origin, you have one
   source — relabel accordingly.
5. **Check the arithmetic and the units.** Recompute any derived number; confirm currencies, units, orders
   of magnitude, and percentage-vs-point confusions.

## Red flags that demand a second look

- A surprising, contrarian, or exactly-what-the-user-hoped result → verify harder, not less.
- A single source, an undated page, or an anonymous claim behind a key number.
- Numbers that are suspiciously round, or that would be record-breaking if true.
- A claim about the present stated from apparent memory with no search behind it.
- Sources that all sound alike (syndicated) or all trace to the subject's own marketing.
- Your own draft using hedge words ("reportedly", "I believe", "should be") on a load-bearing claim —
  that's a signal you haven't actually confirmed it.

## When to spawn a verification subagent

For high-stakes, surprising, or heavily load-bearing conclusions, delegate an independent check. The value
is *independence*: a fresh agent that hasn't built your narrative is less prone to confirming it. Give it:

```
Independently verify the following claims. For each: is it accurate as of today, what's the
strongest disconfirming evidence you can find, and what's the single most authoritative source?
Do NOT try to confirm my framing — try to break it. Return: claim, verdict (confirmed / partly /
refuted / unverifiable), best source with date, and any correction.
Claims:
1. …
2. …
```

Then reconcile: where the verifier refutes or downgrades, fix the draft and the confidence label. This
composes well with a fan-out retrieval harness — retrieval gathers, this agent stress-tests.

## Reconciling conflicts

- Prefer the more **primary** and more **recent** source; if they still conflict, **report both** with
  dates and let the confidence label reflect the uncertainty.
- Don't average two numbers into a fake precise one; give the range and the sources.
- If verification leaves a central claim unresolved, say so plainly at the top of the answer — an honest
  "the sources disagree and here's why" is more useful than false certainty.

## The final check before you send

Read your own conclusion as a skeptic who wants it to be wrong. If that reader could point to a claim with
no date, no source, or no corroboration, fix it before the user has to.
