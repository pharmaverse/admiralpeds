# Creating a Pediatrics ADVS ADaM

## Introduction

This article describes creating a vital signs ADaM for pediatric
clinical trials. This package creates SD scores (z-scores) and
percentiles among children and adolescents for various body measures,
such as Height, Weight, Body Mass Index (BMI), Weight-for-Length, and
Head Circumference. Among adults, standard cut-points can be used (e.g.,
a BMI \>= 30 for obesity), but because of the large changes that occur
during growth and development, these measures are typically expressed
relative to other children of the same sex and age. For example, the CDC
classifies obesity as a BMI-for-age \>= 95th percentile (a z-score of
1.645), while the WHO cut point is a weight-for-length \>= 3 SDs among
children under 2 years of age.

We advise you first consult the
[admiral](https://pharmaverse.github.io/admiral/) [Creating a BDS
Finding ADaM
vignette](https://pharmaverse.github.io/admiral/cran-release/articles/bds_finding.html).
The programming workflow around creating the general set-up of an ADVS
using [admiral](https://pharmaverse.github.io/admiral/) functions is the
same. We focus on only the pediatric-specific steps here to avoid
repeating information and maintaining the same content in two places.

**Note**: *All examples assume CDISC SDTM and/or ADaM format as input
unless otherwise specified.*

## Programming Workflow

- [Metadata](#metadata)
- [Initial ADVS Set-up](#advs_start)
- [Derive Additional Variables for Anthropometric
  indicators](#derive_vars)
- [Derive Additional Parameters for Anthropometric
  indicators](#derive_params)
- [Metadata](#metadata)
- [Initial ADVS Set-up](#advs_start)
- [Derive Additional Variables for Anthropometric
  indicators](#derive_vars)
  - [Importance of Age Units using
    `derive_params_growth_age()`](#age-unit-handling)  
- [Derive Additional Parameters for Anthropometric
  indicators](#derive_params)
- [Summarize and Check the dataset against ADSL](#summary)  
- [Remaining ADVS Set-up](#advs_end)

### Metadata

Once the required packages have been loaded, the first step is preparing
the metadata.

``` r
library(admiral)
library(pharmaversesdtm, warn.conflicts = FALSE)
library(admiralpeds)
library(dplyr, warn.conflicts = FALSE)
library(lubridate)
library(rlang)
library(stringr)
```

Here, we have made some default decisions regarding which metadata to
use in the package. But you are free to replace these with any other
source you prefer (as long as you keep the structure of the dataframe
consistent - as expected by our downstream functions). For example, you
might want to use a different age range selection of WHO metadata (such
as including WHO reference data for between ages [5-19
years](https://www.who.int/tools/growth-reference-data-for-5to19-years/indicators))
or the International Obesity Task Force reference data.

The selection of growth reference files we included and used as metadata
for this package are as follows:

- [2000 CDC Growth
  Charts](https://www.cdc.gov/growthcharts/percentile_data_files.htm)
- For BMI only: [2022 CDC Extended BMI-for-age Growth
  Charts](https://www.cdc.gov/growthcharts/extended-bmi.htm)
- [2006 WHO Growth
  Standards](https://www.who.int/toolkits/child-growth-standards/standards) -
  Expanded Tables: Birth to 5 years

#### Reference Files for Parameters by Age

As growth rates and patterns differ by age and sex, reference values
differ by these two characteristics.

For the various measures, we use the WHO reference data for children \<2
years of age (\<730.5 days) and CDC growth charts for children \>=2
years of age (\>=730.5 days). This is in accord with the [CDC
recommendation](https://www.cdc.gov/growthcharts/who_charts.htm). The
reference data for both charts include the LMS parameters, in which L is
the Box-Cox transformation for normality, M is the median, and S is the
coefficient of variation.

So, the first step is combining the metadata for each measure and
ensuring sex and age are shown consistently. We separate WHO and CDC
metadata for weight-based derivations due to (1) the WHO adjustment
(restricted application of the LMS method) and (2) the CDC extended
method for high BMIs.

Additionally, as the CDC growth charts only offer monthly age intervals,
on the advice of a retired CDC expert in this area, we added
interpolation code in our template to have a record for each day of age.
When converting the CDC months into days (30.4375 days in a month), we
rounded to the nearest whole number of days. Relying on the monthly
charts will result in less accurate calculations, particularly for
weight and height values among children who are 2 years of age. If you
would prefer to rely solely on the monthly chart here, then you could
remove the rounding and the call to the
[`derive_interp_records()`](https:/pharmaverse.github.io/admiralpeds/153_assign_admiral_df/dev/reference/derive_interp_records.md)
function.

We do this pre-processing of the metadata using the following code for
BMI as an example:

``` r
who_bmi_for_age_boys <- admiralpeds::who_bmi_for_age_boys
who_bmi_for_age_girls <- admiralpeds::who_bmi_for_age_girls
cdc_bmiage <- admiralpeds::cdc_bmiage

who_bmi_for_age <- who_bmi_for_age_boys %>%
  mutate(SEX = "M") %>%
  bind_rows(who_bmi_for_age_girls %>%
    mutate(SEX = "F")) %>%
  # Keep patients < 2 yrs old
  filter(Day < 730.5) %>%
  rename(AGE = Day) %>%
  # AGEU is added in metadata, required for derive_params_growth_age()
  mutate(AGEU = "DAYS") %>%
  arrange(AGE, SEX)

cdc_bmi_for_age <- cdc_bmiage %>%
  mutate(
    SEX = case_when(
      SEX == 1 ~ "M",
      SEX == 2 ~ "F",
      TRUE ~ NA_character_
    ),
    # Ensure first that Age unit is "DAYS"
    AGE = round(AGE * 30.4375),
    AGEU = "DAYS"
  ) %>%
  # Interpolate the AGE by SEX so that we get CDC metadata by day instead of
  # month in the same way as WHO metadata
  derive_interp_records(
    by_vars = exprs(SEX),
    parameter = "BMI"
  ) %>%
  # Keep patients >= 2 yrs till 20 yrs - Remove duplicates for 730 Days old which
  # must come from WHO metadata only
  filter(AGE >= 730.5 & AGE <= 7305) %>%
  arrange(AGE, SEX)
```

Here is how the first records of the WHO metadata for BMI now look:

Similarly, for the CDC metadata:

For BMI in the CDC metadata, a dispersion parameter (Sigma) is used to
calculate BMI percentiles and z-scores above the sex- and age-specific
95th percentile (P95).

The above example only shows the parameter BMI, but this follows other
parameters like weight and height. We can combine WHO and CDC metadata
for height as a WHO adjustment is unnecessary. Note that the head
circumference parameter metadata comes only from the WHO reference data,
as CDC provides no equivalent for children \> 2 years of age.

#### Reference Files for HEIGHT

WHO for children \<2 yrs old (\< 730.5 days), and CDC for children \>=2
yrs old (\>= 730.5 days)

``` r
who_lgth_ht_for_age_boys <- admiralpeds::who_lgth_ht_for_age_boys
who_lgth_ht_for_age_girls <- admiralpeds::who_lgth_ht_for_age_girls
cdc_htage <- admiralpeds::cdc_htage

height_for_age <- who_lgth_ht_for_age_boys %>%
  mutate(SEX = "M") %>%
  bind_rows(who_lgth_ht_for_age_girls %>%
    mutate(SEX = "F")) %>%
  # Keep patients < 2 yrs old
  filter(Day < 730.5) %>%
  rename(AGE = Day) %>%
  # AGEU is added in metadata, required for derive_params_growth_age()
  mutate(AGEU = "DAYS") %>%
  bind_rows(cdc_htage %>%
    mutate(
      SEX = case_when(
        SEX == 1 ~ "M",
        SEX == 2 ~ "F",
        TRUE ~ NA_character_
      ),
      # Ensure first that Age unit is "DAYS"
      AGE = round(AGE * 30.4375),
      AGEU = "DAYS"
    ) %>%
    # Interpolate the AGE by SEX so that we get CDC metadata by day instead of
    # month in the same way as WHO metadata
    derive_interp_records(
      by_vars = exprs(SEX),
      parameter = "HEIGHT"
    ) %>%
    # Keep patients >= 2 yrs till 20 yrs - Remove duplicates for 730 Days old which
    # must come from WHO metadata only
    filter(AGE >= 730.5 & AGE <= 7305)) %>%
  arrange(AGE, SEX)
```

Here is how the first records of the WHO metadata for HEIGHT now look:

#### Reference Files for Weight by Length/Height

WHO provides additional reference data for weight-for-length (recumbent
length), instead of age. Again, we combined the metadata for sex to
create a single reference file.

There are also weight-by-height files available, but upon advice from a
retired CDC expert in this area, we chose only to include the
weight-for-length files, as once children can stand, BMI by age is a
more appropriate measure to use. However, in our template, we give the
metadata values variable a generic name, `HEIGHT_LENGTH`, so that any
user could equally choose to pass weight-for-height files if preferred.

We do this using the following code:

``` r
who_wt_for_lgth_boys <- admiralpeds::who_wt_for_lgth_boys
who_wt_for_lgth_girls <- admiralpeds::who_wt_for_lgth_girls

who_wt_for_lgth <- who_wt_for_lgth_boys %>%
  mutate(SEX = "M") %>%
  bind_rows(who_wt_for_lgth_girls %>%
    mutate(SEX = "F")) %>%
  mutate(HEIGHT_LENGTHU = "cm") %>%
  rename(HEIGHT_LENGTH = Length)
```

Here is how the metadata now looks for a body length of 65cm:

### Initial ADVS Set-up

The following steps are to read in the source data, merge ADSL
variables, and derive the usual ADVS analysis variables. The
[admiral](https://pharmaverse.github.io/admiral/) [Creating a BDS
Finding ADaM
vignette](https://pharmaverse.github.io/admiral/cran-release/articles/bds_finding.html)
gives detailed guidance on all these steps.

The only difference here would be the parameter level values, which now
include the pediatrics-specific parameters as needed - for example:

| `PARAMCD` | `PARAM`                | `PARAMN` | `PARCAT1`              | `PARCAT1N` |
|-----------|------------------------|----------|------------------------|------------|
| BMISDS    | BMI-for-age z-score    | 9        | Subject Characteristic | 1          |
| BMIPCTL   | BMI-for-age percentile | 10       | Subject Characteristic | 1          |

### Derive Additional Variables for Anthropometric indicators

To compare against the reference files, we need to know each child’s age
and length/height at the time of each vital signs assessment. So, these
need to be first derived as variables in your ADVS.

Remember to ensure that the unit of these matches that of the reference
files metadata you are comparing against, i.e. “days” for age and “cm”
for length/height in our examples here.

#### Derived Variables for Parameters by Age

A variable for current analysis age could be achieved using the
following code (you might first need to derive `BRTHDT` if not already
available in ADSL, including any partial date imputation rules if those
are possible in your study data collection rules):

``` r
# Calculate Current Analysis Age AAGECUR and unit AAGECURU
advs <- advs %>%
  derive_vars_duration(
    new_var = AAGECUR,
    new_var_unit = AAGECURU,
    start_date = BRTHDT,
    end_date = ADT
  )
```

##### Age Unit Handling and Standardization

##### Understanding Age Unit Requirements

The
[`derive_params_growth_age()`](https:/pharmaverse.github.io/admiralpeds/153_assign_admiral_df/dev/reference/derive_params_growth_age.md)
function requires that the age unit in your input data **exactly
matches** the age unit in your metadata. The function does **NOT**
automatically convert between age units.

**Important**: If your data has ages in days but your metadata is in
months (or vice versa), records will not be matched and warnings will be
issued. These unmatched records will be excluded from the output.

##### Common Age Unit Conversion Factors

When standardizing age units, use these conversion factors:

- 1 week = 7 days
- 1 month = 30.4375 days
- 1 year = 365.25 days

##### Method: Manual Age Unit Conversion

If you prefer to manually convert age units in your dataset to match
your metadata, you can use conditional logic. Based on the `advs`
dataset created earlier with the `AAGECUR` (current age) and `AAGECURU`
(current age unit) variables:

``` r
# Example: Convert all ages to days to match metadata
advs <- advs %>%
  mutate(
    AAGECUR_DAYS = case_when(
      toupper(AAGECURU) == "YEARS" ~ AAGECUR * 365.25,
      toupper(AAGECURU) == "MONTHS" ~ AAGECUR * 30.4375,
      toupper(AAGECURU) == "WEEKS" ~ AAGECUR * 7,
      toupper(AAGECURU) == "DAYS" ~ AAGECUR,
      TRUE ~ NA_real_
    ),
    AAGECURU_STD = "DAYS"
  )
```

Here is how these age variables look:

#### Use the standardized age variables

``` r
advs <- advs %>%
  derive_params_growth_age(
    sex = SEX,
    age = AAGECUR_DAYS, # Use standardized age
    age_unit = AAGECURU_STD, # Use standardized unit
    meta_criteria = height_for_age, # Ensure metadata is also in "days"
    parameter = VSTESTCD == "HEIGHT",
    analysis_var = VSSTRESN,
    set_values_to_sds = exprs(
      PARAMCD = "HGTSDS",
      PARAM = "Height-for-age z-score"
    ),
    set_values_to_pctl = exprs(
      PARAMCD = "HGTPCTL",
      PARAM = "Height-for-age percentile"
    )
  )
```

#### Derived Variables for Weight by Length/Height

Similar to the above, a variable for current analysis length/height
could be achieved using the following code:

``` r
# Derive Current HEIGHT/LENGTH at each time point Temporary variable
advs <- advs %>%
  derive_vars_merged(
    dataset_add = advs,
    by_vars = c(get_admiral_option("subject_keys"), exprs(AVISIT)),
    filter_add = PARAMCD == "HEIGHT" & toupper(VSSTRESU) == "CM",
    new_vars = exprs(HGTTMP = AVAL, HGTTMPU = VSSTRESU)
  )
```

### Derive Additional Parameters for Anthropometric indicators

Now, we get to the most important section, which shows how to create new
records for each derived pediatrics parameter. Only specific examples
are included here, but you’ll find more parameters in the example
template script referenced at the bottom of this vignette.

#### Derived Parameters by Age

Parameters for BMI-for-age z-scores and percentiles could be achieved
using the
[`derive_params_growth_age()`](https:/pharmaverse.github.io/admiralpeds/153_assign_admiral_df/dev/reference/derive_params_growth_age.md)
function as follows:

``` r
## Derive Anthropometric indicators (Z-Scores/Percentiles-for-Age) based on Standard Growth Charts
## For BMI by Age
advs <- advs %>%
  slice_derivation(
    derivation = derive_params_growth_age,
    args = params(
      sex = SEX,
      age = AAGECUR,
      age_unit = AAGECURU,
      parameter = VSTESTCD == "BMI",
      analysis_var = AVAL,
      set_values_to_sds = exprs(
        PARAMCD = "BMISDS",
        PARAM = "BMI-for-age z-score"
      ),
      set_values_to_pctl = exprs(
        PARAMCD = "BMIPCTL",
        PARAM = "BMI-for-age percentile"
      )
    ),
    derivation_slice(
      filter = AAGECUR < 730.5,
      args = params(
        who_correction = TRUE,
        meta_criteria = who_bmi_for_age
      )
    ),
    derivation_slice(
      filter = AAGECUR >= 730.5,
      args = params(
        bmi_cdc_correction = TRUE,
        meta_criteria = cdc_bmi_for_age
      )
    )
  )
```

If only a z-score or percentile were needed, you leave out one of the
`set_values_to_` arguments.

Once again, it is essential to remember the importance of the metadata
being supplied to the above function via the `meta_criteria` argument.
Our default case from this package uses WHO reference data for children
\< 2 years of age and CDC reference data for children \>= 2 years of
age. As the user, you can use other (e.g., International Obesity Task
Force) reference data files created with the LMS method.

For BMI only, you’ll notice from the code above that we have set
`bmi_cdc_correction = TRUE`. This is because we used the CDC extended
percentiles (\> 95th percentile) to monitor high BMI values here. If you
left this argument as default `FALSE` value, only the 2000 CDC Growth
Chart for BMI would be used from the CDC metadata. In 2022, the CDC
released extended percentiles (and z-scores) for BMIs \> 95th percentile
because the original CDC method did not accurately characterize very
high BMIs.

For all weight-based parameters (including BMI), you’ll also see in the
code above that we have set `who_correction = TRUE`. This comes from the
[WHO Child Growth Standards
Guidelines](https://www.who.int/publications/i/item/924154693X) (pages
301-304). This correction is made because the WHO used the LMS method
only for weight-based measures for which the calculated z-scores were
between -3 and +3; this correction allows for the calculation of more
extreme z-scores. If you are not using the WHO metadata (or WHO metadata
for length or head circumference), you could leave
`who_correction = FALSE`, and only the usual LMS method would be
applied. WHO recommends using this correction for all parameters that
involve weight (including BMI).

Here is how these newly derived parameters look:

For height parameters by age, it should be noted that the WHO growth
chart we use for children \<2 years of age refers to body length,
whereas the CDC growth chart for children \>=2 years of age refers to
height. This is explained thoroughly in the next section.

#### Derived Weight by Length/Height

The following code is for Weight by Length/Height z-score and percentile
for children \< 2 years of age, which assumes the “HEIGHT” parameter is
always collected as recumbent length.

You’ll notice the
[`derive_params_growth_height()`](https:/pharmaverse.github.io/admiralpeds/153_assign_admiral_df/dev/reference/derive_params_growth_height.md)
function used is very similar to that used above, but now passing in
height or length instead of age.

``` r
advs <- advs %>%
  restrict_derivation(
    derivation = derive_params_growth_height,
    args = params(
      sex = SEX,
      height = HGTTMP,
      height_unit = HGTTMPU,
      meta_criteria = who_wt_for_lgth,
      parameter = VSTESTCD == "WEIGHT",
      analysis_var = AVAL,
      who_correction = TRUE,
      set_values_to_sds = exprs(
        PARAMCD = "WGTHSDS",
        PARAM = "Weight-for-length/height Z-Score"
      ),
      set_values_to_pctl = exprs(
        PARAMCD = "WGTHPCTL",
        PARAM = "Weight-for-length/height Percentile"
      )
    ),
    filter = AAGECUR < 730.5
  )
```

We consulted with a pediatrician with extensive experience working with
length and height data, who advised that analysts rarely know whether
standing height or recumbent length was measured. It depends mainly on
the age at which the child can stand (on average, two years) and the
preference of the measurer.

If you have strict CRF (case report form) guidelines that standing
height (rather than body length) was measured, you could add 0.7 cm to
these values to approximate the child’s body length.

### Summarize and Check the dataset against ADSL

As the dataset is now nearly complete, this is a good point to check it
against `ADSL`. Tagging it with its name and key variables using
[`admiral_df()`](https:/pharmaverse.github.io/admiral/cran-release/reference/admiral_df.html)
allows [`summary()`](https://rdrr.io/r/base/summary.html) to verify that
there is one record per key. Passing `ADSL` also shows how many subjects
from this dataset have Pediatric Analysis data and whether any subjects
are missing from `ADSL`.

``` r
advs <- admiral_df(
  advs,
  dataset_name = "ADVS",
  dataset_keys = exprs(STUDYID, USUBJID, PARAMCD, AVISIT, ADT, VISITNUM, ATPTN)
)

summary(advs, adsl = adsl)
#> ── ADVS: BDS summary ───────────────────────────────────────────────────────────
#> Subjects (USUBJID): 1
#> Observations: 32 | Variables: 48
#> ✔ Structure: one record per STUDYID, USUBJID, PARAMCD, AVISIT, ADT, VISITNUM,
#>   ATPTN
#> 8 numeric parameters (AVAL):
#>   PARAMCD  records  subjects  visits  missing      min  median     max
#>   BMI            4         1       4        0    16.23   16.62   16.89
#>   BMIPCTL        4         1       4        0    49.38   57.57   64.79
#>   BMISDS         4         1       4        0  -0.0155  0.1915  0.3797
#>   HDCIRC         4         1       4        0    48.34   48.92   49.56
#>   HEIGHT         4         1       4        0    87.65    88.5   89.23
#>   HGTPCTL        4         1       4        0      100     100     100
#>   HGTSDS         4         1       4        0    13.37   13.38   13.41
#>   WEIGHT         4         1       4        0    12.47   13.02   13.45
#> Analysis visits (AVISIT): Screening 1, Baseline, Week 2, Week 4
#> ✔ Checks passed: every parameter has AVAL or AVALC populated
#> Subjects with records out of ADSL: 1 of 5 (20.0%)
#> Subjects with records per arm (TRT01A): Placebo: 1 of 2 | Xanomeline High Dose:
#> 0 of 2 | Xanomeline Low Dose: 0 of 1
#> ✔ Checks passed: all subjects with records are in ADSL
```

### Remaining ADVS Set-up

The [admiral](https://pharmaverse.github.io/admiral/) [Creating a BDS
Finding ADaM
vignette](https://pharmaverse.github.io/admiral/cran-release/articles/bds_finding.html)
covers all remaining steps, such as merging the parameter-level values,
variables, and analysis flags.

## Example Scripts

| ADaM   | Sourcing Command                                            |
|--------|-------------------------------------------------------------|
| `ADVS` | `admiral::use_ad_template("ADVS", package = "admiralpeds")` |
