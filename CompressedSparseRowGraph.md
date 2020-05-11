# CompressedSparseRowGraph

The `CompressedSparseRowGraph<TVertex>` provides a low memory **readonly** data structure compared to a standard matrix based graph structure.

This class is serializable, cloneable. Internally, the data structure is implemented based on [this model](http://www.netlib.org/utk/people/JackDongarra/etemplates/node373.html).

See also [BidirectionalMatrixGraph](BidirectionalMatrixGraph).