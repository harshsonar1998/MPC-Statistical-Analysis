# MPC Statistical Programmer R Challenge: Indoor-Air Monocarbenzine & Blood Monocarbenzine

**Author:** Harsh Sonar  
**Submitted to:** ISRDI, Minnesota Population Center

## About

This project investigates the relationship between indoor-air monocarbenzine (MC) concentration at the household level and blood MC concentration at the participant level. Because multiple participants are nested within households that share a single air measurement, a **linear mixed-effects model** with a random intercept for household is used as the primary analytic approach.

## Key Findings

- No statistically significant association was found between indoor-air MC and blood MC concentration, before or after covariate adjustment.
- The intraclass correlation was essentially zero — blood MC values did not cluster meaningfully within households once exposure was included.
- OLS robustness checks confirmed the mixed-model results.

## Repository Structure

```
├── README.md
├── MPC_MC_Analysis.Rmd          # Full reproducible analysis (R Markdown)
├── MPC_MC_Analysis.pdf          # Rendered PDF report
├── MPC Statistical Programmer R Challenge.pdf  # Original challenge prompt
├── household_sample.csv         # Household-level data (air MC, temp, area, year, housing type)
├── household_members.csv        # Crosswalk linking participants to households
└── individual_sample.csv        # Participant-level data (blood MC, age, gender, weight, race, asthma)
```

## Datasets

| File | Level | Records | Key Variables |
|---|---|---|---|
| `household_sample.csv` | Household | ~500 | `HHID`, `mc_ppb`, `temp`, `htype`, `area`, `year` |
| `individual_sample.csv` | Participant | ~2,500 | `PID`, `Blood_MC`, `Age`, `Gender`, `Weight`, `Race`, `Asthma` |
| `household_members.csv` | Crosswalk | ~2,500 | `HHID` ↔ `PID` |

## Methods

1. **Data linkage** — Three source files joined via inner joins on household and participant IDs (with ID format reconciliation).
2. **Descriptive statistics** — Household-level summaries weighted by unique households; participant-level summaries over all individuals.
3. **Mixed-effects regression** — Unadjusted and adjusted (age, gender, weight, race, asthma) linear mixed-effects models using `lme4` / `lmerTest`.
4. **Robustness check** — Ordinary least squares to confirm negligible clustering effect.

## How to Reproduce

1. Clone this repository.
2. Open `MPC_MC_Analysis.Rmd` in RStudio.
3. Install required packages:
   ```r
   install.packages(c("dplyr", "tidyr", "lme4", "lmerTest", "knitr"))
   ```
4. Update the `setwd()` path in the Import section to your local directory.
5. Knit to PDF or HTML.

## Tools & Packages

- **R** (≥ 4.0)
- `dplyr`, `tidyr` — data wrangling
- `lme4`, `lmerTest` — mixed-effects models
- `knitr` — report generation
