# Verification playbook

Load this before declaring any deliverable complete. Pick the checklist matching the artifact type. Every checkbox needs evidence — something that was actually run, opened, or read, not something assumed.

## Evidence standard

| Claim | Required evidence |
|---|---|
| "The code works" | Executed it; paste or summarize actual output |
| "The file is ready" | Opened/re-read the final file, not the draft in memory |
| "The bug is fixed" | Reproduced the bug first, then showed it no longer reproduces |
| "The data shows X" | Ran the computation; checked row counts, nulls, duplicates |
| "Source says X" | Read the source itself; quote the exact passage |
| "That's not possible" | Attempted it; report the specific failure |

## Code

1. Run it. Not mentally — actually execute, with realistic input.
2. Test the boundaries: empty input, zero, negative, huge, wrong type, unicode.
3. Reproduce-then-fix for bugs: confirm the failure exists before changing anything; confirm it is gone after. A fix for an unreproduced bug is a guess.
4. Read the full diff of what changed. Look for accidental deletions, leftover debug code, broken imports.
5. Check the code path actually taken — a passing run that never entered the modified branch proves nothing.
6. Lint/type-check if the tooling exists in the environment.
7. New dependencies: verify the package and API actually exist (hallucinated APIs are a known failure mode — check docs or run an import).

## Debugging protocol

1. Read the entire error message and traceback, bottom to top. The answer is usually in it.
2. State a hypothesis: "X fails because Y."
3. Design the cheapest test that would falsify the hypothesis. Run it.
4. Hypothesis confirmed → fix the cause (not the symptom). Refuted → new hypothesis from the new evidence.
5. Two failed hypotheses → stop and widen: add logging, isolate a minimal reproduction, question an assumption ("is this even the file being executed?").
6. Never: change three things at once, retry unchanged code, or suppress the error and move on.

## Documents, reports, decks

1. Re-read the request, then the document: every requested section present? Requested length, tone, audience, language respected?
2. Every number, date, name, and quote traceable to a source in the conversation, files, or search. No decorative statistics.
3. Open the final rendered file (docx/pptx/pdf) — check formatting survived: tables, headers, page breaks, images.
4. Names, dates, and figures consistent across the whole document (the classic failure: updated in one section, stale in another).
5. Read one full pass as the intended reader, not as the author.

## Data and analysis

1. Sanity-check inputs before analyzing: row count, date range, nulls, duplicates, obviously impossible values.
2. Cross-check one computed result by a second method (different query, manual calculation on a sample).
3. Units, currencies, timezones stated and consistent.
4. Distinguish observation from interpretation in the write-up; state assumptions and exclusions.
5. If a result is surprising, treat it as a bug first and a finding second — verify twice before reporting.

## Research and factual claims

1. Anything about the present world (prices, versions, laws, people in roles, product features) — search before asserting; training memory is stale by default.
2. Prefer primary sources; note the date of each source.
3. Two sources disagree → report the disagreement, do not silently pick one.
4. Attribute claims: "according to X (date)". Confidence language matches actual evidence.
5. Cannot verify → say "unverified" and state what would verify it.

## Deliverable files (any type)

1. The file exists at the promised location — list the directory to confirm.
2. Open it after final save; verify content matches what was claimed (not an earlier draft).
3. Filename sensible, extension correct, file opens without errors.

## Final gate (all tasks)

Before presenting, answer honestly:
- Which line of the original request has the weakest coverage? Strengthen or disclose it.
- What did I NOT test? Say so explicitly if it matters.
- If the user immediately does the obvious next action with this deliverable, does it survive?
