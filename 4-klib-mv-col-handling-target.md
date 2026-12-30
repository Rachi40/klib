Title: mv_col_handling: don't treat the target as a feature
Repository: akanz1/klib, into main
Branch: fix/mv-col-handling-target

---

When `target` is a column name and that column has missing values itself (above `mv_threshold`), `mv_col_handling` treats it like any other feature with missing values:

- **Wrong correlations:** the target is replaced by 0 and 1 for missing and present. The features are then compared with that, not with the target's values, so the wrong columns can be dropped or kept.
- **KeyError:** if the target correlates with another column, it ends up in the list of columns to check against itself, and the function fails with `KeyError: "['y'] not in index"`.

Passing the same target as a Series works, because it isn't part of the data then.

The target column now keeps its values and is left out of the features. It is never in `cols_mv` or `drop_cols`, and the result matches the one with a Series.

One more effect: a feature that only correlates with the target, and not with another feature, is no longer a candidate for dropping. The docstring describes step 2 as the correlation with other features.

I added two tests to `tests/test_clean.py`, and both fail on main. All 46 tests pass.

Assisted by Claude Code
