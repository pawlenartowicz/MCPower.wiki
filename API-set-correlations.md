# API: set_correlations()

---

## Signature

```python
model.set_correlations(correlations_input: Union[str, numpy.ndarray]) -> MCPower
```

## Description

Sets the correlation structure between predictor variables. In real-world data, predictors are rarely independent -- specifying realistic correlations improves the accuracy of power estimates. Accepts either a human-readable string format for specific pairs or a full NumPy correlation matrix.

Correlations apply only to non-factor (continuous and binary) predictors. Factor (dummy) variables are generated independently and cannot be correlated via this method. Returns `self` for method chaining.

## Parameters

| Parameter | Type | Default | Valid Values | Description |
|---|---|---|---|---|
| `correlations_input` | `str` or `numpy.ndarray` | **required** | See [Input Formats](#input-formats) | Correlation specification. String for pairwise assignments, or a NumPy matrix for the full correlation structure. |

## Input Formats

### String Format -- Full Syntax

```python
model.set_correlations("corr(x1, x2)=0.3, corr(x1, x3)=-0.2")
```

### String Format -- Shorthand

The `corr()` wrapper is optional:

```python
model.set_correlations("(x1, x2)=0.3, (x1, x3)=-0.2")
```

### NumPy Matrix

Provide a full correlation matrix whose dimensions match the number of non-factor predictors, in their formula order:

```python
import numpy as np

# For a model with predictors x1, x2, x3 (all continuous)
model.set_correlations(np.array([
    [1.0, 0.3, -0.2],
    [0.3, 1.0,  0.1],
    [-0.2, 0.1, 1.0],
]))
```

### Correlation Values

- Valid range: -1 to 1 (exclusive of exact -1 and 1 for off-diagonal entries)
- Diagonal entries must be 1.0 (for matrix input)
- The matrix must be symmetric
- The matrix must be **positive semi-definite** (PSD) -- MCPower validates this and raises an error if the matrix is not PSD

## Quick Example

```python
from mcpower import MCPower

model = MCPower("y = x1 + x2 + x3")
model.set_effects("x1=0.5, x2=0.3, x3=0.2")
model.set_correlations("(x1, x2)=0.4, (x2, x3)=0.2")
model.find_power(sample_size=100)
```

## Notes

- **Factor variables cannot be correlated.** Correlations are defined only between continuous and binary predictors. Attempting to set a correlation involving a factor variable will produce an error at apply time.
- Unspecified pairs default to zero correlation (independence).
- When using `upload_data()` with `preserve_correlation="partial"`, correlations are computed from the data and merged with any user-specified values. With `preserve_correlation="strict"` (the default), the full row-bootstrap approach preserves the empirical correlation structure automatically.
- The method raises `TypeError` if the argument is not a string or NumPy array. PSD validation happens at apply time.

## See Also

- [Correlations](Concept-Correlations) -- Full guide to predictor correlations
- [API: upload_data()](API-upload-data) -- Automatic correlation preservation from empirical data
- [Tutorial: Your First Power Analysis](Tutorial-First-Analysis) -- Adding correlations to a model
