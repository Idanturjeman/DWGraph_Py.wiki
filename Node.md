## The function methods

* ### get_edges(self)
Returns a dictionary of all the edges exiting the node.

* ### add_edge(self, key, weight)
Connect this node to another with an edge, this node is the source of the edge.

* ### remove_edge(self, key)
Remove an edge that start in this node.

* ### add_revers_edge(self, key, weight)
Connect this node to another with an edge.

* ### remove_revers_edge(self, key)
Remove an edge that end in this node.

* ### get_revers_edges(self)
Returns a dictionary of all the edges entering the node.

* ### get_path(self)
Return a list containing the ids of nodes, mainly for algorithmic purposes.

* ### set_path(self, path=None)
Sets a new path list to the node, mainly for algorithmic purposes.

* ### append_path(self, key)
Appends the path list with the new key.

* ### get_edge_list(self)
Return a list containing dictionaries of edges.

* ### get_node(self)
Returns a dictionary of the node's data.








