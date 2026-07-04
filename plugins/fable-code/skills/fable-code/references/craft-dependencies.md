# Craft — dependencies

Load for: adding, choosing, pinning, or upgrading a library. Every dependency is code you didn't write but now own the risk of.

## Before adding anything — do you need it?

A dependency is a permanent liability: supply-chain risk, breaking changes, security patching, version conflicts, install weight, and a maintainer who may vanish.

- For a few lines (left-pad, is-odd, a trivial helper), write it yourself. Pulling a package — and its transitive tree — to save five lines is a bad trade.
- Check the standard library first. Modern stdlibs do a lot (HTTP, JSON, dates, crypto primitives, async). Reaching for a package to do what the stdlib already does adds surface for nothing.
- Is it already in the project? Don't add a second HTTP client or a second date library because you prefer its API. Consistency beats preference.

## Choosing between candidates

Judge on evidence, not GitHub-star popularity alone:

- **Maintenance**: recent commits, releases, and issue responses. Last release three years ago with open security issues = abandoned; avoid regardless of stars.
- **Adoption**: download counts and dependents — widely-used libraries get security scrutiny and fast fixes.
- **Transitive weight**: what does IT drag in? A tidy API on top of forty sub-dependencies is forty more risks. Check the dependency tree before committing.
- **Security posture**: known CVEs, a security policy, quick past patch turnaround.
- **License**: compatible with your use. Copyleft (GPL/AGPL) in a proprietary product is a legal problem — check before adding, not after.
- **Fit**: solves your problem without a mountain of unused surface. A focused library beats a kitchen-sink framework you use 5% of.

## Pin everything — reproducible builds

The build that shipped and the build on a new laptop must be byte-identical in dependencies.

- **Commit the lockfile** (`uv.lock`/`poetry.lock`/`requirements.txt` pinned, `package-lock.json`/`pnpm-lock.yaml`, `Cargo.lock` for apps, `packages.lock.json`, `go.sum`). The lockfile pins the entire transitive graph to exact versions and hashes — this is what makes builds reproducible and blocks silently-swapped transitive packages.
- In CI, install from the lockfile in frozen/CI mode (`npm ci`, `uv sync --frozen`, `--locked`) so a build fails loudly if the lockfile is stale rather than resolving something new.
- Manifest ranges express intent (compatible with 2.x); the lockfile records reality (exactly 2.4.1). Keep both; commit both.
- Libraries you publish: keep manifest ranges reasonably wide so you don't force conflicts on consumers. Applications: pin hard.

## Upgrading without breaking

- Upgrade deliberately and in small batches, not a hundred at once — when something breaks you want to know which package did it.
- Read the CHANGELOG/release notes before a major bump; semver's major digit means "expect breakage". Run the test suite after each upgrade; that suite is your seatbelt here.
- Automate the boring part (Dependabot/Renovate) but review the PRs — auto-merging dependency bumps without tests passing is how a supply-chain compromise ships to production.
- Don't chase the newest version for its own sake. "Latest" is not a goal; "supported, secure, and stable" is. But don't rot on an unsupported major either — security patches stop coming.

## Security and supply chain

- Run an audit tool routinely and in CI: `pip-audit`, `npm audit`, `cargo audit`, `dotnet list package --vulnerable`, `govulncheck`. Patch or mitigate known-vulnerable versions.
- Typosquatting is real: verify the exact package name before installing (`requst` vs `requests`). Install from the official registry; be wary of a brand-new package with few downloads impersonating a popular one.
- Pin with hashes where the ecosystem supports it, so a tampered artifact fails verification.
- Vendoring or an internal mirror buys resilience against a package being pulled (the left-pad lesson) and against registry outages — worth it for critical builds.

## Avoiding lock-in

Wrap a heavy third-party dependency behind a thin interface of your own (see craft-architecture) when you can foresee swapping it — payment provider, storage backend, queue. Then a migration touches one adapter, not every call site. Don't do this for stable, ubiquitous libraries (the stdlib, a JSON parser) — the wrapper would cost more than it ever saves.

## Checklist

- [ ] Confirmed the dependency is actually needed (not stdlib, not already present, not trivial)
- [ ] Vetted maintenance, adoption, transitive weight, license, and CVEs
- [ ] Lockfile updated and committed; CI installs frozen from it
- [ ] Upgrades done in small batches with the test suite run after
- [ ] Audit tool run; no known-vulnerable versions shipped
- [ ] Exact package name verified against typosquats
