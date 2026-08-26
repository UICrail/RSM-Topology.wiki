## Network: graph representation

The railway network is understood here as the "iron network" (materialized by tracks, i.e. rails fastened on sleepers). Arguably, a railway network in the wider sense is composed of many other networks: radio, overhead contact line, etc.

Graphs are composed of nodes (or vertices) and edges. Traditional graph representations would assign stations to nodes and railway lines to edges. This seems a natural standpoint when considering passenger traffic. For describing the network itself, this standpoint is no longer natural, as the same elements (tracks) are described in different ways (nodes or edges) depending on the intended usage, which may vary.

For that reason, the SNCF ARIANE model, RailTopoModel (UIC IRS30100) and their successor models chose to represent all material parts of the iron network as nodes called "net elements". Edges, called "net relations", represent how net elements are connected to their neighbours.

| Graph | RSM concept   | denotes  |
| ----- | ------------- | -------- |
| Node  | NetElement    | tracks, track segments, aggregations thereof (material) |
| Edge  | NetRelation   | relations between the above (immaterial) |

As a consequence, the physical inventory of the tracks is entirely and homogeneously described by the set of nodes.

## Narrowing the NetElement concept

From the point of view of graph theory, there is no need to narrow down or specialize the understanding of NetElement.

The need arises from a practical point of view: given a real network (in the field, on the map, on a schema), can we define a set of Net Elements in a deterministic way, i.e. not depending on a particular toolchain, or a particular understanding, or on particular track technologies?

There seems to be only one answer