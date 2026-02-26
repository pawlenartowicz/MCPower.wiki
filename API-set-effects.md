# API: set_effects()

---

## Signature

```python
model.set_effects(effects_string: str) -> MCPower
```

## Description

Sets the standardized effect sizes (beta weights) for each predictor in the model. Effect sizes represent the expected change in the outcome (in standard deviations) per one standard deviation change in the predictor. This is a required step before running any analysis -- without effect sizes, MCPower cannot simulate data.

Each call to `set_effects()` replaces the pending effects string. If you need to update previously set effects after running an analysis, simply call `set_effects()` again — the next `find_power()` or `find_sample_size()` call will merge the new effects with the previously applied ones. Returns `self` for method chaining.

## Parameters

| Parameter | Type | Default | Valid Values | Description |
|---|---|---|---|---|
| `effects_string` | `str` | **required** | Comma-separated `name=value` pairs | Effect size assignments. Values are standardized regression coefficients (beta weights). Negative values are allowed. |

## String Format

### Basic Syntax

Comma-separated `name=value` pairs:

```python
model.set_effects("x1=0.5, x2=0.3")
```

### Interaction Effects

Use `:` notation for interaction terms:

```python
model.set_effects("x1=0.5, x2=0.3, x1:x2=0.2")
```

### Factor Variables

Assign different effects per level using bracket notation:

```python
# Integer-indexed levels (no uploaded data or named levels)
model.set_effects("group[2]=0.4, group[3]=0.6")

# Named levels (after set_factor_levels or upload_data)
model.set_effects("group[drug_a]=0.4, group[drug_b]=0.6")
```

### Updating Effects

After running an analysis, a new `set_effects()` updates (merges with) the previously applied effects:

```python
model.set_effects("x1=0.5, x2=0.3")
model.find_power(sample_size=100)
model.set_effects("x2=0.4")  # x1 remains 0.5, x2 is now 0.4
model.find_power(sample_size=100)  # uses x1=0.5, x2=0.4
```

## Quick Example

```python
from mcpower import MCPower

model = MCPower("y = treatment + motivation + treatment:motivation")
model.set_variable_type("treatment=binary")
model.set_effects("treatment=0.5, motivation=0.3, treatment:motivation=0.2")
model.find_power(sample_size=100)
```

## Notes

- Effect sizes are **standardized** -- they represent the change in outcome (in SDs) per 1 SD change in the predictor.
- For binary predictors, the effect size represents the difference between the two groups in standard deviation units (equivalent to Cohen's d).
- For factor variables, each dummy's effect size represents the difference between that level and the reference level.
- A common guideline: 0.2 = small, 0.5 = medium, 0.8 = large (Cohen's conventions).
- The method raises `TypeError` if the argument is not a string and `ValueError` if it is empty.

## See Also

- [Effect Sizes](Concept-Effect-Sizes) -- Understanding and choosing effect sizes
- [API: set_factor_levels()](API-set-factor-levels) -- Define named factor levels for bracket notation
- [API: set_variable_type()](API-set-variable-type) -- Declare binary/factor variables before setting effects
- [Tutorial: Your First Power Analysis](Tutorial-First-Analysis) -- Complete walkthrough including effect sizes
