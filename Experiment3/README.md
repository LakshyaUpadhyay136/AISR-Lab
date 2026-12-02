# Experiment 3: Maze Traversal using Breadth-First Search and Depth-First Search

## Aim

To represent a maze as an implicit graph and implement Breadth-First Search (BFS) and Depth-First Search (DFS) using a common search function. The experiment compares the number of cells expanded and the path length returned by both algorithms.

## Objectives

- Represent a maze using a 2D grid.
- Generate valid neighbouring cells dynamically.
- Implement BFS using a FIFO queue.
- Implement DFS using a LIFO stack.
- Maintain a frontier and parent dictionary.
- Record the order in which cells are expanded.
- Reconstruct the path from the goal to the start.
- Compare BFS and DFS in terms of cells expanded and path length.

## Theory

A maze can be represented as a graph in which each open cell is a node and each valid movement between adjacent open cells is an edge.

- **BFS** is processed in **Level Order** (breadth-first): it visits all cells at distance $d$ before moving to any cell at distance $d + 1$.
- **DFS** is processed in **Preorder** (depth-first): it visits a node and immediately explores as far down one branch as possible before backtracking to other branches.

In this implementation:

- `1` represents a wall.
- `0` represents an open cell.
- Each cell is represented by a coordinate `(row, column)`.
- Movement is allowed in four directions: up, down, left and right.

The graph is implicit because the edges are not stored separately. Instead, the neighbouring cells are calculated whenever required.

### Breadth-First Search (BFS)

BFS uses a FIFO (First In, First Out) queue. It explores cells in increasing order of distance from the starting cell.

When all movements have equal cost, BFS guarantees a shortest path to the goal.

### Depth-First Search (DFS)

DFS uses a LIFO (Last In, First Out) stack. It explores one branch deeply before considering other branches.

DFS can find a path without guaranteeing that the path is the shortest.

## Algorithm

1. Initialize the frontier with the starting cell.
2. Initialize the parent dictionary with the start cell mapped to `None`.
3. While the frontier is not empty:
   - Remove a cell from the frontier.
   - Record its expansion order.
   - Check whether the cell is the goal.
   - Generate its valid neighbours.
   - Add undiscovered neighbours to the parent dictionary and frontier.
4. If the goal is discovered, reconstruct the path by following parent pointers backwards.
5. Reverse the path to obtain the start-to-goal route.
6. Return the expansion order and path.
7. Run the search separately using BFS and DFS.

## Implementation Details

| Component | Description |
|---|---|
| `maze` | 2D grid representing walls and open cells |
| `neighbours()` | Generates valid adjacent open cells |
| `frontier` | Stores discovered cells waiting to be expanded |
| `parent` | Stores the predecessor of each discovered cell |
| `order` | Records the order of cell expansion |
| `search()` | Performs BFS or DFS depending on the selected mode |
| `path` | Stores the reconstructed route from start to goal |

The same search function is used for both algorithms. The only difference is how a cell is removed from the frontier:

- BFS: `frontier.popleft()`
- DFS: `frontier.pop()`

### Function and Data Structure Explanations

- **`neighbours(cell)`**:
  - **What**: Takes a `(row, column)` coordinate and checks the four cardinal directions (`up`, `down`, `left`, `right`).
  - **Why**: Because the maze is an implicit graph, edges are not stored in memory; `neighbours()` dynamically computes valid adjacent open cells (`0`) within grid bounds.
- **`search(start, goal, mode="bfs")`**:
  - **What**: Runs the graph traversal from `start` to `goal` using either BFS (`mode="bfs"`) or DFS (`mode="dfs"`), then reconstructs the path.
  - **Why**: Unifies both algorithms into a single loop by only changing which end of `frontier` is popped.
- **`frontier` (`collections.deque`)**:
  - **What**: A double-ended queue holding discovered cells that have not yet been expanded.
  - **Why**: Supports $O(1)$ `popleft()` for BFS (FIFO queue) and $O(1)$ `pop()` for DFS (LIFO stack).
- **`parent` (`dict`)**:
  - **What**: Maps each discovered cell to the cell from which it was reached (`{start: None}`).
  - **Why**: Serves two purposes: (1) prevents revisiting already-discovered cells, and (2) lets us trace backwards from `goal` to `start` to reconstruct the final path.
- **`order` (`dict`)**:
  - **What**: Maps each expanded cell to the step index when it was popped from `frontier` (`order[node] = len(order)`).
  - **Why**: Records the exact expansion sequence so we can count how many cells were expanded (`len(order)`) and compare BFS vs. DFS behaviour.

For a complete step-by-step trace on the sample maze, see [DRYRUN.md](DRYRUN.md).

## Requirements

- Python 3.10 or later
- Python standard library (`collections.deque`)

No external packages are required for the current implementation.

## Output

The program displays:

- Algorithm name
- Number of cells expanded
- Path length
- Reconstructed path
- Whether the goal is unreachable

Example output format:

```text
BFS
Cells expanded: 17
Path length: 9
Path: [(1, 1), (2, 1), (3, 1), (4, 1), (5, 1), (5, 2), (5, 3), (5, 4), (5, 5)]

DFS
Cells expanded: 9
Path length: 9
Path: [(1, 1), (1, 2), (1, 3), (2, 3), (3, 3), (3, 4), (3, 5), (4, 5), (5, 5)]
```

The actual values depend on the maze and the order in which neighbouring cells are generated.

## Results and Observations

Measured on the 7×7 sample maze (`START = (1, 1)`, `GOAL = (5, 5)`):

| Algorithm | Cells Expanded | Path Length |
|---|---:|---:|
| BFS | 17 | 9 |
| DFS | 9 | 9 |

Observations:

1. BFS explores cells in increasing order of depth.
2. BFS guarantees the shortest path when all movements have equal cost.
3. DFS follows a branch deeply before exploring alternatives.
4. DFS may return a longer path than BFS.
5. The number of cells expanded depends on the maze structure, start position and goal position.

## Conclusion

The experiment demonstrates how BFS and DFS can be implemented using a common search function and a frontier data structure.

BFS uses a FIFO queue and guarantees a shortest path in an unweighted maze. DFS uses a LIFO stack and may find a path without guaranteeing optimality.

The parent dictionary allows the path to be reconstructed after the goal is reached, while the expansion-order dictionary helps compare the search behaviour of both algorithms.
