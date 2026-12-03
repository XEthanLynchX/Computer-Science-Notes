# Adjacency matrix multiplication 

### First you have to find to A^n where n is number of nodes in the graph

- to find A^2, A^3, ... , A^n use this: c is the current node you're finding A^c = A^c-1 * A^1 

### Questions you have to answer (likely to be a single question on the final)

Given Graph G 
``` A^1: 
[0 1 0 1]
[1 0 0 0]
[1 1 0 1]
[0 1 0 0]
```

1. # of self-loops in G ?
2. # of cycles of length 2 edges in G?
3. Is G a complete graph? 
4. What's the In-degree of node 2 
5. What's the out-degree of node 3 
6. # of direct paths in G
7. # of parallel edges in G
8. What's the total # of paths of length 2 edges
9. What's the total # of paths of length 1 and 2 edges 
10. What's the total # of paths of length from to 3 to 2

Answer key: 
1. 0 
2. 2 cycles (found but looking at diagnol of A^2)
3. No A^1 is not symetrical along the diagnol 
4. 3 (sum of all non-zeros in the column)
5. 3 (sum of all non-zeros in the row)
6. 7 (sum of all non-zero in A^1)
7. 2 (only happens in the directed graph)
8. 9 (add all values in A^2)
9. 16 (sum all non-zero values in A^1 and A^2)
10. 8 (sum row 3 and 2nd col for all graphs)

note:  row is source node and column is destination node
you know how many matrix there based on A^1 size 

## Warshall's Algorithm 
Question: Is there a path from node x to node y 
Answer: compute the reachability (R) matrix
R = A^1 or A^2 or ... or A^n 