# ADA final project

## Project overview
This cross-sectional ecological study examines associations between child poverty, child uninsurance, rurality and pediatric asthma-related emergency department (ED) visit rates across California counties. It was inspired by my summer practicum with AAIR and interest in potential expansion into California.

## Data sources
- California Department of Public Health (2023): pediatric asthma ED visit rates.
- American Community Survey (2024 five-year estimates): child poverty and uninsurance.
- USDA Rural–Urban Continuum Codes (2023): metropolitan status.

The supplied merged county-level dataset contains 56 of 58 counties; Mono and Sierra were excluded because of missing outcome data. No individual patient records are included. The script starts from the cleaned dataset, not the original source files.

## Main variables
- `rate`: pediatric asthma ED visit rate per 10,000 in the reported pediatric age group.
- `child_poverty_pct`: percentage of children living below poverty.
- `children_under19_uninsured_pct`: percentage of children under 19 without insurance.
- `nonmetro`: 0 = metropolitan (reference), 1 = nonmetropolitan.
- `FIPS`: county identifier.

## Files and reproduction
- `California_county_data.csv`: cleaned analytic dataset.
- `ADA_final_project.R`: descriptive statistics, Welch t-test, crude and adjusted linear regression, 95% confidence intervals, diagnostic checks, plots and sensitivity analysis excluding Alpine County.

Open RStudio, set the working directory to the folder containing both files, and run `source("ADA_final_project.R")`. The script uses base R only; no additional packages are required. The intended replication environment is R 4.5.2. The script prints the actual R version when executed. R execution has not yet been independently confirmed.

## Limitations
County-level associations cannot establish individual-level associations or causality. Spatial dependence was not formally assessed. Alpine has a recorded zero rate; its original source record has not been independently verified. Source periods and age definitions differ. Verify source metadata and redistribution permissions before public sharing.
