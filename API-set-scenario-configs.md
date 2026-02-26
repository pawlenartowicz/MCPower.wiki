# API: set_scenario_configs

---

## Signature

```python
model.set_scenario_configs(configs_dict: dict) -> MCPower
```

## Description

Customizes the scenario analysis parameters used when `scenarios=True` (or a list of scenario names) is passed to `find_power()` or `find_sample_size()`. Provided configs are **merged** with the optimistic (zero-perturbation) defaults, so you only need to specify the keys you want to change. New scenario names are also supported.

Scenario analysis runs the power simulation under multiple assumption-violation profiles. The three default scenarios are:

- **Optimistic** -- The user's exact settings with no perturbations (all values zero/normal).
- **Realistic** -- Moderate assumption violations.
- **Doomer** -- Severe assumption violations.

Returns `self` for method chaining.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `configs_dict` | `dict` | required | Mapping of scenario names to configuration dicts. |

### Raises

- **TypeError** -- If `configs_dict` is not a dictionary.

## Configuration Keys

### General Keys (All Model Types)

| Key | Type | Default (Realistic) | Default (Doomer) | Description |
|---|---|---|---|---|
| `heterogeneity` | `float` | `0.2` | `0.4` | Effect size heterogeneity. SD of per-simulation effect multiplier. |
| `heteroskedasticity` | `float` | `0.1` | `0.2` | Correlation between predicted values and error SD. |
| `correlation_noise_sd` | `float` | `0.2` | `0.4` | SD of noise added to predictor correlations. |
| `distribution_change_prob` | `float` | `0.3` | `0.6` | Probability that a variable's distribution is swapped. |
| `new_distributions` | `list` | `["right_skewed", "left_skewed", "uniform"]` | same | Replacement distributions for swapped variables. |

### Residual Perturbation Keys (All Model Types)

These control non-normal residual (error) distributions. They work for **all model types** (OLS and mixed models).

| Key | Type | Default (Realistic) | Default (Doomer) | Description |
|---|---|---|---|---|
| `residual_dists` | `list[str]` | `["heavy_tailed", "skewed"]` | same | Pool of non-normal distributions. Per-simulation, one is randomly picked. |
| `residual_change_prob` | `float` | `0.3` | `0.8` | Probability that residuals use a non-normal distribution per simulation. |
| `residual_df` | `int` | `10` | `5` | Degrees of freedom for heavy-tailed (t) or skewed (chi-squared) residuals. |

### Mixed Model Keys (Cluster Models Only)

These keys are only consumed when cluster specifications are present (mixed-effects models). They are ignored for OLS analyses.

| Key | Type | Default (Realistic) | Default (Doomer) | Description |
|---|---|---|---|---|
| `icc_noise_sd` | `float` | `0.15` | `0.30` | SD of multiplicative noise on τ² (ICC jitter). |
| `random_effect_dist` | `str` | `"heavy_tailed"` | `"heavy_tailed"` | Distribution of random effects (`"normal"`, `"heavy_tailed"`, or `"skewed"`). |
| `random_effect_df` | `int` | `5` | `3` | Degrees of freedom when `random_effect_dist ≠ "normal"`. |

## Quick Example

```python
from mcpower import MCPower

model = MCPower("outcome = treatment + motivation")
model.set_variable_type("treatment=binary")
model.set_effects("treatment=0.5, motivation=0.3")

# Override realistic scenario parameters
model.set_scenario_configs({
    "realistic": {
        "heterogeneity": 0.3,
        "heteroskedasticity": 0.15,
    },
})

model.find_sample_size(
    target_test="treatment",
    from_size=50, to_size=300,
    scenarios=True,
)
```

### Override Mixed Model Parameters

```python
model = MCPower("y ~ treatment + (1|school)")
model.set_cluster("school", ICC=0.2, n_clusters=20)
model.set_effects("treatment=0.5")

model.set_scenario_configs({
    "realistic": {
        "icc_noise_sd": 0.10,
        "random_effect_dist": "normal",
    },
    "doomer": {
        "icc_noise_sd": 0.40,
        "random_effect_df": 2,
        "residual_df": 3,
    },
})

model.find_power(sample_size=1000, scenarios=True)
```

### Add a Custom Scenario

Custom scenarios inherit all default (optimistic) values, so you only need to specify the keys you want to change:

```python
model.set_scenario_configs({
    "extreme": {
        "heterogeneity": 0.6,
        "heteroskedasticity": 0.4,
        "correlation_noise_sd": 0.5,
        "distribution_change_prob": 0.8,
    },
})

model.find_power(sample_size=200, scenarios=True)
# Runs: optimistic, realistic, doomer, AND extreme
```

### Run Only Specific Scenarios

Pass a list of scenario names (case-insensitive) to run only those scenarios:

```python
model.find_power(sample_size=200, scenarios=["optimistic", "extreme"])
# Runs only: optimistic and extreme (skips realistic and doomer)
```

This is useful when you want to compare your baseline against a specific custom scenario without running all of them. Unknown names raise a `ValueError` listing the available scenarios.

## See Also

- [Tutorial: Custom Scenarios](Tutorial-Custom-Scenarios) -- Step-by-step guide with field-specific examples
- [Scenario Analysis](Concept-Scenario-Analysis) -- Conceptual guide to scenario analysis
- [API Reference](API-Reference) -- Full method listing
