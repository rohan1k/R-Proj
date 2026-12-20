# R-Proj

R analytics coursework from my MS at SLU. This repository contains an RStudio project and an R Markdown notebook of Bayesian probability exercises.

## Contents

| File | Description |
| --- | --- |
| `Bayes-Rules.Rmd` | R Markdown notebook titled "Bayes' Rules" with worked exercises on conditional probability and Bayesian updating. |
| `Simulation.Rproj` | RStudio project file for opening this repository in RStudio. |
| `.gitignore` | Git ignore rules for common R and RStudio files, including history, session data, knitr cache, and `.Rproj.user`. |
| `README.md` | This file. |

## Bayes' Rules notebook

`Bayes-Rules.Rmd` is an R Markdown document (`output: html_document`) dated 2024-06-10. It covers two exercises.

### Exercise 2.8 (Flight delays)

Conditional probability calculations for morning, afternoon, and evening flights and delays, including:

- The probability that a flight is delayed given that it is a morning flight
- The probability that a flight is a morning flight given that it is not delayed

### Exercise 2.14 (Late Bus)

A discrete Bayesian update for the probability that a bus is late:

- A prior distribution built from 20 commuter survey responses
- A binomial likelihood for observing 3 late buses in 13 days
- The posterior distribution after applying Bayes' theorem
- A comparison of the prior and posterior distributions, shown with `knitr::kable`

The notebook also includes the default R Markdown starter sections: a `cars` summary and a `pressure` plot.

## Opening the project

1. Install [R](https://www.r-project.org/) and [RStudio](https://posit.co/download/rstudio-desktop/).
2. Clone this repository.
3. Open `Simulation.Rproj` in RStudio.

The project file uses RStudio defaults, including UTF-8 encoding, spaces for tabs, Sweave, and pdfLaTeX.

## Rendering the notebook

In RStudio, open `Bayes-Rules.Rmd` and click **Knit** to produce an HTML document.

From an R session in the repository root:

```r
install.packages("rmarkdown")
rmarkdown::render("Bayes-Rules.Rmd")
```

Knitting uses `knitr` and `rmarkdown`. The exercise chunks use base R (`dbinom`) and `knitr::kable` for tables.
