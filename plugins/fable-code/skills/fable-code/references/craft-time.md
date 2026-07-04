# Craft — time, dates, and timezones

Load for: storing or comparing timestamps, date arithmetic, scheduling and recurring events, parsing/formatting dates, measuring durations.

## The two clocks

Wall clock answers "what time is it"; monotonic clock answers "how much time passed". Wall time jumps — NTP corrections, DST, manual changes — so never measure elapsed time with it: `t2 - t1` across a DST shift is off by an hour. Timeouts, benchmarks, rate limiters, TTLs use the monotonic source (the language playbook names it); wall time is for calendar meaning only.

## Store UTC, display local — with one big exception

- Persist instants in UTC (ISO 8601/RFC 3339 or epoch); convert to the user's zone only at the presentation edge.
- A timezone is not an offset: `+02:00` describes one moment; `Europe/Warsaw` is a *ruleset* that changes with DST and legislation. When future local meaning matters, store the IANA zone name, not the offset.
- The exception — **future events**: "9:00 on 14 March in Warsaw" is stored as local time + zone and resolved to an instant as late as possible, because the zone's rules may change before the date arrives. Converting to UTC eagerly bakes in today's rules and silently shifts the meeting.
- Naive datetimes (no zone attached) are the bug factory: make timezone-aware types the rule, and the boundary that receives a naive value must assign its zone explicitly, once.

## DST — the semiannual outage

- A local day is 23, 24, or 25 hours long. "+24 hours" and "+1 day" are different operations — know which one the requirement means ("daily at 9:00 local" vs "every 24h").
- Spring forward: 02:30 does not exist that day. Fall back: 01:30 happens twice. Every parse, schedule, or recurrence that can land there needs a policy — shift forward, reject, pick first/second — the library has options; choose deliberately, don't inherit a default you can't name.
- Test the transitions: run the suite under `TZ=UTC` **and** one DST-observing zone, and cover the transition days themselves. "Works in my timezone" is the datetime version of "works on my machine".

## Arithmetic and comparison

- Instant math (durations, deadlines) happens in UTC or on the monotonic clock; calendar math (months, business days, "same time tomorrow") happens in the domain's zone with a real date library.
- "+1 month" from January 31 is a policy decision (Feb 28? error? overflow to Mar 3?) — the library picked one; verify it matches the domain.
- Compare instants as instants — normalize to UTC before comparing; never compare formatted strings or local times from mixed zones.
- Date-only values (birthday, invoice date) have no time and no zone — store them as dates, not midnight-in-some-zone, or DST will shift them a day in conversion.

## Parsing and formatting

- Parse strictly: explicit format, explicit zone handling, reject ambiguity (`03/04/05` is three different dates on three continents). Machine-to-machine uses ISO 8601/RFC 3339; humans get locale-aware formatting at the edge (month names, week start, and even digits vary).
- Use the platform's modern library (`java.time`, `chrono`, `Temporal`, `zoneinfo` — see the language playbook), never string surgery or hand-rolled offsets, and keep the tz database updated — the rules genuinely change every year.

## Scheduling and testing time

- Inject the clock. Code that calls `now()` directly is untestable around midnight, month-end, and DST; with a clock parameter/fake, "what happens at 23:59:59 on Dec 31" is a unit test, not a production surprise.
- Cron and schedulers evaluate in *some* zone — find out which; a "daily 02:30" job silently skips or double-fires on transition days.
- Recurring events need the full story: zone, DST policy, and end-of-month rule — a recurrence stored as "every 86400s" drifts against every calendar.

## Checklist

- [ ] Instants stored in UTC with aware types; future local events stored as local time + IANA zone
- [ ] Durations, timeouts, TTLs on the monotonic clock — no wall-clock elapsed math
- [ ] DST policy explicit for nonexistent/ambiguous times; suite run in UTC + a DST zone, transition days covered
- [ ] Calendar vs instant arithmetic separated; month-end policy verified against the domain
- [ ] Date-only values stored as dates, not midnights
- [ ] Strict parsing; ISO between systems; locale-aware formatting only at the edge
- [ ] Clock injected; midnight / month-end / DST / year-end covered by tests
