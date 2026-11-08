# Two ways to use it

## 1. Like any R function (start here)
You already know this style from `hist()` or `plot()`: give it your input, and
it does the work and hands back a result. Each call starts fresh.

```r
res  <- filter_dstat("species.treefile", "dstats.txt", "outgroup_name")
sis  <- sister_admixture("species.treefile", "dstats.txt", "outgroup_name")
```

This is all most people need.

## 2. As an object (for repeated work)
The functions above read the tree and the table every time you call them. If
you want to ask several questions of the same data, loading it once is quicker
and neater. For that, the package also has an **object**.

An object remembers things. You set it up once, then ask it questions. If you
have used `lm()` and then `summary(fit)`, this is the same idea. The `$` is how
R says "the thing inside this object".

```r
f <- DStatFilter$new()          # make an empty object called f
f$loadTree("species.treefile", "outgroup_name")
f$loadTable("dstats.txt")
f$filter()                      # runs the filter, remembers the result

f$result                        # the filtered table
f$sisterAdmixture()             # cherries only
f$sisterAdmixture(level = "clade", summary = TRUE)
f$saveResult("dstat_clean.csv")
```

Reading `f$filter()` aloud: "ask `f` to run its filter".

The steps must run in order: `loadTree`, `loadTable`, `filter`, and only then
`sisterAdmixture`. The package stops with a message if you skip one.

## Which should I use?
| | Functions | Object |
|---|---|---|
| Easiest to learn | yes | |
| One quick answer | yes | |
| Many questions on one table | | yes |
| Very large tables, asked repeatedly | | yes |

Both give the same numbers. The functions just create an object behind the
scenes, use it once, and return the table.