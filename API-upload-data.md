# API: upload_data()

---

## Signature

```python
model.upload_data(
    data,
    columns: Optional[List[str]] = None,
    preserve_correlation: str = "strict",
    data_types: Optional[Dict[str, str]] = None,
    preserve_factor_level_names: bool = True,
)
```

## Description

Uploads empirical data so that simulated data preserves the distribution shapes, correlations, and factor structure of your actual dataset. Variable types are automatically detected from the data. This method is the recommended way to ground a power analysis in real-world distributional properties rather than theoretical assumptions.

Returns `self` for method chaining.

## Parameters

| Parameter | Type | Default | Valid Values | Description |
|---|---|---|---|---|
| `data` | DataFrame, dict, ndarray, or list | **required** | See [Accepted Formats](#accepted-formats) | The empirical data to upload. Must have at least 25 observations. |
| `columns` | `list[str]` or `None` | `None` | List of variable name strings | Variable names for numpy array or list input. Auto-generated as `column_1`, `column_2`, etc. if omitted. Ignored for DataFrame and dict input (names come from column names / keys). |
| `preserve_correlation` | `str` | `"strict"` | `"no"`, `"partial"`, `"strict"` | How to handle correlations between uploaded variables. See [Correlation Modes](#correlation-modes). |
| `data_types` | `dict` or `None` | `None` | See [Type Overrides](#type-overrides) | Override auto-detection for specific variables. |
| `preserve_factor_level_names` | `bool` | `True` | `True`, `False` | When `True` (recommended), factor dummy variables use original data values as level names (e.g., `cyl[6]`, `cyl[8]`). When `False`, uses integer indices. |

## Accepted Formats

| Format | How Names Are Determined |
|---|---|
| **pandas DataFrame** | Column names used automatically |
| **dict** `{str: array-like}` | Dictionary keys used as variable names |
| **numpy ndarray** (2D) | Use `columns` parameter, or auto-named `column_1`, `column_2`, ... |
| **numpy ndarray** (1D) | Single variable; use `columns` for its name |
| **list** (1D or 2D) | Same as numpy array |

## Auto-Detection Rules

Variable types are inferred from the number of unique values in each column:

| Unique Values | Detected Type | Notes |
|---|---|---|
| 1 | Dropped | Constant column, warned and removed |
| 2 | Binary | Mapped to 0/1 |
| 3--6 | Factor | Expanded into dummy variables |
| 7+ | Continuous | Normalized to mean=0, sd=1 |
| String column, 2--20 unique | Factor | String values become level names |
| String column, >20 unique | **Error** | Too many levels for a factor |

## Correlation Modes

### `"strict"` (default)

Bootstraps whole rows from the uploaded data to preserve the exact multivariate relationships between variables. Uploaded variables bypass the normal Cholesky generation pipeline entirely. This is the safest option and recommended for most use cases.

### `"partial"`

Computes a correlation matrix from the uploaded continuous variables and merges it with any user-specified correlations (via `set_correlations()`). Variables are generated using the standard pipeline with the merged correlation structure. User-specified correlations take precedence over data-derived ones.

### `"no"`

No correlation information is extracted from the data. Binary and factor columns use their detected proportions. Continuous columns use lookup-table-based generation. All variables are generated independently (unless the user sets correlations manually).

## Type Overrides

The `data_types` parameter accepts a dictionary to override auto-detection:

### Simple Override

```python
model.upload_data(df, data_types={"hp": "continuous", "cyl": "factor"})
```

Valid type strings: `"binary"`, `"factor"`, `"continuous"`.

### Override with Reference Level

Use a tuple to specify both the type and the reference level:

```python
# Numeric reference level
model.upload_data(df, data_types={"cyl": ("factor", 8)})
# cyl has values [4, 6, 8] -> reference is 8, dummies: cyl[4], cyl[6]

# String reference level
model.upload_data(df, data_types={"origin": ("factor", "USA")})
# origin has values ["Europe", "Japan", "USA"] -> reference is "USA"
```

## Quick Example

```python
import pandas as pd
from mcpower import MCPower

df = pd.read_csv("study_data.csv")

model = MCPower("mpg = hp + wt + cyl")
model.upload_data(df[["hp", "wt", "cyl"]])
# Auto-detected: hp=continuous, wt=continuous, cyl=factor (3 unique values)
# cyl dummies use original values: cyl[6], cyl[8] (reference: cyl[4])

model.set_effects("hp=0.3, wt=0.4, cyl[6]=0.2, cyl[8]=0.5")
model.find_power(sample_size=100)
```

## Notes

- **Chainable.** Like other `set_*` methods, `upload_data()` returns `self` and can be chained.
- **Minimum data size:** The uploaded data must have at least 25 observations. A warning is issued for fewer than 30.
- **Large sample warning:** If the requested `sample_size` exceeds 3x the uploaded data count, a warning is printed about potential extrapolation.
- **Column matching:** Uploaded columns are matched to formula predictors by name. Columns not in the formula are ignored. Formula predictors not in the data use standard generation.
- **String columns:** Columns containing string values are auto-detected as factors (if 2--20 unique values). The first value in sorted order becomes the reference level by default.

## See Also

- [Uploading Data](Tutorial-Own-Data) -- Full conceptual guide to data upload and correlation preservation
- [Tutorial: Using Your Own Data](Tutorial-Own-Data) -- Step-by-step walkthrough with real data
- [API: set_variable_type()](API-set-variable-type) -- Manual type specification (alternative to auto-detection)
- [API: set_factor_levels()](API-set-factor-levels) -- Define named levels without data
- [API: set_correlations()](API-set-correlations) -- Manual correlation specification
