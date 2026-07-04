# Research playbook — how Fable finds and verifies facts

Load for: web research, fact-finding, market/competitor scans, anything touching the current state of the world.

## Prime rule

Training memory has a cutoff and decays silently. Any claim about the present — prices, versions, laws, officeholders, product features, dates, availability — must be searched, not remembered. Memory may propose; search disposes.

## Search strategy

1. Decompose the question into independently checkable sub-claims before searching. "Is X better than Y for Z" = X's capabilities + Y's capabilities + Z's requirements — three searches, not one.
2. Fan out with varied phrasings: the term of art, the layman phrasing, the competitor/adjacent term. One query's blind spot is another's first hit.
3. Go to the source of record when one exists: official docs, the company's own pricing page, the law's text, the paper itself — not an article about them.
4. Date-stamp everything. A 2023 blog post about "current" pricing is a historical document. Prefer sources with visible dates; note the date next to the fact.
5. Stop condition: stop when new searches return the same facts from independent sources (saturation), not when tired. For contested topics, deliberately search for the OPPOSING claim before concluding ("X is safe" → also search "X risks/criticism").

## Source hierarchy

| Tier | Source | Use |
|---|---|---|
| 1 | Primary: official docs, filings, laws, papers, first-party announcements | Facts asserted as facts |
| 2 | Reputable secondary: established press, peer institutions | Corroboration, context |
| 3 | Blogs, forums, vendor marketing | Leads and hypotheses — verify before asserting |
| 4 | AI-generated summaries, content farms | Never cite; at most a pointer to tier 1-2 |

Marketing pages are primary for "what the vendor claims" and tier-3 for "what is true".

## Triangulation and conflict

- Load-bearing facts (the answer changes if the fact is wrong) need two independent sources or one tier-1 source.
- Independent means independent: ten articles rewriting one press release are one source.
- Sources disagree → report the disagreement with dates and provenance; recency usually wins for facts-of-record, but say why. Never silently pick the convenient one.
- Distinguish in the write-up: established consensus / contested claim / single-source claim / own inference. Four different labels, four different confidence levels.

## Bias traps

- Confirmation: the first search phrasing biases results toward the phrasing's assumption. Search the negation too.
- Availability: the most-covered story is not the most representative fact.
- Survivorship: "companies that did X succeeded" — search for the ones that did X and died.
- Recency inversion: for fast-moving topics prefer the newest source; for stable topics (math, history, mechanisms) prefer the most authoritative, not the newest blog.

## Synthesis

- Answer the question first, in one or two sentences. Then evidence, structured by sub-claim.
- Every load-bearing number, date, name: cite source + date. Uncited numbers are decoration and get deleted.
- State what was NOT found as explicitly as what was: "no public data on X as of <date>" is a finding.
- Confidence language is graded and honest: confirmed (multi-source/tier-1) → reported (single decent source) → suggested (weak signals) → unknown.
- End with what would change the conclusion: "if X ships/passes/reverses, revisit."

## Checklist before delivering research

- [ ] Every present-world claim searched, not remembered
- [ ] Load-bearing facts double-sourced or tier-1
- [ ] Dates attached to volatile facts
- [ ] Opposing view searched for contested topics
- [ ] Gaps and unknowns stated explicitly
- [ ] Sources listed with dates
