# Minimum Spanning Tree

Finding the [minimum spanning tree](http://en.wikipedia.org/wiki/Minimum_spanning_tree) of a weighted undirected graph is a fundamental problem that applies to many areas. QuikGraph provides 2 implementations to solve this problem:

* [Prim's](http://en.wikipedia.org/wiki/Prim%27s_algorithm) algorithm is based on Dijkstra shortest path. This algorithm is implemented as an extension method in [AlgorithmExtensions](AlgorithmExtensions). This method returns a sequence of edges that represent the tree.

```csharp
IUndirectedGraph<TVertex, TEdge> graph = ...;
Func<TEdge, double> edgeWeights = ...;
IEnumerable<TEdge> minimumSpanningTree = graph.MinimumSpanningTreePrim(edgeWeights);
```

* [Kruskal's](http://en.wikipedia.org/wiki/Kruskal%27s_algorithm) algorithm is based on disjoint-sets. This algorithm can be invoked similarly to `MinimumSpanningTreePrim`.

```csharp
IUndirectedGraph<TVertex, TEdge> graph = ...;
Func<TEdge, double> edgeWeights = ...;
IEnumerable<TEdge> minimumSpanningTree = graph.MinimumSpanningTreeKruskal(edgeWeights);
```