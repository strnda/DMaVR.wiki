# `data.table` assignment — precipitation data

## Overview

In this project, you will work with the dataset:

```r
prec_data.rds
```

You must use **R** and **`data.table`**.

The aim is to build on what we did in class:

* loading `.rds` data,
* converting to `data.table`,
* filtering in `i`,
* selecting and creating outputs in `j`,
* grouping with `by`,
* using `:=`,
* renaming columns,
* and reshaping data if needed.

Your final submission must be **one file only**:

* either a **commented R script** (`.R`),
* or a **Quarto document** (`.qmd`).

---

## What we did in class

In class, we worked with code in this style:

```r
dta <- readRDS(file = "prec_data.rds")

library(data.table)

dta_t <- as.data.table(x = dta)

dta_t[VALUE > 0,
      .(mean = mean(x = VALUE),
        sd = sd(x = VALUE),
        iqr = IQR(x = VALUE),
        min = min(x = VALUE),
        max = max(x = VALUE)),
      by = .(STATION, year(x = DT))]
```

Use the **same naming and coding style** in this project.

---

## Naming and code standards

Use the following standards.

### Object names

Use short, clear names similar to class:

* `dta` for the raw object from `readRDS()`
* `dta_t` for the `data.table`
* `nz` for filtered non-zero data
* `dt` for helper tables
* `st_sum` for station summary
* `el_sum` for element summary

Do **not** use very long object names unless necessary.

### Function style

Write function calls in the same style as in class, for example:

```r
mean(x = VALUE)
sd(x = VALUE)
IQR(x = VALUE)
as.data.table(x = dta)
readRDS(file = "prec_data.rds")
```

### `data.table` style

Use:

```r
DT[i, j, by]
```

and use `.()` for output columns.

### Comments

Write short comments like we did in class, for example:

```r
## convert to data.table
## summary by station
## remove helper column
```

### Indentation

Keep code clean and consistently indented.

---

## Main task

Using `data.table`, investigate the precipitation dataset and answer this question:

> How can the dataset be cleaned and analysed using `data.table`, and what important patterns or suspicious data problems can be found?

---

## Required sections

Your script or Quarto file must contain these sections:

1. Load data
2. Convert to `data.table`
3. Basic inspection
4. Filtering and summaries
5. Duplicate analysis
6. Cleaning
7. Station summaries
8. Element summaries
9. `:=`, `setnames()`, reshape or merge
10. Final conclusions

---

## Part 1 — Load data

Read the file and store it as:

```r
dta
```

Then convert it to `data.table` and store it as:

```r
dta_t
```

Use code in this style:

```r
dta <- readRDS(file = "prec_data.rds")

library(data.table)

dta_t <- as.data.table(x = dta)
```

---

## Part 2 — Basic inspection

Show the following:

* `class(x = dta)`
* `class(x = dta_t)`
* first rows using `head()`
* size of both objects using `object.size()`
* column names
* number of rows
* number of columns

Also identify:

* which variables look like identifiers,
* which variables are categorical,
* which variables may need cleaning.

---

## Part 3 — Filtering and summary statistics

Create a filtered object called:

```r
nz
```

This object should contain only rows with:

```r
VALUE > 0
```

Then calculate:

* mean,
* sd,
* iqr,
* min,
* max

for `VALUE`:

* by `STATION`
* by `STATION` and year of `DT`

Use the same style as in class, for example:

```r
nz <- dta_t[VALUE > 0, .(STATION, DT, VALUE)]

nz[, .(mean = mean(x = VALUE),
       sd = sd(x = VALUE),
       iqr = IQR(x = VALUE),
       min = min(x = VALUE),
       max = max(x = VALUE)),
   by = STATION]
```

You must also do the grouped summary by:

```r
.(STATION, year(x = DT))
```

---

## Part 4 — Duplicate analysis

Investigate duplicates in the data.

You must:

* count exact duplicate rows,
* show a few examples,
* define what a “logical duplicate” means in this dataset,
* count logical duplicates,
* explain whether they should be removed.

At least one of your duplicate checks must use `data.table`.

---

## Part 5 — Cleaning

Create a cleaned version of the table.

You may overwrite `dta_t` or create a new object if you prefer, but your code must clearly show what was changed.

Your cleaning must include:

* handling missing values,
* handling duplicates,
* checking suspicious `VALUE`s,
* discussing `FLAG`,
* discussing `QUALITY`.

You must use `:=` at least **three times**.

Example style:

