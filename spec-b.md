# Spec B: Fix unicode dtype cast regression in IndexVariable.copy(deep=True)

## Background

`Dataset.copy(deep=True)`, `DataArray.copy()`, `copy.copy()`, and `copy.deepcopy()` all cast `IndexVariable` coordinates with unicode dtype (`<U*`) to `object` dtype. This is a regression introduced in xarray >= 0.12.2.

Root cause: `IndexVariable.copy()` at `variable.py:1950` constructs a new `PandasIndexAdapter` without passing the original `dtype`, so `PandasIndexAdapter.__init__` re-infers dtype from the pandas Index, which may return `object` instead of `<U*`.

## Files to modify

- `xarray/core/variable.py` — fix line 1950 in `IndexVariable.copy()`: pass `dtype=self._data.dtype` when constructing the new `PandasIndexAdapter`
- `xarray/tests/test_variable.py` — extend `test_copy_index` (line 495) to cover unicode dtype preservation
- `xarray/tests/test_dataset.py` — extend `test_copy` (line 2043) to assert dtype preservation for unicode-dtype coordinate after deep copy
- `xarray/tests/test_dataarray.py` — add assertion to `test_copy_with_data` or `test_copy_coords` that unicode coord dtype is preserved after copy

## Context files

- `xarray/core/indexing.py:1232–1244` — `PandasIndexAdapter.__init__`: accepts optional `dtype`; when `dtype=None` it re-infers from the array, which drops unicode
- `xarray/core/variable.py:743–831` — `Variable.copy()`: works correctly (uses `as_compatible_data` which preserves dtype); contrast with `IndexVariable.copy()` to understand the pattern difference
- `xarray/core/dataarray.py:777–854` — `DataArray.copy()`: delegates to `Variable.copy()` and iterates coords
- `xarray/core/dataset.py:842–960` — `Dataset.copy()`: delegates to `v.copy(deep=deep)` for each variable

## Acceptance criteria

- [ ] `IndexVariable('x', ['foo', 'bar']).copy(deep=True).dtype` equals `np.dtype('<U3')`, not `object`
- [ ] `IndexVariable('x', ['foo', 'bar']).copy(deep=False).dtype` equals `np.dtype('<U3')`
- [ ] `Dataset(coords={'x': ['foo']}).copy(deep=True).coords['x'].dtype` equals `np.dtype('<U3')`
- [ ] `DataArray(dims=['x'], coords={'x': ['foo']}).copy(deep=True).coords['x'].dtype` equals `np.dtype('<U3')`
- [ ] `DataArray(dims=['x'], coords={'x': ['foo']}).copy(deep=False).coords['x'].dtype` equals `np.dtype('<U3')`
- [ ] `copy.copy(ds).coords['x'].dtype` equals `np.dtype('<U3')` (shallow copy via `copy` module)
- [ ] `copy.deepcopy(ds).coords['x'].dtype` equals `np.dtype('<U3')` (deep copy via `copy` module)
- [ ] All existing tests in `test_variable.py`, `test_dataset.py`, `test_dataarray.py` continue to pass

## Build/test

```bash
cd /home/agent/workspace
python -m pytest xarray/tests/test_variable.py::TestVariable::test_copy_index \
                 xarray/tests/test_variable.py::TestIndexVariable::test_copy_index \
                 xarray/tests/test_dataset.py::TestDataset::test_copy \
                 xarray/tests/test_dataarray.py -k "copy" -v
```

Full suite for affected files:
```bash
cd /home/agent/workspace
python -m pytest xarray/tests/test_variable.py xarray/tests/test_dataset.py xarray/tests/test_dataarray.py -x -q
```

## Tests

### test_variable.py — extend `test_copy_index` in `TestIndexVariable`

Add a unicode-dtype case alongside the existing MultiIndex case:

```python
def test_copy_index_dtype_preserved(self):
    """deep copy must not cast unicode IndexVariable to object dtype."""
    for strings in [['foo', 'bar'], ['a']]:
        v = IndexVariable('x', strings)
        assert v.dtype.kind == 'U', "precondition: dtype should be unicode"
        for deep in [True, False]:
            w = v.copy(deep=deep)
            assert w.dtype == v.dtype, (
                f"copy(deep={deep}) changed dtype from {v.dtype} to {w.dtype}"
            )
            assert isinstance(w._data, PandasIndexAdapter)
```

