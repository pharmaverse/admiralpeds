# Changelog

## admiralpeds (development version)

### Documentation

- Added summaries for the intermediate datasets in the `ad_advs`
  template and the final dataset in the
  `Creating a Pediatrics ADVS ADaM` vignette.
  ([\#153](https://github.com/pharmaverse/admiralpeds/issues/153))

### Various

Developer Notes

- Added `AGENTS.md` and `tests/testthat/AGENTS.md` to give AI coding
  assistants context on
  [admiral](https://pharmaverse.github.io/admiral/)/ADaM conventions,
  kept current by a monthly `{admiralci}` workflow that syncs
  [admiraldev](https://pharmaverse.github.io/admiraldev/) guidance,
  following the same pattern adopted by
  [admiral](https://pharmaverse.github.io/admiral/).
  ([\#150](https://github.com/pharmaverse/admiralpeds/issues/150))

- Bumped `RoxygenNote` to 8.1.0. `DESCRIPTION` now stores this as
  `Config/roxygen2/version`, following roxygen2’s migration away from
  the `RoxygenNote` field.
  ([\#152](https://github.com/pharmaverse/admiralpeds/issues/152))

- Assigned the “admiral_df” class to all datasets produced by
  [admiralpeds](https://pharmaverse.github.io/admiralpeds/) functions;
  Bumped `RoxygenNote` to 8.1.2.
  ([\#153](https://github.com/pharmaverse/admiralpeds/issues/153))

## admiralpeds 0.4.0

CRAN release: 2026-07-14

### Documentation

- Updated the documentation and test cases for age unit handling in
  input data and metadata.
  ([\#133](https://github.com/pharmaverse/admiralpeds/issues/133))

- Added a new vignette “Explore ADaM Templates” to the “Get Started”
  menu. It displays the
  [admiralpeds](https://pharmaverse.github.io/admiralpeds/) templates.
  ([\#132](https://github.com/pharmaverse/admiralpeds/issues/132))

### Various

Developer Notes

- Added the `Downloads` Badge and corrected the `Test Coverage` Badge.
  ([\#129](https://github.com/pharmaverse/admiralpeds/issues/129))

- Added Dark Mode and icon tooltips to the website, and implemented a
  new PR website workflow, accessible by adding the “\[create website\]”
  keyword to PR titles.
  ([\#131](https://github.com/pharmaverse/admiralpeds/issues/131))

- Clickable links to GitHub profiles were added in the home page sidebar
  for every [admiralpeds](https://pharmaverse.github.io/admiralpeds/)
  author.
  ([\#140](https://github.com/pharmaverse/admiralpeds/issues/140))

- Removed links to templates.
  ([\#141](https://github.com/pharmaverse/admiralpeds/issues/141))

- Up-versioned [admiraldev](https://pharmaverse.github.io/admiraldev/)
  to 1.5.0, as the custom
  [admiral](https://pharmaverse.github.io/admiral/) roclets (i.e.,
  `roxygen_*()` functions) have now been moved to
  [admiraldev](https://pharmaverse.github.io/admiraldev/).
  ([\#142](https://github.com/pharmaverse/admiralpeds/issues/142))

## admiralpeds 0.3.0

CRAN release: 2026-01-23

### Documentation

- Added the “Ask AI” widget to the the bottom right of each page. It
  enables users to ask questions about
  [admiralpeds](https://pharmaverse.github.io/admiralpeds/) and the rest
  of the [admiral](https://pharmaverse.github.io/admiral/) ecosystem and
  receive answers from an LLM. It is trained on the documentation of all
  [admiral](https://pharmaverse.github.io/admiral/) packages and
  provided by [kapa.ai](https://docs.kapa.ai/kapa-for-open-source).
  ([\#120](https://github.com/pharmaverse/admiralpeds/issues/120))

- Used custom [admiraldev](https://pharmaverse.github.io/admiraldev/)
  roclet, resulting in cleared “Permitted” and “Default” values in
  function documentation.
  ([\#112](https://github.com/pharmaverse/admiralpeds/issues/112))

- Added links to [admiral](https://pharmaverse.github.io/admiral/)
  ecosystem.
  ([\#114](https://github.com/pharmaverse/admiralpeds/issues/114))

- Updated the installation instructions in `README.md`.
  ([\#115](https://github.com/pharmaverse/admiralpeds/issues/115))

### Various

Developer Notes

- Updated [lintr](https://lintr.r-lib.org) configurations to use central
  configurations from
  [admiraldev](https://pharmaverse.github.io/admiraldev/).
  ([\#113](https://github.com/pharmaverse/admiralpeds/issues/113))

- Removed explicit [`return()`](https://rdrr.io/r/base/function.html)
  statements from
  [`derive_params_growth_age()`](https:/pharmaverse.github.io/admiralpeds/153_assign_admiral_df/dev/reference/derive_params_growth_age.md)
  and
  [`derive_params_growth_height()`](https:/pharmaverse.github.io/admiralpeds/153_assign_admiral_df/dev/reference/derive_params_growth_height.md).
  ([\#123](https://github.com/pharmaverse/admiralpeds/issues/123))

## admiralpeds 0.2.1

CRAN release: 2025-08-20

### Documentation

- Removed display of data types from the `WHO` metadata.
  ([\#104](https://github.com/pharmaverse/admiralpeds/issues/104))

### Various

Developer Notes

- Updated the company name as `Cytel Inc.` in `LICENSE.md`.
  ([\#109](https://github.com/pharmaverse/admiralpeds/issues/109))

- Added copyright holder logos.
  ([\#106](https://github.com/pharmaverse/admiralpeds/issues/106))

- Updated the default math-rendering to `mathjax`.
  ([\#104](https://github.com/pharmaverse/admiralpeds/issues/104))

## admiralpeds 0.2.0

CRAN release: 2025-01-16

### Updates of Template program

- `ADVS` template updated in line with {admiral} to calculate change
  from baseline variables only for post-baseline records.
  ([\#95](https://github.com/pharmaverse/admiralpeds/issues/95))

### Documentation

- Added CRAN installation instructions to README.
  ([\#10](https://github.com/pharmaverse/admiralpeds/issues/10))

- Subject based test data (e.g. DM, VS) has been migrated out of
  [admiralpeds](https://pharmaverse.github.io/admiralpeds/) to
  [pharmaversesdtm](https://pharmaverse.github.io/pharmaversesdtm/).
  ([\#40](https://github.com/pharmaverse/admiralpeds/issues/40))

## admiralpeds 0.1.0

CRAN release: 2024-08-21

- Initial package release focused mainly on Anthropometric indicators
  (i.e. child growth development charts).
