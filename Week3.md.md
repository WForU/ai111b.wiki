# Week 3

## Genetic Algorithm

```py
import random
import math

# Genetic Algorithm parameters
population_size = 100
chromosome_length = 10
mutation_rate = 0.01
generations = 100

# Define the fitness function
def fitness_function(chromosome):
    # Example fitness function: maximize the sum of chromosome values
    return sum(chromosome)

# Generate an initial population
population = [[random.randint(0, 1) for _ in range(chromosome_length)] for _ in range(population_size)]

for _ in range(generations):
    parents = [max(random.sample(population, 5), key=lambda x: fitness_function(x)) for _ in range(2)]
    offspring = [parent[:chromosome_length // 2] + parent[chromosome_length // 2:] for parent in parents]
    mutated_offspring = [[1 - gene if random.random() < mutation_rate else gene for gene in chromosome] for chromosome in offspring]
    population[population.index(min(population, key=lambda x: fitness_function(x)))] = mutated_offspring[0]
    population[population.index(min(population, key=lambda x: fitness_function(x)))] = mutated_offspring[1]

best_chromosome = max(population, key=lambda x: fitness_function(x))
best_fitness = fitness_function(best_chromosome)

print("Square root of best fitness:", math.sqrt(best_fitness))
```