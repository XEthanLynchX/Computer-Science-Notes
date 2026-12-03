[[Data Structures & Algos/Class Notes/Lectures|← All lectures]]

# Lecture 21: Graphs

Builds on the trees unit ([[Data Structures & Algos/Class Notes/Lecture 13|Lecture 13]] to [[Data Structures & Algos/Class Notes/Lecture 19|Lecture 19]]). A tree is just a special kind of graph: connected, no cycles, one path between any two nodes. Graphs drop those rules.

> [!important] On the final
> This lecture is the vocabulary. [[Data Structures & Algos/Class Notes/Lecture 22|Lecture 22]] uses it for the big adjacency matrix question (self-loops, in/out-degree, paths of length k, reachability). Know **row = source, column = destination** cold.

---

## What a graph is

A **graph** is a set of **vertices** (nodes) and a set of **edges** (connections between them):

**G = ⟨V, E⟩**

- **V** = the vertices
- **E** = the edges, each written as a pair of vertices

### Example graph

**G = ⟨ {1, 2, 3, 4}, {(1,3), (1,4), (2,3), (2,4)} ⟩**

- 4 vertices: 1, 2, 3, 4
- 4 edges: 1–3, 1–4, 2–3, 2–4

```
  1       2
  | \   / |
  |   X   |
  | /   \ |
  3       4
```

Every edge connects one of {1, 2} to one of {3, 4}. Whether (1,3) means "1 → 3 only" or "1 and 3 are connected both ways" depends on whether the graph is **directed** or **undirected**.

---

## The four kinds of graphs

Two yes/no questions:

1. **Directed?** Does an edge have a direction (one-way) or not (two-way)?
2. **Weighted?** Does each edge carry a number (cost, distance, time) or not?

| | **Unweighted** | **Weighted** |
| --- | --- | --- |
| **Undirected** | Facebook friends (friendship goes both ways) | Road map with distances (a road works both ways) |
| **Directed** | Instagram follows (A follows B ≠ B follows A) | Flights with ticket prices (ATL → NYC can cost more than NYC → ATL) |

### Undirected graphs

Edges are two-way. The edge {1, 3} means you can go 1 → 3 **and** 3 → 1. Drawn as plain lines.

1. **Undirected-weighted:** every line has a number on it.
2. **Undirected-unweighted:** lines only. Every edge "costs" the same.

### Directed graphs (digraphs)

Edges are one-way. The edge (1, 3) means 1 → 3 **only**. Drawn as arrows. Order matters: (1, 3) is the **source** 1 and the **destination** 3.

1. **Directed-weighted:** every arrow has a number on it.
2. **Directed-unweighted:** arrows only.

---

## Terms

| Term | Meaning |
| --- | --- |
| **Adjacent** | Two vertices with an edge between them |
| **Self-loop** | An edge from a vertex to **itself**: (2, 2) |
| **Degree** (undirected) | Number of edges touching a vertex |
| **In-degree / fan-in** (directed) | Number of arrows coming **into** a vertex |
| **Out-degree / fan-out** (directed) | Number of arrows going **out of** a vertex |
| **Path** | A sequence of edges you can follow: 1 → 2 → 4 |
| **Path length** | Number of **edges** in the path (1 → 2 → 4 has length 2) |
| **Cycle** | A path that starts and ends at the **same** vertex: 1 → 2 → 1 |
| **Complete graph** | Every vertex has an edge to **every other** vertex |

Fan-in and fan-out are just other names for in-degree and out-degree. Picture a fan: arrows fanning **in** to a node, or fanning **out** of it.

---

## Types of directed graphs

