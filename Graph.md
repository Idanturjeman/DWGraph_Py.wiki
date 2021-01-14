This graph is directed and weighted and consists of **[nodes](https://github.com/Idanturjeman/DWGraph_Py/wiki/Node)** and edges.

## The function methods

* #### all_out_edges_of_node(self, id1: int)
Returns a dictionary of all the edges exiting the node.

* ### all_in_edges_of_node(self, id1: int)
Returns a dictionary of all the edges entering the node.

* ### add_node(self, node_id: int, pos: tuple = None)
Add a new node to the graph, if the node already exist does nothing.

* ### add_edge(self, id1: int, id2: int, weight: float)
connects 2 nodes with an edge weighted as weight, when id1 is the src node and id2 is the dest.

* ### remove_edge(self, node_id1: int, node_id2: int)
Remove an existing edge from the graph.

* ### remove_node(self, node_id: int)
Remove the node from the graph and all his edges, if the node doesn't exist, does nothing.

* ### get_graph(self)
Returns a dictionary containing all the edges and nodes of the graph.




