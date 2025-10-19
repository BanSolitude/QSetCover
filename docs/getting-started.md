# Getting Started

This repository focuses on the Set Cover problem (and variants). Currently, the codebase is a scaffold; the implementation is pending. The docs define the intended APIs and usage to guide contributors.

## Prerequisites
- Python 3.10+

## Install
For local development, clone the repository and install in editable mode:

```bash
pip install -e .
```

If a package is not yet published, you can run scripts directly with Python:

```bash
python main.py --help
```

## Quick Start
Once the Python API is implemented (see the proposed interface in [Python API](python-api.md)) you will be able to:

```python
from qsetcover import SetCoverSolver, Universe, Subset

universe = Universe(elements=[1, 2, 3, 4])
subsets = [
    Subset(id="A", elements=[1, 2]),
    Subset(id="B", elements=[2, 3]),
    Subset(id="C", elements=[3, 4])
]
solver = SetCoverSolver(strategy="greedy")
solution = solver.solve(universe, subsets)
print(solution.cover_ids)
```

For CLI usage, see [CLI](cli.md).
