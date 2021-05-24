# QuikGraph

<img src="images/quikgraph_logo.png" width="128" height="128" style="display: block; margin-left: auto; margin-right: auto" />

## General information

QuikGraph provides generic directed/undirected graph data structures and algorithms for .NET.

QuikGraph comes with algorithms such as depth first search, breath first search, A* search, shortest path, k-shortest path, maximum flow, minimum spanning tree, etc.

QuikGraph supports a wide range of targets for maximal compatibility.

- .NET Standard 1.3+
- .NET Core 1.0+
- .NET Framework 3.5+
- Works under [Unity 3D](Unity3D-Integration)

Supports Source Link

**[Getting started with QuikGraph](README)**

## A simple example

This example takes a `DataSet`, builds the graph of tables and constraints from the schema and computes the table topological sort.
This can be useful to figure order to populate a database.

```csharp
var dataSet = new DataSet();             // Get your data set
DataSetGraph graph = dataSet.ToGraph();  // Wraps the dataset into a DataSetGraph
foreach(DataTable table in graph.TopologicalSort()) // Applies a topological sort to the data set graph
{
    Console.WriteLine(table.TableName); // In which order should we delete the tables?
}
```

See also [DataSetGraph](DataSetGraph).

## Packages

QuikGraph is available on [NuGet](https://www.nuget.org) in several modules.

[![Nuget Status](https://img.shields.io/nuget/v/quikgraph.svg)](https://www.nuget.org/packages/QuikGraph) [QuikGraph](https://www.nuget.org/packages/QuikGraph) (Core)

    PM> Install-Package QuikGraph

[![Nuget Status](https://img.shields.io/nuget/v/quikgraph.serialization.svg)](https://www.nuget.org/packages/QuikGraph.Serialization) [QuikGraph.Serialization](https://www.nuget.org/packages/QuikGraph.Serialization)

    PM> Install-Package QuikGraph.Serialization

[![Nuget Status](https://img.shields.io/nuget/v/quikgraph.graphviz.svg)](https://www.nuget.org/packages/QuikGraph.Graphviz) [QuikGraph.Graphviz](https://www.nuget.org/packages/QuikGraph.Graphviz)

    PM> Install-Package QuikGraph.Graphviz

[![Nuget Status](https://img.shields.io/nuget/v/quikgraph.data.svg)](https://www.nuget.org/packages/QuikGraph.Data) [QuikGraph.Data](https://www.nuget.org/packages/QuikGraph.Data)

    PM> Install-Package QuikGraph.Data

[![Nuget Status](https://img.shields.io/nuget/v/quikgraph.msagl.svg)](https://www.nuget.org/packages/QuikGraph.MSAGL) [QuikGraph.MSAGL](https://www.nuget.org/packages/QuikGraph.MSAGL)

    PM> Install-Package QuikGraph.MSAGL

[![Nuget Status](https://img.shields.io/nuget/v/quikgraph.petri.svg)](https://www.nuget.org/packages/QuikGraph.Petri) [QuikGraph.Petri](https://www.nuget.org/packages/QuikGraph.Petri)

    PM> Install-Package QuikGraph.Petri

## Where to go next

* [Table of Contents](README)
* [Documentation](https://kernelith.github.io/QuikGraph)
* [External Information](https://quickgraph.codeplex.com/documentation) (The website was closed)