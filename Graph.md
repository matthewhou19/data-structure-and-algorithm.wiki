## Types

* Directed
* Undirected
* Cyclic
* Acyclic
* With Edge Labels

## Terminology

* Set of vertices, a.k.a. nodes.
* Set of edges: Pairs of vertices.
* Vertices with an edge between are adjacent.
* Optional: Vertices or edges may have labels (or weights).
* A path is a sequence of vertices connected by edges.
* A cycle is a path whose first and last vertices are the same.
* A graph with a cycle is ‘cyclic’.
* Two vertices are connected if there is a path between them. If all vertices are connected, we say the graph is connected.

## Some Graph-Processing Problems

s-t Path. Is there a path between vertices s and t?

Shortest s-t Path. What is the shortest path between vertices s and t?

Cycle. Does the graph contain any cycles?

Euler Tour. Is there a cycle that uses every edge exactly once?

Hamilton Tour. Is there a cycle that uses every vertex exactly once?

Connectivity. Is the graph connected, i.e. is there a path between all vertex pairs?

Biconnectivity. Is there a vertex whose removal disconnects the graph?

Planarity. Can you draw the graph on a piece of paper with no crossing edges?

Isomorphism. Are two graphs isomorphic (the same graph in disguise)?

## Graph Representations

Common convention: Number nodes irrespective of label, and use number throughout the graph implementation. To lookup a vertex by label, use a Map<Label, Integer>.

Graph Interface

```java
public class Graph {
  public Graph(int V):               //Create empty graph with v vertices
  public void addEdge(int v, int w): //add an edge v-w
  Iterable<Integer> adj(int v):      //vertices adjacent to v
  int V():                           //number of vertices
  int E():                          // number of edges
}
```

1. matrix representation Θ(N2)
2. Edge Sets: Collection of all edges.   {(0, 1), (0, 2), (1, 2)}

Representation 3: Adjacency lists.

* Common approach: Maintain array of lists indexed by vertex number.
* Most popular approach for representing graphs.

How to interpret: No matter what “shape” of increasingly complex graphs we generate, as V and E grow, the runtime will always grow exactly as Θ(V + E).

* Example shape 1: Very sparse graph where E grows very slowly, e.g. every vertex is connected to its square: 2 - 4, 3 - 9, 4 - 16, 5 - 25, etc.
  * E  is Θ(sqrt(V)). Runtime is Θ(V + sqrt(V)), which is just Θ(V).
* Example shape 2: Very dense graph where E grows very quickly, e.g. every vertex connected to every other.

E is Θ(V2). Runtime is Θ(V + V2), which is just Θ(V2).

```java
public class Graph {
	private final int V;  private List<Integer>[] adj;

	public Graph(int V) {
    	    this.V = V;
    	    adj = (List<Integer>[]) new ArrayList[V];
    	    for (int v = 0; v < V; v++) {
             adj[v] = new ArrayList<Integer>();
         }
	} 

	public void addEdge(int v, int w) {
         adj[v].add(w);   adj[w].add(v);
	}

	public Iterable<Integer> adj(int v) {
        return adj[v];
	}
}

```

## Problems

### Traversal

common design pattern in graph

```java
public class Path {
          //Find all paths from G
    public Path(Graph G, int s) {          }
    //is there a path from s to v?
    boolean hasPathTo(int v){             return false;         }

        // path from s to v (if any)
    Iterable<Integer> pathTo(int v) {             return null;         }
}

```

#### DFS

1. preorder
2. postorder
3. postorder and topological sort

   Precisely, a topological sort is  **a graph traversal in which each node v is visited only after all its dependencies are visited** . A topological ordering is possible if and only if the graph has no directed cycles, that is, if it is a **directed acyclic graph** (DAG).

**DFS question:**

1. traverse all vertices
2. find if path exists
3. find all path between two vertices
   Use a LinkedList to remember all the vertices has been traversed, and use backtrack


### Shortest path

1. unweighted graph   Bfs
2. weighted graph  Dijkstra’s Algorithm to get all the path from a to all the position  (use pair in pq)
3. When you have a direction when you start. We can optimize the dijkstra's performance by use A*  algo
   A* use a heurestic distance add to the distance to the orginal location. The key of the h(v) is never overestimate.

### Minimum Spanning Tree

**Definition:**

* Is connected.
* Is acyclic.
* Includes all of the vertices.
* has  minimum total weight

Idea :

1. cut property
2. prim's algorithms
3. kruskal's Demo
