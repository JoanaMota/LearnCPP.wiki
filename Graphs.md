# Graphs

A Graph is a non-linear data structure that reflect the pairwise relationship between things.

A graph consists in:

- vertices
- edges (pair of vertices)

<img src="images/graph.png" alt="drawing" width="500"/>

```
Vertices = {0, 1, 2, 3}
Edges = {(0,1), (0,2), (0,3), (1,2)}
```

- **Adjacency:** A vertex is said to be adjacent to another vertex if there is an edge connecting them.
- **Path:** A sequence of edges that allows you to go from vertex A to vertex B is called a path.

## Types

- **Undirected:** All edges in an undirected graph are bidirectional and do not point in any particular direction.
- **Directed:** In a directed graph, all edges are unidirectional; they point in a single direction.
- **Weighted:** Each edge has a weight or cost.
- **Cyclic:** Contains a path that starts and finishes at the same vertex.

[More types of graphs in here.](https://www.baeldung.com/cs/graph-theory-intro#types-of-graphs)

## Memory

### Adjacency Matrix

Is a 2D array of V x V vertices.

<img src="images/adjacency-matrix.png" alt="drawing" width="400"/>

**Time Complexity:**

- :-1: O(V^2) build matrix
- :+1: O(1) to detect if two nodes have an edge.

**Space Complexity:** :-1: O(V^2)

If the graph is undirected then the matrix is symmetric.

We can store the cost of the edge in the adjacency matrix of a weighted graph rather than storing 0 or 1.

:point_right: If the graph is dense and the number of edges is large, an adjacency matrix should be the first choice, because it does not depend on the number of edges.

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Graphs/adjacency_matrix.cpp)

### Adjacency List

Represents a graph as an **array of linked lists**.

<img src="images/adjacency-list.png" alt="drawing" width="400"/>

If we have a weighted graph, we store the cost with the vertex using pairs.

**Time Complexity:**

- :+1: Average: O(E) build matrix. Worst Case (Complete Graph): O(V^2)
- :-1: O(n) to detect if two nodes have an edge.

**Space Complexity:** :+1: Average: O(V + E). Worst Case (Complete Graph): O(V^2)

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/Graphs/adjacency_list.cpp)

## Search

We can traverse a Graph with the algorithms **Depth-first-search (DFS)** and **Breadth-first-search (BFS)**.

Both algorithms mark each vertex as **Visited** or **Not Visited** to avoid cycles.

1. Put any one of graph's vertices at the back of a queue/stack.
2. Take the front/top item and add it to the visited list.
3. Create a list of that vertex's adjacent nodes. Add the ones which aren't in the visited list to the back of the queue/stack.
4. Repeat steps 2 and 3 until the queue/stack is empty.

**Time complexity:** O(V + E)

**Space complexity:** O(V)

### [(DFS)](https://www.programiz.com/dsa/graph-dfs) vs [(BFS)](https://www.programiz.com/dsa/graph-bfs)

|                                                                                 DFS                                                                                 |                                                                          BFS                                                                          |
| :-----------------------------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------: |
|                                                                           Uses a [Stack]                                                                            |                                                                    Uses a [Queue]                                                                     |
|                                                                        Edge-based algorithm                                                                         |                                                                Vertex-based algorithm                                                                 |
|                                                                  Memory consumption **Efficient**                                                                   |                                                            Memory consumption Inefficient                                                             |
|                                                       Doesn’t guarantee the shortest path to the destination                                                        |                                                    Finds the **shortest path** to the destination                                                     |
|                                                                      Infinite loops can occur                                                                       |                                                                 **NO infinite loops**                                                                 |
| Used for problem-solving, topological sorting which needs backtracking of the graph, identifying the cycles in a graph, and discovering the paths between two nodes | Used for finding the shortest path between two nodes, discovering all the connected components in the graph, analyzing if a graph is bipartite or not |
|                                                                  ![](images/graph-dfs-step-0.png)                                                                   |                                                           ![](images/graph-bfs-step-0.png)                                                            |
|                                                                  ![](images/graph-dfs-step-1.png)                                                                   |                                                           ![](images/graph-bfs-step-1.png)                                                            |
|                                                                  ![](images/graph-dfs-step-2.png)                                                                   |                                                           ![](images/graph-bfs-step-2.png)                                                            |
|                                                                  ![](images/graph-dfs-step-3.png)                                                                   |                                                           ![](images/graph-bfs-step-3.png)                                                            |
|                                                                  ![](images/graph-dfs-step-4.png)                                                                   |                                                           ![](images/graph-bfs-step-4.png)                                                            |
|                                                                  ![](images/graph-dfs-step-5.png)                                                                   |                                                           ![](images/graph-bfs-step-5.png)                                                            |


[Most common algorithms with Graphs](https://www.techiedelight.com/graphs-interview-questions/)