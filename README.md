# Smart City Network Planner

## Project Description
Smart City Network Planner is a Java console application for a Data Structures Lab mini project. It models a city as an undirected, weighted graph. Locations are vertices and roads are edges whose weights represent distances in kilometres. The supplied data contains **15 locations** and **25 roads**.

## City Graph
The graph below is generated from the supplied `data/city.txt` file. Red nodes represent hospitals; blue nodes represent other locations. Edge labels show road distances in kilometres.

![Smart City road graph](assets/city_graph.png)

## Technologies and Requirements
- Java 8 or newer
- Eclipse IDE (or a Java compiler)
- No external Java libraries are required

## Project Structure
```text
SmartCityNetworkPlanner/
├── src/
│   └── smartcity/
│       ├── Main.java
│       ├── Location.java
│       ├── Road.java
│       ├── CityGraph.java
│       ├── CityFileLoader.java
│       ├── CustomHashTable.java
│       ├── NetworkAlgorithms.java
│       ├── MinHeap.java
│       └── DisjointSet.java
├── data/
│   └── city.txt
├── assets/
│   └── city_graph.png
├── screenshots/
│   └── (add your actual module output screenshots here)
├── .project
└── README.md
```

## How to Run in Eclipse
1. Extract the project folder from the ZIP file.
2. Open Eclipse and select **File → Import → General → Existing Projects into Workspace**.
3. Choose the extracted `SmartCityNetworkPlanner` folder and finish the import.
4. Confirm that `src/smartcity` contains the Java source files and that `data/city.txt` is at the project root beside `src`.
5. In Package Explorer, open `src → smartcity → Main.java`.
6. Right-click `Main.java` and select **Run As → Java Application**.
7. When prompted, enter a menu number. Choose `0` to exit.

The program loads `data/city.txt` using a relative path. Run it with the project root as the working directory so the data file can be found.

## Modules

### 1. Location Directory – Custom Hash Table
Uses a custom hash table with separate chaining to search, add, and display locations. The menu also explains why deleting a location with connected roads is disabled in this implementation.

### 2. City Map – Graph Representation
Stores the road network as an adjacency list and an adjacency matrix. It can display both representations, add or remove a road, and show city statistics.

### 3. Network Check – BFS and DFS
Runs Breadth-First Search (BFS) and Depth-First Search (DFS) from a selected location, identifies connected components, checks whether the whole city is connected, and finds a route with the fewest roads (unweighted BFS).

### 4. Fibre Network Planner – Kruskal and Prim
Builds a minimum spanning tree (MST) using Kruskal's algorithm with a Disjoint Set / Union-Find structure, and Prim's algorithm using a custom binary min-heap. Both total network lengths are displayed.

### 5. Emergency Dispatch – Dijkstra
Finds the nearest reachable hospital and the shortest-distance route to a selected emergency location. It also allows a road to be closed and the route to be recalculated.

### 6. Fire Station Planner – Floyd-Warshall
Calculates shortest distances between all pairs of locations and recommends a fire-station location based on the smallest maximum distance to the other locations (graph centre).

## Time Complexity Analysis
Let **V** be the number of locations (vertices), **E** the number of roads (edges), and **L** the length of a location-name string.

| Algorithm / Operation | Time Complexity | Notes |
|---|---:|---|
| Hash function | O(L) | Processes each character in the key. |
| Hash table search / insert / delete | Average O(1), worst O(V) | Separate chaining; worst case when many keys share a bucket. |
| BFS | O(V + E) | Adjacency-list representation. |
| DFS | O(V + E) | Adjacency-list representation. |
| Connected components | O(V + E) | Visits every vertex and edge. |
| Fewest-roads path (BFS) | O(V + E) | Unweighted shortest path. |
| Kruskal | O(E log E) | Sorting edges dominates; Union-Find operations are near-constant amortized. |
| Prim (custom binary min-heap) | O(E log E) | Heap insertions/removals are logarithmic; duplicate candidate edges may be stored. |
| Dijkstra (this implementation) | O(V² + E) | Selects the next vertex by a linear scan, then scans adjacency lists. |
| Floyd-Warshall | O(V³) | Three nested loops over all vertices. |
| Adjacency matrix rebuild | O(V² + E) | Reinitializes the matrix and copies current adjacency edges. |

## Module Output Screenshots
Add genuine screenshots captured from your own Eclipse Console after running each module. Save the image files in the `screenshots/` folder and use the matching filenames below. These are placeholders until you add your screenshots.

### 1. Location Directory
![Location Directory output](screenshots/01-location-directory.png)

### 2. City Map
![City Map output](screenshots/02-city-map.png)

### 3. Network Check (BFS and DFS)
![Network Check output](screenshots/03-network-check.png)

### 4. Fibre Network Planner (Kruskal and Prim)
![Fibre Network Planner output](screenshots/04-fibre-network.png)

### 5. Emergency Dispatch (Dijkstra)
![Emergency Dispatch output](screenshots/05-emergency-dispatch.png)

### 6. Fire Station Planner (Floyd-Warshall)
![Fire Station Planner output](screenshots/06-fire-station.png)

## Data File
`data/city.txt` contains the location count, road count, location names and types, and the weighted road connections used by the application.

## Notes
- Do not upload the Eclipse `bin/` folder.
- Keep `src/`, `data/`, `assets/`, `screenshots/`, `.project`, and `README.md` in the repository.
- If a web version is developed, include its `web/` folder and put the deployed live URL at the very top of this README. This project ZIP does not include a web version.
