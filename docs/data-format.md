# Problem and Data Format

This project addresses the classic Set Cover problem:

- Given a universe of elements U and a collection of subsets S whose union equals U, find a minimum-size (or minimum-cost) subcollection that covers U.

## Text File Formats in this Repo
Two sample files exist to illustrate input data:

- `universe.txt`: Each line contains a single element identifier (string or integer).
- `sets.txt`: One set per line in the format `set_id: comma,separated,elements`.

### Example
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

## JSON Schema (proposed)
To enable programmatic use, we propose a JSON format:

```json
{
  "universe": ["1", "2", "3", "4"],
  "sets": [
    { "id": "A", "elements": ["1", "2"], "cost": 1.0 },
    { "id": "B", "elements": ["2", "3"], "cost": 1.0 },
    { "id": "C", "elements": ["3", "4"], "cost": 1.0 }
  ]
}
```

- **universe**: Array of element identifiers (strings for portability)
- **sets**: Array of objects
  - **id**: Unique set identifier
  - **elements**: Elements contained in the set
  - **cost**: Optional; defaults to 1.0 for unweighted set cover

## Validation Rules
- Universe must be non-empty
- All set elements must be members of the universe
- Duplicate set IDs are invalid
- Costs, if present, must be non-negative
