This class is an implementation of node_data interface, which represents the set of operations applicable on a node (vertex) in a (directional) weighted graph.<br />
Each NodeData has 6 fields: a static mcCounter that counts the mode of the graph (how many changes have been made), a key that hold the numeric order which the nodes were insert to the graph, a location which is the point of the node, a weight, an info and a tag.<br />
All the nodes are in a HashMap of nodes- the key of it is the key of the node and the value is all of the other information.


**The functions-**
* **Constructor:**<br />
We have one constructor that builds a new node from a given point. It deep copies the given point, increases the key by one and set the weight, info and tag to their default values: infinity, "", 0 respectively.

* compareTo- Comparator for nodes weights

**Getters and setters:**  
* getKey- Returns the key (id) associated with this node.
* getLocation- Returns the location (of applicable) of this node, if none return null.
* setLocation- Allows changing this node's location.
* getWeight- Returns the weight associated with this node.
* setWeight- Allows changing this node's weight.
* getInfo- Returns the remark (meta data) associated with this node.
* setInfo- Allows changing the remark (meta data) associated with this node.
* getTag- Temporal data (aka color: e,g, white, gray, black) which can be used be algorithms 
* setTag- Allows setting the "tag" value for temporal marking an node - common practice for marking by algorithms.
