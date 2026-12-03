[[Data Structures & Algos/Class Notes/Lectures|← All lectures]]

# Lecture 22: Adjacency Matrix Multiplication & Warshall's Algorithm

Builds on [[Data Structures & Algos/Class Notes/Lecture 21|Lecture 21]] (graph terms, adjacency matrix, int vs. boolean matrix multiplication).

> [!important] On the final
> Likely **one big question**: you get a graph's adjacency matrix A¹ and answer 10 questions like the ones in [[#The final exam question]]. To do it you need A¹, A², …, Aⁿ computed correctly. Practice the multiplication until it's fast.

---

## The two rules everything depends on

1. **Row = source (from), column = destination (to).** A[i][j] = 1 means an edge **i → j**.
2. **Aᵏ [i][j] = the number of paths of length k (k edges) from i to j.**

You know how many powers to compute from the size of A¹: a **4 × 4** matrix means 4 nodes, so compute **A¹ through A⁴**. (n = number of nodes.)

---

## Computing A², A³, …, Aⁿ

Build each power from the one before it:

**Aᶜ = Aᶜ⁻¹ × A¹**

So A² = A¹ × A¹, A³ = A² × A¹, A⁴ = A³ × A¹. Always multiply by the **original** A¹.

### Shortcut: add rows

Multiplying by a 0/1 matrix is just **adding rows**:

> To get **row i of (M × A¹)**, look at row i of M. For every column k with a number in it, add **that number × row k of A¹**.

This is much faster than doing 16 dot products by hand.

### Worked example (the matrix from class)

Nodes 1 to 4.

```
A¹ =    1  2  3  4
    1 [ 0  1  0  1 ]
    2 [ 1  0  0  0 ]
    3 [ 1  1  0  1 ]
    4 [ 0  1  0  0 ]
```

Edges: 1 → 2, 1 → 4, 2 → 1, 3 → 1, 3 → 2, 3 → 4, 4 → 2 (7 edges).

**A² = A¹ × A¹**, using the row shortcut:

| Row | Row i of A¹ has 1s in columns… | So add rows of A¹… | Result |
| --- | --- | --- | --- |
| 1 | 2, 4 | [1 0 0 0] + [0 1 0 0] | [1 1 0 0] |
| 2 | 1 | [0 1 0 1] | [0 1 0 1] |
| 3 | 1, 2, 4 | [0 1 0 1] + [1 0 0 0] + [0 1 0 0] | [1 2 0 1] |
| 4 | 2 | [1 0 0 0] | [1 0 0 0] |

```
A² =    1  2  3  4
    1 [ 1  1  0  0 ]
    2 [ 0  1  0  1 ]
    3 [ 1  2  0  1 ]
    4 [ 1  0  0  0 ]
```

Check one: A² [3][2] = 2. The two paths of length 2 from 3 to 2 are 3 → 1 → 2 and 3 → 4 → 2. ✓

**A³ = A² × A¹:**

| Row | Row i of A² | So add… | Result |
| --- | --- | --- | --- |
| 1 | [1 1 0 0] | row 1 + row 2 of A¹ | [1 1 0 1] |
| 2 | [0 1 0 1] | row 2 + row 4 | [1 1 0 0] |
| 3 | [1 2 0 1] | row 1 + **2 ×** row 2 + row 4 | [2 2 0 1] |
| 4 | [1 0 0 0] | row 1 | [0 1 0 1] |

```
A³ =    1  2  3  4
    1 [ 1  1  0  1 ]
    2 [ 1  1  0  0 ]
    3 [ 2  2  0  1 ]
    4 [ 0  1  0  1 ]
```

**A⁴ = A³ × A¹:**

```
A⁴ =    1  2  3  4
    1 [ 1  2  0  1 ]
    2 [ 1  1  0  1 ]
    3 [ 2  3  0  2 ]
    4 [ 1  1  0  0 ]
```

| Matrix | Sum of all entries | = total paths of that length |
| --- | --- | --- |
| A¹ | 7 | 7 paths of length 1 (the edges) |
| A² | 9 | 9 paths of length 2 |
| A³ | 12 | 12 paths of length 3 |
| A⁴ | 16 | 16 paths of length 4 |

Notice **column 3 is all 0s in every power**. Nothing ever points into node 3 (in-degree 0), so no path of any length can end there.

---

## Cheat sheet: where to look

