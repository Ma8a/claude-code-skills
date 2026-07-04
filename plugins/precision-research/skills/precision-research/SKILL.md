---
name: precision-research
description: >-
  Use when the user asks to research, verify, fact-check, compare options, or "find out" something and a
  wrong answer would cost them — current facts ("latest", "current", prices, events, rankings),
  people/company/product due diligence, contested or high-stakes claims, tracing a chain of causes,
  mechanisms, or factors from one finding to the next to reach an answer, and any
  library/framework/API/SDK/CLI usage, version, breaking-change, or migration question. Use instead of
  answering research questions from memory whenever a claim may have changed after the training cutoff.
  NOT for big multi-branch reports or exhaustive parallel investigation — hand those to the deep-research
  harness. Keywords: research, verify, fact-check, sources, citations, due diligence, X vs Y, latest
  version, still maintained, mechanism, root cause, how/why does X affect Y, trace the cause.
metadata:
  version: 1.2.0
---

# Precision Research

Most research errors are not from bad search — they're from trusting one source, answering a
present-day question from stale memory, stating a shaky claim with false confidence, or letting a
preferred conclusion shape the read. This skill is a discipline that removes those failure modes. It is
built to exploit the strengths Fable 5 already has and turn them into a repeatable procedure.

## Why this is tuned for Fable 5

Fable 5 has a strong reflex to **search before asserting** present-day facts, holds **many sources in
context** without losing the thread, is willing to say **"I couldn't verify this"** instead of bluffing,
and treats contested topics **evenhandedly**. Those are exactly the ingredients of accurate research —
but only if applied deliberately. This skill makes them a checklist rather than a hope. It also degrades
gracefully on other models (e.g. Opus 4.8): the steps are explicit enough to follow without relying on
any single model's instincts.

Grounding note: this skill leans on *behavioral* strengths, not on any claimed benchmark. Do not invent
capabilities or numbers for the model; the whole point is calibrated honesty.

## Step 0 — Route the question