These three properties come from relations (discrete math). Each one has a quick **matrix test** (matrices are covered in [[#Representation]] below).

| Type | Rule | In plain words | Matrix test |
| --- | --- | --- | --- |
| **Reflexive** | (v, v) for **every** vertex v | Every node has a self-loop | The whole **diagonal** is 1 |
| **Symmetric** | If (a, b) then (b, a) | Every arrow has a matching arrow back | A[i][j] = A[j][i] (mirror image across the diagonal) |
| **Transitive** | If (a, b) and (b, c) then (a, c) | Any 2-step trip also has a 1-step shortcut | Wherever A² (boolean) has a 1, A also has a 1 |

- A **symmetric** directed graph behaves exactly like an **undirected** graph, since every connection goes both ways.
- A graph can be any mix of the three, or none of them.

---

## Representation

How you store a graph in code.

### 1. Adjacency matrix

An **n × n** grid (n = number of vertices).

- **Row = source**, **column = destination**.
- A[i][j] = 1 if there's an edge **i → j**, otherwise 0.
- For a **weighted** graph, store the weight instead of 1.

The example graph as a **directed** graph (1 → 3, 1 → 4, 2 → 3, 2 → 4):

```
        to: 1  2  3  4
from 1:   [ 0  0  1  1 ]
from 2:   [ 0  0  1  1 ]
from 3:   [ 0  0  0  0 ]
from 4:   [ 0  0  0  0 ]
```

The same graph as an **undirected** graph. Every edge is stored twice (both directions), so the matrix is **symmetric**:

```
        1  2  3  4
   1: [ 0  0  1  1 ]
   2: [ 0  0  1  1 ]
   3: [ 1  1  0  0 ]
   4: [ 1  1  0  0 ]
```

Reading the directed matrix:

- **Row sum** = out-degree. Row 1 sums to 2, so node 1 has out-degree 2.
- **Column sum** = in-degree. Column 3 sums to 2, so node 3 has in-degree 2.
- **Diagonal** = self-loops. All 0 here, so no self-loops.

### 2. Edge list

Just list the edges as pairs:

```
(1,3)
(1,4)
(2,3)
(2,4)
```

For a weighted graph, add the weight: `(1, 3, 7)`.

### Matrix vs. edge list

| | Adjacency matrix | Edge list |
| --- | --- | --- |
| Space | O(V²), even if there are few edges | O(E) |
| "Is there an edge i → j?" | **O(1)**: check A[i][j] | O(E): scan the list |
| Find all neighbors of a node | O(V): scan its row | O(E) |
| Best for | Dense graphs, and the **matrix math** in [[Data Structures & Algos/Class Notes/Lecture 22\|Lecture 22]] | Sparse graphs |

> [!note] Adjacency list
> A third common option (you may see it in other courses or interviews): each vertex keeps a list of its neighbors. 1: [3, 4], 2: [3, 4], 3: [ ], 4: [ ]. Space O(V + E).

---

## Matrix operations you need

The adjacency matrix lets you answer path questions with **matrix multiplication**. That's the whole of [[Data Structures & Algos/Class Notes/Lecture 22|Lecture 22]], so make sure the mechanics are solid.

Running example, a "diamond" (directed):

```
    1
   / \
  v   v
  2   3
   \ /
    v
    4
```

Edges: 1 → 2, 1 → 3, 2 → 4, 3 → 4.

```
A =   1  2  3  4
  1 [ 0  1  1  0 ]
  2 [ 0  0  0  1 ]
  3 [ 0  0  0  1 ]
  4 [ 0  0  0  0 ]
```

### Matrix multiplication (int)

**C[i][j] = row i of the first matrix · column j of the second** (multiply matching entries, then add).

A² [1][4] = row 1 of A · column 4 of A
= (0·0) + (1·1) + (1·1) + (0·0) = **2**

That 2 means there are **2 paths of length 2 from 1 to 4**: 1 → 2 → 4 and 1 → 3 → 4.

> [!tip] Key fact
> **A^k [i][j] = the number of paths of length k from i to j.** This is why matrix multiplication shows up in a graphs lecture.

### Matrix multiplication (boolean)

Same pattern, but **AND** replaces × and **OR** replaces +. The answer is only ever 0 or 1.

A² [1][4] = (0 AND 0) OR (1 AND 1) OR (1 AND 1) OR (0 AND 0) = **1**

| | Int multiplication | Boolean multiplication |
| --- | --- | --- |
| Operations | × and + | AND and OR |
| Entry means | **How many** paths of length k | **Is there** a path of length k (yes/no) |
| A² [1][4] in the diamond | 2 | 1 |
| Used for | Counting paths | Reachability (Warshall's algorithm) |

### Matrix addition

Add entry by entry. The two matrices must be the **same size**.

- **Int:** C[i][j] = A[i][j] + B[i][j]. A + A² counts paths of length 1 **or** 2.
- **Boolean:** C[i][j] = A[i][j] OR B[i][j]. A OR A² says whether there's a path of length 1 or 2.

---

## Traversing a graph: DFS and BFS

Same two ideas as tree traversals ([[Data Structures & Algos/Class Notes/Lecture 15|Lecture 15]]), with one new rule: **graphs can have cycles**, so you must keep a **visited** list. Without it, a cycle like 1 → 2 → 1 would loop forever.

| | **DFS** (depth-first) | **BFS** (breadth-first) |
| --- | --- | --- |
| Data structure | **Stack** (or recursion, which uses the runtime stack) | **Queue** |
| Strategy | Go as **deep** as possible, then back up | Visit all neighbors first, **level by level** |
| Tree version | Preorder | Level-order |
| Good for | Detecting cycles, exploring every path | **Shortest path** in an unweighted graph |
| Time (adjacency matrix) | O(V²) | O(V²) |

### Trace

Diamond plus one more edge, 4 → 5. Start at 1, visit neighbors in **increasing order**.

```
    1
   / \
  v   v
  2   3
   \ /
    v
    4
    |
    v
    5
```

**DFS from 1:** 1 → 2 → 4 → 5 (dead end, back up to 1) → 3 (its neighbor 4 is already visited)

**DFS order: 1, 2, 4, 5, 3**

**BFS from 1:**

| Step | Dequeue | Enqueue (unvisited neighbors) | Queue after |
| --- | --- | --- | --- |
| 1 | 1 | 2, 3 | [2, 3] |
| 2 | 2 | 4 | [3, 4] |
| 3 | 3 | (4 already seen) | [4] |
| 4 | 4 | 5 | [5] |
| 5 | 5 | none | [ ] |

**BFS order: 1, 2, 3, 4, 5**

DFS reaches 5 before 3 because it dives down. BFS finishes each "level" before moving on.

### Code (Java)

Nodes numbered 0 to n − 1, `adj` is the adjacency matrix.

```java
// DFS: recursion uses the runtime stack
void dfs(int[][] adj, int v, boolean[] visited) {
    visited[v] = true;
    System.out.print(v + " ");
    for (int w = 0; w < adj.length; w++) {
        if (adj[v][w] == 1 && !visited[w]) {   // edge v -> w, not seen yet
            dfs(adj, w, visited);
        }
    }
}

// BFS: queue
void bfs(int[][] adj, int start) {
    boolean[] visited = new boolean[adj.length];
    Queue<Integer> queue = new LinkedList<>();
    visited[start] = true;                     // mark when ENQUEUED
    queue.add(start);
    while (!queue.isEmpty()) {
        int v = queue.remove();
        System.out.print(v + " ");
        for (int w = 0; w < adj.length; w++) {
            if (adj[v][w] == 1 && !visited[w]) {
                visited[w] = true;
                queue.add(w);
            }
        }
    }
}
```

Mark a node visited when you **enqueue** it, not when you dequeue it. Otherwise the same node can get added to the queue twice (4 would be added by both 2 and 3).

---

## Common mistakes

- **"A graph is a set of nodes and a set of vertices."** Nodes and vertices are the same thing. A graph is vertices **and edges**.
- **Flipping row and column.** Row = **from** (source), column = **to** (destination). A[1][3] = 1 means 1 → 3, not 3 → 1.
- **Mixing up in-degree and out-degree.** Out-degree = **row** sum (arrows leaving). In-degree = **column** sum (arrows arriving).
- **Counting an undirected edge once in the matrix.** An undirected edge {1, 3} sets **both** A[1][3] and A[3][1].
- **Using int multiplication when the question is yes/no.** Reachability ("is there a path?") uses **boolean** multiplication. Counting ("how many paths?") uses **int**.
- **Path length = number of nodes.** It's the number of **edges**. 1 → 2 → 4 has length 2.
- **Forgetting the visited list** in DFS/BFS. Trees don't need it; graphs do.

---

## Practice

1. Directed graph with edges 1 → 2, 2 → 3, 3 → 1, 3 → 3. Write the adjacency matrix. What are the out-degree of 3 and the in-degree of 1? How many self-loops?

> [!example]- Answer
> ```
>       1  2  3
>   1 [ 0  1  0 ]
>   2 [ 0  0  1 ]
>   3 [ 1  0  1 ]
> ```
> Out-degree of 3 = row 3 sum = **2**. In-degree of 1 = column 1 sum = **1**. Self-loops = diagonal sum = **1** (the edge 3 → 3).

2. Is the graph in question 1 reflexive? Symmetric? Transitive?

> [!example]- Answer
> - **Not reflexive:** the diagonal isn't all 1s (only 3 has a self-loop).
> - **Not symmetric:** 1 → 2 exists but 2 → 1 doesn't.
> - **Not transitive:** 1 → 2 and 2 → 3, but there's no 1 → 3.

3. In the diamond graph, what's A² [1][4] with **int** multiplication and with **boolean** multiplication? What does each one tell you?

> [!example]- Answer
> Int: **2**, so there are 2 paths of length 2 from 1 to 4 (through 2 and through 3). Boolean: **1**, so yes, there is at least one path of length 2 from 1 to 4.

4. Run BFS and DFS from node 1 on the undirected graph with edges {1,2}, {1,3}, {2,4}, {3,4}, {4,5}. Visit neighbors in increasing order.

> [!example]- Answer
> - **BFS:** 1, 2, 3, 4, 5
> - **DFS:** 1, 2, 4, 3, 5. From 4 the unvisited neighbors are 3 and 5; 3 is smaller, so DFS goes to 3 first. 3's neighbors (1 and 4) are visited, so it backs up to 4 and then visits 5.
>
> Undirected edges go both ways, so 4 can reach 3 here. In the directed diamond it couldn't.

5. Why do DFS and BFS need a visited list on graphs but not on trees?

> [!example]- Answer
> A tree has no cycles, and each node is reached from exactly one parent. A graph can have cycles (1 → 2 → 1) and several paths to the same node (1 → 2 → 4 and 1 → 3 → 4). Without a visited list you'd loop forever or visit nodes more than once.
