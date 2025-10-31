
import heapq

def dijkstra(graph, source):
    # Number of vertices
    V = len(graph)
    # Distance array, initialized to infinity
    distances = [float('inf')] * V
    distances[source] = 0
    min_heap = [(0, source)]
    
    while min_heap:
        curr_dist, u = heapq.heappop(min_heap)
        if curr_dist > distances[u]:
            continue
        for v, weight in graph[u]:
            if distances[u] + weight < distances[v]:
                distances[v] = distances[u] + weight
                heapq.heappush(min_heap, (distances[v], v))
    return distances

# Example graph as adjacency list
graph = {
    0: [(1, 4), (7, 8)],
    1: [(0, 4), (2, 8), (7, 11)],
    2: [(1, 8), (3, 7), (5, 4), (8, 2)],
    3: [(2, 7), (4, 9), (5, 14)],
    4: [(3, 9), (5, 10)],
    5: [(2, 4), (3, 14), (4, 10), (6, 2)],
    6: [(5, 2), (7, 1), (8, 6)],
    7: [(0, 8), (1, 11), (6, 1), (8, 7)],
    8: [(2, 2), (6, 6), (7, 7)]
}
source = 0
distances = dijkstra(graph, source)

# Output section
print("Vertex\tDistance from Source")
for vertex, distance in enumerate(distances):
    print(f"{vertex}\t{distance}")

