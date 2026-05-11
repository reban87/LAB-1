# Lab Guide: Uninformed & Informed Search (8-Puzzle Solver)

## What is this program?

This program solves the **8-puzzle problem** — a 3×3 grid with 8 numbered tiles and one blank space (`0`). The goal is to slide tiles into a target arrangement.

**Twist (Expense 8-Puzzle):** The number on each tile also represents its **move cost**. Moving tile `6` costs 6, moving tile `1` costs 1.

---

## Step 1 — Check Python is Installed

Open Terminal (Mac) or Command Prompt (Windows) and run:

```
python --version
```

You need **Python 3.x**. If not installed, download from [python.org](https://www.python.org).

---

## Step 2 — Navigate to the Project Folder

```
cd path/to/Uninformed-and-Informed-Search
```

---

## Step 3 — Understand the Input Files

**`start.txt`** — the starting configuration of the puzzle:

```
2 3 6
1 0 7
4 8 5
```

**`goal.txt`** — the target configuration you want to reach:

```
1 2 3
4 5 6
7 8 0
```

> `0` is the blank tile. The objective is to slide tiles one at a time until the grid matches `goal.txt`.

---

## Step 4 — Run the Program

The command format is:

```
python Main.py start.txt goal.txt <algorithm>
```

Try each algorithm one by one and observe the differences:

```bash
# Uninformed Search (no knowledge of goal direction)
python Main.py start.txt goal.txt bfs
python Main.py start.txt goal.txt dfs
python Main.py start.txt goal.txt ucs
python Main.py start.txt goal.txt dls
python Main.py start.txt goal.txt ids

# Informed Search (uses a heuristic to guide the search)
python Main.py start.txt goal.txt greedy
python Main.py start.txt goal.txt a*
```

---

## Step 5 — Reading the Output

Every run will print something like this:

```
Run -> Breadth First Search
Nodes Popped: 14
Nodes Expanded: 15
Nodes Generated: 30
Max Fringe Size: 12
Solution Found at depth 5
Move 3 Right
1	2	3
4	0	5
7	8	6
...
Final total_cost: 18
```

| Term | What it means |
|---|---|
| **Nodes Popped** | Number of states taken out of the queue and checked |
| **Nodes Expanded** | Number of states that generated child states |
| **Nodes Generated** | Total states created during the search |
| **Max Fringe Size** | Peak number of states waiting in the queue (memory usage) |
| **Depth** | Number of moves in the solution |
| **Total Cost** | Sum of tile numbers moved (the "expense") |

---

## Algorithm Reference

| Algorithm | Type | Uses Heuristic? | Finds Optimal Solution? |
|---|---|---|---|
| `bfs` — Breadth First Search | Uninformed | No | Yes (fewest moves) |
| `ucs` — Uniform Cost Search | Uninformed | No | Yes (cheapest cost) |
| `dfs` — Depth First Search | Uninformed | No | No |
| `dls` — Depth Limited Search | Uninformed | No | No |
| `ids` — Iterative Deepening Search | Uninformed | No | Yes (fewest moves) |
| `greedy` — Greedy Best-First Search | Informed | Yes (h only) | No |
| `a*` — A* Search | Informed | Yes (g + h) | Yes |

### What is the heuristic?

Informed algorithms use **Manhattan Distance** — for each tile, count how many rows + columns it is away from its correct position. This gives the algorithm a sense of direction toward the goal.

---

## Discussion Questions

1. Run `bfs` and `a*` on the same `start.txt`. Compare **Nodes Popped**. Why does A* examine fewer states?

2. Run `bfs` and `ucs`. The depth may be the same, but is the **Total Cost** different? Why?

3. Run `dfs`. Is the solution depth larger than `bfs`? What does that tell you about DFS?

4. What happens if you set a very easy start (e.g., one move away from goal)? Edit `start.txt` and try:
   ```
   1 2 3
   4 5 6
   7 0 8
   ```

---

## Editing the Start State

Open `start.txt` and change the numbers to set up a different puzzle. Rules:
- Use the digits `0` through `8`, each exactly once
- `0` is the blank tile
- Each row on its own line, numbers separated by spaces
- Keep the `END OF FILE` line at the bottom
