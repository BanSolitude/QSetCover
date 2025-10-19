# Python API (proposed)

The current repository does not yet expose public Python APIs. This document defines a clean, typed interface for future implementation.

## Data Structures

```python
from dataclasses import dataclass
from typing import List, Set, Literal, Optional

StrategyName = Literal["greedy", "ilp", "exact", "lp_relaxation"]

@dataclass(frozen=True)
class Universe:
    elements: Set[str]

@dataclass(frozen=True)
class Subset:
    id: str
    elements: Set[str]
    cost: float = 1.0

@dataclass(frozen=True)
class Solution:
    cover_ids: List[str]
    total_cost: float
```

## Solver Interface

```python
class SetCoverSolver:
    def __init__(self, strategy: StrategyName = "greedy", *, time_limit_s: Optional[float] = None):
        ...

    def solve(self, universe: Universe, subsets: List[Subset]) -> Solution:
        """Compute a set cover.
        - Raises ValueError if inputs are invalid or cover is impossible.
        """
        ...
```

## I/O Helpers

```python
class IO:
    @staticmethod
    def load_text(universe_path: str, sets_path: str) -> tuple[Universe, list[Subset]]:
        ...

    @staticmethod
    def load_json(path: str) -> tuple[Universe, list[Subset]]:
        ...
```

## Usage Example

```python
from qsetcover import SetCoverSolver, IO

universe, subsets = IO.load_text("universe.txt", "sets.txt")
solver = SetCoverSolver(strategy="greedy")
solution = solver.solve(universe, subsets)
print("Cover:", solution.cover_ids)
print("Total cost:", solution.total_cost)
```

## Error Handling
- `ValueError`: Invalid input or no cover possible
- `TimeoutError`: If `time_limit_s` is exceeded
