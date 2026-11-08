# dstatree

Filter D-statistic (ABBA-BABA) results using your species tree.

It works like any R function: give it files, get a table back.

```r
library(dstatree)
res <- filter_dstat("species.treefile", "dstats.txt", "outgroup_name")
```

## Why it exists
D-statistics are often computed on a cluster, giving many tables with one row
per trio of species. Most trios do not match the species tree. dstatree keeps
the ones that do, adds p-values, and points out signals involving closely
related species.

## Install
```r
# install.packages("remotes")
remotes::install_github("RMP-deb/dstatree")
```

## Pages
- [Getting started](Getting-started): your first run, with a tiny example
- [The science](The-science): what a D-statistic measures and why the tree matters
- [Reading the output](Reading-the-output): what each column means
- [Two ways to use it](Two-ways-to-use-it): functions or an object
- [How the code works](How-the-code-works): for people who want to read or change it
- [Limits](Limits): what this cannot tell you

## Licence
GPL (>= 3). Versions released before the licence change were Apache-2.0.