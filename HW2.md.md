# 旅行推銷員問題的一個好的解

The traveling salesman problem (TSP) is an algorithmic problem tasked with finding the shortest route between a set of points and locations that must be visited. In the problem statement, the points are the cities a salesperson might visit. The salesman‘s goal is to keep both the travel costs and the distance traveled as low as possible. Rather than focus on finding the most effective route, TSP is often concerned with finding the cheapest solution. In TSPs, the large amount of variables creates a challenge when finding the shortest route, which makes approximate, fast and cheap solutions all the more attractive.

## Code : 

``` py
import random
import math

def tsp_simulated_annealing(cities, distances, initial_temperature, cooling_rate, iterations):
    num_cities = len(cities)
    current_route = random.sample(cities, num_cities)  # Random initial route
    current_distance = calculate_total_distance(current_route, distances)

    best_route = current_route[:]
    best_distance = current_distance

    temperature = initial_temperature

    for _ in range(iterations):
        # Generate a neighboring route by swapping two random cities
        neighbor_route = current_route[:]
        city_indices = random.sample(range(num_cities), 2)
        neighbor_route[city_indices[0]], neighbor_route[city_indices[1]] = neighbor_route[city_indices[1]], neighbor_route[city_indices[0]]

        neighbor_distance = calculate_total_distance(neighbor_route, distances)

        # Determine whether to accept the neighbor route
        if neighbor_distance < current_distance:
            current_route = neighbor_route[:]
            current_distance = neighbor_distance
        else:
            probability = math.exp((current_distance - neighbor_distance) / temperature)
            if random.random() < probability:
                current_route = neighbor_route[:]
                current_distance = neighbor_distance

        # Update the best route if necessary
        if current_distance < best_distance:
            best_route = current_route[:]
            best_distance = current_distance

        # Cool down the temperature
        temperature *= cooling_rate

    return best_route, best_distance

def calculate_total_distance(route, distances):
    total_distance = 0
    num_cities = len(route)

    for i in range(num_cities):
        current_city = route[i]
        next_city = route[(i + 1) % num_cities]  # Wrap around to the first city

        total_distance += distances[current_city][next_city]

    return total_distance

# Example usage
cities = ['A', 'B', 'C', 'D', 'E']
distances = {
    'A': {'A': 0, 'B': 10, 'C': 8, 'D': 15, 'E': 20},
    'B': {'A': 10, 'B': 0, 'C': 12, 'D': 18, 'E': 25},
    'C': {'A': 8, 'B': 12, 'C': 0, 'D': 11, 'E': 14},
    'D': {'A': 15, 'B': 18, 'C': 11, 'D': 0, 'E': 6},
    'E': {'A': 20, 'B': 25, 'C': 14, 'D': 6, 'E': 0}
}

initial_temperature = 1000
cooling_rate = 0.99
iterations = 10000

best_route, best_distance = tsp_simulated_annealing(cities, distances, initial_temperature, cooling_rate, iterations)

print("Best Route:", best_route)
print("Best Distance:", best_distance)
```

The result suppose to be like this : 

``` py
Best Route: ['A', 'C', 'D', 'E', 'B', 'A']
Best Distance: 42
```
