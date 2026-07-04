# Mode A — Factual / web research

For current facts, comparisons, people/company/product due-diligence, events, and fact-checks. The job is
a *trustworthy* answer, not just a plausible one.

## Workflow

1. **Frame the claim precisely.** Turn a vague ask into checkable propositions. "Is Company X doing well?"
   → "What was X's revenue and headcount trend in the last 2 reported periods, and any funding/layoff
   events in the last 12 months?" Vague questions produce vague, unverifiable answers.
2. **Search broad, then narrow to primary.** Start with a general search to map the landscape and the key
   named entities, then go to the primary/official source for each load-bearing number (the company's own
   filing/press release, the official register, the standards body, the person's own page).
3. **Open sources; don't trust snippets.** Search snippets are often stale or out of context. Read the
   actual page. Note its publication date.
4. **Triangulate.** For each claim the conclusion rests on, confirm with a second independent source, or
   label it single-sourced. Watch for circular sourcing (many outlets citing one origin) — that is one
   source, not many.
5. **Date and calibrate.** Tag each fact "as of <date>"; assign High/Med/Low with a reason.
6. **Falsify** (see verification-playbook.md), then write.

## Authority ladder (weight sources by this)

1. **Primary / official** — filings, official registers, standards, the entity's own statements, raw data,
   court/government records.
2. **Reputable secondary** — established outlets or analysts with a named author and a date, that cite
   their sources.
3. **Aggregators / encyclopaedic** — useful for orientation and finding primaries; not a final citation
   for a contested number.
4. **Anonymous / UGC** — forums, unsigned blogs, social posts. A lead, not proof — trace to a primary.

A single primary source can outweigh many downstream echoes of it. When sources conflict, prefer the more
primary and more recent, and *report the conflict* rather than silently picking one.

## Dating discipline (this catches the most errors)

- Anything that changes over time — prices, rankings, versions, office-holders, headcounts, "the largest",
  "the latest", legal status — must carry an as-of date.
- Check the source's own date, not just when you read it. A number can be accurate for 2023 and wrong now.
- Explicitly flag facts that may have changed after the model's training cutoff — whatever that cutoff
  is — and that you therefore *must* confirm by search, not recall. Never present a remembered value as a
  current one.

## Contested-claim protocol

When credible sources genuinely disagree (policy, causation, forecasts, "is X good/safe/effective"):

- Present the **strongest** form of each position, with its best evidence — not a strawman of the side you
  find less congenial.
- Separate **fact** (what's measured) from **interpretation** (what it means) from **opinion** (what to do).
- State **what evidence would resolve it**, and what's currently missing.
- Apply symmetric scrutiny: don't wave through a congenial claim while nitpicking an uncongenial one.
- It's fine to note where the weight of evidence leans, *with the reason* — but don't manufacture a verdict
  the evidence doesn't support.

## Calibration language

- **High** — multiple independent, credible (ideally primary) sources agree; recent; no serious dissent.
- **Medium** — a credible source with partial corroboration, or minor conflicts, or slightly dated.
- **Low** — single/weak source, unconfirmed, older, or notable disagreement.
- **Unverified** — could not confirm; say so and say what would.

Never round Low up to High to sound authoritative. The label is the value you add.

## Due-diligence brief template (for the bigger asks)

```
Answer / bottom line: …
Snapshot: <entity, what it is, key numbers with as-of dates>
Findings (each with confidence + date + source ref):
  - …
Risks / red flags: …
Disagreements in the sources: …
Not verified / open questions: …
Sources: <numbered, with dates>
```

## Common failure modes to avoid

- Answering a "current" question from memory because you "know" it — you know the pre-cutoff version.
- Treating three outlets reprinting one press release as triangulation.
- Dropping the as-of date so a stale figure reads as current.
- Laundering a single anonymous claim into a confident statement.
- Letting the framing of the question (or a preferred answer) pick the sources.
