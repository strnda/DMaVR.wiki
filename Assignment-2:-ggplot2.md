# `ggplot2` assignment — precipitation data

## Overview

In this project, you will work with the dataset:

`prec_data.rds`

Your task is to analyse the dataset visually using **R**, **`ggplot2`**, and the logic of the **Grammar of Graphics**.

This assignment is based on the same precipitation dataset and on the plotting ideas used in class: mapping variables inside `aes()`, choosing suitable geoms, faceting, scales, themes, and reshaping data when needed. In the class materials, we already worked with `ggplot()`, `geom_line()`, `geom_point()`, `geom_boxplot()`, `stat_ecdf()`, `facet_grid()`, scale functions, and reshaping with `melt()` before plotting.

Your submission must be **one file only**:

- either a **commented R script** (`.R`),
- or a **Quarto document** (`.qmd`).

---

## Main goal

Using the same dataset, create a **visual analysis** that answers this question:

> How can the precipitation dataset be explored with `ggplot2` so that important temporal patterns, differences among stations, differences among elements, and suspicious data-quality problems become visible?

This is **not** a “make a few default plots” exercise.

You are expected to:

- think carefully about what each plot should show,
- choose mappings and geoms deliberately,
- justify your design decisions,
- and explain what each visualisation reveals that would be hard to see from tables alone.

---

## Required packages

You must use:

- `ggplot2`
- `data.table`

You may also use:

- `scales`
- `patchwork` or `cowplot`
- `lubridate`

If you use extra packages, keep them reasonable and clearly justified.

---

## What we did in class

In class, we worked in a style like this:

- reading `.rds` data,
- converting to `data.table`,
- creating rolling or aggregated variables,
- reshaping with `melt()`,
- plotting with `ggplot()`,
- using `aes()` for mappings,
- choosing geoms,
- using `facet_grid()`,
- and adjusting scales and themes. fileciteturn0file0L1-L88 fileciteturn0file1L1-L24

Use the **same spirit and similar code style** in this project.

---

## Naming and code standards

Use naming that stays close to what we used in class.

### Object names

Use short and readable names such as:

- `dta` for the raw object from `readRDS()`
- `dta_t` for the `data.table`
- `dt` for helper tables
- `dta_m` for reshaped long data
- `st_sel` for selected stations
- `el_sel` for selected elements
- `p1`, `p2`, `p3`, ... for plots

Do **not** create very long object names unless necessary.

### Function style

Use function calls in the same style as in class, for example:

- `readRDS(file = "prec_data.rds")`
- `as.data.table(x = dta)`
- `mean(x = VALUE)`
- `month(x = DT)`
- `ggplot(data = dta_t, mapping = aes(x = DT, y = VALUE))`

### Comments

Write short comments like:

- `## load data`
- `## select stations`
- `## reshape for plotting`
- `## daily totals`
- `## final comparison plot`

### Plot style

Your code should make it clear that you understand these Grammar of Graphics ideas:

- data
- mapping
- geom
- statistic
- facet
- scale
- coordinate system
- theme

You do **not** need to define these formally, but your code and comments must show that you know how they work.

---

## Important difficulty requirement

This is an **advanced interpretation assignment**.

To receive full credit, your work must include **your own choices** and **your own reasoning**.

That means:

- you must not use only the first 5 stations or all stations by default,
- you must define and justify your own station selection rule,
- you must explain why each plot is needed,
- you must explain why your chosen mappings and scales are appropriate,
- and you must identify at least **two places** where a “standard default plot” would be misleading.

A submission with many plots but little reasoning will not receive a high mark.

---

## Required sections

Your script or Quarto file must contain these sections:

1. Load data
2. Convert to `data.table`
3. Basic inspection for plotting
4. Data preparation for visualisation
5. Station selection strategy
6. Temporal plots
7. Distribution plots
8. Quality and suspicious-data plots
9. Element comparison plots
10. Faceting and scale decisions
11. Reshape step
12. Final visual conclusions

---

## Part 1 — Load data

Read the file and store it as:

`dta`

Then convert it to `data.table` and store it as:

`dta_t`

Use code in this style:

```r
dta <- readRDS(file = "prec_data.rds")

library(data.table)
library(ggplot2)

dta_t <- as.data.table(x = dta)
```

---

## Part 2 — Basic inspection for plotting

Before plotting, inspect the data.

You must show at least:

- `class(x = dta)`
- `class(x = dta_t)`
- `head(x = dta_t)`
- column names
- number of rows and columns
- time range of `DT`
- number of unique `STATION`s
- number of unique `ELEMENT`s

Then briefly discuss:

