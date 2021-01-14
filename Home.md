# Directed Weighted Graph Data Structure and Algorithms - Python Implementation 
# About

- This project contains an implementation of a Directed Weighted Graph Data Structure and Algorithms.
- As part of this project, we are asked to compare running time differences between this implementation to the well known python's open source library NetworkX. for more information about NetworkX please visit: https://github.com/networkx/networkx

### General explanation about directed weighted graphs as taken from Wikipedia: (https://en.wikipedia.org/wiki/Directed_graph)
- In mathematics, and more specifically in graph theory, a directed graph (or digraph) is a graph that is made up of a set of vertices connected by edges, where the edges have a direction associated with them.

- In formal terms, a directed graph is an ordered pair G = (V, A) where:

  - V is a set whose elements are called vertices, nodes, or points;
  - A is a set of ordered pairs of vertices, called arrows, directed edges (sometimes simply edges with the corresponding set named E instead of A), directed arcs, or directed lines "

# Classes and Methods
### General UML Diagram:
![](https://github.com/yevgenyl/ex3/blob/master/res/UML.png?raw=true)
### Class Node
  - This class represents a node (single vertex) in a directed weighted graph.
### Class DiGraph
  - This class represents a directed (positive) weighted graph data structure G(V, E).
  - Class methods include:
    - `deep_copy` - Returns a deep copy of this graph.
    - `v_size` - Returns the number of vertices in this graph.
    - `e_size` - Returns the number of edges in this graph.
    - `get_all_v` - Returns a dictionary of all the nodes in the Graph, each node is represented using a pair.
    - `all_in_edges_of_node` - Returns a dictionary of all the nodes connected to (into) node_id.
    - `all_out_edges_of_node` - Returns a dictionary of all the nodes connected from node_id.
    - `get_mc` - Returns the current version of this graph.
    - `add_edge` - Adds an edge to the graph.
    - `add_reverse_edge` - Helper functions. Saves the reverse edge of the given edge in R dictionary.
    - `add_node` - Adds a node to the graph.
    - `remove_node` - Removes a node from the graph.
    - `remove_edge` - Removes an edge from the graph.
    - `as_dict` - Returns a deep copy of this graph as a dictionary.
    - `__eq__` - Override of the default eq from Object.
    - `__str__` - Override of the default str from Object.
### Class GraphAlgo
  - This class represents a set of algorithms applicable on a directed weighted graph including:
    1) Shortest Path - Dijkstra.
    2) Strongly connected Components (SCC) -
        1) Tarjan's recursive algorithm
        2) Simple iterative algorithm using BFS (searches for intersections).
    3) Strongly connected component - using BFS.
    4) Save to Json.
    5) Load from Json.
    6) Plot the graph.
  - Class methods include:
    - `get_graph` - Returns the directed graph on which the algorithm works on.
    - `load_from_json` - Loads a graph from a json file.
    - `save_to_json` - Saves the graph in JSON format to a file.
    - `shortest_path` - Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm.
    - `connected_component` - Finds the Strongly Connected Component(SCC) that node id1 is a part of.
    - `connected_components` - Finds all the Strongly Connected Component(SCC) in the graph.
    - `scc` - Strongly connected components (SCC). This functions used both for SCCs and for a single SCC (by id).
    - `bfs` - BFS algorithm. Helper algorithm for the SCC algorithm. Returns a list representing all visited nodes.
    - `scc_tarjan` - Tarjan's - Strongly Connected Components (SCC) algorithm implementation. Returns a list of lists representing the strongly connected components.
    - `dfs` - DFS algorithm implementation used by Tarjan's algorithm. Returns a list of SCCs or a single SCC if node_id is specified.
    - `plot_graph` - Plots the graph.
### Abstract classes (interfaces)
  - **GraphInterface**: This abstract class represents an interface of a graph.
  - **GraphAlgoInterface**: his abstract class represents an interface of graph algorithms.
### Test Classes located inside the "tests" package:
  - **TestDiGraph**: this class was used to test the DiGraph class.
  - **TestGraphAlgo**: this class was used to test the GraphAlgo class.
