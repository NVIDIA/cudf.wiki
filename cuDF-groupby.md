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

- **Grouping**
  - [x] A Python function, to be called on each of the axis labels.
  - [x] A list or NumPy array of the same length as the selected axis.
  - [x] A dict or Series, providing a label -> group name mapping.
  - [x] For DataFrame objects, a string indicating a column to be used to group. Of course df.groupby('A') is just syntactic sugar for df.groupby(df['A']), but it makes life simpler.
  - [x] For DataFrame objects, a string indicating an index level to be used to group.
  - [x] A list of any of the above things.
- **GroupBy object**
  - [x] `sort=True/False`
  - [ ] `GroupBy.groups`
  - [x] Grouping by levels using `levels` argument
  - [x] Grouping by a combination of levels and columns using a `Grouper` object
  - [x] Column selection in groupby, e.g., `df.groupby('A')['C']`
  - [x] Iterating through groups (`for name, group in df.groupby(..)`)
  - [ ] Selecting a group (`df.groupby(...).get_group(...)`)
- [ ] **Aggregation**
  - [x] `mean()`
  - [x] `sum()`
  - [x] `size()`
  - [x] `count()`
  - [x] `std()`
  - [x] `var()`
  - [ ] `sem()`
  - [x] `describe()`
  - [ ] `first()`
  - [ ] `last()`
  - [x] `nth()`
  - [x] `min()`
  - [x] `max()`
  - [x] `nunique()`
  - [ ] Any function that reduces a `Series` to a single value (e.g., `df.groupby('a').agg(lambda s: 1)`.
  - `agg()` interface
    - [x] list
    - [x] dict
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
  - [x] Exclusion of "nuisance" columns
  - [ ] `observed` keyword for Categorical grouper
  - [x] `NA` and `NaT` group handling
  - [x] `Grouper` object
  - [ ] `head()` and `tail()`
  - [ ] `cumcount()`

## What libcudf supports

Currently, `libcudf` supports the following aggregations for groupby:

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