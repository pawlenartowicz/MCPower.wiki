# API: find_power()

---

## Signature

```python
model.find_power(
    sample_size: int,
    target_test: str = "all",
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

Estimates statistical power for a given sample size by running Monte Carlo simulations. Each simulation generates a synthetic dataset, fits the model, and tests the specified effects. Power is the proportion of simulations that produce a significant result (p < alpha). This is the primary analysis method -- use it when you already know your sample size and want to determine whether it provides adequate power.

Automatically applies all pending settings before running if any have changed since the last call.

## Parameters

| Parameter | Type | Default | Valid Values | Description |
|---|---|---|---|---|
| `sample_size` | `int` | **required** | >= 20 (and >= 15 + number of predictors) | Number of observations per simulation. For mixed models, this is the total number of observations across all clusters. |
| `target_test` | `str` | `"all"` | See [Target Test Options](#target-test-options) | Which effects to test for significance. |
| `correction` | `str` or `None` | `None` | `None`, `"bonferroni"`, `"holm"`, `"fdr"`, `"benjamini-hochberg"`, `"tukey"` | Multiple comparison correction method. `"fdr"` and `"benjamini-hochberg"` are aliases. `"tukey"` requires post-hoc contrasts in `target_test`. |
| `print_results` | `bool` | `True` | `True`, `False` | Print a formatted results table to stdout. |
| `scenarios` | `bool` or `list[str]` | `False` | `True`, `False`, or list of scenario names | Controls scenario analysis. `True` runs all configured scenarios. A list of names (case-insensitive) runs only the specified scenarios, e.g. `["optimistic", "extreme"]`. |
| `summary` | `str` | `"short"` | `"short"`, `"long"` | Output detail level. `"long"` includes additional diagnostics. |
| `return_results` | `bool` | `False` | `True`, `False` | Return the results as a Python dictionary. |
| `test_formula` | `str` | `""` | Valid formula string | Formula for statistical testing. Data is always generated using the constructor formula, but the analysis model uses this formula instead. The test formula must be a subset of the generation formula variables. Leave empty to use the same formula for both. If the formula contains random effects like `(1\|school)`, analysis switches to mixed model testing. |
| `progress_callback` | `None`, `False`, or callable | `None` | See [Progress Callback](#progress-callback) | Controls progress reporting during simulations. |
| `cancel_check` | callable or `None` | `None` | Callable returning `bool` | Optional function that returns `True` to abort the analysis mid-run. Checked between simulations. Primarily used for GUI integration. |

## Target Test Options

| Value | Meaning |
|---|---|
| `"all"` | Overall F-test plus all individual fixed effects (no post-hoc contrasts) |
| `"overall"` | Overall model F-test only |
| `"x1"` | A specific predictor by name |
| `"x1, x2"` | Comma-separated list of specific tests |
| `"group[1] vs group[2]"` | Post-hoc pairwise comparison between two factor levels |
| `"all-posthoc"` | All pairwise contrasts for every factor variable |
| `"-overall"` | Exclude a test (prefix with `-`); use with keywords like `"all, -overall"` |
| `"all, all-posthoc, -overall"` | Combine keywords and exclusions |

Duplicate tests in the resolved list raise a `ValueError`.

## Correction Options

| Value | Method |
|---|---|
| `None` | No correction |
| `"bonferroni"` | Bonferroni correction (conservative) |
| `"holm"` | Holm-Bonferroni step-down (less conservative than Bonferroni) |
| `"fdr"` or `"benjamini-hochberg"` | Benjamini-Hochberg false discovery rate |
| `"tukey"` | Tukey HSD (requires at least one post-hoc contrast in `target_test`) |

## Progress Callback

| Value | Behavior |
|---|---|
| `None` (default) + `print_results=True` | Automatic `PrintReporter` on stderr |
| `None` + `print_results=False` | Silent (no progress output) |
| `callable(current: int, total: int)` | Custom callback invoked periodically |
| `False` | Explicitly disable all progress reporting |

## Returns

- **`None`** when `return_results=False` (the default).
- **`dict`** when `return_results=True`, containing:
  - `result["model"]` -- metadata (formula, sample size, alpha, n_simulations)
  - `result["results"]["individual_powers"]` -- dict of power per effect (e.g., `{"treatment": 85.2, "overall": 96.1}`)
  - `result["results"]["individual_powers_corrected"]` -- present when a correction is applied

## Quick Example

```python
from mcpower import MCPower

model = MCPower("y = x1 + x2 + x1:x2")
model.set_effects("x1=0.5, x2=0.3, x1:x2=0.2")

# Basic usage (prints results to stdout)
model.find_power(sample_size=100)

# Programmatic access with correction
result = model.find_power(
    sample_size=200,
    target_test="x1, x2",
    correction="bonferroni",
    return_results=True,
    print_results=False,
)
```

## Test Formula Example

Generate data with a full model but test with a reduced model to evaluate model misspecification:

```python
model = MCPower("y = x1 + x2 + x3")
model.set_effects("x1=0.5, x2=0.3, x3=0.2")

# Full model (default)
model.find_power(100)

# Reduced model (omit x3 from analysis)
result = model.find_power(100, test_formula="y = x1 + x2",
                          return_results=True, print_results=False)
# result contains power for x1 and x2 only
```

See [Tutorial: Using test_formula](Tutorial-Test-Formula) for more examples including mixed-model cross-testing.

## See Also

- [API: find_sample_size()](API-find-sample-size) -- Find the minimum sample size for target power
- [Tutorial: Your First Power Analysis](Tutorial-First-Analysis) -- Step-by-step walkthrough
- [Multiple Testing Corrections](Tutorial-Multiple-Testing) -- When and how to apply corrections
- [ANOVA & Post-Hoc Tests](Tutorial-ANOVA-PostHoc) -- Post-hoc pairwise comparisons
- [Scenario Analysis](Concept-Scenario-Analysis) -- Robustness testing under assumption violations
