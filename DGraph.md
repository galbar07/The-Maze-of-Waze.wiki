This class is an implementation of graph interface, which This represents a directional weighted graph. It has a road-system or communication network in mind - and should support a large number of nodes (over 100,000). <br />
Each DGraph has 2 fields: a nodes HashMap and an edges HashMap.

**The functions-**
* **Constructors:**<br />
We have one constructor that builds a a new DGraph and creates two empty HashMaps: one for the nodes and one for the edges.


* addNode-Adds a new node to the graph with the given node_data.
	 * Note: this method runs in O(1) time.
	 ////??????///// 
* removeNode- Deletes the node (with the given ID) from the graph- and removes all edges which starts or ends at this node.<br />
If a node with that key dosen't exsit- returns null.
	 * This method runs in O(n), |V|=n, as all the edges should be removed. 
* removeEdge-  Deletes the edge from the graph<br />
If an edge with these src and dest dosen't exsit- returns null.
	 * Note: this method runs in O(1) time.
* connect- 	Connects an edge with weight w between node src to node dest.<br />
If the src or dest doesn't exist or the weight of the edge is negative- throws an exception. <br />
        Our algorithm doesn't allow to create an existing edge, meaning an edge with the same src, dest and weight.<br />
        It also can't update an existing edge's weight in case of given a different weight than the one that has those src and dest.<br />
	 *  Note: this method runs in O(1) time.


**Getters:** 
* getNode-  Returns the node_data by the node_id.<br /> If a node with that node_id dosen't exsit- returns null.
* getEdge- Returns the data of the edge (src,dest), null if none.
	 * Note: this method runs in O(1) time.
* getV-Returns a pointer (shallow copy) for the collection representing all the nodes in the graph. 
	 * Note: this method runs in O(1) time.
* getE- Return a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node). 
	 * Note: this method runs in O(1) time.
* getMc- Return the Mode Count - for testing changes in the graph.
* nodeSize- Returns the number of vertices (nodes) in the graph. 
	 * Note: this method should run in O(1) time. 
* edgesSize-  returns the number of edges (assume directional graph). 
	 * Note: this method should run in O(1) time.
