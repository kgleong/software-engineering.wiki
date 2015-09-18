# Implementation
Using DFS to search a graph for a given value.

```java
List<Vertex> DFS(Vertex vertex,
                Vertex vertexToFind,
                List<Vertex> path,
                Set<Vertex> visitedVertexList) {
    List<Vertex> pathToEnd = null;

    if(vertex == vertexToFind) {
        pathToEnd = path;
        pathToEnd.add(vertexToFind);
    }
    else if(vertex != null) {
        for(Vertex neighbor : vertex.adjacencyList) {
            if(!vistedVertexList.contains(neighbor)) {
                vistedVertexList.add(neighbor);

                List<Vertex> pathIncludingNeighbor = new ArrayList<>(path);
                pathIncludingNeighbor.add(neighbor);

                pathToEnd = DFS(neighbor,
                                vertexToFind,
                                pathIncludingNeighbor,
                                visitedVertexList)

                if(pathToEnd != null) {
                    return;
                }
            }
        }
    }
    return pathToEnd;
}

public class Vertex {
    public List<Vertex> adjacencyList;
}
```

# Runtime and Memory Analysis
The runtime of DFS is **O(V + E)**.
* **V**: number of vertices in the graph.
* **E**: number of edges in the graph.

The space required for DFS is **O(V)**.
* May need to store a set of already visited vertices.
* If a stack is used, in the worst case all vertices would need to be pushed onto the stack while searching.

# References
[DFS - Wikipedia](https://en.wikipedia.org/wiki/Depth-first_search)
