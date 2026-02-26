# API: set_simulations / set_parallel / set_max_failed_simulations

---

## set_simulations

### Signature

```python
model.set_simulations(n_simulations: int, model_type: str = None) -> MCPower
```

### Description

Sets the number of Monte Carlo simulations used to estimate power. More simulations yield more precise power estimates at the cost of longer runtime.

MCPower maintains **separate simulation counts** for OLS (linear regression) and mixed-effects models. The `model_type` parameter controls which count is updated. When `model_type` is `None`, both counts are set to the same value.

Returns `self` for method chaining.

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `n_simulations` | `int` | required | Number of simulations. Must be a positive integer. |
| `model_type` | `str` or `None` | `None` | Which simulation count to update: `None` sets both OLS and mixed-model counts, `"linear"` sets only the OLS count, `"mixed"` sets only the mixed-model count. |

#### Default Simulation Counts

| Model Type | Default Count |
|---|---|
| OLS (linear regression) | 1,600 |
| Mixed-effects models | 800 |

Mixed-effects models use fewer simulations by default because each simulation is more computationally expensive (LME fitting vs. OLS).

#### Raises

- **ValueError** -- If `n_simulations` is not a positive integer or `model_type` is not one of `None`, `"linear"`, `"mixed"`.

### Quick Example

```python
from mcpower import MCPower

# Set both OLS and mixed to the same count
model = MCPower("y = x1 + x2")
model.set_simulations(3200)
model.set_effects("x1=0.5, x2=0.3")
model.find_power(sample_size=100)

# Set OLS and mixed independently
model = MCPower("satisfaction ~ treatment + (1|school)")
model.set_simulations(2000, model_type="linear")
model.set_simulations(1000, model_type="mixed")

# Method chaining
model = (
    MCPower("y = x1 + x2")
    .set_simulations(3200)
    .set_effects("x1=0.5, x2=0.3")
)
```

#### Precision vs. Runtime

| Simulations | Approximate SE of Power Estimate | Use Case |
|---|---|---|
| 400 | ~2.5% | Quick exploration |
| 800 | ~1.8% | Mixed-model default |
| 1,600 | ~1.2% | OLS default; good for most analyses |
| 5,000 | ~0.7% | High-precision estimates |
| 10,000 | ~0.5% | Publication-quality precision |

The standard error of a power estimate at 80% power is approximately `sqrt(0.8 * 0.2 / n_sims)`.

---

## set_parallel

### Signature

```python
model.set_parallel(enable: Union[bool, str] = True, n_cores: int = None) -> MCPower
```

### Description

Controls whether MCPower distributes simulation work across multiple CPU cores using `joblib`. Parallelization can speed up large analyses, particularly for mixed-effects models where each simulation involves iterative LME fitting.

The default mode is `"mixedmodels"`, which enables parallelization **only** for mixed-effects analyses. Standard OLS models stay sequential because the C++ backend is already fast enough that parallelization overhead outweighs the benefit at default simulation counts.

Returns `self` for method chaining.

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `enable` | `bool` or `str` | `True` | Parallelization mode (see table below). Note: the constructor initializes parallel mode to `"mixedmodels"`, but `set_parallel()` defaults to `True`. |
| `n_cores` | `int` or `None` | `None` | Number of CPU cores to use. Defaults to `cpu_count // 2`. |

#### Parallelization Modes

| Value | Behavior |
|---|---|
| `True` | Parallel processing for all analyses (OLS and mixed). |
| `False` | Sequential processing only. |
| `"mixedmodels"` | Parallel only for mixed-model analyses; OLS stays sequential. **(Default)** |

#### Notes on n_cores

- When `n_cores` is `None`, MCPower uses half the available CPU cores (`cpu_count // 2`).
- Setting `n_cores=1` is equivalent to `enabled=False`.
- Using more cores than physically available provides no benefit and may hurt performance due to context-switching overhead.

#### Requirements

- Requires `joblib` to be installed. If `joblib` is not available, MCPower falls back to sequential processing with a warning.

### Quick Example

```python
from mcpower import MCPower

# Default: parallel for mixed models only
model = MCPower("y ~ treatment + (1|school)")
model.set_cluster("school", ICC=0.2, n_clusters=20)
model.set_effects("treatment=0.5")
model.find_power(sample_size=1000)  # Runs in parallel automatically

# Force parallel for OLS (useful with very high simulation counts)
model = MCPower("y = x1 + x2 + x3 + x4 + x5")
model.set_effects("x1=0.5, x2=0.3, x3=0.2, x4=0.1, x5=0.4")
model.set_simulations(10000)
model.set_parallel(True, n_cores=4)
model.find_power(sample_size=200)

# Disable parallelization entirely
model.set_parallel(False)

# Method chaining
model = (
    MCPower("y ~ treatment + (1|school)")
    .set_cluster("school", ICC=0.2, n_clusters=20)
    .set_effects("treatment=0.5")
    .set_parallel(True, n_cores=8)
)
```

