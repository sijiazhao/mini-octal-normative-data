# Mini-OCTAL normative data

*Version 1, released 23 December 2026.*

Age-adjusted normative data for Mini-OCTAL, the short online cognitive assessment of the OCTAL project (University of Oxford).

These data are shared publicly for Mini-OCTAL licensees, who can use them to compute age-corrected performance on each task metric. More data will be released as the project rolls out. Any use of them must give the full citation below. See `LICENSE`.

## About this version

- **English only.** Performance may differ by language and region, so these norms apply only to people tested in English. Norms for other languages will be released separately.
- **May differ from the cited paper.** These norms can differ from those reported in the methods paper, partly because they draw on different data: this English version leaves out the participants tested in other languages.
- **Data up to 30 November 2026.** This version uses sessions collected from 15 June 2024 to 30 November 2026, the latest date for which data were included. It is not updated daily, and sessions after that date are not in it.
- **Many projects are not yet included.** Mini-OCTAL is being used in many projects, in other countries, clinics and languages, whose data have not yet been brought together. None of those data are in this version. Later versions will add them as the project rolls out.

## The file

`MiniOctal_MetricsByAge.csv`: one row per year of age from 18 to 89, with the distribution of each key Mini-OCTAL metric among healthy adults of that age.

- **Reference sample:** 726 healthy adults aged 18 to 89, all tested in English.
- **Age weighting:** each row uses the healthy adults closest in age, weighted by how close their age is (a Gaussian kernel, standard deviation 2.5 years, widened where data are sparse).
  - `age_window_from`, `age_window_to`: the age range that holds 95% of the weight.
  - `n`: the number of healthy adults in that range.
  - `effective_n`: the weighted equivalent, rounded to a whole number. People further from the target age count less, so the row carries the information of about this many people of exactly that age.
- **For each metric, on its raw scale:** `_mean`, `_sd`, and the percentiles `_p2`, `_p5`, `_p10`, `_p16`, `_p25`, `_p50`, `_p75`, `_p84`, `_p90`, `_p95`, `_p98`.
- **Also for each metric:** `_scored_mean` and `_scored_sd`, the mean and SD after the transform and sign used for z-scores (see below).

| Metric | What it measures | Better is | Transform for z-scores |
|---|---|---|---|
| `dsst_nCorrect` | Digit symbol substitution (DSST): number of correct matches in one minute | higher | none |
| `srt_median` | Simple reaction time (SRT): median reaction time (ms) | lower | −ln(x) |
| `ois_corrRate_immediate` | Object-in-scene memory (OIS): identification accuracy, immediate (proportion, 0 to 1) | higher | none |
| `ois_locErr_immediate` | OIS: location error, immediate (% of the scene's side) | lower | −ln(1 + x) |
| `ois_corrRate_delayed` | OIS: identification accuracy, delayed (proportion, 0 to 1) | higher | none |
| `ois_locErr_delayed` | OIS: location error, delayed (% of the scene's side) | lower | −ln(1 + x) |
| `tangram_delayed_RelativeAccuracy` | Tangram: relative accuracy of the three pieces rebuilt from memory, delayed (0 to 100) | higher | none |
| `number_rt` | DSST digit-only block: median response time (ms) | lower | −ln(x) |

## How to use it

**Percentiles (recommended for individual people).** Take the row for the person's age, rounded to the nearest year, and find where their score falls among that row's percentiles. For metrics where lower is better, the 2nd percentile is the best score, so use 100 minus the percentile to keep "low = impaired". Several metrics bunch at the best end of the range in healthy adults (for example OIS identification accuracy, immediate, and Tangram), so z-scores misstate how unusual a score is. Percentiles do not.

**z-scores (for group analyses and composites).** Transform the raw score as in the table, then z = (scored value − `_scored_mean`) / `_scored_sd` at the person's age. Higher z is better on every metric.

**Ages.** The table covers ages 18 to 89, the age of the oldest healthy adult in the reference sample. Few healthy adults are over 85, so the rows from 85 up draw mostly on people in their 70s and early 80s (see `age_window_from`). Interpret them with care, and do not use the table for people over 89.

## Citation (required)

Zhao, S. et al. Towards dementia screening beyond the clinic with a brief patient-centred digital cognitive assessment. Preprint.

## Contact

Dr Sijia Zhao, Department of Experimental Psychology, University of Oxford: sijia.zhao@psy.ox.ac.uk