```r
nz[, new_col := TRUE]

nz[, id := 1:.N,
   by = STATION]
```

You must also remove at least one helper column using:

```r
col_name := NULL
```

---

## Part 6 — Renaming and column work

Use `setnames()` at least once.

Example style:

```r
setnames(x = nz,
         old = c("old_name"),
         new = c("new_name"),
         skip_absent = TRUE)
```

You must also create at least one new column that is useful for analysis.

Examples:

* indicator for suspicious row,
* year from `DT`,
* indicator for missing `QUALITY`,
* row id within station.

---

## Part 7 — Station summary

Create a station-level summary object called:

```r
st_sum
```

It must include at least:

* `STATION`
* number of rows
* mean of `VALUE`
* sd of `VALUE`
* min of `VALUE`
* max of `VALUE`
* number of non-zero rows
* number of suspicious or flagged rows

Then answer:

1. Which stations seem most problematic?
2. Which stations have the highest non-zero precipitation?
3. Which stations have the most records?
4. Which stations have the most suspicious rows?

---

## Part 8 — Element summary

Create an element-level summary object called:

```r
el_sum
```

It must include at least:

* `ELEMENT`
* number of rows
* number of stations
* mean of `VALUE`
* sd of `VALUE`
* proportion of missing values
* number of flagged rows
* number of questionable-quality rows

Then answer:

1. Which `ELEMENT` seems most reliable?
2. Which `ELEMENT` seems least reliable?
3. Do different `ELEMENT`s seem to have different scales?
4. Which `ELEMENT` would you trust most for further analysis?

---

## Part 9 — Required `data.table` features

Your submission must include all of the following:

* `as.data.table(x = ...)`
* filtering in `i`
* column selection with `.()`
* grouped summary with `by =`
* `.N`
* `:=`
* removing a column with `:= NULL`
* `setnames()`
* at least one `merge()` or join
* at least one reshape step with `melt()` or `dcast()`
  or a clear attempt with explanation
* at least one helper table such as `dt`

---

## Part 10 — Merge task

Build on the homework idea from class.

### Task

Using your filtered non-zero data, create a helper table with zero values over a sequence of dates or datetimes, and then merge it with your filtered data **without using the original raw dataset directly for the final merge step**.

You may follow the style below:

```r
dt <- data.table(VALUE = 0,
                 DT = seq(from = as.POSIXct(x = "2018-01-01 00:00:00"),
                          to = as.POSIXct(x = "2026-01-01 00:00:00"),
                          by = "hour"))
```

Then explain:

* what your helper table represents,
* how the merge works,
* and why this is useful.

---

## Part 11 — Reshape task

Use either `dcast()` or `melt()`.

For example, you may:

* reshape station values into wide form,
* or reshape back into long form.

You do not have to copy the exact code from class, but your code must follow the same style.

Then explain what the reshape helped you see.

---

## Part 12 — Final discussion

At the end of your file, briefly discuss:

* what the main data problems were,
* what you cleaned,
* what decisions were uncertain,
* which station or element looked most suspicious,
* and what `data.table` operations were most useful.

---

## Required objects

Your file must create these objects:

```r
dta
dta_t
nz
st_sum
el_sum
```

You may create additional objects if needed.

---

## Suggested script structure

```r
## load data
## load package
## convert to data.table

## basic inspection

## filter VALUE > 0
## summary by station
## summary by station and year

## duplicate analysis

## cleaning using :=

## rename columns

## station summary
## element summary

## merge task
## reshape task

## final conclusions
```

---

## Suggested Quarto structure

```markdown
---
title: "data.table project"
format: html
---

## Load data

## Basic inspection

## Filtering and summaries

## Duplicate analysis

## Cleaning

## Station summary

## Element summary

## Merge task

## Reshape task

## Final conclusions
```

---

## Marking rubric

### Correct use of `data.table` — 30%

You correctly use syntax and tools shown in class.

### Cleaning and duplicate analysis — 20%

You identify and explain real problems in the data.

### Summaries and interpretation — 20%

You produce correct summaries and interpret them well.

### Use of class style and standards — 15%

You follow naming, comment style, and coding conventions from class.

### Reproducibility — 10%

Your file runs from start to finish.

### Clarity — 5%

Your code and explanations are easy to follow.

---

## Important note

This project is based directly on the style and topics covered in class. You are expected to write code that looks like something **you could reasonably produce from the course materials**.

Use the class conventions for:

* naming,
* comments,
* indentation,
* and `data.table` syntax.

```
```
