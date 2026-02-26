# MCPower Wiki

Welcome to the MCPower documentation wiki -- the central resource for both the **MCPower Python library** and the **MCPower GUI desktop application**.

## What MCPower Does

MCPower is a Monte Carlo power analysis tool for complex statistical models. Instead of relying on closed-form formulas (which break down with interactions, correlated predictors, or clustered data), MCPower **simulates thousands of datasets** and counts how often your analysis detects real effects.

Two core functions drive every analysis:

- **`find_power()`** -- Given a sample size, estimate statistical power
- **`find_sample_size()`** -- Find the minimum sample size for a target power level

## Two Ways to Use MCPower

### Python Library

Install from PyPI and use MCPower directly in your scripts, notebooks, or pipelines:

```bash
pip install mcpower
```

```python
from mcpower import MCPower

model = MCPower("y = x1 + x2 + x1:x2")
model.set_effects("x1=0.5, x2=0.3, x1:x2=0.2")
model.find_power(sample_size=100)
```

See [Installation](Installation) for optional dependencies and setup details.

### Desktop Application

**MCPower GUI** is a standalone desktop application for Windows, Linux, and macOS. No Python installation required -- download a ready-to-run executable from the [latest release](https://github.com/pawlenartowicz/mcpower-gui/releases/latest).

The GUI provides the same analytical engine with a point-and-click interface for defining models, setting effect sizes, and viewing power curves.

## Supported Models

| Model Type | Status |
|---|---|
| OLS Linear Regression | Supported |
| Factor Variables (ANOVA) | Supported |
| Post-Hoc Pairwise Comparisons | Supported |
| Mixed-Effects Models (Random Intercepts) | Supported |
| Mixed-Effects Models (Random Slopes) | Supported |
| Mixed-Effects Models (Nested Effects) | Supported |
| Logistic Regression | Planned |

## Citation

If you use MCPower in your research, please cite it:

> Lenartowicz, P. (2025). *MCPower: Monte Carlo Power Analysis for Complex Statistical Models* [Computer software]. Zenodo. [https://doi.org/10.5281/zenodo.16502734](https://doi.org/10.5281/zenodo.16502734)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.16502734.svg)](https://doi.org/10.5281/zenodo.16502734)

## Quick Links

- [Installation](Installation) -- Get MCPower installed (Python library or desktop app)
- [Quick Start](Quick-Start) -- Your first power analysis in 2 minutes
- [Model Specification](Model-Specification) -- Formula syntax and model building
- [Effect Sizes](Concept-Effect-Sizes) -- Setting and interpreting effect sizes
- [Mixed-Effects Models](Concept-Mixed-Effects) -- Random intercepts, slopes, and nested effects
- [ANOVA & Post-Hoc Tests](Tutorial-ANOVA-PostHoc) -- Pairwise comparisons between factor levels
- [API Reference](API-Reference) -- Full method reference

## Links

- [MCPower on GitHub](https://github.com/pawlenartowicz/MCPower)
- [MCPower GUI on GitHub](https://github.com/pawlenartowicz/mcpower-gui)
- [MCPower on PyPI](https://pypi.org/project/MCPower/)
- [Report Issues](https://github.com/pawlenartowicz/MCPower/issues)
