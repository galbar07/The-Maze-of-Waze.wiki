This class is an implementation of graph_algorithms interface, which represents the "regular" Graph Theory algorithms including:
  1. clone();
  1. init(String file_name);
  2. save(String file_name);
  3. isConnected();
  4. double shortestPathDist(int src, int dest);
 5. List<Node> shortestPath(int src, int dest);
 
Each Graph_Algo has a graph_algo field, of type graph.

**The functions-**
* **Constructors:** <br />
We have 2 Constructors: a default one and a one that inits a graph_algo from a given graph

* init(graph)- Inits this set of algorithms on the parameter - graph.
* init(String)-  Inits a graph from file
* save- Saves the graph to a file.
* isConnected- Returns true if and only if (iff) there is a valid path from EVREY node to each other node. 
  * NOTE: assume directional graph - a valid path (a-->b) does NOT imply a valid path (b-->a).
* myNeighbors-  Determines which of the nodes in the graph are connected by an edge, meaning- this node's neighbors and counts them.
* allWhiteNeighbors- Determines which of this node's neighbors is white, meaning- not been visited, with tag=0
* colorWhite- Colors all this node's neighbors white, sets tag to 0
* shortestPathDist- Returns the length of the shortest path between src to dest.<br /> If there isn't one- returns minus infinity
* shortestPath- Returns the the shortest path between src to dest - as an ordered List of nodes: src--> n1-->n2-->...dest<br />
	If there isn't one or if the src or dest node doesn't exist- returns null.<br />
        If there the dest node weight is infinity (meaning, it hasn't been visited) or if it is not in the list of nodes that put together the shortest path (the one that is returned) - reutrns null.<br />
	 see: https://en.wikipedia.org/wiki/Shortest_path_problem
* TSP- Computes and returns a relatively short path which visit each node in the targets List. <br />
        If the list of relatively short path (the one that is returned) is empty- returns null.<br />
In our project, when this algorithm is called: the returned list can contain some nodes that weren't on the targets list but are in the graph and reachable. Also, it can go through the same node more than once and dosen't need to go back to the src node. <br />
	 *Note*: this is NOT the classical traveling salesman problem, as you can visit a node more than once, and there is no need to return to source node -  just a simple path going over all nodes in the list. 
* copy- Returns a deep copy of this graph.
* serialize
* deserialize