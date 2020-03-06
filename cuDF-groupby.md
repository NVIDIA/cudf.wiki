# cuDF groupby

This page documents the design and features of `groupby` in cuDF.

## Issues

The following cuDF issues relate to groupby, and some or all of these need to be addressed as part of this design. These are presented in no particular order:

* [Dask DataFrames groupby...apply](https://github.com/rapidsai/cudf/issues/3682)
* [Groupby with as_index=False doesn't support multiple aggregation functions](https://github.com/rapidsai/cudf/issues/3737)
* [Support apply_row's null-mask handling logic with groupby.apply_grouped UDFs](https://github.com/rapidsai/cudf/issues/3614)
* [Rank](https://github.com/rapidsai/cudf/issues/3591)
* [Documentation for groupby](https://github.com/rapidsai/cudf/issues/3321)
* [Allow access to groupby groups](https://github.com/rapidsai/cudf/issues/3082)
* [Rolling groupby](https://github.com/rapidsai/cudf/issues/2789)
* [Top N rows of group](https://github.com/rapidsai/cudf/issues/2592)
* [`nunique` aggregation](https://github.com/rapidsai/cudf/issues/1974)

## GroupBy features checklist

- [ ] **Grouping**
  - [ ] A Python function, to be called on each of the axis labels.
  - [ ] A list or NumPy array of the same length as the selected axis.
  - [ ] A dict or Series, providing a label -> group name mapping.
  - [ ] For DataFrame objects, a string indicating a column to be used to group. Of course df.groupby('A') is just syntactic sugar for df.groupby(df['A']), but it makes life simpler.
  - [ ] For DataFrame objects, a string indicating an index level to be used to group.
  - [ ] A list of any of the above things.
- [ ] **GroupBy object**
  - [ ] `sort=True/False`
  - [ ] `GroupBy.groups`
  - [ ] Grouping by levels using `levels` argument
  - [ ] Grouping by a combination of levels and columns using a `Grouper` object
  - [ ] Column selection in groupby, e.g., `df.groupby('A')['C']`
  - [ ] Iterating through groups (`for name, group in df.groupby(..)`)
  - [ ] Selecting a group (`df.groupby(...).get_group(...)`)
- [ ] **Aggregation**
  - [ ] `mean()`
  - [ ] `sum()`
  - [ ] `size()`
  - [ ] `count()`
  - [ ] `std()`
  - [ ] `var()`
  - [ ] `sem()`
  - [ ] `describe()`
  - [ ] `first()`
  - [ ] `last()`
  - [ ] `nth()`
  - [ ] `min()`
  - [ ] `max()`
  - [ ] `nunique()`
  - [ ] Any function that reduces a `Series` to a single value (e.g., `df.groupby('a').agg(lambda s: 1)`.
  - [ ] `agg()` interface
    - [ ] list
    - [ ] dict
    - [ ] Named aggregation to control output column names (`df.groupby('a').agg(min_height=('col_name', 'agg_func'))`)
- [ ] **Transformation**
  - [ ] Transformation using `lambda` (`df.groupby('a').transform(lambda x: x - x.max())`)
  - [ ] Broadcasting scalars to the size of each group when transforming (`df.groupby('a').transform(lambda x: x.max())`)
  - [ ] Groupby rolling
- [ ] **Filtration**
  - [ ] `GroupBy.filter()`
- [ ] **Dispatching to instance methods**
- [ ] **Apply**
- [ ] **Other features**
  - [ ] Exclusion of "nuisance" columns
  - [ ] `observed` keyword for Categorical grouper
  - [ ] `NA` and `NaT` group handling
  - [ ] `Grouper` object
  - [ ] `head()` and `tail()`
  - [ ] `cumcount()`

## What libcudf supports

Currently, `libcudf` supports the following aggregations:

```
COUNT_VALID
COUNT_ALL
SUM
ARGMIN
ARGMAX
MIN
MAX
MEAN
VARIANCE
STD
QUANTILE
MEDIAN
NUNIQUE
NTH_ELEMENT
```

Only a subset of these aggregations are supported for string columns, namely:

```
COUNT_VALID
COUNT_ALL
ARGMIN
ARGMAX
MIN
MAX
NUNIQUE
NTH_ELEMENT
```