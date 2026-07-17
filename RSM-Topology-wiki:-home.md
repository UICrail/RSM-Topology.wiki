## Network: graph representation

The railway network is understood here as the "iron network" (materialized by tracks, i.e. rails fastened on sleepers). Arguably, a railway network in the wider sense is composed of many other networks: radio, overhead contact line, etc.

Graphs are composed of nodes (or vertices) and edges. Traditional graph representations would assign stations to nodes and railway lines to edges. This seems a natural standpoint when considering passenger traffic. For describing the network itself, this standpoint is no longer natural, as the same elements (tracks) are described in different ways (nodes or edges) depending on the intended usage, which may vary.

For that reason, the SNCF ARIANE model, RailTopoModel (UIC IRS30100) and their successor models chose to represent all material parts of the iron network as nodes called "net elements". Edges, called "net relations", represent how net elements are connected to their neighbours.

| Graph | RSM concept   | denotes  |
| ----- | ------------- | -------- |
| Node  | NetElement    | tracks, track segments, aggregations thereof |
| Edge  | NetRelation   | relations between the above |