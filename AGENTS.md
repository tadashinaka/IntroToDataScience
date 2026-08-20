# AGENTS.md

## Cursor Cloud specific instructions

This repository is an educational **R data-science tutorial** (the "Introduction to Data Science with R" series on the Titanic dataset). It is not an application or service — there is no web server, database, build system, lint config, or test suite. "Running" the project means executing the standalone R scripts in an R interpreter.

### Services

There are no long-running services. Nothing needs to be started in `start`/`terminals`, and there are no ports to expose.

### How to run

- Scripts must be run from the repository root so the relative `read.csv("train.csv")` / `read.csv("test.csv")` paths resolve. The data files `train.csv` and `test.csv` are committed, so no download step is needed.
- Run a script end-to-end with `Rscript`, e.g. `Rscript TitanicDataAnalysis_Video1.R` (data exploration + plots) or `Rscript TitanicDataAnalysis_Video4.R` (trains random forests). `TitanicDataAnalysis_Video7.R` writes Kaggle submission CSVs (e.g. `RF_SUB_*.csv`, `RPART_SUB_*.csv`).
- The scripts were written for **interactive** use in RStudio (many auto-print `ggplot2` plots and inspect data frames). They still run fine non-interactively via `Rscript`; when run that way, any auto-printed plots are written to a `Rplots.pdf` file in the working directory rather than shown on screen. That stray `Rplots.pdf` is a byproduct, not a tracked artifact — delete it before committing.
- The CSV headers are lowercase (`survived`, `pclass`, `name`, ...), which matches the column names used throughout the scripts. Do not swap in a capitalized-header Kaggle CSV, or the scripts will break.

### Lint / test / build

None are configured (no `.lintr`, no `testthat/`, no `Makefile`, no CI). Do not expect these commands to exist.

### Dependencies

Required CRAN packages (declared via `library()` calls, no manifest file exists): `ggplot2`, `stringr`, `randomForest`, `caret`, `doSNOW`, `rpart`, `rpart.plot`, `infotheo`, `Rtsne`. These plus R itself are already installed in the base environment/snapshot; the startup update script only reinstalls any that are missing. Packages are installed as precompiled binaries from the Posit Public Package Manager (P3M) noble binary repo, which is much faster than compiling from CRAN source.
