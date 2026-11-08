# Getting started

## What you need
1. **A tree file** in Newick format, such as IQ-TREE's `.treefile`.
2. **A table of D-statistics** with columns `H1`, `H2`, `H3` and `Z`.
   Dsuite's column names (`P1`, `P2`, `P3`, `Z-score`) are renamed automatically.
3. **The name of your outgroup**, spelled exactly as it appears in the tree.

The species names in the table must match the tip names in the tree.

## Try it with a tiny example
This makes its own files, so you can run it as it is.

```r
library(dstatree)

tree_file  <- tempfile(fileext = ".tre")
table_file <- tempfile(fileext = ".txt")

writeLines("(((A,B),C),D,O);", tree_file)    # O is the outgroup
write.table(
  data.frame(H1 = c("A", "A", "A"),
             H2 = c("B", "C", "B"),
             H3 = c("C", "B", "D"),
             Z  = c(4.2, 3.5, -3.8)),
  table_file, sep = "\t", quote = FALSE, row.names = FALSE)

filter_dstat(tree_file, table_file, "O")
```

The tree says A and B are each other's closest relatives. So the trios
(A, B; C) and (A, B; D) fit the tree and are kept. The middle one,
(A, C; B), does not fit and is dropped.

Now ask about signals involving closely related species:

```r
sister_admixture(tree_file, table_file, "O")
```

## With your own data
```r
res <- filter_dstat("species.treefile", "dstats.txt", "outgroup_name")
head(res)                          # strongest signals first
write.csv(res, "dstat_clean.csv", row.names = FALSE)

sister_admixture("species.treefile", "dstats.txt", "outgroup_name",
                 level = "clade", summary = TRUE)
```

## If something goes wrong
| Message | Usual cause |
|---|---|
| `Outgroup '...' is not a tip in the tree` | Misspelt outgroup name. Check `ape::read.tree("species.treefile")$tip.label`. |
| `Names not in tree: ...` | Names in the table differ from the tree, for example a missing suffix. |
| `Table needs columns H1, H2, H3 and Z` | Your columns have other names. Rename them before running. |