# How the code works

For anyone who wants to read or change the code. Everything is in one file,
`R/DStatFilter.R`, and R loads it as soon as you call `library(dstatree)`.

## The pieces
- **`DStatFilter`**: a class (R's "Reference Class") that holds the data and does the work.
- **`filter_dstat()` and `sister_admixture()`**: short functions at the bottom of the
  file that build a `DStatFilter`, run the steps in order, and return a table.
- **`pairKey()`**: a small helper used internally.

## What the object stores
| Field | Holds |
|---|---|
| `tree` | the rooted tree |
| `outgroup` | the outgroup name |
| `depth` | a lookup table of ancestor depths (see below) |
| `data` | the table as loaded |
| `result` | the table after filtering |

| Method | Does |
|---|---|
| `loadTree()` | reads and roots the tree, builds `depth` |
| `loadTable()` | reads the table, standardises the column names |
| `filter()` | keeps congruent trios, adds p-values |
| `sisterAdmixture()` | finds signals on sister pairs or clades |
| `saveResult()` | writes the result to a CSV file |

Each method saves its output into a field with `<<-`, which changes the object
itself rather than a temporary copy, and returns the object invisibly so calls
can be chained.

## The depth trick
To decide whether H1 and H2 are closer to each other than to H3, compare where
their lineages join the tree.

1. Every branch is given length 1, so a node's **depth** is its number of steps
   from the root. Deeper means more recent.
2. `ape::mrca()` gives, for every pair of species, the node where they join.
   It is run once and stored in the `depth` matrix.
3. For each row, three lookups are made: depth of (H1,H2), (H1,H3) and (H2,H3).

A trio is congruent when:

```
depth(H1,H2) > depth(H1,H3)  and  depth(H1,H2) > depth(H2,H3)
```

The closest pair joins most recently, so its ancestor is the deepest.

## Why it is fast
The lookups are vectorised: R does all the rows at once with
`depth[cbind(H1, H2)]` instead of looping, and the tree work is done once
instead of once per row. In testing, 5 million rows took a few seconds.

## sisterAdmixture
1. Find where H1 and H2 meet, and which species sit below that node.
2. Work out which branch of that split each species is on.
3. The recipient is H2 if Z is positive, otherwise H1.
4. `level = "cherry"` keeps clades of exactly two species; `"clade"` keeps all.
5. `summary = TRUE` groups by clade and H3, then counts pairs tested, pairs
   significant, and whether they point at the same branch.

## Checks included
Only essential ones: the outgroup is in the tree, the table has the needed
columns, every name in the table is a tree tip, and methods are run in order.