| Question | Where to look |
| --- | --- |
| # of self-loops | **Diagonal of A¹**: add it up |
| # of cycles of length 2 | **Diagonal of A²**: add it up |
| Is G complete? | **A¹**: every entry off the diagonal must be 1 |
| In-degree of node j | **Column j of A¹**: add it up |
| Out-degree of node i | **Row i of A¹**: add it up |
| # of edges ("direct paths") | **All of A¹**: add it up |
| # of parallel edges | **A¹**: count 1s whose mirror entry is also 1 (A[i][j] = A[j][i] = 1, i ≠ j) |
| Total # of paths of length k | **All of Aᵏ**: add it up |
| Total # of paths of length 1 to k | Add up A¹ + A² + … + Aᵏ |
| # of paths from i to j (any length) | Entry **[i][j]** in every matrix A¹ … Aⁿ, added together |
| Is there a path from i to j? | Reachability matrix **R** ([[#Warshall's Algorithm]]) |

---

## The final exam question

Same A¹ as the [[#Worked example (the matrix from class)]]. Try each one before opening the answer.

**1. # of self-loops in G?**

> [!example]- Answer
> **0.** The diagonal of A¹ is all 0s. No node has an edge to itself.

**2. # of cycles of length 2 in G?**

> [!example]- Answer
> **2.** Add up the diagonal of A²: 1 + 1 + 0 + 0 = 2.
>
> A² [1][1] = 1 is the path 1 → 2 → 1, and A² [2][2] = 1 is 2 → 1 → 2. Those are the **same loop** between 1 and 2, counted once from each node. The course counts it with the diagonal sum, so the answer is 2. If a question ever asks for **distinct** 2-cycles, divide by 2.

**3. Is G a complete graph?**

> [!example]- Answer
> **No.** A complete graph has an edge from every node to every other node, so **every entry off the diagonal is 1**. A¹ has 0s off the diagonal (for example, there's no 1 → 3).
>
> "A¹ isn't symmetric" is also enough to say no, because a complete graph's matrix is always symmetric. But symmetric alone doesn't prove complete. Check for off-diagonal 0s.

**4. What's the in-degree of node 2?**

> [!example]- Answer
> **3.** Column 2 of A¹ = [1, 0, 1, 1]. Arrows come into 2 from 1, 3 and 4.

**5. What's the out-degree of node 3?**

> [!example]- Answer
> **3.** Row 3 of A¹ = [1, 1, 0, 1]. Arrows go out of 3 to 1, 2 and 4.

**6. # of direct paths in G?**

> [!example]- Answer
> **7.** A direct path is a single edge (a path of length 1), so add up all of A¹: 2 + 1 + 3 + 1 = 7.

**7. # of parallel edges in G?**

> [!example]- Answer
> **2.** Look for pairs where the edge goes both ways: A[i][j] = 1 **and** A[j][i] = 1. The only pair is 1 → 2 and 2 → 1. That's 2 edges.
>
> This only makes sense for **directed** graphs. In an undirected graph every edge is stored both ways, so every edge would look "parallel."
>
> Sanity check: with no self-loops, this count always equals the diagonal sum of A² from question 2. Each two-way pair puts a 1 on the diagonal of A² for both of its nodes.

**8. Total # of paths of length 2?**

> [!example]- Answer
> **9.** Add up all of A²: 2 + 2 + 4 + 1 = 9.

**9. Total # of paths of length 1 and 2?**

> [!example]- Answer
> **16.** Add up A¹ and A²: 7 + 9 = 16.

**10. Total # of paths from node 3 to node 2?**

> [!example]- Answer
> **8.** Take entry **[3][2]** (row 3, column 2) from **every** power up to Aⁿ and add them:
>
> | | A¹ | A² | A³ | A⁴ | Total |
> | --- | --- | --- | --- | --- | --- |
> | [3][2] | 1 | 2 | 2 | 3 | **8** |
>
> Stop at A⁴ because there are 4 nodes.

---

## Warshall's Algorithm

**Question:** Is there a path from node x to node y (of **any** length)?

**Answer:** Compute the **reachability matrix R**. R[x][y] = 1 means y can be reached from x.

**R = A¹ OR A² OR A³ OR … OR Aⁿ**

Use **boolean** multiplication and OR (see [[Data Structures & Algos/Class Notes/Lecture 21#Matrix multiplication (boolean)|Lecture 21]]). You only care **whether** a path exists, not how many.

Why stop at Aⁿ? With n nodes, if y is reachable from x at all, there's a path of length **n or less**. Anything longer has to repeat a node, which means it contains a loop you could cut out.

### R for the class example

Put a 1 wherever **any** of A¹, A², A³, A⁴ has a nonzero entry:

```
R =     1  2  3  4
    1 [ 1  1  0  1 ]
    2 [ 1  1  0  1 ]
    3 [ 1  1  0  1 ]
    4 [ 1  1  0  1 ]
```

Reading it:

- **Column 3 is all 0s:** no node can reach 3, because nothing points into it.
- **R [1][1] = 1:** node 1 can reach **itself** (1 → 2 → 1), even though it has no self-loop. A 1 on R's diagonal means that node is on a cycle.
- Node 3 can reach everything **except** itself.

### The algorithm version

Computing every power is O(n⁴) (n multiplications, each O(n³)). **Warshall's algorithm** builds the same R in **O(n³)** with three loops:

```java
// adj: boolean adjacency matrix, nodes 0 to n-1
boolean[][] warshall(boolean[][] adj) {
    int n = adj.length;
    boolean[][] R = new boolean[n][n];
    for (int i = 0; i < n; i++)
        R[i] = adj[i].clone();                     // start with R = A¹

    for (int k = 0; k < n; k++)                    // allow k as a middle stop
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++)
                R[i][j] = R[i][j] || (R[i][k] && R[k][j]);   // i -> k -> j
    return R;
}
```

**Idea:** after round k, R[i][j] is true if you can get from i to j using only nodes 0 to k as stops in between. When k reaches the last node, every possible stop is allowed, so R is the full reachability matrix. Running it on the class example gives the same R as above.

The **k loop must be the outer loop.** Putting it inside gives wrong answers.

---

## Common mistakes

- **Multiplying by the wrong matrix.** A³ = A² × **A¹**, not A² × A².
- **Flipping row and column.** "Paths from 3 to 2" is entry **[3][2]**: row 3, column 2.
- **Stopping too early or too late.** Compute up to **Aⁿ**, where n = number of nodes (the size of the matrix).
- **In-degree vs. out-degree.** In = **column** sum. Out = **row** sum.
- **Using int for R.** The reachability matrix is **boolean**: 0 or 1 only. A² [3][2] = 2 just becomes 1 in R.
- **Diagonal of A² with self-loops.** If the graph **has** self-loops, A²'s diagonal also counts going around a self-loop twice (v → v → v). Subtract those before calling it "cycles of length 2."
- **Assuming R's diagonal is all 1s.** A node only reaches itself if it's on a cycle or has a self-loop.

---

## Practice

A new graph. Compute A² to A⁴ yourself before checking.

```
A¹ =    1  2  3  4
    1 [ 0  1  1  0 ]
    2 [ 0  0  1  0 ]
    3 [ 1  0  0  1 ]
    4 [ 0  1  1  0 ]
```

> [!example]- A², A³, A⁴
> ```
> A² =  1  2  3  4      A³ =  1  2  3  4      A⁴ =  1  2  3  4
>   1 [ 1  0  1  1 ]      1 [ 1  2  2  1 ]      1 [ 2  2  4  2 ]
>   2 [ 1  0  0  1 ]      2 [ 0  2  2  0 ]      2 [ 2  0  2  2 ]
>   3 [ 0  2  2  0 ]      3 [ 2  0  2  2 ]      3 [ 2  4  4  2 ]
>   4 [ 1  0  1  1 ]      4 [ 1  2  2  1 ]      4 [ 2  2  4  2 ]
>  sum = 12              sum = 22              sum = 38
> ```

1. # of self-loops?

> [!example]- Answer
> **0.** Diagonal of A¹ is all 0s.

2. # of cycles of length 2?

> [!example]- Answer
> **4.** Diagonal of A² = 1 + 0 + 2 + 1 = 4. That's two distinct loops (1 ↔ 3 and 3 ↔ 4), each counted from both ends. Node 3 gets 2 because it's in both loops.

3. In-degree of node 3? Out-degree of node 1?

> [!example]- Answer
> In-degree of 3 = column 3 = 1 + 1 + 0 + 1 = **3**. Out-degree of 1 = row 1 = **2**.

4. # of parallel edges?

> [!example]- Answer
> **4.** Two-way pairs: 1 → 3 and 3 → 1, 3 → 4 and 4 → 3. Matches the diagonal of A² (no self-loops).

5. Total # of paths of length 1 and 2?

> [!example]- Answer
> **19.** Sum of A¹ (7) + sum of A² (12).

6. Total # of paths from node 1 to node 4?

> [!example]- Answer
> **4.** Entry [1][4] in each power: 0 + 1 + 1 + 2 = 4.

7. Is there a path from 2 to 1? Compute R.

> [!example]- Answer
> **Yes:** 2 → 3 → 1 (A² [2][1] = 1).
>
> R is **all 1s**. Every node can reach every node, including itself. A directed graph like this is called **strongly connected**.
