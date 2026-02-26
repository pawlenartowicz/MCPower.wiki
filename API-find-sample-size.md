# API: find_sample_size()

---

## Signature

```python
model.find_sample_size(
    target_test: str = "all",
    from_size: int = 30,
    to_size: int = 200,
    by: int = 5,
    correction: Optional[str] = None,
    print_results: bool = True,
    scenarios: Union[bool, list[str]] = False,
    summary: str = "short",
    return_results: bool = False,
    test_formula: str = "",
    progress_callback = None,
    cancel_check = None,
) -> Optional[dict]
```

## Description

Finds the minimum sample size needed to achieve the target power level (default 80%) by running Monte Carlo simulations at each sample size in the specified range. The method sweeps from `from_size` to `to_size` in steps of `by`, computing power at each point, and reports the first sample size that meets or exceeds the target. Use this when you know the effect sizes you expect but need to determine how many participants to recruit.

Automatically applies all pending settings before running if any have changed since the last call.

## Parameters

| Parameter | Type | Default | Valid Values | Description |
|---|---|---|---|---|
| `target_test` | `str` | `"all"` | See [target_test options](API-find-power#target-test-options) | Which effects to test. Same syntax as `find_power()`. |
| `from_size` | `int` | `30` | >= 20 (and >= 15 + number of predictors) | Minimum sample size to search. |
| `to_size` | `int` | `200` | > `from_size` | Maximum sample size to search. |
| `by` | `int` | `5` | >= 1 | Step size between consecutive sample sizes. |
| `correction` | `str` or `None` | `None` | `None`, `"bonferroni"`, `"holm"`, `"fdr"`, `"benjamini-hochberg"`, `"tukey"` | Multiple comparison correction method. `"fdr"` and `"benjamini-hochberg"` are aliases. `"tukey"` requires post-hoc contrasts in `target_test`. |
| `print_results` | `bool` | `True` | `True`, `False` | Print a formatted results table to stdout. |
| `scenarios` | `bool` or `list[str]` | `False` | `True`, `False`, or list of scenario names | Controls scenario analysis. `True` runs all configured scenarios. A list of names (case-insensitive) runs only the specified scenarios, e.g. `["optimistic", "extreme"]`. |
| `summary` | `str` | `"short"` | `"short"`, `"long"` | Output detail level. |
| `return_results` | `bool` | `False` | `True`, `False` | Return the results as a Python dictionary. |
| `test_formula` | `str` | `""` | Valid formula string | Formula for statistical testing. Data is always generated using the constructor formula, but the analysis model uses this formula instead. The test formula must be a subset of the generation formula variables. Leave empty to use the same formula for both. If the formula contains random effects like `(1\|school)`, analysis switches to mixed model testing. |
| `progress_callback` | `None`, `False`, or callable | `None` | See [progress callback](API-find-power#progress-callback) | Controls progress reporting. Total spans all sample sizes x simulations. |
| `cancel_check` | callable or `None` | `None` | Callable returning `bool` | Optional function that returns `True` to abort the analysis mid-run. Primarily used for GUI integration. |

## Returns

- **`None`** when `return_results=False` (the default).
- **`dict`** when `return_results=True`, containing:
  - `result["model"]` -- metadata (formula, alpha, target power, search range)
  - `result["results"]` -- per-sample-size power estimates and first-achieved sizes for each tested effect

## Quick Example

```python
from mcpower import MCPower

model = MCPower("y = treatment + age")
model.set_effects("treatment=0.4, age=0.2")
model.set_variable_type("treatment=binary")

# Search from 30 to 300 in steps of 10
model.find_sample_size(from_size=30, to_size=300, by=10)

# Programmatic access
result = model.find_sample_size(
    target_test="treatment",
    from_size=50,
    to_size=500,
    by=25,
    return_results=True,
    print_results=False,
)
```

## Notes

- The target power level is set via `model.set_power()` (default: 80%).
- If no sample size in the range achieves target power, the results indicate this -- consider widening the range or increasing effect sizes.
- For mixed models, each sample size refers to the **total** number of observations across all clusters.
- Progress reporting spans all sample sizes multiplied by the number of simulations, so the total count is larger than a single `find_power()` call.

## Test Formula Example

Generate data with a full model but test with a reduced model to evaluate model misspecification:

```python
model = MCPower("y = x1 + x2 + x3")
model.set_effects("x1=0.5, x2=0.3, x3=0.2")

# Full model (default)
model.find_sample_size(target_test="x1, x2, x3")

# Reduced model (omit x3 from analysis)
result = model.find_sample_size(target_test="x1, x2",
                                test_formula="y = x1 + x2",
                                return_results=True, print_results=False)
# result contains sample sizes for x1 and x2 only
```

See [Tutorial: Using test_formula](Tutorial-Test-Formula) for more examples including mixed-model cross-testing.

## See Also

- [API: find_power()](API-find-power) -- Estimate power at a fixed sample size
- [Tutorial: Finding Sample Size](Tutorial-Sample-Size) -- Step-by-step sample size determination
- [Multiple Testing Corrections](Tutorial-Multiple-Testing) -- Correction methods explained
- [Scenario Analysis](Concept-Scenario-Analysis) -- Robustness testing under assumption violations
