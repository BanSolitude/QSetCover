# Examples

## Example 1: Text files + Greedy

`universe.txt`:
```
1
2
3
4
```

`sets.txt`:
```
A: 1,2
B: 2,3
C: 3,4
```

```python
from qsetcover import SetCoverSolver, IO

universe, subsets = IO.load_text("universe.txt", "sets.txt")
solver = SetCoverSolver(strategy="greedy")
solution = solver.solve(universe, subsets)
print(solution.cover_ids)
```

## Example 2: JSON + Exact

```json
{
  "universe": ["1", "2", "3", "4"],
  "sets": [
    {"id": "A", "elements": ["1", "2"]},
    {"id": "B", "elements": ["2", "3"]},
    {"id": "C", "elements": ["3", "4"]}
  ]
}
```

```python
from qsetcover import SetCoverSolver, IO

universe, subsets = IO.load_json("instance.json")
solver = SetCoverSolver(strategy="exact")
solution = solver.solve(universe, subsets)
print(solution.cover_ids)
```
