# Time-Series Window Functions

**R · dplyr · FRED · Data validation**

## Overview
Compare daily CAD, MXN and CNY exchange rates per USD with year-to-date and six-observation averages.

## Analytical workflow
Download three FRED series for 2022-01-01 through 2026-09-11; combine and validate dates, positive values and unique currency-date keys; group by currency and year for cumulative means and by currency for lag-based moving averages.

## Project files
- [Data 607 Week 3B Code Base.Rmd](Data%20607%20Week%203B%20Code%20Base.Rmd) — analysis source.
- See the repository for accompanying rendered reports and any included source data.

## Reproduce
Install dplyr, knitr, ggplot2 and tidyr; render in RStudio with internet access.

## Limitations
Six reported observations are not necessarily six calendar days.

*Academic project — DATA 607, CUNY School of Professional Studies.*
