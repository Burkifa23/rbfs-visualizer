# Recursive Best-First Search (RBFS) Visualizer

This document provides a detailed technical explanation of **Recursive Best-First Search (RBFS)** as implemented in **`rbfs-visualizer.html`** for solving the Ghana Route-Finding Problem.

---

## What is Recursive Best-First Search?

**Recursive Best-First Search (RBFS)** is a heuristic search algorithm that matches the optimal search direction of **A* Search** but operates under **linear space complexity** equivalent to Depth-First Search:

1. **DFS-like Space Complexity**: Instead of keeping an open list of all visited nodes in memory (which grows exponentially in A*), RBFS only keeps the active recursion branch in memory.
2. **A*-like Path Selection**: It expands paths based on A*'s evaluation function f(n) = g(n) + h(n).
3. **F-Limit Backtracking**: To achieve linear space, it prunes paths when their cost exceeds a dynamic threshold limit. When it backtracks, it **remembers the best cost value** found along that pruned subtree by backing it up to the parent node.

---

## Step-by-Step Algorithm Mechanics

RBFS simulates A* by calling itself recursively down the tree, carrying a local f-limit:

1. **Root Node**: Start by calling RBFS on the start node with a limit of \infty.
2. **Expansion**: Compute the f-values of all children nodes. Adjust them monotonically:
   \[f(child) = \max(f(parent), g(child) + h(child))\]
3. **Limit Assessment**:
   * Sort children by their adjusted f-values.
   * Let the child with the lowest cost be best and the next-lowest be alternative.
   * If best.f > limit, return best.f to the parent (backtrack).
   * Otherwise, set the child's limit to:
     \[new\_limit = \min(limit, alternative.f)\]
   * Recurse into best with this new\_limit.
4. **State Backing Up**: When a recursive call returns, it yields the best f-value encountered in its subtree. Update the child's f-value in the parent's child-list to this returned value, and re-sort.

---

## Visualizing the Ghana Road Network with RBFS

In the visualizer, you can select a **Start City** (e.g., **Tamale**) and a **Destination City** (e.g., **Korle Bu**).

Here is a conceptual trace of how RBFS operates:
* **Start**: Tamale is pushed onto the stack. Its neighbors Wa, Bolgatanga, Yendi, Kintampo, and Techiman are evaluated.
* **Descend**: Techiman is the best child (f \approx 480). The next best is Kintampo (f \approx 500). So, we descend into Techiman with a limit of 500.
* **Backtrack**: Suppose we expand Techiman \to Sunyani \to Kumasi. As the path winds around, the f-value of the path climbs. As soon as a child's f(n) exceeds 500, the recursion unwinds (backtracks), updating the f-value of the Techiman branch in Tamale's list.
* **Switching Paths**: Since Techiman's cost is now higher than Kintampo's (500), the algorithm switches exploration focus to the Kintampo branch.

This "yo-yo" motion down branches and back up represents the classic signature of linear-space heuristic search.

---

## Complexity Analysis

### 1. Space Complexity
Since RBFS only stores nodes along the active path and their siblings, memory usage remains linear.

The space complexity is:
\[O(b \cdot d)\]
where:
* b: average branching factor (\approx 3 to 5 in Ghana).
* d: depth of the optimal path.

### 2. Time Complexity
The time complexity depends heavily on the accuracy of the heuristic function. If the heuristic is highly accurate, it avoids excessive backtracking.

In the worst case (frequent switching between sibling branches due to small, fluctuating f-costs):
\[O(b^d)\]
This overhead from re-evaluating pruned paths can sometimes be high, but the memory savings make it invaluable in resource-constrained environments.

---

## 🎨 Visualization State System

The visualizer shows the active execution states of RBFS in real-time:
* 🔘 **Slate Gray (`#cbd5e1`)** — Unvisited cities.
* 🔵 **Soft Blue (`#74ade8`)** — Nodes currently in the active recursive stack path.
* 🟡 **Amber Gold (`#d97706`)** — Current tip node of recursion (top stack frame).
* 🔴 **Crimson Red (`#ef4444`) dashed line** — Edge that was pruned/backtracked due to exceeding the f-limit.
* 🟢 **Emerald Green (`#10b981`)** — Final optimal resolved route.
* **Call Stack Panel** — Shows the active stack frame list with their current f-values and local f-limit constraints.
