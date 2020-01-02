This class is an implementation of edge_data interface, which represents the set of operations applicable on a directional edge(src,dest) in a (directional) weighted graph.<br />
Each EdgeData has 5 fields: src is the key of the source node of this edge and dest is the key of the destinetion node of this edge. As NodeData, it also has weight, info and tag .<br />
All the edges are in a HashMap of edges- the key of it is the key of the node and the value is another HashMap of edges, meaning that each node will contain a value of hash map which is mapped by the source node and the value is the destination node.

**The functions-**
* **Constructor:**<br />
We have one constructor that bulids an edge from a given src key, dest key and weight.

**Getters and setters:**  
* getSrc- Returns the id of the source node of this edge.
* getDest-Returns the id of the destination node of this edge
* getWeight- Reruens the weight of this edge.
* getInfo- Returns the remark (meta data) associated with this edge.
* setInfo- Allows changing the remark (meta data) associated with this edge.
* getTag- Temporal data (aka color: e,g, white, gray, black) which can be used by algorithms 
* setTag- Allows setting the "tag" value for temporal marking an edge - common practice for marking by algorithms.


