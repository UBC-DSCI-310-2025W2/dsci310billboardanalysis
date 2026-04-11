# dsci-310-group-17-billboardanalysis
[![R-CMD-check](https://github.com/UBC-DSCI-310-2025W2/dsci310billboardanalysis/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/UBC-DSCI-310-2025W2/YOUR-REPO-NAME/actions/workflows/R-CMD-check.yaml)

## Contributors/Authors and Attributions 

- May Eindra Tet Toe (University of British Columbia)
- Anastasia Tountas (University of British Columbia)
- Tran Anh Thu Phung (University of British Columbia)
- Harry Nguyen (University of British Columbia)

## Summary 

This repository contains the package dsci310billboard analysis with key functions 
for loading, preprocessing, and analyzing data from the Billboard Hot 100 music rankings. 
This package is designed for use with the DSCI 310 Project: 
[Predicting Billboard #1 Hits](https://github.com/UBC-DSCI-310-2025W2/dsci-310-group-17). 
At a high level, the package contains functions that assist in each part of the project.

| Function    | Purpose |
|-------------|---------|
| load_data   | Reads project data from URL.   |
| compute_summary_stats   | Computes summary stats before EDA and analysis.   |
| extract_top_coefficients     | Extracts the top regression coefficients from a regression model   |
| clean_and_join_billboard       | add function use   |

# Package Ecosystem

This package draws on several existing functions listed in the `DESCRIPTION` file. 
Notable existing packages that this project originate from the tidyverse ecosystem. These include: `dyplr`, 
`readr`, `stringr`, `tibble`, and `tidyr`. Our function differs from this ecosystem through the
integration of functions `caret` and `stats` for modelling, and `broom` for tidy model output analysis. 
The integration of all these components, makes our function very specific and intended for use 
within the Billboard Hot 100 Project. 

## Repository Strucutre

## Installation Instructions

## Useage 


For help and detailing function use, type the following command into the Console in R:

```bash
?function_name
```
## Getting Help and Contributing

Contributions to this package are welcome. For usage questions, general inquiries or to make a contribution
to this repository, [open a GitHub issue](https://github.com/UBC-DSCI-310-2025W2/dsci310billboardanalysis/issues)
See `CONTRIBUTING.md` for details.

## Lisence
The software code in this project is licensed under the MIT License.  
See `LICENSE.md` for details.
