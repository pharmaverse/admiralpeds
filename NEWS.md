# admiralpeds (development version)

## Documentation

- Added summaries for the intermediate datasets in the `ad_advs` template and the final dataset
in the `Creating a Pediatrics ADVS ADaM` vignette. (#153)

## Various

<details>

<summary>Developer Notes</summary>

* Added `AGENTS.md` and `tests/testthat/AGENTS.md` to give AI coding assistants context on `{admiral}`/ADaM conventions, kept current by a monthly `{admiralci}` workflow that syncs `{admiraldev}` guidance, following the same pattern adopted by `{admiral}`. (#150)

* Bumped `RoxygenNote` to 8.1.0. `DESCRIPTION` now stores this as `Config/roxygen2/version`, following roxygen2's migration away from the `RoxygenNote` field. (#152)

* Assigned the "admiral_df" class to all datasets produced by `{admiralpeds}` functions; Bumped `RoxygenNote` to 8.1.2. (#153)

</details>

# admiralpeds 0.4.0

## Documentation

- Updated the documentation and test cases for age unit handling in input data and metadata. (#133)

- Added a new vignette "Explore ADaM Templates" to the "Get Started" menu. It displays the `{admiralpeds}` templates. (#132)

## Various

<details>

<summary>Developer Notes</summary>

* Added the `Downloads` Badge and corrected the `Test Coverage` Badge. (#129)

* Added Dark Mode and icon tooltips to the website, and implemented a new PR website workflow, accessible by adding the "[create website]" keyword to PR titles. (#131)

* Clickable links to GitHub profiles were added in the home page sidebar for every `{admiralpeds}` author. (#140)

* Removed links to templates. (#141)

* Up-versioned `{admiraldev}` to 1.5.0, as the custom `{admiral}` roclets (i.e., `roxygen_*()` functions) have now been moved to `{admiraldev}`. (#142)

</details>

# admiralpeds 0.3.0

## Documentation

- Added the "Ask AI" widget to the the bottom right of each page. It enables users to ask questions about `{admiralpeds}` and the
rest of the `{admiral}` ecosystem and receive answers from an LLM. It is trained on the documentation of all `{admiral}` packages
and provided by [kapa.ai](https://docs.kapa.ai/kapa-for-open-source). (#120)

- Used custom `{admiraldev}` roclet, resulting in cleared "Permitted" and "Default" values in function documentation. (#112)

- Added links to `{admiral}` ecosystem. (#114)

- Updated the installation instructions in `README.md`. (#115)

## Various

<details>

<summary>Developer Notes</summary>

* Updated `{lintr}` configurations to use central configurations from `{admiraldev}`. (#113)

* Removed explicit `return()` statements from `derive_params_growth_age()` and `derive_params_growth_height()`. (#123)

</details>

# admiralpeds 0.2.1

## Documentation

- Removed display of data types from the `WHO` metadata. (#104)

## Various

<details>

<summary>Developer Notes</summary>

* Updated the company name as `Cytel Inc.` in `LICENSE.md`. (#109)

* Added copyright holder logos. (#106)

* Updated the default math-rendering to `mathjax`. (#104)

</details>

# admiralpeds 0.2.0

## Updates of Template program

- `ADVS` template updated in line with {admiral} to calculate change from baseline variables only for post-baseline records. (#95)

## Documentation

- Added CRAN installation instructions to README. (#10)

- Subject based test data (e.g. DM, VS) has been migrated out of `{admiralpeds}` to `{pharmaversesdtm}`. (#40)

# admiralpeds 0.1.0

- Initial package release focused mainly on Anthropometric indicators (i.e. child growth development charts).
