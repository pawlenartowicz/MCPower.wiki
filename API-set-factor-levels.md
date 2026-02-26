# API: set_factor_levels()

---

## Signature

```python
model.set_factor_levels(spec: str) -> MCPower
```

## Description

Defines named factor levels for categorical variables without requiring uploaded data. This gives dummy variables meaningful names (e.g., `group[drug_a]` instead of `group[2]`), making effect specifications and results easier to read. The first listed level becomes the reference level and does not receive its own dummy variable.

Use this when you want descriptive level names but do not have empirical data to upload. Returns `self` for method chaining.

## Parameters

| Parameter | Type | Default | Valid Values | Description |
|---|---|---|---|---|
| `spec` | `str` | **required** | `"var=level1,level2,..."` format | Factor level definitions. Multiple factors are separated by `;`. Each factor must have at least 2 levels. Variables must exist in the formula. |

## String Format

### Single Factor

The first listed level is the reference (omitted from dummies):

```python
model.set_factor_levels("group=control,drug_a,drug_b")
# Creates dummies: group[drug_a], group[drug_b]
# Reference level: control
```

### Multiple Factors

Separate multiple factor definitions with `;`:

```python
model.set_factor_levels("group=control,drug_a,drug_b; dose=low,medium,high")
# group dummies: group[drug_a], group[drug_b]   (reference: control)
# dose dummies:  dose[medium], dose[high]        (reference: low)
```

### Using Named Levels with set_effects

After defining named levels, use the level names in bracket notation:

```python
model.set_factor_levels("group=control,drug_a,drug_b")
model.set_effects("group[drug_a]=0.4, group[drug_b]=0.6")
```

## Quick Example

```python
from mcpower import MCPower

model = MCPower("y = group + age")
model.set_variable_type("group=(factor,3)")
model.set_factor_levels("group=placebo,low_dose,high_dose")
model.set_effects("group[low_dose]=0.3, group[high_dose]=0.6, age=0.2")
model.find_power(sample_size=120)
```

## Notes

- The variable must already exist in the formula. The method raises `TypeError` if the argument is not a string, and `ValueError` at apply time if the variable is not found or has fewer than 2 levels.
- The variable should be declared as a factor (via `set_variable_type()`) before or after calling `set_factor_levels()`. MCPower applies settings in the correct order regardless of call sequence.
- If you upload data with `upload_data()` and `preserve_factor_level_names=True` (the default), level names are extracted automatically from the data. In that case, `set_factor_levels()` is typically unnecessary.
- Level names cannot contain commas, semicolons, or equals signs.

## See Also

- [API: set_variable_type()](API-set-variable-type) -- Declare factor variables
- [API: set_effects()](API-set-effects) -- Set effects using named level bracket notation
- [API: upload_data()](API-upload-data) -- Automatic named levels from empirical data
- [ANOVA & Post-Hoc Tests](Tutorial-ANOVA-PostHoc) -- Factor comparisons and post-hoc tests
- [Variable Types](Concept-Variable-Types) -- Factor variable concepts
