# Mouse Maze Problem

**The Mouse Maze Problem**, also known as the Rat in a Maze Problem, is a classic problem in computer science and graph theory. The problem is typically stated as follows: 

Given a maze represented as a grid, with some cells blocked and some cells open, the task is to find a path for a mouse (rat) to reach its destination from a given starting position. The mouse can only move in four directions: up, down, left, and right. The objective is to find a valid path from the starting position to the destination position, if one exists. The maze is usually represented as a two-dimensional matrix, where each cell can be either open (denoted as a '0' or '.') or blocked (denoted as a '1' or '#'). The starting position is typically denoted as the top-left corner of the maze, and the destination position is denoted as the bottom-right corner of the maze.

**The Mouse Maze Problem** can be solved using various graph search algorithms, such as **depth-first search (DFS)**, **breadth-first search (BFS)**, or A* search. These algorithms explore different paths in the maze until a valid path from the starting position to the destination position is found, or until all possible paths have been explored. Im gonna show you how to solve the **Mouse Maze Problem** using **BFS**

## Code : 

``` py
from collections import deque

def is_valid_move(maze, visited, row, col):
    num_rows = len(maze)
    num_cols = len(maze[0])
    
    if row < 0 or row >= num_rows or col < 0 or col >= num_cols:
        return False
    
    if maze[row][col] == '#' or visited[row][col]:
        return False
    
    return True

def solve_mouse_maze(maze):
    num_rows = len(maze)
    num_cols = len(maze[0])

    start_row, start_col = 0, 0
    dest_row, dest_col = num_rows - 1, num_cols - 1

    visited = [[False for _ in range(num_cols)] for _ in range(num_rows)]
    visited[start_row][start_col] = True

    # Define possible moves: up, down, left, right
    row_moves = [-1, 1, 0, 0]
    col_moves = [0, 0, -1, 1]

    queue = deque([(start_row, start_col, [])])

    while queue:
        current_row, current_col, path = queue.popleft()

        if current_row == dest_row and current_col == dest_col:
            return path + [(current_row, current_col)]

        for i in range(4):
            next_row = current_row + row_moves[i]
            next_col = current_col + col_moves[i]

            if is_valid_move(maze, visited, next_row, next_col):
                visited[next_row][next_col] = True
                queue.append((next_row, next_col, path + [(current_row, current_col)]))

    return []  # No valid path found

# Example usage
maze = [
    ['S', '.', '.', '.', '.', '.'],
    ['.', '#', '#', '#', '.', '.'],
    ['.', '.', '.', '#', '.', '.'],
    ['.', '#', '#', '#', '#', '.'],
    ['.', '.', '.', '.', '.', '.'],
    ['.', '#', '#', '#', 'D']
]

path = solve_mouse_maze(maze)

if path:
    print("Path found:")
    for row, col in path:
        maze[row][col] = 'x'
    for row in maze:
        print(' '.join(row))
else:
    print("No path found.")
```

Result : 

``` py
Path found:
S x x x x x
. # # x . x
. . x # . x
. # # # x .
. . . . x .
. # # # x D
```