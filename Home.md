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