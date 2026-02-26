# API: Progress Reporting

---

## Overview

Both `find_power()` and `find_sample_size()` accept a `progress_callback` parameter that controls how progress is reported during the simulation. Progress is reported from the innermost simulation loop, providing fine-grained feedback on long-running analyses.

## Signature (as parameter)

```python
model.find_power(
    sample_size: int,
    progress_callback=None,   # <-- progress parameter
    print_results: bool = True,
    ...
)

model.find_sample_size(
    progress_callback=None,   # <-- progress parameter
    print_results: bool = True,
    ...
)
```

## Resolution Logic

The behavior of `progress_callback` depends on both its value and the `print_results` parameter:

| `progress_callback` | `print_results` | Behavior |
|---|---|---|
| `None` (default) | `True` (default) | Auto `PrintReporter()` -- prints progress to stderr |
| `None` | `False` | Silent -- no progress output |
| `callable` | any | Uses the provided callback `(current: int, total: int)` |
| `False` | any | Explicitly disables progress |

## Built-in Reporters

MCPower provides two built-in reporter classes:

```python
from mcpower import PrintReporter, TqdmReporter
```

### PrintReporter

Writes text-based progress to stderr. This is the default when `print_results=True`.

```python
from mcpower import MCPower, PrintReporter

model = MCPower("y = x1 + x2")
model.set_effects("x1=0.5, x2=0.3")

# Default behavior (PrintReporter auto-selected)
model.find_power(sample_size=100)
# Output on stderr: "Progress: 45.2% (723/1600)"

# Explicit PrintReporter
model.find_power(sample_size=100, progress_callback=PrintReporter())
```

### TqdmReporter

Displays a `tqdm` progress bar. Requires the `tqdm` package to be installed.

```python
from mcpower import MCPower, TqdmReporter

model = MCPower("y = x1 + x2")
model.set_effects("x1=0.5, x2=0.3")

model.find_power(sample_size=100, progress_callback=TqdmReporter())
# Displays: [=========>          ] 45% 723/1600
```

## Custom Callbacks

Any callable that accepts `(current: int, total: int)` can be used as a progress callback:

```python
from mcpower import MCPower

model = MCPower("y = x1 + x2")
model.set_effects("x1=0.5, x2=0.3")

# Simple print callback
model.find_power(
    sample_size=100,
    progress_callback=lambda cur, tot: print(f"{cur}/{tot}"),
)

# Percentage callback
def show_percent(current, total):
    pct = current / total * 100
    print(f"\r{pct:.1f}% complete", end="", flush=True)

model.find_power(sample_size=100, progress_callback=show_percent)
```

### GUI Integration

For GUI applications, the callback bridges simulation progress to UI updates:

```python
# PySide6 / PyQt example
def on_progress(current, total):
    progress_signal.emit(current, total)  # Emit Qt signal to update progress bar

model.find_power(
    sample_size=100,
    print_results=False,
    progress_callback=on_progress,
)
```

## Disabling Progress

```python
# Explicitly disable (even when print_results=True)
model.find_power(sample_size=100, progress_callback=False)

# Implicitly disabled (no print_results, no explicit callback)
model.find_power(sample_size=100, print_results=False)
```

## Total Simulation Count

The `total` value passed to callbacks reflects the **total number of simulation iterations** across all scenarios and sample sizes:

| Analysis | Total |
|---|---|
| `find_power(N)` | `n_simulations` |
| `find_power(N, scenarios=True)` | `n_simulations * 3` (optimistic + realistic + doomer) |
| `find_sample_size(from, to, by)` | `n_simulations * n_sample_sizes` |
| `find_sample_size(..., scenarios=True)` | `n_simulations * n_sample_sizes * 3` |

### Throttling

The built-in `ProgressReporter` wrapper throttles updates to approximately 200 calls maximum (`update_every = max(1, total // 200)`), avoiding excessive I/O overhead on fast simulations.

## Quick Example

```python
from mcpower import MCPower, PrintReporter, TqdmReporter

model = MCPower("y = x1 + x2 + x3")
model.set_effects("x1=0.5, x2=0.3, x3=0.2")

# Default: auto PrintReporter
model.find_power(sample_size=100)

# tqdm progress bar
model.find_power(sample_size=100, progress_callback=TqdmReporter())

# Custom callback
model.find_power(
    sample_size=100,
    progress_callback=lambda c, t: print(f"{c}/{t}"),
)

# Silent
model.find_power(sample_size=100, progress_callback=False)

# Programmatic use (no console output at all)
result = model.find_power(
    sample_size=100,
    print_results=False,
    return_results=True,
)
```

## See Also

- [API Reference](API-Reference) -- Full method listing
- [API: Return Values](API-Return-Values) -- Accessing results programmatically
- [Quick Start](Quick-Start) -- Getting started with MCPower