1. Which variables are natural candidates for `x`?
2. Which variables are natural candidates for `y`?
3. Which variables are suitable for `colour`, `group`, `facet`, `linetype`, `shape`, `alpha`, or `size`?
4. Which variables should **not** be mapped directly because they would make the plot unreadable?

---

## Part 3 — Data preparation for visualisation

Prepare the data for plotting.

You must create at least **four** new variables that help with visual analysis.

Examples include:

- year from `DT`
- month from `DT`
- day or hour from `DT`
- indicator for `VALUE > 0`
- indicator for missing `QUALITY`
- indicator for suspicious `VALUE`
- aggregated daily, weekly, or monthly precipitation
- rank of event size within station

At least **two** of your new variables must be created with `:=`.

You must also explain why each created variable is useful for plotting.

---

## Part 4 — Station selection strategy

You may **not** simply plot all stations at once and leave the result unreadable.

Create a station-selection object called:

`st_sel`

This object must contain **exactly 6 stations** chosen by a rule that you define.

Your rule must be quantitative and reproducible.

Examples of acceptable strategies:

- stations with the largest number of non-zero values,
- stations with the highest total precipitation,
- stations with the highest variance,
- stations with the largest number of flagged rows,
- three “stable” and three “problematic” stations based on your own computed criteria.

You must:

1. compute the rule,
2. create `st_sel`,
3. explain why this rule is useful for visual comparison,
4. and discuss what is lost because of your choice.

A purely arbitrary choice of stations will lose marks.

---

## Part 5 — Temporal plots

Create **at least three** time-based plots.

Your time-based plots must include all of the following:

### Plot A — raw or near-raw time series

A plot that shows the original time development for your selected stations.

Requirements:

- use `geom_line()` or a justified alternative,
- use faceting or another clear strategy to keep the plot readable,
- discuss overplotting,
- explain whether zeros should stay visible.

### Plot B — aggregated time series

Create an aggregated time plot using one of these time scales:

- day,
- week,
- month.

You must compute the aggregation yourself before plotting.

Requirements:

- explain why the aggregation level is appropriate,
- explain what becomes clearer after aggregation,
- explain what information is lost.

### Plot C — extreme-event view

Create a plot designed specifically to reveal unusual or extreme precipitation events.

Examples:

- top events highlighted in time,
- threshold exceedances,
- labelled extreme values,
- station-wise extremes in facets.

Requirements:

- the plot must include a deliberate design choice beyond the default,
- at least one annotation or highlighting step must be used,
- and you must explain why your design reveals extremes effectively.

---

## Part 6 — Distribution plots

Create **at least two** distribution-focused plots.

Choose from:

- `geom_histogram()`
- `geom_density()`
- `geom_boxplot()`
- `geom_violin()`
- `stat_ecdf()`
- another justified distribution plot

Your distribution section must satisfy all of these:

1. One plot must compare distributions across **stations**.
2. One plot must compare distributions across **elements**.
3. At least one plot must address the problem of many zero values.
4. At least one plot must discuss whether a transformed scale is useful.
5. At least one plot must discuss why a particular distribution plot could be misleading here.

---

## Part 7 — Quality and suspicious-data plots

This section is required and is meant to be difficult.

You must create **at least two** plots focused on data quality.

Your quality plots must investigate at least **three** of the following:

- missing `QUALITY`
- values in `FLAG`
- suspiciously repeated values
- long zero runs
- impossible or unlikely jumps
- station-specific anomalies
- element-specific differences in quality patterns

At least one plot in this section must combine:

- a temporal aspect,
- a quality indicator,
- and station or element comparison.

You must also define what **you** consider “suspicious” and make that rule explicit in code.

---

## Part 8 — Element comparison plots

Create an element-selection object called:

`el_sel`

Then create **at least two** plots that compare `ELEMENT`s.

Your element comparison must answer these questions:

1. Do different `ELEMENT`s appear to be measured on similar or different scales?
2. Do some `ELEMENT`s appear noisier or less reliable?
3. Does the same station behave differently across `ELEMENT`s?
4. Which `ELEMENT` would you trust most for later analysis, based on visual evidence?

At least one of these plots must use faceting.

At least one of these plots must involve a scale decision that you discuss explicitly.

---

## Part 9 — Grammar of Graphics explanation

For **four** of your plots, you must briefly explain the plot in this format:

- **data:** what data frame or table is used
- **mapping:** which variables are mapped inside `aes()`
- **geom:** which geometric object is used
- **stat:** whether you use the default or an explicit statistic
- **facet:** whether faceting is used and why
- **scale:** whether scales are adjusted and why
- **theme:** what theme choices matter

This explanation may be short, but it must be specific.

---

## Part 10 — Faceting and scale decisions

