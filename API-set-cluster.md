# API: set_cluster()

---

## Signature

```python
model.set_cluster(
    grouping_var: str,
    ICC: Optional[float] = None,
    n_clusters: Optional[int] = None,
    cluster_size: Optional[int] = None,
    random_slopes: Optional[List[str]] = None,
    slope_variance: float = 0.0,
    slope_intercept_corr: float = 0.0,
    n_per_parent: Optional[int] = None,
) -> MCPower
```

## Description

Configures the clustering structure for a mixed-effects model. The grouping variable must correspond to a random-effect term in the formula (e.g., `(1|school)`). This method defines the intraclass correlation (ICC), the number of clusters, and optionally random slopes or nested grouping. Call it once per random-effect grouping variable.

For non-nested terms, specify either `n_clusters` or `cluster_size` -- the other is derived from the sample size at analysis time. For nested child terms, use `n_per_parent` instead. Returns `self` for method chaining.

## Parameters

| Parameter | Type | Default | Valid Range | Description |
|---|---|---|---|---|
| `grouping_var` | `str` | **required** | Must match a random-effect term in the formula | Name of the grouping variable (e.g., `"school"`). |
| `ICC` | `float` or `None` | `None` (defaults to `0.0`) | 0 or 0.1--0.9 | Intraclass correlation coefficient. Proportion of total variance attributable to between-cluster differences. ICC=0 is allowed but produces a warning. Values outside 0.1--0.9 (except 0) are rejected for numerical stability. |
| `n_clusters` | `int` or `None` | `None` | Integer >= 2 | Number of clusters. Mutually exclusive with `cluster_size`. Not used for nested child terms. |
| `cluster_size` | `int` or `None` | `None` | Integer >= 5 (warning if < 10) | Number of observations per cluster. Mutually exclusive with `n_clusters`. Not used for nested child terms. |
| `random_slopes` | `list[str]` or `None` | `None` | List of predictor names | Predictors with random slopes. Requires a `(1+x\|group)` term in the formula. |
| `slope_variance` | `float` | `0.0` | >= 0 | Between-cluster variance of the random slope. Only meaningful when `random_slopes` is set. Requires `random_slopes` if > 0. |
| `slope_intercept_corr` | `float` | `0.0` | -1 to 1 | Correlation between the random intercept and random slope within each cluster. |
| `n_per_parent` | `int` or `None` | `None` | Positive integer | Number of child sub-groups per parent group. Required (and only valid) for nested child terms when the formula uses `(1\|A/B)` syntax. |

## Usage Patterns

### Random Intercept Only

The simplest mixed-effects structure. Each cluster has its own intercept offset:

```python
model = MCPower("y ~ treatment + (1|school)")
model.set_cluster("school", ICC=0.2, n_clusters=20)
```

Or specify cluster size instead of count:

```python
model.set_cluster("school", ICC=0.2, cluster_size=25)
```

### Random Slopes

Each cluster has its own intercept **and** its own slope for specified predictors:

```python
model = MCPower("y ~ x1 + (1 + x1|school)")
model.set_cluster("school", ICC=0.2, n_clusters=20,
                   random_slopes=["x1"],
                   slope_variance=0.1,
                   slope_intercept_corr=0.3)
```

### Nested Random Effects

Classrooms nested within schools -- call `set_cluster()` twice, parent first:

```python
model = MCPower("y ~ treatment + (1|school/classroom)")

# Parent level
model.set_cluster("school", ICC=0.15, n_clusters=10)

# Child level (3 classrooms per school = 30 total classrooms)
model.set_cluster("classroom", ICC=0.10, n_per_parent=3)
```

For nested child terms, `n_clusters` and `cluster_size` must **not** be specified -- they are derived from the parent configuration.

## Quick Example

```python
from mcpower import MCPower

model = MCPower("satisfaction ~ treatment + motivation + (1|school)")
model.set_cluster("school", ICC=0.2, n_clusters=20)
model.set_effects("treatment=0.5, motivation=0.3")
model.find_power(sample_size=600)  # 600 / 20 = 30 obs per cluster
```

## Notes

- **ICC range:** 0 (no clustering) or 0.1--0.9 for numerical stability. An ICC of 0 is allowed but triggers a warning. Values outside 0.1--0.9 (except 0) are rejected because extreme ICCs cause convergence issues in mixed models.
- **Minimum cluster size:** At least 5 observations per cluster (enforced). A warning is issued if cluster size falls below 10.
- **Design effect:** Clustering reduces effective sample size by `1 + (cluster_size - 1) * ICC`. Higher ICC or larger clusters require more total observations for the same power.
- **Convergence failures:** Complex cluster structures may cause some simulations to fail. Use `model.set_max_failed_simulations(0.10)` to allow up to 10% failures (default is 3%).
- The method raises `ValueError` if the grouping variable is not in the formula, if both/neither of `n_clusters`/`cluster_size` are given (for non-nested terms), or if slope parameters are invalid.

## See Also

- [Mixed-Effects Models](Concept-Mixed-Effects) -- Full conceptual guide to clustering, ICC, and design effects
- [Tutorial: Mixed-Effects Models](Tutorial-Mixed-Intercepts) -- Step-by-step mixed model analysis
- [API: Constructor](API-Constructor) -- Random-effect formula syntax
- [API: find_power()](API-find-power) -- Running the analysis after configuring clusters
