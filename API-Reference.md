# API Reference

Complete method reference for the MCPower class.

---

## Table of Contents

- [Constructor](#constructor)
- [Core Methods](#core-methods)
  - [find_power](#find_power)
  - [find_sample_size](#find_sample_size)
- [Configuration Methods](#configuration-methods)
  - [set_effects](#set_effects)
  - [set_variable_type](#set_variable_type)
  - [set_correlations](#set_correlations)
  - [set_cluster](#set_cluster)
  - [set_simulations](#set_simulations)
  - [set_alpha](#set_alpha)
  - [set_power](#set_power)
  - [set_seed](#set_seed)
  - [set_parallel](#set_parallel)
  - [set_max_failed_simulations](#set_max_failed_simulations)
  - [set_factor_levels](#set_factor_levels)
  - [set_scenario_configs](#set_scenario_configs)
  - [upload_data](#upload_data)
- [Method Chaining](#method-chaining)
- [Progress Reporting](#progress-reporting)
- [Return Value Structure](#return-value-structure)

---

## Constructor

```python
MCPower(data_generation_formula: str)
```

Creates a new power analysis model from an R-style formula.

```python
from mcpower import MCPower

model = MCPower("y = x1 + x2 + x1:x2")
model = MCPower("y ~ x + (1|school)")
```

See [Model Specification](Model-Specification) for formula syntax.

---

## Core Methods

### find_power

```python
model.find_power(
    sample_size: int,
    target_test: str = "all",
    correction: Optional[str] = None,
    print_results: bool = True,
    scenarios: Union[bool, List[str]] = False,
    summary: str = "short",
    return_results: bool = False,
    test_formula: str = "",
    progress_callback = None,
    cancel_check = None,
)
```

Estimate power at a given sample size.

| Parameter | Default | Description |
|---|---|---|
| `sample_size` | required | Sample size to test |
| `target_test` | `"all"` | Which effects to test. Options: `"all"`, `"overall"`, specific names (e.g., `"treatment"`), comma-separated list, post-hoc syntax (e.g., `"group[1] vs group[2]"`) |
| `correction` | `None` | Multiple testing correction: `"bonferroni"`, `"holm"`, `"fdr"` / `"benjamini-hochberg"`, `"tukey"` (requires post-hoc contrasts in `target_test`). See [API: Correction Methods](API-set-correction). |
| `print_results` | `True` | Print results table to stdout |
| `scenarios` | `False` | `True` (all scenarios), `False`, or list of scenario names |
| `summary` | `"short"` | `"short"` or `"long"` (detailed output with plots) |
| `return_results` | `False` | Return results as a Python dict |
| `test_formula` | `""` | Alternative formula for testing (data generated with constructor formula) |
| `progress_callback` | `None` | `None` (auto), `False` (disable), or callable `(current, total)` |
| `cancel_check` | `None` | Optional callable returning `True` to abort |

### find_sample_size

```python
model.find_sample_size(
    target_test: str = "all",
    from_size: int = 30,
    to_size: int = 200,
    by: int = 5,
    correction: Optional[str] = None,
    print_results: bool = True,
    scenarios: Union[bool, List[str]] = False,
    summary: str = "short",
    return_results: bool = False,
    test_formula: str = "",
    progress_callback = None,
    cancel_check = None,
)
```

Find the minimum sample size for target power.

| Parameter | Default | Description |
|---|---|---|
| `target_test` | `"all"` | Which effects to test |
| `from_size` | `30` | Minimum sample size to search |
| `to_size` | `200` | Maximum sample size to search |
| `by` | `5` | Step size between sample sizes |
| `correction` | `None` | Multiple testing correction: `"bonferroni"`, `"holm"`, `"fdr"`, `"tukey"` |
| `print_results` | `True` | Print results table |
| `scenarios` | `False` | `True` (all scenarios), `False`, or list of scenario names |
| `summary` | `"short"` | `"short"` or `"long"` |
| `return_results` | `False` | Return results dict |
| `test_formula` | `""` | Alternative formula for testing |
| `progress_callback` | `None` | Progress reporting |
| `cancel_check` | `None` | Optional callable returning `True` to abort |

---

## Configuration Methods

All `set_*` methods return `self` for method chaining. They can be called in any order -- MCPower applies them in the correct sequence when the analysis runs.

### set_effects

```python
model.set_effects(effects_string: str) -> MCPower
```

Set effect sizes (standardized regression coefficients). See [Effect Sizes](Concept-Effect-Sizes).

```python
model.set_effects("treatment=0.5, age=0.3, group[2]=0.4, group[3]=0.6")
```

### set_variable_type

```python
model.set_variable_type(variable_types_string: str) -> MCPower
```

Set variable types. See [Variable Types](Concept-Variable-Types).

```python
model.set_variable_type("treatment=binary, condition=(factor,3), income=right_skewed")
model.set_variable_type("treatment=(binary,0.3)")  # 30% proportion
model.set_variable_type("group=(factor,0.2,0.5,0.3)")  # custom proportions
```

### set_correlations

```python
model.set_correlations(correlations_input) -> MCPower
```

Set predictor correlations. Accepts string or numpy matrix. See [Correlations](Concept-Correlations).

```python
model.set_correlations("corr(x1, x2)=0.3, corr(x1, x3)=-0.2")
model.set_correlations("(x1, x2)=0.3")  # shorthand
model.set_correlations(np.array([[1,.4],[.4,1]]))  # matrix
```

### set_cluster

```python
model.set_cluster(
    grouping_var: str,
    ICC: Optional[float] = None,
    n_clusters: int = None,
    cluster_size: int = None,
    random_slopes: list = None,
    slope_variance: float = 0,
    slope_intercept_corr: float = 0,
    n_per_parent: int = None,
) -> MCPower
```

Configure cluster structure for mixed-effects models. See [Mixed-Effects Models](Concept-Mixed-Effects).

| Parameter | Description | Valid Range |
|---|---|---|
| `grouping_var` | Name of the grouping variable | String matching formula |
| `ICC` | Intraclass correlation coefficient | 0 or 0.1-0.9 |
| `n_clusters` | Number of clusters (mutually exclusive with `cluster_size`) | Integer >= 2 |
| `cluster_size` | Observations per cluster | Integer >= 5 |
| `random_slopes` | Predictors with random slopes | List of variable names |
| `slope_variance` | Variance of the random slope | >= 0 |
| `slope_intercept_corr` | Correlation between intercept and slope | -1 to 1 |
| `n_per_parent` | Sub-groups per parent (nested effects) | Positive integer |

**Usage patterns:**

```python
# Random intercept
model.set_cluster("school", ICC=0.2, n_clusters=20)

# Random slopes
model.set_cluster("school", ICC=0.2, n_clusters=20,
                   random_slopes=["x1"], slope_variance=0.1, slope_intercept_corr=0.3)

# Nested: parent first, then child with n_per_parent
model.set_cluster("school", ICC=0.15, n_clusters=10)
model.set_cluster("classroom", ICC=0.10, n_per_parent=3)
```

### set_simulations

```python
model.set_simulations(n_simulations: int, model_type: str = None) -> MCPower
```

Set the number of Monte Carlo simulations. Default: 1,600 for OLS, 800 for mixed models. Higher values increase precision but take longer.

| Parameter | Default | Description |
|---|---|---|
| `n_simulations` | required | Number of simulations (positive integer) |
| `model_type` | `None` | Which count to set: `None` (both), `"linear"` (OLS only), `"mixed"` (mixed models only) |

See [Performance & Backends](Concept-Performance). **Detailed:** [API: set_simulations](API-set-simulations).

### set_alpha

```python
model.set_alpha(alpha: float) -> MCPower
```

Set significance level. Default: 0.05. Valid range: 0 to 0.25.

### set_power

```python
model.set_power(power: float) -> MCPower
```

Set target power level (as percentage). Default: 80. Used by `find_sample_size()` to determine when target is reached.

### set_seed

```python
model.set_seed(seed: Optional[int] = None) -> MCPower
```

Set random seed for reproducible results.

**Detailed:** [API: set_alpha / set_power / set_seed](API-set-alpha-power-seed).

### set_parallel

```python
model.set_parallel(enable: Union[bool, str] = True, n_cores: int = None) -> MCPower
```

Control parallelization. `enable` can be `True`, `False`, or `"mixedmodels"`. The constructor default is `"mixedmodels"`, but `set_parallel()` defaults to `True`. **Detailed:** [API: set_parallel](API-set-simulations#set_parallel).

### set_max_failed_simulations

```python
model.set_max_failed_simulations(percentage: float) -> MCPower
```

Set the maximum proportion of allowed convergence failures for mixed models. Default: 0.03 (3%). Range: 0 to 1. **Detailed:** [API: set_max_failed_simulations](API-set-simulations#set_max_failed_simulations).

```python
model.set_max_failed_simulations(0.10)  # Allow 10% failures
```

### set_factor_levels

```python
model.set_factor_levels(spec: str) -> MCPower
```

Define named factor levels without uploaded data. The first listed level becomes the reference level.

```python
model.set_factor_levels("group=control,drug_a,drug_b")
model.set_factor_levels("group=control,drug_a; dose=low,medium,high")  # multiple factors
```

### set_scenario_configs

```python
model.set_scenario_configs(configs_dict: dict) -> MCPower
```

Customize scenario analysis parameters. Provided configs are merged with defaults: existing scenario keys are updated, new keys are added. See [Scenario Analysis](Concept-Scenario-Analysis). **Detailed:** [API: set_scenario_configs](API-set-scenario-configs).

```python
model.set_scenario_configs({
    "realistic": {"heterogeneity": 0.3, "heteroskedasticity": 0.15},
    "custom_scenario": {"heterogeneity": 0.5, "correlation_noise_sd": 0.3},
})
```

### upload_data

```python
model.upload_data(
    data,
    columns: list = None,
    preserve_correlation: str = "strict",
    data_types: dict = None,
    preserve_factor_level_names: bool = True,
)
```

Upload empirical data. Returns `self` for method chaining. See [Uploading Data](Tutorial-Own-Data).

| Parameter | Default | Description |
|---|---|---|
| `data` | required | pandas DataFrame, dict, numpy array, or list |
| `columns` | `None` | Variable names for numpy/list input (auto-generated if omitted) |
| `preserve_correlation` | `"strict"` | `"no"`, `"partial"`, or `"strict"` |
| `data_types` | `None` | Override auto-detection: `{"var": "continuous"}` or `{"var": ("factor", "ref_level")}` |
| `preserve_factor_level_names` | `True` | When True, factor dummies use original data values as level names |

---

## Method Chaining

All `set_*` methods and `upload_data()` return `self`, enabling chaining.

```python
model = (
    MCPower("y = treatment + motivation + age")
    .set_effects("treatment=0.5, motivation=0.3, age=0.2")
    .set_variable_type("treatment=binary")
    .set_correlations("corr(motivation, age)=0.3")
    .set_alpha(0.01)
)
```

---

## Progress Reporting

**Detailed:** [API: Progress Reporting](API-Progress).

The `progress_callback` parameter controls progress feedback:

| Value | Behavior |
|---|---|
| `None` (default) + `print_results=True` | Auto `PrintReporter()` (stderr) |
| `None` + `print_results=False` | Silent |
| `callable` | Use that callback `(current: int, total: int)` |
| `False` | Explicitly disable progress |

Built-in reporters:

```python
from mcpower import PrintReporter, TqdmReporter

model.find_power(100, progress_callback=PrintReporter())      # stderr text
model.find_power(100, progress_callback=TqdmReporter())       # tqdm bar
model.find_power(100, progress_callback=lambda c, t: None)    # custom
model.find_power(100, progress_callback=False)                 # silent
```

---

## Return Value Structure

**Detailed:** [API: Return Values](API-Return-Values).

When `return_results=True`, both `find_power()` and `find_sample_size()` return a dictionary:

```python
result = model.find_power(sample_size=200, target_test="all", return_results=True, print_results=False)

# Key fields:
result["results"]["individual_powers"]            # {"treatment": 85.2, "overall": 96.1, ...}
result["results"]["individual_powers_corrected"]  # (present when correction is used)
result["model"]["data_formula"]                   # "y = treatment + motivation"
result["model"]["sample_size"]                    # 200
result["model"]["alpha"]                          # 0.05
result["model"]["n_simulations"]                  # 1600
```
