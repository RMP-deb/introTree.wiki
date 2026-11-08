# Reading the output

## `filter_dstat()`
Returns one row per trio that fits the tree, strongest first. Your original
columns are kept, with these added:

| Column | Meaning |
|---|---|
| `congruent` | always TRUE after filtering |
| `abs_Z` | absolute Z, used for sorting |
| `p` | two-sided p-value from Z |
| `p_adj` | p-value adjusted for many tests (Benjamini-Hochberg) |
| `significant` | `abs_Z` is above the threshold (default 3) |

## `sister_admixture()`
Returns the significant rows only, with these added:

| Column | Meaning |
|---|---|
| `clade` | all species below the point where H1 and H2 meet |
| `clade_size` | how many species that is (2 means a cherry) |
| `recipient` | the species H3 shares more with (H2 if Z is positive, otherwise H1) |
| `toward_side` | the species on the recipient's side of the split |

## With `summary = TRUE`
One row per clade and H3.

| Column | Meaning |
|---|---|
| `n_tests` | how many pairs were tested |
| `n_significant` | how many of those were significant |
| `toward_side` | the side they all point at, or `mixed` if they disagree |
| `max_abs_Z` | the strongest signal in the group |

## How to read it
- Several significant pairs pointing at the same side suggest one event on that
  side, not several.
- `mixed` means no single side explains the signal. It may involve particular
  species instead.
- A significant signal says H3 shares more with one side. It does not say which
  way the genes moved.