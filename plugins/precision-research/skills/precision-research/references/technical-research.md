# Mode B — Technical research

For libraries, frameworks, APIs, SDKs, CLIs: usage, configuration, versions, breaking changes, migrations,
and "which of X vs Y should I use". Training memory is systematically unreliable here — APIs churn, and the
version you remember is often not the one the user is on.

## The cardinal rule

**Do not answer library/API specifics from memory.** Method signatures, config keys, default values, and
"best practice" all drift between versions. Confirm against current docs for the *user's* version before
asserting. A plausible-looking but wrong API call wastes more of the user's time than a slower, correct one.

## Workflow

1. **Pin the version first.** Ask or detect which version the user is on — check `package.json`,
   `requirements.txt`/`poetry.lock`, `go.mod`, `Gemfile.lock`, `pom.xml`, etc. The answer is version-specific;
   without the version you're guessing.
2. **Go docs-first.** Use the library-documentation tool (a Context7-style docs MCP, if connected):
   resolve the library, then query the specific topic. It returns current, version-aware documentation.
   If unavailable, go to the official docs site for that exact version (not a random tutorial).
3. **Prefer official over incidental.** Official docs > official changelog/release notes > maintainer blog
   posts > high-quality third-party guides > forum answers. Forum/StackOverflow answers are often pinned to
   an old version — check the date and the version they assume.
4. **Verify against the user's actual code** when possible: read the relevant file/window, confirm the API
   you're recommending matches how the rest of their code uses the library.
5. **Check currency/maintenance** (this is a Mode A sub-question): latest release and its date, whether the
   project is actively maintained, whether the feature is stable, deprecated, or removed. Report the as-of
   date.
6. **Give runnable, version-correct output**, and note the version it targets.

## Version-pinning your answer

- Prefix version-sensitive answers with the version they apply to: "In React 19 …", "As of pandas 2.x …".
- Call out when the user's version differs from the current/recommended one and what changes between them.
- Distinguish **stable** vs **experimental/beta** vs **deprecated** APIs explicitly — don't recommend a
  deprecated path without saying so.
- For migrations, work from the official migration guide / changelog between the two specific versions, not
  general recollection of "what changed".

## X vs Y comparisons

Users asking "which should I use" want a decision, not a feature dump. Structure it:

- **Restate their constraints** (stack, scale, team, perf needs, licensing) — the right answer depends on
  them, and the honest answer is often "it depends, here's on what".
- Compare on the axes that matter *for their case*, each point dated and sourced (maintenance, ecosystem,
  performance claims, license, learning curve, lock-in).
- Verify performance/popularity claims against current data — don't repeat "X is faster" from memory;
  benchmarks and momentum shift.
- Give a **recommendation with the reason and the conditions under which it flips**. Note the main risk of
  the pick. Stay evenhanded: steelman the option you're not picking.

## Red flags that you're about to be wrong

- You're recalling an exact signature/config key without having checked docs this session → check.
- The user's version is older/newer than the one you're implicitly assuming → re-pin.
- Your answer comes from a forum post with no date/version → find the official source.
- "It's probably still called that" → confirm; renames and removals are exactly what breaks.

## Output

Runnable snippet or precise steps, prefixed with the target version, plus a one-line "verify on your
version by <check>" when there's any residual uncertainty, and the doc link you used.
