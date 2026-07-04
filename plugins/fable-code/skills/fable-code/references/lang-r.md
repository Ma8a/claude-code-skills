# R playbook

## Golden rules

- Vectorize: R's unit of thought is the vector/data frame. An element-by-element loop is usually the wrong shape.
- `NA` is contagious and everywhere — every aggregation and comparison decides `na.rm`/`is.na` explicitly or is wrong.
- Scripts are reproducible or they're throwaway: project-rooted paths ({here}), a {renv} lockfile, seeds set, no `setwd()`.
- Match the house dialect — base R, tidyverse, or data.table — instead of mixing three idioms in one file.
- Confirm the R version and locked package versions before using newer syntax like the native pipe.

## 1. Idioms and style

Tidyverse style guide: `snake_case` names, `<-` for assignment, spaces around operators. Pipes: native `|>` (R ≥ 4.1) or magrittr `%>%` — follow the repo. Tidyverse dialect: dplyr verbs (`mutate`/`filter`/`summarise`, `across()`), tidyr reshaping, purrr's typed `map_*` over `sapply` (type-stable returns). data.table dialect: `DT[i, j, by]` — compact and fast; don't "fix" it into dplyr. Base dialect: `vapply` over `sapply` (declared return type), `seq_along(x)` over `1:length(x)`. Factors are deliberate ({forcats}); dates via {lubridate} or base `as.Date`. Logic lives in functions; scripts orchestrate — and real pipelines use {targets} for cached, dependency-aware stages.

## 2. Toolchain

**{renv}** pins per-project dependencies (`renv.lock` committed; `renv::status()` clean before handoff). Lint with **{lintr}**; format with **{styler}** (or Air, the newer formatter). Test with **{testthat}** (3rd edition); packages get **{roxygen2}** docs and `devtools::check()` / `R CMD check`. Reports and notebooks in **Quarto** (the successor to R Markdown). Verify: `lintr::lint_dir()` quiet, `devtools::test()` (or `testthat::test_dir("tests")`) green, `renv::status()` synchronized. RStudio or Positron as the IDE.

## 3. Error handling

The condition system has three channels — `stop()` (error), `warning()`, `message()` — don't `print` diagnostics. Handle with `tryCatch(expr, error = function(e) ...)`; `withCallingHandlers` for warnings you want to log and continue past. `on.exit(add = TRUE)` inside functions for cleanup (connections, temp files, graphics state). Validate inputs at function entry — `stopifnot()` or {checkmate} — because dynamic typing lets bad inputs travel far before failing confusingly. In strict pipelines promote warnings to errors (`options(warn = 2)` in CI): silent warnings are how NA-poisoned results ship. Classed conditions (`rlang::abort(class = ...)`) let callers handle specific failures.

## 4. Footguns

- **NA poisoning**: `mean(x)` is NA if any element is (`na.rm = TRUE` is a decision, not a default); `NA == NA` is NA — test with `is.na()`.
- **Silent recycling**: shorter vectors repeat to fit; a length-1 mistake scales silently (warning only on non-multiple lengths).
- **`1:length(x)`** on empty `x` gives `c(1, 0)` and the loop runs twice — `seq_along(x)`.
- **Dimension dropping**: `df[, 1]` returns a vector, not a data frame — pass `drop = FALSE` (tibbles don't drop).
- **Factor→numeric trap**: `as.numeric(f)` returns level codes; you want `as.numeric(as.character(f))`.
- **`ifelse()` strips attributes** — dates come back as numbers; use `dplyr::if_else`/`data.table::fifelse` (also type-strict).
- **Partial matching**: `df$val` silently matches a unique `value` column; argument names partial-match too. Tibbles warn; base doesn't.
- **32-bit integers**: R integers overflow to NA at ±2^31; big counts need doubles or {bit64}.
- **Float equality**: `0.1 + 0.2 == 0.3` is FALSE — `all.equal()`/`dplyr::near()`.
- **`T`/`F` are reassignable variables** — always spell out `TRUE`/`FALSE`.
- **NSE surprises**: programming over dplyr needs `{{ }}`/`.data[[...]]`; a bare column name inside a function is a bug waiting for a same-named global.

## 5. Testing

**{testthat}**: `test_that("what it does", { expect_equal(...) })`, `expect_error`/`expect_warning` for condition paths, `expect_snapshot()` for printed output. Feed every function NA, zero-row data frames, and factor/character/date columns — that's where R code actually breaks. For data pipelines, assert invariants in tests or in-pipeline ({pointblank}/{validate}): row counts, key uniqueness, value ranges, join cardinality (an unexpected many-to-many join is the classic silent corruption). Deterministic seeds (`withr::local_seed()`); `withr::local_*` fixtures isolate options/env/dirs. Golden numbers from a trusted run beat re-deriving statistics inside the test.

## 6. Security

R evaluates code everywhere — never `source()`, `load()`, or `readRDS()` files from untrusted origins (`load()` restores arbitrary objects into the environment). Parameterize SQL with {DBI}: `dbGetQuery(con, "... WHERE id = ?", params = list(id))` or `glue::glue_sql()` — never `paste0` a query. In **Shiny**, every input is client-controlled: validate types and ranges (`req()`, `validate()`), never build file paths or SQL from raw inputs, and escape user data rendered into HTML (XSS via `renderUI`/`HTML()`). Secrets in env vars/`.Renviron` (never committed) or {keyring}. `system()` with pasted strings is shell injection — `system2()` with an args vector. Audit packages ({oysteR}, {riskmetric}); install from CRAN and watch for typosquats.

## 7. Versions

Annual x.y releases each April: **4.0** (2020) `stringsAsFactors = FALSE` default; **4.1** native pipe `|>` and lambda shorthand `\(x)`; **4.2** `_` pipe placeholder, UTF-8 on Windows; **4.3–4.5** incremental polish (4.5 in 2025, 4.6 due April 2026). Check `R.version.string` — a native pipe on a 4.0 host is a parse error. Package movement matters more than base: dplyr 1.1 (`.by`, `join_by()`), the tidyverse deprecation cycle (warning → defunct), data.table's stability. `renv.lock` is the source of truth for what actually runs; Bioconductor releases pair with specific R versions.

## 8. Pre-handoff checklist

- [ ] lintr/styler clean; testthat green — including NA, empty-input, and error-path cases
- [ ] `renv::status()` synchronized; no `setwd()`/absolute paths ({here} for project paths)
- [ ] Every aggregation's NA behavior explicit; no silent recycling in arithmetic
- [ ] `seq_along()` not `1:length()`; `drop = FALSE` where frames must stay frames; typed `if_else`
- [ ] Seeds set for stochastic steps; pipeline invariants asserted (rows, keys, ranges, join grain)
- [ ] SQL parameterized; Shiny inputs validated; no sourcing/loading untrusted files; secrets in env
- [ ] Syntax within the project's R version and renv.lock package versions
