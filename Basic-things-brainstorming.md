Nested classes

* Building - elevators

routing to building floors to account for through building routes

points - coordinates on the map
vectors - connect points to create routes
* accessible/inaccessible
* floor/elevation/outdoor
* * can only connect to points on the same level

entrances - special point types
* floor/elevation

elevators - special point type
* multiple floor/elevation

entire map is a grid, vectors have start and end points
* graph data structure
* no intersections -> they become points
* directional graph
* weighted based on distance
* each node has characteristics [floor, coordinates]
* each edge has characteristics [distance, accessible (boolean), hazard level (1, 2, 3)]
every point has list of other points it can connect to and if that is accessible in the connection