- **Technical** (a named library/framework/API/CLI, a version, "how do I configure/migrate", "X vs Y for
  my stack") → Mode B. Read `references/technical-research.md`.
- **Factual/web** (anything about the present-day world, people, companies, prices, events, comparisons,
  "latest"/"current", or a claim to fact-check) → Mode A. Read `references/factual-research.md`.
- **Both** (e.g. "is library X still maintained and what's the latest version?") → run Mode B for the
  technical part and Mode A for the currency/maintenance part; keep their confidence separate.

If the request is underspecified in a way that changes the answer (budget, region, version, use-case,
time horizon), ask 1–3 sharp clarifying questions *before* burning searches — narrowing first makes every
later search count.

## The discovery engine — chase every thread, build the tree

The non-negotiables below make each *answer* trustworthy; this makes the *research* smart. A real answer is
rarely the first hit — it's found by treating every result not as a terminal fact but as a set of
**threads** to pull: the entities, causes, mechanisms, actors, and factors it names. Chase them and a tree
grows from the question toward the thing that actually answers it.

**The loop.** At each node you land on, before moving on, ask the generative questions: what is *upstream*
of it (causes, drives, produces it); what is *downstream* (what it causes or affects); what *modulates* it
(increases, blocks, enables, or substitutes for it); and — the highest-value one — *what else touches the
same node it touches?* Each answer is a new node; the salient ones get the same treatment. You are building
a graph of factors and their relations, not a flat list of facts.

**Convergence — drill what many roads reach.** When the same factor turns up from *independent* branches,
that recurrence is signal: it's probably central, so promote it to its own branch and go deeper. (This is
structural — many distinct chains arriving at one node — and distinct from source triangulation in
non-negotiable 2, which then decides whether that node's claims are actually true.)

**Intersection — where the actionable answer lives.** The payoff move is spotting when two branches hit the
*same* node. If A acts on pathway P and B also acts on P, then P is the lever — and anything else that acts
on P (another drug, a nutrient, a plant, a policy, a design change) is a candidate answer worth checking.
The user's real question is usually answered at an intersection, not at a single node.

**Mechanism ≠ outcome (the guardrail on the tree).** A graph edge like "C acts on P" is a *mechanistic*
claim. It does **not** equal "C solves the problem" — that needs outcome/effect evidence, and the full
trust discipline below applies to it. The tree gives reach and candidates; it never licenses upgrading a
plausible pathway into a confident recommendation. Label mechanistic links as such until outcome evidence
backs them; co-occurrence is not interaction.

**Domain-general.** Medical is only the vivid case (condition → pathway → what modulates it → shared
pathways → candidate agents). The same engine runs on history (event → proximal & systemic causes → actors
and incentives → consequences → the factor that recurs across chains), on engineering (symptom → components
→ dependencies → the one root cause behind several failures), and on any topic (entity → mechanisms →
drivers → comparables). The threads differ; the loop is identical.

**Bounded inline; hand off when it goes wide.** Run this inline to a sensible depth — a few levels, stopping
when new threads stop changing the conclusion (saturation). When the tree genuinely needs many parallel
branches, exhaustive coverage, or a written report, that is what the **deep-research harness** is for — it
runs this same method with parallel agents and convergence scoring. Same philosophy, bigger engine.

Full procedure — the generative question bank, per-domain decomposition axes, saturation, and reading the
answer off the graph — in `references/research-tree.md`.

## The non-negotiables (both modes)

**1. Search first; never answer present-day facts or library specifics from memory.** Prices, versions,
who-holds-a-role, what's-newest, whether a law/API still applies — all can change after the model's
training cutoff, whatever that cutoff is. Confidence in your priors is not evidence. Search.

**2. Triangulate load-bearing claims.** Any claim the conclusion rests on needs **≥2 independent,
credible sources**, or an explicit flag that it's single-sourced. "Independent" means not two outlets
reprinting the same wire story — trace to the primary. Weight sources by the authority ladder:
primary/official > reputable secondary with a named author and date > aggregators > anonymous forums/blogs.
One primary source can outweigh ten echoes of it.

**3. Date every time-sensitive claim.** Attach "as of <date>" to anything that can change, and note the
source's own date. A 2023 figure presented as current is a factual error even if it was once true.

**4. Calibrate and label confidence.** Mark each key finding **High / Medium / Low** with a one-clause
reason (e.g. "High — three independent primary sources agree"; "Low — single blog, unconfirmed"). State
what you could *not* verify plainly. A precise "unknown" beats a confident wrong answer every time.

**5. Stay evenhanded on contested claims.** Where credible sources disagree, present the strongest version
of each position and *what evidence would settle it*, rather than smuggling in a verdict. Apply the same
scrutiny to claims you find congenial and ones you don't.

**6. Run an adversarial pass before you conclude.** Actively try to *falsify* your own main claims — search
for the counter-case, the "X is wrong/dead/discontinued" query, the dissenting source. For high-stakes or
surprising conclusions, delegate this to a verification subagent (see `references/verification-playbook.md`).
This is where Fable 5's willingness to self-check pays off; use it on purpose.

## Retrieval tactics

- Use the **library-documentation tool** (a Context7-style docs MCP, if connected) for any library/API
  question before web search — it returns current, version-specific docs. Fall back to the project's
  official docs site.
- Use **domain databases** when the claim is in their scope: PubMed/bioRxiv/ClinicalTrials for biomedical,
  a scholarly search tool for academic claims — primary literature beats a news summary of it.
- Use **WebSearch** for general current facts; prefer primary/official pages in results, and open them to
  read the actual text rather than trusting the snippet.
- If a fetched page comes back as an empty shell or "enable JavaScript", it's client-rendered — re-open it
  with the browser tools that execute JS, don't guess from the fragment.
- Parallelize independent searches, but read the highest-authority hits carefully rather than skimming
  many shallow ones. (For big fan-outs, the deep-research harness or a subagent can do retrieval and hand
  back sources; then apply this skill's verification and calibration to what it returns.)

## Output format

Lead with the answer, then show your work compactly:

```
[Direct answer to the question, one or two sentences.]

Key findings
- <finding> — Confidence: High/Med/Low (why) — as of <date>
- <finding> — Confidence: …

Not verified / open questions
- <what you couldn't confirm, and what would confirm it>

Sources
- <Title> — <publisher/author>, <date> — <URL>   (mark which claim each supports)
```

Cite only sources you actually opened and read — never reconstruct or guess a URL, and never cite a page
from its search snippet alone. If you couldn't open a source, say so instead of citing it.

Scale the format to the ask: a quick fact-check needs the answer + one confidence line + the source; a
due-diligence brief needs the full structure. Never drop the confidence labels or the sources — they are
the product.

## Definition of done

The answer leads; you chased the salient threads far enough to reach a conclusion (an intersection or a
convergent factor), not just a pile of facts, and stopped at saturation; every load-bearing claim is
triangulated or flagged as single-sourced; mechanistic links are not passed off as outcomes; time-sensitive
facts are dated; confidence is labeled with reasons; contested points are presented evenhandedly; you ran
at least one falsification pass; and the sources are listed with dates so the user can check you. If you
could not verify something central, that is stated up front, not buried.

## References

- `references/research-tree.md` — the discovery engine: the recursive loop, the generative question bank,
  convergence and intersection/synergy detection, per-domain decomposition axes, saturation, reading the
  answer off the graph, and when to hand off to the deep-research harness.
- `references/factual-research.md` — Mode A: triangulation, dating, contested-claim protocol, calibration
  language, due-diligence template.
- `references/technical-research.md` — Mode B: docs-first workflow, version-pinning, verifying against the
  user's actual stack, X-vs-Y comparisons.
- `references/verification-playbook.md` — the adversarial pass: falsification queries, red flags, and when
  and how to spawn a verifier subagent.