#### When to Use Each Mode

| Scenario | Recommended Mode | Reasoning |
|---|---|---|
| OLS with default 1,600 sims | `"mixedmodels"` (default) | C++ backend is fast enough; parallel overhead not worthwhile. |
| OLS with 5,000+ sims | `True` | High simulation count justifies parallelization overhead. |
| Mixed models | `"mixedmodels"` (default) | LME fitting is expensive; parallel processing helps substantially. |
| Debugging / profiling | `False` | Sequential execution is easier to reason about and profile. |
| Resource-constrained environment | `False` or low `n_cores` | Avoid saturating shared machines. |

---

## set_max_failed_simulations

### Signature

```python
model.set_max_failed_simulations(percentage: float) -> MCPower
```

### Description

Sets the maximum acceptable proportion of failed (non-converging) simulations before the analysis raises an error. This is primarily relevant for **mixed-effects models**, where the iterative LME fitting procedure may occasionally fail to converge.

When a simulation iteration fails to converge, it is discarded. If the failure rate exceeds this threshold, the analysis raises an error rather than returning unreliable power estimates based on too few successful simulations.

Returns `self` for method chaining.

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `percentage` | `float` | `0.03` | Maximum failure rate as a proportion. Range: 0 to 1. |

#### Raises

- **ValueError** -- If `percentage` is not between 0 and 1.

#### Common Thresholds

| Threshold | Meaning | Use Case |
|---|---|---|
| `0.03` | 3% (default) | Random intercept models with adequate sample sizes |
| `0.10` | 10% | Random intercept models with smaller samples or higher ICC |
| `0.20` | 20% | Random slope models |
| `0.30` | 30% | Complex nested models or random slopes with small clusters |

### Quick Example

```python
from mcpower import MCPower

# Random intercept model -- default threshold is usually fine
model = MCPower("satisfaction ~ treatment + (1|school)")
model.set_cluster("school", ICC=0.2, n_clusters=20)
model.set_effects("treatment=0.5")
model.find_power(sample_size=1000)

# Random slopes -- relax the threshold
model = MCPower("y ~ x1 + (1 + x1|school)")
model.set_cluster("school", ICC=0.2, n_clusters=20,
                   random_slopes=["x1"], slope_variance=0.1)
model.set_effects("x1=0.5")
model.set_max_failed_simulations(0.20)
model.find_power(sample_size=1000)

# Nested design -- more tolerance needed
model = MCPower("score ~ treatment + (1|school/classroom)")
model.set_cluster("school", ICC=0.15, n_clusters=10)
model.set_cluster("classroom", ICC=0.10, n_per_parent=3)
model.set_effects("treatment=0.5")
model.set_max_failed_simulations(0.30)
model.find_power(sample_size=1500)
```

#### When Failures Are Expected

Convergence failures are more common when:

- **Small cluster sizes** -- Fewer than 10 observations per cluster increases failure rates.
- **High ICC** -- Strong within-cluster correlation (> 0.4) makes estimation harder.
- **Random slopes** -- More parameters to estimate per cluster.
- **Nested effects** -- Multiple variance components to estimate simultaneously.
- **Scenario analysis (doomer)** -- Perturbed distributions and ICC noise amplify convergence difficulty.

#### Diagnosing High Failure Rates

If you encounter the error "Too many failed simulations", it typically signals an **inadequate design** rather than a software problem. Consider:

1. **Increasing the sample size** -- More observations per cluster improves convergence.
2. **Increasing `n_clusters`** -- More clusters are statistically more informative.
3. **Reducing ICC** -- If plausible for your research context.
4. **Relaxing the threshold** -- As a last resort, if you understand the trade-off.

```python
# Error: too many failed simulations
# Solution: increase sample size or relax threshold
model.set_max_failed_simulations(0.10)  # Allow 10%
```

#### OLS Models

For standard OLS (linear regression) models, convergence failures do not occur. This method has no practical effect on OLS analyses.

---

## See Also

- [API Reference](API-Reference) -- Full method listing
- [Performance & Backends](Concept-Performance) -- Runtime considerations
- [Mixed-Effects Models](Concept-Mixed-Effects) -- Complete guide to mixed-effects support
- [API: set_alpha / set_power / set_seed](API-set-alpha-power-seed) -- Other simulation parameters
