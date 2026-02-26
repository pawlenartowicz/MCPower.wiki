# API: set_alpha / set_power / set_seed

Three methods for configuring the core statistical parameters of a power analysis.

---

## set_alpha

### Signature

```python
model.set_alpha(alpha: float) -> MCPower
```

### Description

Sets the significance level (Type I error rate) used for hypothesis testing. A simulation counts an effect as "detected" when its p-value falls below this threshold.

Returns `self` for method chaining.

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `alpha` | `float` | `0.05` | Significance level. Must satisfy `0 ≤ alpha ≤ 0.25`. |

### Raises

- **ValueError** -- If `alpha` is outside the valid range.

### Quick Example

```python
from mcpower import MCPower

# Use stricter significance threshold
model = MCPower("y = x1 + x2")
model.set_effects("x1=0.5, x2=0.3")
model.set_alpha(0.01)
model.find_power(sample_size=100)

# Chained
model = (
    MCPower("y = x1 + x2")
    .set_effects("x1=0.5, x2=0.3")
    .set_alpha(0.01)
)
```

### Common Alpha Levels

| Alpha | Use Case |
|---|---|
| 0.05 | Standard threshold (default) |
| 0.01 | Stricter threshold, common in some fields |
| 0.005 | Proposed "redefine statistical significance" threshold |
| 0.10 | Exploratory research, pilot studies |

---

## set_power

### Signature

```python
model.set_power(power: float) -> MCPower
```

### Description

Sets the target statistical power level as a percentage. This value is used by `find_sample_size()` to determine when the target has been reached -- it reports the smallest sample size where estimated power meets or exceeds this threshold.

The target power does **not** affect `find_power()`, which simply reports the estimated power at the given sample size regardless of the target.

Returns `self` for method chaining.

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `power` | `float` | `80` | Target power as a percentage (0--100). |

### Raises

- **ValueError** -- If `power` is outside the valid range.

### Quick Example

```python
from mcpower import MCPower

# Require 90% power instead of the default 80%
model = MCPower("y = x1 + x2")
model.set_effects("x1=0.5, x2=0.3")
model.set_power(90)
model.find_sample_size(from_size=50, to_size=300)
```

### Common Power Targets

| Power | Use Case |
|---|---|
| 80% | Standard target (default). Accepted in most fields. |
| 90% | Higher confidence. Common for clinical trials and well-funded studies. |
| 95% | Very conservative. Requires substantially larger samples. |

---

## set_seed

### Signature

```python
model.set_seed(seed: Optional[int] = None) -> MCPower
```

### Description

Sets the random seed for the pseudo-random number generator, enabling reproducible results. When the same seed, formula, effects, and sample size are used, MCPower produces identical power estimates across runs.

Pass `None` to enable fully random (non-reproducible) seeding.

Returns `self` for method chaining.

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `seed` | `int` or `None` | `2137` | Non-negative integer up to 3,000,000,000, or `None` for random seeding. |

### Raises

- **TypeError** -- If `seed` is not an integer or `None`.
- **ValueError** -- If `seed` is negative or exceeds 3,000,000,000.

### Quick Example

```python
from mcpower import MCPower

model = MCPower("y = x1 + x2")
model.set_effects("x1=0.5, x2=0.3")

# Reproducible results
model.set_seed(42)
model.find_power(sample_size=100)  # Always produces the same output

# Random seeding (different results each run)
model.set_seed(None)
model.find_power(sample_size=100)
```

### Notes

- The C++ backend uses `std::mt19937`, while Python uses `numpy.random`. The same seed produces **different** random sequences across backends, but statistical properties (power estimates) are comparable.
- The default seed is `2137`. Change it if you want a different reproducible sequence.

---

## See Also

- [API Reference](API-Reference) -- Full method listing
- [API: set_simulations](API-set-simulations) -- Simulation count configuration
- [Quick Start](Quick-Start) -- Getting started with MCPower
