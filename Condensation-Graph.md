# Condensation Graph

This algorithm condensates any graph by merging a set of edges in a _condensed edge_. The user can provide a predicate of edges to specify which edge to condensate or condense by components as well.

The [AlgorithmExtensions](AlgorithmExtensions) class provide various helpers to condensate graphs:

```csharp
IVertexAndEdgeListGraph<TVertex, TEdge> graph = ...; // Input graph

// Condensations
var weaklyCondensed = graph.CondensateWeaklyConnected();
var stronglyCondensed = graph.CondensateStronglyConnected();
```