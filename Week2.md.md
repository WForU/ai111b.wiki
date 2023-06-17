# Week 2

## Hill Climbing Algorithm

## Advantages : 
* Hill Climbing can be efficient for solving problems where the search space is relatively small, and the global optimum is not required. It can quickly converge to a local optimum.
*  Hill Climbing typically doesn't require large amounts of memory to store the search space or search history. It only needs to maintain the current state and a few variables for tracking.

## Disadvantages : 
* Hill Climbing doesn't have a mechanism to backtrack or undo its previous moves. Once it moves to a new state, it doesn't keep track of the previous state or explore other options. This can limit its ability to find the global optimum.
* The performance of Hill Climbing can heavily depend on the initial state. If the algorithm starts from a poor initial state, it may converge to a suboptimal solution or get stuck in local optima.
* One of the main limitations of Hill Climbing is its tendency to get stuck in local optima. If the algorithm reaches a peak or plateau, it cannot explore other regions of the search space that might lead to a better solution.

***


* Double Variable

```py
import random

def hill_climbing(function, initial_state, step_size, max_iterations):
    current_state = initial_state

    for _ in range(max_iterations):
        neighbors = generate_neighbors(current_state, step_size)
        best_neighbor = max(neighbors, key=lambda x: function(x))

        if function(best_neighbor) >= function(current_state):
            current_state = best_neighbor
        else:
            break

    return current_state

def generate_neighbors(state, step_size):
    neighbors = []
    for i in range(len(state)):
        neighbor = state.copy()
        neighbor[i] += random.uniform(-step_size, step_size)
        neighbors.append(neighbor)
    return neighbors

def function(x):
    # Replace this with your own function
    return -(x[0] ** 2 + x[1] ** 2)  # Example function: maximize -(x^2 + y^2)

# Define the parameters for hill climbing
initial_state = [1.0, 2.0]  # Initial state for the algorithm
step_size = 0.1  # Size of the random steps to generate neighbors
max_iterations = 100  # Maximum number of iterations to perform

result = hill_climbing(function, initial_state, step_size, max_iterations)

print("Maximum value found:", function(result))
print("Optimal solution:", result)
```