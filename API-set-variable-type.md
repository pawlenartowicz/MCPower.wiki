# API: set_variable_type()

---

## Signature

```python
model.set_variable_type(variable_types_string: str) -> MCPower
```

## Description

Sets the statistical distribution type for one or more predictor variables. By default all predictors are treated as standard normal (continuous). Use this method to declare variables as binary, categorical (factor), or to specify non-normal distributions such as skewed or uniform. Factor variables are automatically expanded into dummy variables.

Multiple calls **update** previously set types rather than resetting them. Returns `self` for method chaining.

## Parameters

| Parameter | Type | Default | Valid Values | Description |
|---|---|---|---|---|
| `variable_types_string` | `str` | **required** | Comma-separated `name=type` pairs | Variable type assignments. See [Supported Types](#supported-types) for the full list. |

## Supported Types

| Type String | Description | Generated Distribution |
|---|---|---|
| `normal` | Standard normal (default) | N(0, 1) |
| `binary` | Binary variable with 50/50 split | Bernoulli(0.5) |
| `(binary, p)` | Binary with custom proportion | Bernoulli(p), where 0 < p < 1 |
| `(factor, k)` | Factor with k levels, equal proportions | k-1 dummy variables |
| `(factor, p1, p2, ..., pk)` | Factor with custom level proportions | k-1 dummies; proportions are normalized to sum to 1 |
| `right_skewed` | Right-skewed (heavy right tail) | Chi-squared-like transform |
| `left_skewed` | Left-skewed (heavy left tail) | Mirrored right-skew |
| `high_kurtosis` | Heavy-tailed (leptokurtic) | t-distribution (df=3) |
| `uniform` | Uniform distribution | U(0, 1) transformed |

## String Format

### Basic Syntax

```python
model.set_variable_type("treatment=binary, condition=(factor,3)")
```

### Binary with Custom Proportion

```python
model.set_variable_type("treatment=(binary,0.3)")  # 30% in treatment group
```

### Factor with Equal Proportions

```python
model.set_variable_type("condition=(factor,3)")  # 3 levels, ~33% each
```

### Factor with Custom Proportions

```python
# 3 levels with proportions 20%, 50%, 30% -- must sum to 1.0
model.set_variable_type("group=(factor,0.2,0.5,0.3)")
```

### Multiple Assignments

```python
model.set_variable_type(
    "treatment=binary, condition=(factor,3), income=right_skewed"
)
```

### Updating Types

Calling again updates existing entries without clearing others:

```python
model.set_variable_type("x1=binary, x2=right_skewed")
model.set_variable_type("x2=normal")  # x1 remains binary, x2 is now normal
```

## Quick Example

```python
from mcpower import MCPower

model = MCPower("y = treatment + condition + income")
model.set_variable_type("treatment=binary, condition=(factor,3), income=right_skewed")
model.set_effects("treatment=0.5, condition[2]=0.3, condition[3]=0.4, income=0.2")
model.find_power(sample_size=150)
```

## Notes

- Factor variables create k-1 dummy variables (level 1 is the reference by default). After declaring a factor, use bracket notation in `set_effects()` to assign effects to each dummy.
- When `upload_data()` is used, variable types are auto-detected and typically do not need to be set manually. Use `set_variable_type()` to override auto-detection.
- The method raises `TypeError` if the argument is not a string.
- Validation of types and proportions happens when `find_power()` or `find_sample_size()` is called.

## See Also

- [Variable Types](Concept-Variable-Types) -- Full guide to variable types and distributions
- [API: set_effects()](API-set-effects) -- Setting effect sizes for typed variables
- [API: set_factor_levels()](API-set-factor-levels) -- Define named factor levels
- [API: upload_data()](API-upload-data) -- Automatic type detection from empirical data
