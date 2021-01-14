The algorithms calculate the **[Directed Weighted Graph](https://github.com/Idanturjeman/ShortedPathOnGraph/wiki/Weighted-Graph)**, and we can used it for our finding shorted path.

* ### shortestPathDist(self, id1: int, id2: int)
Used dijkstra's algo for calculated the shortset path from the source node to the destination ones in the best efficient way. **see [Dijkstra's algorithms](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) for more info.**

* ### get_graph
Return the directed graph on which the algorithm works on.

* ### load_from_json(self, file_name: str)
Loads a graph from a json file.

* ### save_to_json(self, file_name: str)
Saves the graph in JSON format to a file

* ### connected_component(self, id1: int)
Finds the Strongly Connected Component(SCC) with **[BFS algorithms](https://en.wikipedia.org/wiki/Breadth-first_search)** that node id1 is a part of.

* ### connected_components(self)
Finds all the Strongly Connected Component(SCC) in the graph.

* ### plot_graph(self)
Plots the graph with **[matplotlib](https://matplotlib.org/3.3.3/api/index.html)**.
If the nodes have a position, the nodes will be placed there.
Otherwise, they will be placed in a random but elegant manner.







