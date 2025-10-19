# CLI (proposed)

A minimal command-line interface can wrap the Python API.

## Usage

```bash
qsetcover solve \
  --universe universe.txt \
  --sets sets.txt \
  --strategy greedy \
  --time-limit 2.0
```

## Commands
- `solve`: Solve a set cover instance

### Options
- `--universe PATH`: Path to `universe.txt`
- `--sets PATH`: Path to `sets.txt`
- `--strategy {greedy,ilp,exact,lp_relaxation}`
- `--time-limit SECONDS` (optional)
- `--json PATH` (optional): Read a single JSON file instead of text pair

## Output
- Prints selected set IDs and total cost
- Exit code 0 on success; non-zero on failure
