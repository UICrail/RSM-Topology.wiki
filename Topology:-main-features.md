## Purpose

Expose the basic concepts of network topology and their evolution.

## Network: graph representation

The railway network is understood here as the "iron network" (materialized by tracks, i.e. rails fastened on sleepers). Arguably, a railway network in the wider sense is composed of many other networks: radio, overhead contact line, etc.

Graphs are composed of nodes (or vertices) and edges. Traditional graph representations would assign stations to nodes and railway lines to edges. This seems a natural standpoint when considering passenger traffic. For describing the network itself, this standpoint is no longer natural, as the same elements (tracks) are described in different ways (nodes or edges) depending on the intended usage, which may vary.

For that reason, the SNCF ARIANE model, RailTopoModel (UIC IRS30100) and their successor models chose to represent all material parts of the iron network as nodes called "net elements". Edges, called "net relations", represent how net elements are connected to their neighbours.

| Graph | RSM concept   | materialized by  |
| ----- | ------------- | -------- |
| Node  | NetElement    | tracks, track segments, aggregations thereof (material) |
| Edge  | NetRelation   | relations between the above (immaterial) |

As a consequence, the physical inventory of the tracks can entirely and homogeneously related to the set of nodes.

## Specializing the NetElement concept

From the point of view of graph theory, there is no need to narrow down or specialize the understanding of NetElement.

The first specialization consists in distinguishing linear net elements (evoking a track, line...) from non-linear ones (evoking a station, yard, buffer...). Linear entities are expected to have some kind of "distance along" (a metric), or at least, if we skip the metrics, two extremities. These extremities are characterized by intrinsic coordinates 0 and 1. Intermediate values, may define some "distance along" (normalized against the length of the element), but again, metrics and geometry need not be defined.

## Narrowing down the Linear (Net) Element concept

The need arises from a practical point of view: given a real network (in the field, on the map, on a schema), can we define a set of Net Elements in a shared, conventional way, i.e. not depending on a particular toolchain, or a particular understanding, or on particular track technologies?

There seems to be at least one obvious answer, namely that net elements should start or end:
* where there is no continuation (case: buffer stop, sand...)
* where it reaches the extremities of other linear elements (case: turnout, junction...)

In other words, no linear element can branch off from the middle, or some other intermediate point, of another linear element

Advantages:
* this convention is simple and unambiguous.
* the resulting network graph is the dual graph (nodes turned to edges, and conversely) of the conventional graph (where nodes are junctions or end points) restricted to nodes of degree 1 (buffers stops), 3 (switches), 4 (crossings) or more (turntables...) but not 2 (consecutive linear elements must be merged to a single one).
* path finding is much easier, as we will see.

Drawbacks:
* if a branch track is added somewhere along a track, the linear element corresponding to that track must be split. So one additional track (in the field) results in three additional linear elements in the model and a deleted one: if it was referred to, all references will need to be updated. As this is a relatively rare event, such reference updates seem manageable.

## Refining the non-linear element concept

In earlier RTM or RSM versions, non-linear elements had no extension (they were associated with an intrinsic coordinate of value 0). This matches the original intent of RTM, namely that from a distant point of view, a railway network is composed of stations linked by lines, with stations being dots and lines being curves on a small-scale map (MACRO representation).

In the present version, linear elements have two extremities (through which vehicles can enter or leave the element). Non-linear elements may have more "extremities" (e.g. a station on a double-track line has four "extremities").

This change reduces the information loss when moving from a MICRO representation (track level) to a MACRO representation (line and station level). Also, there is no longer any technical need for segregating representation levels, as they only differ by their level of detail. It is up to the model user to tidy up the network representation levels if needed. 