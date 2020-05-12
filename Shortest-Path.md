# Shortest Path

This **single source shortest path** can be expressed as follows: given a weighted directed graph, find the minimum path between a vertex `u` and  any other vertex `v`.

Depending on the properties of the weights and the graph, different algorithms can be applied:

* positive weights and graph is a [Directed Acyclic Graph](http://en.wikipedia.org/wiki/Directed_acyclic_graph): [DagShortestPathAlgorithm](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.ShortestPath.DagShortestPathAlgorithm-2.html)
* positive weights: [DijsktraShortestPathAlgorithm](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.ShortestPath.DijkstraShortestPathAlgorithm-2.html)
* positive weights, with heuristics: [AStartShortestPathAlgorithm](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.ShortestPath.AStarShortestPathAlgorithm-2.html)
* positive or negative weights: [BellmanFordShortestPathAlgorithm](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.ShortestPath.BellmanFordShortestPathAlgorithm-2.html)

## Quick example

The [AlgorithmExtensions](AlgorithmExtensions) contains extension methods to compute the shortest path without the ugly details.

```csharp
IVertexAndEdgeListGraph<int, Edge<int>> cities = ...; // A graph of cities
Func<Edge<int>, double> cityDistances = ...; // A delegate that gives the distance between cities

int sourceCity = 0; // Starting city
int targetCity = 0; // Ending city

// Returns a delegate that can be used to retrieve the paths
TryFunc<int, IEnumerable<int>> tryGetPath = cities.ShortestPathsDijkstra(cityDistances, sourceCity);
// Enumerating path to targetCity, if any
if (tryGetPath(targetCity, out IEnumerable<Edge<int>> path))
{
    foreach (Edge<int> edge in path)
    {
        Console.WriteLine(edge);
    }
}
```

## Full example

This sample shows how to compute the shortest path between different cities.

```csharp
// Creating the algorithm instance
var dijkstra = new DijkstraShortestPathAlgorithm<int, Edge<int>>(cities, cityDistances);

// Creating the observer
var vis = new VertexPredecessorRecorderObserver<int, Edge<int>>();

// Compute and record shortest paths
using (vis.Attach(dijkstra))
{
    dijkstra.Compute(sourceCity);
}

// vis can create all the shortest path in the graph
if (vis.TryGetPath(targetCity, out IEnumerable<Edge<int>> path))
{
    foreach(Edge<int> edge in path)
    {
        Console.WriteLine(edge);
    }
}
```