Use a helper postcondition:

```python
def assert_dtype_preserved(original, copied, deep):
    assert copied.dtype == original.dtype, (
        f"copy(deep={deep}): dtype {original.dtype} -> {copied.dtype}"
    )
```

Apply `assert_dtype_preserved` in every copy test that touches an `IndexVariable` with string/unicode data.

### test_dataset.py — extend `test_copy`

After the existing deep-copy block (line 2064), add:

```python
# Regression: deep copy must not cast unicode coord dtype to object
ds_str = xr.Dataset(coords={'x': ['foo'], 'y': ('x', ['bar'])},
                    data_vars={'z': ('x', ['baz'])})
for copied in [ds_str.copy(deep=True), deepcopy(ds_str)]:
    assert copied.coords['x'].dtype == ds_str.coords['x'].dtype
    assert copied.coords['y'].dtype == ds_str.coords['y'].dtype
for copied in [ds_str.copy(deep=False), copy(ds_str)]:
    assert copied.coords['x'].dtype == ds_str.coords['x'].dtype
```

### test_dataarray.py — add unicode dtype preservation test

```python
def test_copy_unicode_coord_dtype_preserved():
    da = xr.DataArray([1], dims=['x'], coords={'x': ['foo']})
    for deep in [True, False]:
        copied = da.copy(deep=deep)
        assert copied.coords['x'].dtype == da.coords['x'].dtype, (
            f"copy(deep={deep}) changed coord dtype"
        )
```

## The fix

In `xarray/core/variable.py`, line 1950, change:

```python
# BEFORE
data = PandasIndexAdapter(self._data.array.copy(deep=True))
```

to:

```python
# AFTER
data = PandasIndexAdapter(self._data.array.copy(deep=True),
                          dtype=self._data.dtype)
```

This is a one-line fix. `self._data` is a `PandasIndexAdapter`; `self._data.dtype` is the original dtype stored at construction time, which correctly records `<U3` etc. Passing it through preserves the dtype across the deep copy.

## Invariants

BehaviorPreservation(IndexVariable.copy, dtype): `v.copy(deep=any).dtype == v.dtype` for all valid `IndexVariable` instances. This must hold for both `deep=True` and `deep=False`.

DtypeRoundtrip(IndexVariable): constructing an `IndexVariable` from string data and then copying it (shallow or deep) must produce an object with identical `.dtype` to the original. No implicit widening to `object`.

## Patterns

- **BehaviorPreservation** for dtype: write the assertion as `assert copied.dtype == original.dtype` driven by a parametrized loop over `deep in [True, False]` — do NOT hand-enumerate expected dtypes. Follow the pattern of `test_copy` in `test_variable.py:480`.

## Enumerations

Before implementing, the agent MUST verify:

- **Callers of `PandasIndexAdapter(...)` without `dtype=`**: grep for `PandasIndexAdapter(` in the codebase and confirm no other call site omits `dtype` when copying an existing adapter (the only known site is `variable.py:1950`).
- **`deep` flag paths in `IndexVariable.copy`**: `deep=True` (line 1945–1950), `deep=False` (line 1952), `data` provided (line 1954–1957). All three paths must be checked — the fix only touches the `deep=True` path.
- **Copy entry points that reach `IndexVariable.copy`**: `Variable.copy`, `DataArray.copy`, `Dataset.copy`, `copy.copy()` (via `__copy__`), `copy.deepcopy()` (via `__deepcopy__`). All five must be covered by regression tests.

## DO NOT change

- `PandasIndexAdapter.__init__` signature or behavior — the fix must stay in `IndexVariable.copy`, not in the adapter
- `Variable.copy` (lines 743–831) — it already works correctly
- `as_compatible_data` — unrelated to this bug
- Any test not related to copy/dtype

## Configuration

No configuration values involved. No hardcoded dtype strings in the fix — use `self._data.dtype` directly.
