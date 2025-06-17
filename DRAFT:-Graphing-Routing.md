## Dijksta's Algorithm
1. Initialize:
Set the distance to the source node as 0.
Set the distance to all other nodes as infinity.
Mark all nodes as unvisited.
Use a priority queue (min-heap) to always process the node with the smallest tentative distance.

2. Process Nodes:
While there are unvisited nodes:
Pick the unvisited node with the smallest tentative distance.
For each of its neighbors, calculate the tentative distance from the source.
If this new distance is smaller, update the neighbor's distance.
Mark the current node as visited (done processing it).

3. Repeat until all nodes have been visited or the shortest path to the desired node is found.

## Helpful resources
* [Dijksta's Algorithm](https://www.datacamp.com/tutorial/dijkstra-algorithm-in-python)
* [Dijksta's using Matrix](https://www.w3schools.com/dsa/dsa_algo_graphs_dijkstra.php)
* [A* Algorithm](https://www.datacamp.com/tutorial/a-star-algorithm)

