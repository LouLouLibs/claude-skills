---
name: bazerdata
description: Use BazerData.jl for Stata-style data work on Julia DataFrames - frequency tables (tabulate), quantile groups (xtile), winsorizing or trimming outliers (winsorize), filling gaps in panels (panel_fill), and time-aware lags and leads (tlag, tlead, tshift). Use when Julia code imports BazerData, or when translating Stata commands such as tabulate, xtile, winsor2, tsfill, ipolate, L. or F. to Julia.
license: MIT
compatibility: Julia 1.10 or later; BazerData 0.9.1 or later
---

# BazerData.jl

```julia
using BazerData, DataFrames, Dates
```

| Task | Call |
|---|---|
| One-way table | `tabulate(df, :x)` |
| Two-way table | `tabulate(df, [:x, :y], format_tbl=:wide)` |
| Deciles, numbered 1 to 10 | `xtile(df.x, 10)` |
| Weighted deciles | `xtile(df.x, 10, weights=StatsBase.Weights(df.w))` |
| Winsorize at 1% and 99% | `winsorize(df.x, probs=(0.01, 0.99))` |
| Trim instead | `winsorize(df.x, probs=(0.01, 0.99), replace_value=missing)` |
| Lag by id | `transform!(groupby(df, :id), [:x, :t] => tlag => :lag_x)` |
| Fill gaps in a panel | `panel_fill(df, :id, :t, [:x, :y], gap=Month(1), method=:linear, flag=true)` |

`xtile`, `winsorize`, `tlag`, `tlead` and `tshift` take vectors and return a vector of the same length. `tabulate` and `panel_fill` take a DataFrame.

## Common mistakes

**Lags without `groupby`.** `tlag(df.x, df.t)` does not know about ids. Sort, then group:

```julia
sort!(df, [:id, :t])
transform!(groupby(df, :id), [:x, :t] => ((x, t) -> tlag(x, t, n=Month(1))) => :lag_x)
```

The same goes for `xtile` and `winsorize` when they should be computed within a group or a year.

**Lags with dates.** The default shift of a `Date` is one day, so pass `n=Month(1)`, `n=Year(1)`, etc. For `DateTime`, `n` must be in milliseconds: `n=Millisecond(Hour(1))`. The match is exact: one month before April 30 is March 30, so end-of-month dates give `missing`. Use `firstdayofmonth.(t)` as the time variable.

**Lags with gaps.** A lag is `missing` if that period is not in the data. This is intended: do not replace it with a row shift such as `ShiftedArrays.lag`. If the gaps should be filled, call `panel_fill` first.

**Direction in `panel_fill`.** `:backwards` (the default) carries the previous value forward. `:forwards` takes the next value, which uses future information. `:linear` and `:nearest` use it too.

**Other things about `panel_fill`:**
- Only the named columns are filled; the others are `missing` in new rows.
- Nothing is added before the first or after the last observation of an id.
- Dates need a period for `gap`. Dates off the grid are rounded down with a warning, and a column such as `date_rounded` is added; use it for later lags.
- `flag=true` adds a `flag` column, and is an error if there is already one.
- `panel_fill` returns a new DataFrame; `panel_fill!` changes its argument.

**`tabulate` prints.** It returns `nothing` by default. Use `out=:df` for a DataFrame with columns `freq`, `pct` and `cum` (it also prints), or `out=:string` for text only.

**`tabulate` counts missing values**, unlike Stata without the `missing` option. Use `dropmissing(df, :x)` first to leave them out.

**`xtile` and Stata.** Both use groups 1 to n, but the cutpoints are computed differently, so a few observations can be in another group.

## Documentation

Docstrings: `?panel_fill` in the REPL, or `julia --project -e 'using BazerData; display(@doc panel_fill)'`.
Guides: <https://louloulibs.github.io/BazerData.jl/stable/>; their source is in `docs/src/man/` of the installed package, `pkgdir(BazerData)`.
