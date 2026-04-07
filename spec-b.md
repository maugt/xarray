# Spec: Fix `Dataset.merge()` to accept DataArray input

## Background

`xr.merge([ds, da])` works because the top-level `merge()` function converts each
`DataArray` to a `Dataset` via `.to_dataset()` before calling `merge_core()`.
`ds.merge(da)` fails because `dataset_merge_method()` passes `other` directly to
`merge_core()` without that conversion, causing `coerce_pandas_values()` to call
`.items()` on a `DataArray` (which doesn't exist).

## Files to modify

- `xarray/core/merge.py` — in `dataset_merge_method()`, convert `other` from
  `DataArray` to `Dataset` via `.to_dataset()` before any processing, mirroring the
  pattern already used in the top-level `merge()` function (line ~790)

## Files to create/modify

_(none additional)_

## Context files

- `xarray/core/merge.py` — read `merge()` (top-level, ~line 577) to see the existing
  DataArray→Dataset conversion pattern; read `dataset_merge_method()` (~line 798) for
  the function being fixed; read `coerce_pandas_values()` (~line 369) to understand why
  DataArray cannot be passed through unchanged
- `xarray/core/dataarray.py` — read `to_dataset()` (~line 490) and
  `_to_dataset_whole()` (~line 462) to understand what `.to_dataset()` does for a named
  DataArray and what it raises for an unnamed one
- `xarray/tests/test_merge.py` — `TestMergeMethod` class for existing `ds.merge()`
  tests; `TestMergeFunction.test_merge_dataarray_unnamed` for the unnamed-DataArray
  error case that must still apply

## Acceptance criteria

- [ ] `ds.merge(da)` returns the same result as `xr.merge([ds, da])` when `da` is a
  named `DataArray`
- [ ] `ds.merge(da)` raises `ValueError` with message matching `"without providing an
  explicit name"` when `da` is an unnamed `DataArray` (same error `xr.merge` raises)
- [ ] `ds.merge(ds2)` (Dataset + Dataset) continues to work identically to before
- [ ] `ds.merge(dict_like)` (dict input) continues to work identically to before
- [ ] All existing tests in `TestMergeMethod` pass unchanged

## Build/test

```bash
cd /home/agent/workspace
python -m pytest xarray/tests/test_merge.py -v
```

Smoke-test the exact reproducer from the issue report:

```bash
python - <<'EOF'
import xarray as xr
ds = xr.Dataset({'a': 0})
da = xr.DataArray(1, name='b')
expected = xr.merge([ds, da])
actual = ds.merge(da)
assert actual.identical(expected), f"Mismatch:\n{actual}\nvs\n{expected}"
print("OK:", actual)
EOF
```

## Tests

Add to the `TestMergeMethod` class in `xarray/tests/test_merge.py`:

**`test_merge_dataarray`** — basic named DataArray:
```python
def test_merge_dataarray(self):
    ds = xr.Dataset({'a': 0})
    da = xr.DataArray(1, name='b')
    expected = xr.merge([ds, da])
    actual = ds.merge(da)
    assert actual.identical(expected)
```

**`test_merge_dataarray_with_coords`** — DataArray that shares a dimension with the
Dataset (verifies alignment is preserved):
```python
def test_merge_dataarray_with_coords(self):
    ds = xr.Dataset({'a': ('x', [1, 2])}, coords={'x': [0, 1]})
    da = xr.DataArray([3, 4], dims='x', coords={'x': [0, 1]}, name='b')
    expected = xr.merge([ds, da])
    actual = ds.merge(da)
    assert actual.identical(expected)
```

**`test_merge_dataarray_unnamed_raises`** — unnamed DataArray must raise:
```python
def test_merge_dataarray_unnamed_raises(self):
    ds = xr.Dataset({'a': 0})
    da = xr.DataArray(1)  # no name
    with raises_regex(ValueError, "without providing an explicit name"):
        ds.merge(da)
```

Use the algebraic postcondition `actual.identical(xr.merge([ds, da]))` as the verifier
in every positive test case — do **not** hand-compute expected data variable values.

## Invariants

BehaviorPreservation(`dataset_merge_method`, `other=Dataset`) — the fix must not alter
behavior when `other` is already a Dataset, a dict, or any other existing supported type.

## Patterns

Follow the exact pattern from `xarray/core/merge.py` top-level `merge()` (~line 790):

```python
from .dataarray import DataArray
other = other.to_dataset() if isinstance(other, DataArray) else other
```

Apply this conversion at the **top** of `dataset_merge_method()`, before any of the
`overwrite_vars` logic, so that all subsequent code paths see a Dataset-like `other`.

## Enumerations

Before implementing, enumerate all code paths in `dataset_merge_method()` that access
`other` and verify each is safe after conversion:

- `overwrite_vars == set(other)` (line ~820) — iterating `other` to build a set:
  safe after conversion because `Dataset` is iterable over variable names
- `for k, v in other.items()` (line ~826) — safe after conversion because `Dataset`
  has `.items()`
- `objs = [dataset, other]` (lines ~818, ~822) — passed to `merge_core` →
  `coerce_pandas_values`: safe after conversion because `Dataset` is handled by the
  `isinstance(obj, Dataset)` branch

Callers of `dataset_merge_method` — agent must grep and list them all; currently the
only known caller is `Dataset.merge` in `xarray/core/dataset.py` (~line 3591).

## DO NOT change

- `xarray/core/merge.py` — `coerce_pandas_values()`: fix belongs in
  `dataset_merge_method()`, not here; adding DataArray handling in
  `coerce_pandas_values()` would be a broader change with unknown side effects
- `xarray/core/dataset.py` — `Dataset.merge()` method signature and docstring (other
  than possibly noting DataArray is accepted); do not change parameter names or defaults
- Top-level `xr.merge()` behavior — already works correctly, must remain unchanged
- `xarray/tests/test_merge.py` — existing tests must not be modified, only new tests
  added

## Configuration

None — no hardcoded values involved.