# Algorithms
  - **Dijkstra Shortest Path Algorithm** (see: https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm). 
    - Dijkstra's algorithm (or Dijkstra's Shortest Path First algorithm, SPF algorithm) is an algorithm for finding the shortest paths between nodes in a graph, which may represent, for example, road networks.  **O(V + E l o g V)**
  - **Trajan's SCC Recursive Algorithm** - implemented but not used because of the stack limit in Python. (see: https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm). **O(|V|+|E|)**.
  - **DFS Recursive Algorithm** - used by Tarjan's Algorithm as a sub routine.
  - **Find all SCCs by intersection** - Simple iterative algorithm:
    - For all nodes in a graph which are not already a part of some SCC do:
     - BFS traverse all out edges from some starting node.
     - BFS traverse all in edges of some starting node.
     - Intersect the above two lists. each intersection represents a Strongly Connected Component.
     - Repeat for the rest of the nodes until all SCCs are found.
  - **BFS** - iterative algorithm used by the above algorithm as a sub routine. **O(|V|+|E|)**
# Running Time and Performance
## Introduction
  - As part of this project, we are asked to compare running time differences between this implementation to the well known python's open source library **NetworkX**. for more information about NetworkX please visit: https://github.com/networkx/networkx .
  - At the other hand we are also asked to compare running time differences between this **python** implementation to our previous **Java** implementation.
  - The algorithms which are compared include:
    - **Dijkstra shortest path**.
    - **Strongly connected components (SCCs)**.
    - **Strongly connected component (single SCC)** - compared only between this python implementation to our last Java implementation.
  - The comparisons performed on a predefined graphs that are loaded from JSON files. This files can be found inside the /ex3/Graphs_no_pos/ folder:
    - **G_10_80_0.json** - 10 nodes and 80 edges.
    - **G_100_800_0.json** - 100 nodes and 800 edges.
    - **G_1000_8000_0.json** - 1000 nodes and 8000 edges.
    - **G_10000_80000_0.json** - 10000 nodes and 80000 edges.
    - **G_20000_160000_0.json** - 20000 nodes and 160000 edges.
    - **G_30000_240000_0.json** - 30000 nodes and 240000 edges.
  - All the comparisons are made on a MacBook Pro with **2.3 GHz 8-Core Intel Core i9** and **16 GB 2400 MHz DDR4 Memory**.
  - Below you'll find comparison bar charts (running times in seconds):
# Dijkstra Shortest Path Algorithm Running Times
### Compared with NetworkX's `single_source_dijkstra()`
![](https://github.com/yevgenyl/ex3/blob/master/res/dijkstra_compare.png?raw=true)
# Strongly connected components (SCCs) Running Times
### Compared with NetworkX's `strongly_connected_components()`
![](https://github.com/yevgenyl/ex3/blob/master/res/sccs_compare.png?raw=true)
# Strongly connected component (single SCC) Running Times
![](https://github.com/yevgenyl/ex3/blob/master/res/scc_single_compare.png?raw=true)
# How To Use This Project
- In order to be able to use this project, you should have the following libraries installed:

  - **cycler==0.10.0**
  - **kiwisolver==1.3.1**
  - **matplotlib==3.3.3**
  - **numpy==1.19.5**
  - **Pillow==8.1.0**
  - **pyparsing==2.4.7**
  - **python-dateutil==2.8.1**
  - **six==1.15.0**
  - **networkx~=2.5**

- Simply clone this project to you computer and then import it to your favorite IDE (PyCharm, etc..).

- Then you should create a new class with `main` method or use it in any other way that you prefer.

- Below is an example of creating a new directed weighted graph and adding a vertices to it:
  ```python
  g = DiGraph()  # Creates an empty directed graph
  for n in range(4):  # Adding 4 nodes to the graph with ids (0 to 3)
    g.add_node(n)
  g.add_edge(0, 1, 1) # Add an edge between node 0 to node 1 with weight of 1.
  ``` 
# Plotting the Graph:
```python
g = GraphAlgo(some_graph)
g.plot_graph
```
### Below you'll see different graph plots using `plot_graph()` function:
![](https://github.com/yevgenyl/ex3/blob/master/res/1.png?raw=true)
![](https://github.com/yevgenyl/ex3/blob/master/res/2.png?raw=true)
![](https://github.com/yevgenyl/ex3/blob/master/res/3.png?raw=true)
![](https://github.com/yevgenyl/ex3/blob/master/res/4.png?raw=true)
![](https://github.com/yevgenyl/ex3/blob/master/res/5.png?raw=true)
![](https://github.com/yevgenyl/ex3/blob/master/res/6.png?raw=true)