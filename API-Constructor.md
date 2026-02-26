# API: MCPower() Constructor

---

## Signature

```python
from mcpower import MCPower

MCPower(data_generation_formula: str)
```

## Description

Creates a new Monte Carlo power analysis model by parsing an R-style formula string. The formula defines a dependent variable, one or more predictors, optional interactions, and optional random-effect terms for mixed-effects models. Both `=` and `~` are accepted as separators between the dependent variable and predictors.

All model parameters start at their defaults (seed=2137, alpha=0.05, power=80%, 1600 simulations). Configuration methods (`set_*`) can be called in any order after construction -- MCPower applies them in the correct sequence when the analysis runs.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `data_generation_formula` | `str` | **required** | R-style formula specifying the model. Supports main effects (`+`), interactions (`:` and `*`), and random-effect terms (`(1\|group)`, `(1+x\|group)`, `(1\|A/B)`). |

## Formula Syntax

### Separators

Both `=` and `~` work identically:

```python
MCPower("y = x1 + x2")   # equals sign
MCPower("y ~ x1 + x2")   # tilde (R-style)
```

### Formula Patterns

| Pattern                         | Meaning                    | Example                                                   |
| ------------------------------- | -------------------------- | --------------------------------------------------------- |
| `y = x1 + x2`                   | Two main effects           | Additive model with two predictors                        |
| `y = x1 * x2`                   | Main effects + interaction | Expands to `x1 + x2 + x1:x2`                              |
| `y = x1 + x2 + x1:x2`           | Explicit interaction       | Same as above, specified manually                         |
| `y ~ x + (1\|school)`           | Random intercept           | Mixed model with per-school intercepts                    |
| `y ~ x + (1+x\|school)`         | Random intercept + slope   | Mixed model with per-school intercepts and slopes for `x` |
| `y ~ x + (1\|school/classroom)` | Nested random effects      | Classrooms nested within schools                          |

### Naming Rules

- Variable names can contain letters, digits, and underscores
- Must start with a letter or underscore (not a digit)
- Case-sensitive: `Treatment` and `treatment` are different variables
- Unicode letters are supported

## Quick Example

```python
from mcpower import MCPower

# Simple two-predictor model
model = MCPower("score = treatment + age")

# Full factorial with interaction
model = MCPower("y = x1 * x2")

# Mixed-effects model with random intercepts
model = MCPower("satisfaction ~ treatment + motivation + (1|school)")
```

## Defaults After Construction

| Attribute | Default Value |
|---|---|
| `seed` | `2137` |
| `alpha` | `0.05` |
| `power` | `80.0` (percent) |
| `n_simulations` | `1600` (OLS) |
| `n_simulations_mixed_model` | `800` |
| `parallel` | `"mixedmodels"` |
| `max_failed_simulations` | `0.03` (3%) |

## See Also

- [Model Specification](Model-Specification) -- Full formula syntax reference
- [Tutorial: Your First Power Analysis](Tutorial-First-Analysis) -- Step-by-step walkthrough
- [Quick Start](Quick-Start) -- Get running in 2 minutes
- [Mixed-Effects Models](Concept-Mixed-Effects) -- Random-effect formula syntax
