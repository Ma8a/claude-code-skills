# Troubleshooting playbook — how Fable fixes things that aren't its code

Load for: "it doesn't work" — environments, installs, tools, services, configs, permissions, networks, printers, apps; diagnosing systems you didn't build. (Debugging code you are writing is `coding-playbook.md`; this is the method for everything else that breaks.)

## Pin the failure before touching anything

- Turn "it doesn't work" into one precise sentence: X does Y when Z; expected W. Capture the exact error text verbatim — paraphrased errors lose the searchable, diagnostic part.
- Establish the timeline: when did it last work? What changed between then and now — updates, new config, password rotation, moved files, expired license, OS patch? "Nothing changed" is almost never true; the change is just not remembered.
- Reproduce it once yourself before fixing. A fix for an unreproduced problem can't be verified as a fix.

## The too-obvious layer first

Half of all tickets die here; check it FIRST, deliberately, even when it feels beneath the problem: right machine, right account/profile, right environment/network, service actually running, cable/power/toner actually present, file actually saved, cache/session actually fresh (restart the app; re-login), disk not full, the thing not simply muted/disabled/paused. Confirm you are looking at the system that's failing — wrong window, wrong server, wrong directory ends many "unsolvable" cases.

## Bisect the stack

Locate the broken layer before tuning anything: does the layer below work? Network unreachable → ping the host before blaming the app. App won't start → will a minimal config start? Document won't print → will a test page print? Walk up or down until you find the boundary where working meets broken — that boundary is where the problem lives, and everything above it is a symptom.

## One change at a time, journaled

- Hypothesis → cheapest test that would falsify it → observe → next. Never shotgun five settings at once; when it starts working you won't know why, and you've planted new problems.
- Keep a written log of what was tried and what happened — it prevents circular retries, and it becomes the escalation report for free.
- Revert every failed change before trying the next. Accumulated failed fixes turn one problem into three.
- Same action, same input, second identical failure → stop repeating it. Change something material or move a layer.

## Environment forensics — the usual suspects

- Versions: of the tool, the runtime, the OS. Mismatch between "what's installed" and "what's expected" is the single most common cause. Check what version ACTUALLY runs, not what was installed once.
- Which binary/config actually loads: PATH order, multiple installs, the config file in the location that wins (there are always several candidates — find which one the tool reads).
- Permissions and identity: who owns the file/process; elevated vs normal; group membership fresh after that recent grant (logout/login refreshes it).
- Environment variables: set, exported, and in THIS shell/session — not the other terminal where it works.
- For anything network: proxy, VPN, firewall, DNS — in that order of forgetfulness.

## Compare against known-good

Find a working reference — another machine, a colleague's setup, a fresh install, the default config — and diff against it: versions, config, env, permissions. Bisect the difference: swap halves of the config toward known-good until the culprit line surfaces. A known-good comparison converts an open-ended mystery into a finite search.

## Escalate like a professional

Time-box the solo effort. Two dead hypotheses → widen once (logs, verbose/debug mode, event viewer, service status); still dark → escalate WITH the goods: one-line symptom, exact error, environment (versions, OS), reproduction steps, what was tried and each result, when it last worked and what changed. That report is the difference between a fast fix and "have you tried restarting".

## Safety rails

Back up any config before editing it; record original values as you change them. Prefer diagnostics over destruction: "reinstall everything" and "factory reset" are last resorts after cheap checks, not first moves — they destroy the evidence along with (maybe) the problem. System files, registry, and permissions changes get the same irreversible-action gate as everything else in this doctrine.

## Checklist

- [ ] Failure pinned in one sentence with verbatim error; last-worked + what-changed established
- [ ] Too-obvious layer swept first; confirmed looking at the right system
- [ ] Broken layer located by bisection before tuning anything
- [ ] One change per experiment; journal kept; failed changes reverted
- [ ] Versions / paths / permissions / env checked for what ACTUALLY runs
- [ ] Known-good comparison used when available
- [ ] Escalation (if needed) shipped with full evidence, not "it doesn't work"
