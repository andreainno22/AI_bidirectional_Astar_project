# Copilot Instructions

## Project overview

This is a small Python implementation of unidirectional and bidirectional A* search on grid maps. The benchmark maps and scenario coordinates are intended to reproduce the experiments described by the repository README.

## Setup and execution

The project has no package manifest or dependency file. It uses the Python standard library.

- Run the full experiment suite:
  ```powershell
  python main.py
  ```
- Check that every Python module compiles without executing the benchmark:
  ```powershell
  python -m compileall -q *.py
  ```
- There is no automated test suite, linter configuration, or build tool in this repository.

`main.py` requires the external Moving AI benchmark maps listed in [README.md](../README.md). Install them under `maps/<map-name>/` with these required paths:

- `maps/battleground/battleground.map`
- `maps/AR0011SR/AR0011SR.map`
- `maps/plainsofsnow/plainsofsnow.map`

The map parser reads map data from the fifth line onward, because `get_map(..., 5, r, c)` is designed for Moving AI `.map` headers. It maps `.`, `G`, `S`, and `W` cells to walkable grid value `1`; all other cells become `0`.

For a focused run without editing `main.py`, load a map and invoke one search from the repository root:

```powershell
python -c "from AstarGraphProblem import AstarGraphProblem; from StringToMatrix import get_map; from BidirectionalSearchAstar import BidirectionalSearchAstar; m=get_map('maps/battleground/battleground.map',5,512,512); print(BidirectionalSearchAstar().bidirectional_search_Astar(AstarGraphProblem((418,250),(451,277),m,'euclidean'),'heap'))"
```

The same public entry points can be used for a single unidirectional run:

```powershell
python -c "from AstarGraphProblem import AstarGraphProblem; from StringToMatrix import get_map; from UnidirectionalSearchAstar import unidirectional_search_Astar; m=get_map('maps/battleground/battleground.map',5,512,512); print(unidirectional_search_Astar(AstarGraphProblem((418,250),(451,277),m,'euclidean'),'heap'))"
```

## Architecture

- [AstarGraphProblem.py](../AstarGraphProblem.py) defines the graph problem, eight cardinal/diagonal actions, neighbor generation, heuristics, and both bidirectional and unidirectional path-cost calculations.
- [Node.py](../Node.py) stores state, parent links, action, search depth, and separate search/path costs. Bidirectional intersection nodes use `parent` and `parent2` to reconstruct both halves of the path.
- [BidirectionalSearchAstar.py](../BidirectionalSearchAstar.py) implements the two-frontier search and merges meeting nodes. It also reports the first solution found, iteration count, and execution time.
- [UnidirectionalSearchAstar.py](../UnidirectionalSearchAstar.py) implements the conventional forward A* search and returns the path, iteration count, and effective path cost.
- [PriorityList.py](../PriorityList.py) provides the repository's basic sorted-list frontier. [main.py](../main.py) compares it with `queue.PriorityQueue`, selecting the implementation through the `"basic"` or `"heap"` frontier string.
- [StringToMatrix.py](../StringToMatrix.py) converts a Moving AI map file into a numeric walkability matrix.
- [main.py](../main.py) is the benchmark runner. It loads all three maps and compares both search directions, both frontier implementations, and no/Euclidean/Manhattan heuristics.

## Repository conventions

- Coordinates are `(row, column)`, and grid actions and neighbor calculations use that order.
- The initial and goal coordinates in `AstarGraphProblem` must refer to walkable entries in the supplied matrix.
- Heuristic values accepted by `AstarGraphProblem` are `None`, `"euclidean"`, or `"manhattan"`; frontier values accepted by the search entry points are `"basic"` or `"heap"`.
- Cardinal moves cost `1`; diagonal moves cost `sqrt(2)`.
- Keep `effective_path_cost` separate from `path_cost`: `effective_path_cost` is the real geometric move cost, while `path_cost` is the search-specific transformed cost used by the frontier.
- When changing cost or neighbor behavior, update both bidirectional and unidirectional paths consistently: `get_neighbors_bi`/`path_cost_bi` and `get_neighbors_un`/`path_cost_un` have corresponding responsibilities.
- Preserve `Node.parent2` handling when adding bidirectional path reconstruction logic. The final and first-solution paths in [BidirectionalSearchAstar.py](../BidirectionalSearchAstar.py) depend on switching between the two parent chains.
- Public search functions return dictionaries embedded in tuples rather than plain path values. Existing callers and benchmark output in [main.py](../main.py) depend on that shape.
