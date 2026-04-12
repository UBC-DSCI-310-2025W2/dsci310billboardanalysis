# R Package: dsci310group17billboardanalysis
[![R-CMD-check](https://github.com/UBC-DSCI-310-2025W2/dsci310billboardanalysis/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/UBC-DSCI-310-2025W2/YOUR-REPO-NAME/actions/workflows/R-CMD-check.yaml)

### An R package for preprocessing and analyzing Billboard Hot 100 Data.

## Contributors/Authors and Attributions 

- May Eindra Tet Toe (University of British Columbia)
- Anastasia Tountas (University of British Columbia)
- Tran Anh Thu Phung (University of British Columbia)
- Harry Nguyen (University of British Columbia)

## Summary 

This repository contains the package dsci310billboardanalysis with key functions 
for loading, preprocessing, and analyzing data from the Billboard Hot 100 music rankings. 
This package is designed for use with the DSCI 310 Project: 
[Predicting Billboard #1 Hits](https://github.com/UBC-DSCI-310-2025W2/dsci-310-group-17). 
At a high level, the package contains functions that assist in each part of the project.

| Function    | Purpose |
|-------------|---------|
| load_data   | Reads project data from URL or CSV   |
| compute_summary_stats   | Computes summary stats before EDA and analysis   |
| clean_and_join_billboard       | Reads, cleans, and joins billboard data   |
| extract_genre_levels    | Extracts the genre labels from the data |
| one_hot_encode_genre_with_levels | Performs one-hot encoding transformation on  fixed genre levels |
| preprocess_billboard_split | Splits data into train and test sets |
| log_transform_columns | Performs log transformation on data columns |
| one_hot_encode_genre | Performs one  hot encoding on genre levels |
| simplify_key_column | Simplifies the key column into 3 levels |
| extract_top_coefficients | Extracts the top regression coefficients from a regression model |

## Package Ecosystem

This package draws on several existing functions listed in the `DESCRIPTION` file. 
Notable existing packages that this project originate from the tidyverse ecosystem. These include: `dplyr`, 
`readr`, `stringr`, `tibble`, and `tidyr`. Our function differs from this ecosystem through the
integration of functions `caret` and `stats` for modelling, and `broom` for tidy model output analysis. 
The integration of all these components, and the use cases of all of our functions, makes our 
package very specific and intended for use within the [Billboard Hot 100 Project](https://github.com/UBC-DSCI-310-2025W2/dsci-310-group-17). 

## Repository Structure

```bash
dsci310billboardanalysis/
├── R/                # Contains scripts with packaged functions
├── man/              # Documentation files
├── DESCRIPTION       # Package metadata
├── tests/            # Unit tests for package functions
└── README.md         # Project overview
```

## Installation Instructions
Install the package in the R console using: 

```r
install.packages("devtools") #run if devtools is not yet installed
devtools::install_github("UBC-DSCI-310-2025W2/dsci310billboardanalysis")
```

## Usage 
In the desired script, load the library using: 

```r
library(dsci310billboardanalysis)
```

Example workflow (only using first 3 functions): 

```r
data<- load_data("<URL>")
clean_data<- clean_and_join_billboard(data)
summary_stats<-compute_summary_stats(clean_data)
```

For help and details on function use, type the following command into the R Console:

```r
?<function_name>
```
## Getting Help and Contributing

Contributions to this package are welcome. For usage questions, general inquiries or to make a contribution
to this repository, [open a GitHub issue](https://github.com/UBC-DSCI-310-2025W2/dsci310billboardanalysis/issues)
See `CONTRIBUTING.md` for details.

## License
The software code in this project is licensed under the MIT License.  
See `LICENSE.md` for details.
