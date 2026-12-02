# Experiment 2: The Eight Queens Problem

## Aim

To formulate the eight queens problem as a constraint satisfaction problem, solve it using both **Generate-and-Test** and **Backtracking with Pruning**, and measure how representation and search strategy affect the number of nodes visited and execution time.

## Objectives

- Formulate the $N$-queens problem as variables, domains, and constraints.
- Show how choosing a permutation representation eliminates row and column conflicts before search begins.
- Implement the Generate-and-Test approach and measure its runtime.
- Implement Backtracking with Pruning, count the nodes visited, and verify all solutions.
- Compare both approaches empirically across board sizes $n = 4$ to $10$.

## Theory

A constraint satisfaction problem (CSP) consists of **variables**, a **domain** for each variable, and **constraints**.

- A naive formulation places 8 queens anywhere on 64 squares, giving $\binom{64}{8} = 4,426,165,368$ placements.
- Representing the board as a 1D list/tuple of length $n$ (one queen per row or column) removes one entire axis of conflicts, reducing the space to $8^8 = 16,777,216$.
- Restricting the board to a **permutation** of `0..7` eliminates both row and column conflicts by construction, reducing the space to $8! = 40,320$.
- **Diagonal conflicts** must still be checked explicitly. Two queens at $(i, r_i)$ and $(j, r_j)$ share a diagonal if and only if:

$$|r_i - r_j| = |i - j|$$

### Generate and Test

Generate-and-Test enumerates all $n!$ permutations of `range(n)` and filters out any board where `conflicts(board) != 0`. It is simple and guaranteed to find all solutions, but it performs no early pruning and examines every permutation.

### Backtracking with Pruning

Backtracking places queens one column at a time (`col = 0` to `n - 1`). Before placing a queen at `(row, col)`, `is_safe()` checks only the already-filled columns `0..col - 1`. If a placement leads to no valid completion, it is undone (`board[col] = -1`) and the search backtracks to try the next row.

## Algorithm

### Generate and Test
1. Generate all permutations of `range(n)`.
2. For each permutation, count diagonal conflicts using `conflicts(board)`.
3. Keep all permutations with `conflicts(board) == 0`.
4. Measure elapsed time and print the solution count and first solution.

### Backtracking with Pruning
1. Initialize `board = [-1] * n`, `sols = []`, and `nodes = [0]`.
2. Call `place(0)` starting at column `0`.
3. If `col == n`, record `tuple(board)` as a valid solution and return.
4. For each `row` in `range(n)`:
   - Increment `nodes[0]`.
   - If `is_safe(board, col, row)` is `True`:
     - Place the queen: `board[col] = row`.
     - Recurse: `place(col + 1)`.
     - Undo placement (backtrack): `board[col] = -1`.
5. Return `sols` and `nodes[0]`.

## Implementation Details

| Component | Description |
|---|---|
| `conflicts(board)` | Counts diagonal attacking pairs in a complete board |
| `is_safe(board, col, row)` | Checks if placing a queen at `(row, col)` conflicts with columns `0..col-1` |
| `solve(n=8)` | Runs recursive backtracking and returns `(sols, nodes_visited)` |
| `place(col)` | Recursive helper inside `solve()` that places, recurses, and backtracks |
| `board` | 1D list/tuple representing queen positions |

### Function Explanations

- **`conflicts(board)`**:
  - **What**: Iterates over all pairs `(i, j)` with `i < j` and counts how many satisfy `abs(board[i] - board[j]) == abs(i - j)`.
  - **Why**: Used in Generate-and-Test to test complete permutations for diagonal attacks (row and column conflicts are already impossible due to `permutations`).
- **`is_safe(board, col, row)`**:
  - **What**: Checks all previously filled columns `c` in `0..col - 1` for a row conflict (`board[c] == row`) or diagonal conflict (`abs(board[c] - row) == abs(c - col)`).
  - **Why**: Enables early pruning in backtracking so invalid partial boards are abandoned immediately instead of completing all $n$ columns.
- **`solve(n=8)` & `place(col)`**:
  - **What**: `solve(n)` initializes the board, solution list, and node counter, then runs `place(0)` recursively. `place(col)` tries each row, recurses to `col + 1` if safe, and resets `board[col] = -1` on return.
  - **Why**: Systematically explores the search tree while undoing choices (`board[col] = -1`) so sibling branches start with a clean state.

## Requirements

- Python 3.10 or later
- Python standard library (`itertools.permutations`, `time`)

## Output

The notebook outputs:

- Total number of solutions found (`92` for $n = 8$) and runtime for Generate-and-Test
- Total number of solutions, nodes visited (`15720` for $n = 8$), and first solution for Backtracking
- A scaling table comparing `solutions`, `nodes`, `backtrack` time, and `generate` time for $n = 4$ to $10$

Example scaling output format:

```text
  n  solutions      nodes   backtrack    generate
  4          2         60     0.0001s     0.0001s
  5         10        220     0.0001s     0.0002s
  6          4        894     0.0004s     0.0019s
  7         40       3584     0.0020s     0.0162s
  8         92      15720     0.0087s     0.1585s
  9        352      72378     0.0454s     1.7631s
 10        724     348150     0.2272s    24.1727s
```

## Results and Observations

| $n$ | Solutions | Nodes Visited (Backtracking) | Backtracking (s) | Generate & Test (s) |
|---:|---:|---:|---:|---:|
| 4 | 2 | 60 | 0.0001 | 0.0001 |
| 5 | 10 | 220 | 0.0001 | 0.0002 |
| 6 | 4 | 894 | 0.0004 | 0.0019 |
| 7 | 40 | 3584 | 0.0020 | 0.0162 |
| 8 | 92 | 15720 | 0.0087 | 0.1585 |
| 9 | 352 | 72378 | 0.0454 | 1.7631 |
| 10 | 724 | 348150 | 0.2272 | 24.1727 |

Observations:

1. Both methods find the exact same number of solutions for every board size $n$.
2. Generate-and-Test scales as $O(n!)$, examining all $n!$ permutations without early exit.
3. Backtracking prunes invalid partial boards early via `is_safe()`, making it dramatically faster as $n$ grows (~106× faster at $n = 10$: `0.2272s` vs `24.1727s`).
4. Resetting `board[col] = -1` after recursion is essential; omitting it leaves stale values that corrupt sibling branches.

## Conclusion

The experiment demonstrates how problem representation and search strategy impact performance. Using a permutation representation eliminates row and column conflicts by construction, while Backtracking with Pruning avoids exploring invalid subtrees, outperforming Generate-and-Test by orders of magnitude as $n$ increases.
