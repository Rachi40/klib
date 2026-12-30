Title: pool_duplicate_subsets: respect min_col_pool
Repository: akanz1/klib, into main
Branch: fix/pool-min-col-pool

---

`pool_duplicate_subsets` can pool fewer columns than `min_col_pool` allows.

The loop makes the subsets smaller step by step, and it takes the number of steps from all columns of the data. The subsets are only built from the columns with enough duplicates, though. Every column with unique values, such as an id, adds one step too many.

An example: three columns with duplicates and three id columns, with the default `min_col_pool=3`. The function pools two of the columns, or even a single one, which is then only renamed to `pooled_vars` with other numbers in it. Without the id columns, the same data is returned unchanged.

The loop now goes from the number of columns with duplicates down to `min_col_pool`. That list doesn't change between the steps, so it is now built once before the loop.

I added a test to `tests/test_clean.py` that fails on main. All 45 tests pass.

Assisted by Claude Code
