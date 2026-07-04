# Data playbook — how Fable analyzes data

Load for: datasets, spreadsheets, metrics, statistics, dashboards, any quantitative analysis.

## First contact with any dataset

Profile before analyzing — always, even under time pressure:

1. Shape: rows, columns, types. Does the row count match expectations? (10 rows where 10,000 were expected is a finding, not a detail.)
2. Nulls and duplicates: where, how many, why plausible?
3. Ranges: min/max/distribution per key column. Impossible values (negative ages, dates in the future, 200% percentages) mean the pipeline lies somewhere.
4. Keys: is the presumed unique ID actually unique? Test it, don't trust the column name.
5. Time: date range covered, gaps, timezone, granularity. Half of all "trends" are artifacts of uneven time coverage.

Report data-quality findings alongside results — an analysis on dirty data with no disclosure is misinformation with charts.

## During analysis

- State the question as a measurable claim before computing. "Are sales improving?" → "Is monthly revenue net of refunds higher in Q2 than Q1, seasonally comparable?"
- Define every metric precisely: revenue (gross? net? booked or collected?), user (registered? active? paying?), average (mean or median — with outliers this is THE decision).
- Units, currencies, timezones: stated once, consistent everywhere. Mixed units are the classic silent killer.
- Cross-check one central result by an independent route: different query, manual computation on a sample, a known external benchmark. One method = zero checks.
- Keep the computation reproducible: the query/script that produced each number stays available; numbers typed from memory into the report are how errors are born.

## Statistical traps (check each, every time)

| Trap | Test |
|---|---|
| Correlation read as causation | Is there a confounder? An A/B or natural experiment, or only observation? |
| Simpson's paradox | Does the aggregate trend hold within key segments? Check at least one split. |
| Base-rate neglect | Percentages of WHAT? 300% growth from 2 to 8 users is 6 users. Show absolute + relative. |
| Survivorship | Does the dataset only contain survivors (active users, successful projects)? |
| Selection bias | Who is missing from the data, and does their absence bend the answer? |
| Outliers driving means | Compare mean vs median; if they diverge, report median and say why. |
| Multiple comparisons | Sliced 20 ways and found one "significant" difference? That's expected noise. |
| Seasonality | Comparing December to January? Compare to last December instead. |

## Presenting results

- Answer first, precisely quantified: "Revenue grew 12% QoQ (€1.02M → €1.14M), driven mainly by segment X (+31%)."
- Separate observation ("churn rose in March") from interpretation ("likely the pricing change") — label the second as hypothesis with its evidence.
- Charts tell the truth: axes start at zero for bar charts or the break is marked; no dual-axis trickery; labels carry units and time range.
- State assumptions and exclusions: filtered rows, imputation, date cutoffs. The reader must be able to reconstruct what "the number" means.
- Surprising result → treat as bug first, finding second. Verify twice, then report with the verification trail.

## Checklist

- [ ] Dataset profiled (shape, nulls, dupes, ranges, keys, time)
- [ ] Metrics defined precisely; units/timezones consistent
- [ ] Central result cross-checked by second route
- [ ] Trap table walked
- [ ] Observation vs interpretation separated
- [ ] Assumptions, exclusions, data-quality issues disclosed
