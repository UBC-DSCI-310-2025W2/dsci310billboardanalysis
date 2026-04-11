# Contributing to dsci310billboardanalysis

This outlines how to propose a change to dsci310billboardanalysis.

## How to contribute
We welcome all contributions to this project!

If you notice a bug or have a feature request, please [open an issue](https://github.com/UBC-DSCI-310-2025W2/dsci310billboardanalysis/issues).

If you'd like to contribute a feature or bug fix:

1. Fork the repository (or create a branch if you are a collaborator).
2. Make changes with clear commit messages.
3. Open a pull request describing what you changed and why.

All changes should be made on a separate branch (not directly on `main`).

We aim to review pull requests within 7 days.

### Pull request process

*   Fork the package and clone onto your computer. If you haven't done this before, we recommend using `usethis::create_from_github("UBC-DSCI-310-2025W2/dsci310billboardanalysis", fork = TRUE)`.

*   Install all development dependencies with `devtools::install_dev_deps()`, and then make sure the package passes R CMD check by running `devtools::check()`. 
    If R CMD check doesn't pass cleanly, it's a good idea to ask for help before continuing. 
*   Create a Git branch for your pull request (PR). We recommend using `usethis::pr_init("brief-description-of-change")`, or creating a branch manually and opening a PR on GitHub.

*   Make your changes, commit to git, and then create a PR by running `usethis::pr_push()`, and following the prompts in your browser.
    The title of your PR should briefly describe the change.
    The body of your PR should contain `Fixes #issue-number`.

### Code style

*  We use [roxygen2](https://cran.r-project.org/package=roxygen2), with [Markdown syntax](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd-formatting.html), for documentation.  

*  We use [testthat](https://cran.r-project.org/package=testthat) for unit tests. 
   Contributions with test cases included are easier to accept.  

## Code of Conduct

Please note that the dsci310billboardanalysis project is released with a
[Contributor Code of Conduct](CODE_OF_CONDUCT.md). By contributing to this
project you agree to abide by its terms.