You must make and discuss **at least three** deliberate presentation decisions from this list:

- `facet_grid()` versus `facet_wrap()`
- fixed versus free scales
- transformed versus untransformed axis
- direct labels versus legend-only design
- colour mapping versus linetype mapping
- alpha transparency for overplotting
- ordering factor levels before plotting
- coordinate changes if justified

At least one of your decisions must include a short explanation of an option you **tried and rejected**.

---

## Part 11 — Reshape task

Use either `melt()` or `dcast()` before plotting.

You must create a reshaped object called:

`dta_m`

Possible ideas:

- reshape several aggregated variables into a long format for faceted plotting,
- reshape station summaries into long form for comparison,
- reshape wide station data back into long form for a Grammar of Graphics workflow.

Then explain:

1. why reshaping was needed,
2. how it helped the plot design,
3. and what would be more awkward without it.

A correct but unnecessary reshape will receive fewer marks than a reshape that is clearly useful.

---

## Part 12 — Multi-panel final figure

Create one final combined figure that acts like a short visual report.

This figure must contain **at least four panels**.

You may use:

- faceting inside one plot,
- or a plot-composition package such as `patchwork`.

The final figure must contain:

- at least one temporal panel,
- at least one distribution panel,
- at least one quality/anomaly panel,
- and at least one comparative panel.

You must also add a short caption or comment explaining:

- what story the figure tells,
- what a reader should notice first,
- and what uncertainty remains.

---

## Part 13 — Saving output

Save **at least two** figures to disk with `ggsave()`.

Your code must clearly show:

- file name,
- width,
- height,
- and a sensible resolution if relevant.

Use readable file names.

Examples:

- `fig_station_timeseries.png`
- `fig_quality_flags.png`

---

## Part 14 — Final discussion

At the end of the file, write a brief discussion answering these questions:

1. Which visualisation was the most informative?
2. Which visualisation was the hardest to design well?
3. Which plotting choices were most important for readability?
4. What suspicious data problems became visible only after plotting?
5. Which station looked most unusual?
6. Which `ELEMENT` looked most trustworthy, and which least trustworthy?
7. Which default `ggplot2` choices would have produced a poor or misleading result here?

---

## Required objects

Your file must create these objects:

- `dta`
- `dta_t`
- `st_sel`
- `el_sel`
- `dta_m`
- `p1`
- `p2`
- `p3`
- `p4`

You may create additional objects if needed.

---

## Required plotting features

Your submission must include all of the following somewhere in the file:

- `ggplot()`
- `aes()`
- at least **four** different geoms
- at least one use of `facet_grid()` or `facet_wrap()`
- at least one manual or transformed scale
- at least one theme adjustment
- at least one plot with annotations or highlighted data
- at least one plot based on reshaped data
- at least one saved figure with `ggsave()`

---

## Strong recommendations

You will probably need to think about these issues:

- zero inflation,
- extreme skewness,
- too many timestamps,
- too many stations,
- inconsistent quality markers,
- the difference between readability and completeness,
- and when faceting is better than colour.

Do not try to show everything in one figure.

A good project is selective, justified, and visually clear.

---

## Suggested script structure

```r
## load data
## load packages
## convert to data.table

## basic inspection

## create helper variables
## select stations
## select elements

## temporal plots
## distribution plots
## quality plots
## element comparison plots

## reshape for plotting

## final multi-panel figure
## save figures

## final conclusions
```

---

## Suggested Quarto structure

```markdown
---
title: "ggplot2 project"
format: html
---

## Load data

## Basic inspection

## Data preparation

## Station selection

## Temporal plots

## Distribution plots

## Quality and suspicious-data plots

## Element comparison plots

## Reshape step

## Final combined figure

## Final conclusions
```

---

## Marking rubric

### Correct use of `ggplot2` and Grammar of Graphics — 30%

You correctly use mappings, geoms, facets, scales, themes, and plot structure.

### Data preparation and visual reasoning — 20%

You prepare the data well and make thoughtful choices before plotting.

### Interpretation and quality analysis — 20%

You identify meaningful patterns and suspicious problems through visual analysis.

### Difficulty and originality of choices — 15%

Your station selection, plot design, highlighting, and explanations show your own thinking.

### Reproducibility — 10%

Your file runs from start to finish.

### Clarity — 5%

Your code and explanations are easy to follow.

---

## Important note

This project is intentionally more open and more difficult than a basic plotting exercise.

There is no single correct set of plots.

What matters is whether your visual analysis is:

- technically correct,
- clearly designed,
- well justified,
- and genuinely informative.

A weak submission will look like a sequence of default plots.

A strong submission will look like a careful visual argument built from the data.
