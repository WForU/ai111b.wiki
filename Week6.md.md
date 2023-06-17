# Week 6

## DFS (Depth-First Search)

```py
def dfs(graph, start, visited):
    visited.add(start)
    print(start)

    for neighbor in graph[start]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited)

graph = {
    'A': ['B', 'C'],
    'B': ['D', 'E'],
    'C': ['F'],
    'D': [],
    'E': ['F'],
    'F': []
}

visited = set()

dfs(graph, 'A', visited)
```

* BFS

```py
from collections import deque

def bfs(graph, start):
    visited = set()
    queue = deque([start])

    while queue:
        node = queue.popleft()
        print(node)
        visited.add(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                queue.append(neighbor)

graph = {
    'A': ['B', 'C'],
    'B': ['D', 'E'],
    'C': ['F'],
    'D': [],
    'E': ['F'],
    'F': []
}

bfs(graph, 'A')
```

* Eight Queens Problem

```py
import backtracking

def is_safe(queens, row, col):
    for r, c in queens:
        if row == r or col == c or abs(row - r) == abs(col - c):
            return False
    return True

def solve_eight_queens():
    board_size = 8
    queens = []
    solution = backtracking.queens(board_size, queens, is_safe)
    return solution

solution = solve_eight_queens()

if solution:
    print("Solution:")
    for row, col in solution:
        print("." * col + "Q" + "." * (board_size - col - 1))
else:
    print("No solution exists.")
```