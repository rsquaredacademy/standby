
<!-- README.md is generated from README.Rmd. Please edit that file -->

# standby

<!-- badges: start -->

[![CRAN
status](https://www.r-pkg.org/badges/version/standby)](https://CRAN.R-project.org/package=standby)
[![R-CMD-check](https://github.com/rsquaredacademy/standby/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/rsquaredacademy/standby/actions/workflows/R-CMD-check.yaml)
[![Codecov test
coverage](https://codecov.io/gh/rsquaredacademy/standby/branch/develop/graph/badge.svg)](https://app.codecov.io/gh/rsquaredacademy/standby?branch=develop)
<!-- badges: end -->

standby helps analysts who build Shiny apps add loading screens,
notifications, alerts and tooltips without writing JavaScript.

## Installation

``` r
# Release version from CRAN
install.packages("standby")

# Development version from GitHub
# install.packages("pak")
pak::pak("rsquaredacademy/standby")
```

## Quick example

The examples use a simulated chain of five stores. `revenue` is the
money taken from sales, in pounds, and `orders` is the number of
purchases.

``` r
set.seed(2026)
sales <- data.frame(
  store = c("Northgate", "Riverside", "Harbourside", "Elm Park", "Old Mill"),
  revenue = round(runif(5, 40, 120)) * 1000,
  orders = as.integer(round(runif(5, 300, 900)))
)
sales
#>         store revenue orders
#> 1   Northgate   96000    315
#> 2   Riverside   85000    580
#> 3 Harbourside   51000    817
#> 4    Elm Park   63000    452
#> 5    Old Mill   84000    648
```

The five stores report 379,000 in revenue together; Northgate leads with
96,000.

The snippets assume `library(shiny)` and `library(standby)`. Each
feature uses the same pattern. Add its `use*()` function to the UI, then
call its function in the server or wrap an output.

### Show a loading spinner

How do I tell users the sales table is still loading?

``` r
# UI
useSpinkit()
spinkit(tableOutput("sales"), type = "plane", color = "#2563eb")

# Server
output$sales <- renderTable({
  Sys.sleep(3)  # a slow sales query
  sales
})
```

While the query runs, the table area shows a spinning blue plane, then
the rows appear.

standby offers four other loader families, or styles of animation: Three
Dots, VizLoad, Spinners and Loaders.

### Confirm a refresh or report a failure

How do I confirm a refresh, or report a failed store feed?

``` r
# UI
useNotify()
actionButton("refresh", "Refresh data")
actionButton("down", "Feed down")

# Server
observeEvent(input$refresh, {
  notify("Data refreshed", "Sales are up to date.", type = "success")
})
observeEvent(input$down, {
  notify("Refresh failed", "Could not reach the store feed.", type = "error")
})
```

A green toast (a short message at the top right) confirms the refresh; a
red toast reports the failed feed.

### Explain a key figure with a tooltip

How do I explain what a number on the dashboard means?

``` r
# UI
useMicroTip()
div(id = "kpi", textOutput("total", inline = TRUE))

# Server
output$total <- renderText(
  paste("Revenue:", format(sum(sales$revenue), big.mark = ","))
)
microTip(id = "kpi", tip = "Total revenue across all stores", position = "bottom")
```

Hovering the revenue figure shows a short note below it: the total
across all five stores.

### Warn about a destructive action

How do I tell a user that clearing the table cannot be undone?

``` r
# UI
useBootBox()
actionButton("clear", "Clear sales")

# Server
observeEvent(input$clear, {
  bootBox("Clear sales?", "This removes the current sales table. It cannot be undone.")
})
```

A pop-up dialog shows the message, and the user closes it with the close
button.

## Learn more

- [Documentation site](https://standby.rsquaredacademy.com)
- Vignettes:
  - [Loading
    Screens](https://standby.rsquaredacademy.com/articles/standby.html)
  - [Alerts and
    Notifications](https://standby.rsquaredacademy.com/articles/buzz.html)
- [NEWS](https://standby.rsquaredacademy.com/news/index.html)

## Getting help and contributing

**Help:** open an
[issue](https://github.com/rsquaredacademy/standby/issues) with a
minimal reproducible example, built with
[reprex](https://reprex.tidyverse.org/).

**Contributing:** read the [contributing
guide](https://github.com/rsquaredacademy/standby/blob/develop/.github/CONTRIBUTING.md).

**Code of Conduct:** Please note that the standby project is released
with a [Contributor Code of
Conduct](https://standby.rsquaredacademy.com/CODE_OF_CONDUCT.html). By
contributing to this project, you agree to abide by its terms.

**Citation:** run `citation("standby")`. The [authors
page](https://standby.rsquaredacademy.com/authors.html) lists the
package authors.

<div data-rsa-signup="" data-site="standby.rsquaredacademy.com"
data-privacy-url="https://www.rsquaredacademy.com/privacy-policy.html">

</div>
