# Terraform / HCL playbook

## Golden rules

- Read the plan before every apply — line by line. The plan is your diff, your test, and your last chance before real infrastructure changes.
- Never edit state by hand and never bypass it in the console; state is the single source of truth and drift is a bug.
- `for_each` over `count` wherever identity matters — index shifts silently destroy and recreate resources.
- Secrets end up in state and plan files — protect the state like a credential store, because it is one.
- Pin everything: `required_version`, provider versions, module versions. Unpinned IaC is a time bomb with someone else's timer.

## 1. Idioms and style

`snake_case` names for resources/variables/outputs; resource names describe role, not type (`aws_instance.web`, not `aws_instance.instance`). Every `variable` gets a `type`, a `description`, and `validation` where inputs can be wrong; every `output` a `description`. `locals` for derived values and naming conventions. Small, composable modules with a narrow variable surface — a module with forty inputs is a program pretending to be a module. Prefer explicit `depends_on` only when Terraform can't infer the edge; implicit references are the dependency graph. Separate state per environment (directories/backends over workspaces for real isolation). `moved` blocks for refactors so renames don't destroy. Avoid provisioners — they're the escape hatch of last resort; use cloud-init/user data or configuration management.

## 2. Toolchain

Core loop: `terraform fmt -check`, `terraform validate`, `terraform plan -out=plan.tfplan`, `terraform apply plan.tfplan` — apply the saved plan, not a fresh one. Lint with **tflint** (provider-aware rules); scan with **trivy**/**checkov** for misconfigurations. Native tests: `terraform test` (HCL `run` blocks, 1.6+; mocked providers 1.7+); **Terratest** for Go-driven integration. Policy as code with OPA/conftest or Sentinel. Remote state backend with locking (S3+lock, Terraform Cloud/HCP, etc.) — never local state in a team. **OpenTofu** is the Linux Foundation fork (post-license-change) — mostly drop-in; know which binary the repo standardizes on. Verify: `terraform fmt -check && terraform validate && tflint && terraform test`.

## 3. Error handling

The plan is the error surface — read it for unexpected `destroy`/`replace` lines; `-replace` and `-target` are surgical tools, not routine. Encode preconditions in the config: variable `validation` blocks, resource `precondition`/`postcondition` (lifecycle), and `check` blocks (1.5+) for post-apply assertions. Handle drift deliberately: `terraform plan -refresh-only` to see it, `import` (or `import` blocks, 1.5+) to adopt out-of-band resources, `state rm` only with a written reason. A failed apply is partially applied — re-plan immediately; never assume rollback happened, because there is none. `prevent_destroy` on stateful crown jewels (databases, buckets with data).

## 4. Footguns

- **`count` index shifts**: removing item 0 renumbers the rest — Terraform destroys and recreates them all. `for_each` keys on identity; use it for any collection that can change.
- **Secrets in state and plan**: `sensitive = true` masks display only — the value sits in plaintext in the state file and in saved plans. Protect/encrypt state; prefer ephemeral values (1.10+) or fetching secrets at deploy time.
- **Conditional resource + index**: `count = var.enabled ? 1 : 0` makes every reference `resource[0]` — and breaks when disabled. Wrap in `try()`/`one()` or restructure.
- **`for_each` over computed values** fails with "known after apply" — keys must be known at plan time; restructure or two-stage apply.
- **Missing implicit dependency**: using a hardcoded name instead of a resource reference severs the graph edge — parallel creation races. Reference attributes, not strings.
- **Unpinned module/provider**: `source = "...?ref=main"` or a floating provider constraint imports someone's breaking change into your next apply.
- **Console/manual edits** create drift the next plan will "fix" — sometimes by deleting what a human added.
- **`-auto-approve` on a fresh plan in CI**: the plan nobody read is the outage everybody reads about. Apply a reviewed, saved plan artifact.
- **Workspaces as environments** share backend config and blast radius; prod deserves its own state and credentials.
- **Provider default region/credentials from the environment** — an apply against the wrong account. Pin providers explicitly per root module.
- **Destroy-time provisioners don't run** on already-failed resources; don't hang cleanup on them.

## 5. Testing

Layered: `validate` + tflint + scanner (fast, every commit) → `terraform test` with mocked providers for module logic (variables, conditionals, outputs) → plan-diff review in CI on real backends (the plan posted to the PR *is* the test) → Terratest/ephemeral-environment applies for critical modules (spin up, assert real attributes, destroy). Test the failure paths: invalid variable values must fail validation with a readable message. Policy tests (OPA/conftest) assert org rules — "no public buckets" — against the plan JSON (`terraform show -json`). Never let CI apply what CI didn't plan.

## 6. Security

State files contain every secret an apply ever touched — encrypt at rest, restrict access tighter than the repo, lock the backend. CI authenticates with short-lived OIDC federation, not long-lived cloud keys in variables. Scanners (trivy/checkov) in CI catch public buckets, open security groups, unencrypted disks before they exist. Least-privilege provider credentials per root module — the dev pipeline can't touch prod. Mark sensitive variables/outputs (`sensitive = true`) so they don't leak into logs, and remember plans posted to PRs can leak values too. Module supply chain: pin registry modules by exact version, review before bumping — a module is arbitrary code execution against your cloud account.

## 7. Versions

Check `terraform version` and `required_version`. HCL2 arrived in **0.12** (the great rewrite); **1.0** (2021) brought compatibility promises; **1.5** import blocks and `check` blocks; **1.6** the native test framework — and the BUSL license change that spawned **OpenTofu** (Linux Foundation fork; state-encryption and its own features from 1.7+); **1.7** test mocking, `removed` blocks; **1.8** provider-defined functions; **1.10** ephemeral values (secrets that never touch state); the 1.x line continues into 2026. Providers version independently (a major AWS-provider bump is its own migration). Modules declare `required_providers` — honor their floors.

## 8. Pre-handoff checklist

- [ ] `fmt -check`, `validate`, tflint, and a misconfig scanner all clean
- [ ] Plan read line by line — zero unexpected destroys/replaces; saved plan is what gets applied
- [ ] `for_each` (not `count`) wherever identity matters; `moved` blocks cover renames
- [ ] `required_version`, providers, and module sources pinned; bumps reviewed deliberately
- [ ] No secrets in code; state encrypted and access-restricted; sensitive flags set; CI on OIDC
- [ ] Variable validations and pre/postconditions guard the sharp edges; `prevent_destroy` on stateful data
- [ ] `terraform test`/policy checks green; environments isolated (separate state, separate creds)
