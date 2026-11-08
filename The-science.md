# The science

## In one sentence
A D-statistic checks whether one species shares more of its DNA changes with
one of two relatives than with the other, which can hint at gene flow.

## The question
Two species can share the same DNA change for two reasons: they inherited it
from a common ancestor, or genes flowed between them after they split
(introgression). D-statistics test for the second reason.

## Four species and two patterns
Take three species and an outgroup arranged as a tree:

```
(((H1, H2), H3), O)
```

The outgroup carries the ancestral allele (A). The changed allele is B.
At each variable site we look at the pattern across (H1, H2, H3, O):

- **ABBA**: H2 and H3 share the changed allele
- **BABA**: H1 and H3 share the changed allele

With no gene flow, the two patterns turn up about equally often. Both can arise
by chance when a gene's history differs from the species tree (incomplete
lineage sorting), and neither is favoured.

## The statistic
```
D = (ABBA - BABA) / (ABBA + BABA)
```
- D near 0: no imbalance
- D positive: H3 shares more with H2
- D negative: H3 shares more with H1

## Significance
The genome is cut into blocks, each block is dropped in turn, and the spread of
results gives a standard error (a block jackknife).

```
Z = D / standard error
```
An absolute Z above 3 is a common cut-off, about p = 0.003 for one test.

## Why the tree matters
D assumes H1 and H2 are closest relatives, with H3 further out. Every set of
three species can be written three ways:

```
(A,B ; C)     (A,C ; B)     (B,C ; A)
```
Only one matches the tree. The tables often contain all three. dstatree keeps
the one where H1 and H2 are closer to each other than either is to H3, which is
called **congruent**, and drops the rest.

## Sister pairs and larger groups
A **cherry** is two species that are each other's closest relatives. When H1 and
H2 are a cherry, a significant D means H3 is closer to one of them, which
suggests gene flow between H3 and that species.

Pairs inside a bigger group matter as well. In `((A,B),C)`, the pairs (A,C) and
(B,C) are valid tests but are not cherries. If both say H3 is closer to the A+B
branch, a single event on that branch could explain both. Counting them as two
events would overstate the evidence, because trios that share species are not
independent. `sister_admixture(level = "clade", summary = TRUE)` groups them
so you can see this.

## Many tests
With many trios, some will look significant by chance. p-values are adjusted
with Benjamini-Hochberg, which controls the expected share of false discoveries.
Treat adjusted values as a guide, since trios share species.