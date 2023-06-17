# Week 1

## Hill Climbing Algorithm

**Hill Climbing** is a simple optimization algorithm used to find the best solution in a given problem space. It belongs to the family of local search algorithms, which iteratively improve a solution by making incremental changes. The basic idea behind hill climbing is to start with an initial solution and then iteratively move to a neighboring solution that has a better evaluation or fitness value. This process continues until a local optimum is reached, where no immediate neighbor has a better value, or a stopping criterion is met.

```py
import random

def evaluate(x):
    # Objective function to maximize
    return -x**2

def hill_climbing():
    # Initialize a random solution
    current_solution = random.uniform(-10, 10)
    best_solution = current_solution

    while True:
        neighbors = []
        for i in range(10):
            # Generate 10 neighboring solutions by adding a small random value
            neighbor = current_solution + random.uniform(-0.5, 0.5)
            neighbors.append(neighbor)

        # Evaluate the current and neighboring solutions
        current_fitness = evaluate(current_solution)
        neighbor_fitnesses = [evaluate(neighbor) for neighbor in neighbors]

        # Check if any neighbor has a better fitness value
        if max(neighbor_fitnesses) > current_fitness:
            # Move to the best neighbor
            best_neighbor = neighbors[neighbor_fitnesses.index(max(neighbor_fitnesses))]
            current_solution = best_neighbor

            # Update the best solution if necessary
            if evaluate(current_solution) > evaluate(best_solution):
                best_solution = current_solution
        else:
            # No better neighbor found, terminate the algorithm
            break

    return best_solution

best_solution = hill_climbing()

print("Best solution:", best_solution)
print("Best fitness:", evaluate(best_solution))
```

* This is using Optuna

```py
import optuna

def objective(trial):
    x = trial.suggest_uniform('x', -10, 10)
    return -x**2

study = optuna.create_study(direction='maximize')
study.optimize(objective, n_trials=100)

best_solution = study.best_params['x']
best_fitness = study.best_value

print("Best solution:", best_solution)
print("Best fitness:", best_fitness)
```

* Using simulated annealing to perform image segmentation by minimizing the energy function of the segmentation result.

```py
import numpy as np
import matplotlib.pyplot as plt
from scipy.ndimage import gaussian_filter

def energy_function(image, mask):
    # Calculate the energy function of the segmentation result
    foreground_pixels = image[mask]
    background_pixels = image[~mask]
    foreground_mean = foreground_pixels.mean()
    background_mean = background_pixels.mean()
    energy = np.abs(foreground_mean - background_mean)
    return energy

def generate_neighbor(mask):
    # Generate a neighboring mask by flipping a random pixel
    new_mask = mask.copy()
    i, j = np.random.randint(0, mask.shape[0]), np.random.randint(0, mask.shape[1])
    new_mask[i, j] = not new_mask[i, j]
    return new_mask

def acceptance_probability(current_energy, new_energy, temperature):
    # Calculate the acceptance probability for a worse solution
    if new_energy < current_energy:
        return 1.0
    return np.exp((current_energy - new_energy) / temperature)

def simulated_annealing(image, initial_temperature, cooling_rate):
    # Initialize a random mask
    mask = np.random.choice([True, False], size=image.shape)

    current_energy = energy_function(image, mask)
    best_mask = mask.copy()
    best_energy = current_energy

    temperature = initial_temperature

    while temperature > 1:
        # Generate a neighboring mask
        new_mask = generate_neighbor(mask)
        new_energy = energy_function(image, new_mask)

        # Decide whether to move to the new mask
        if acceptance_probability(current_energy, new_energy, temperature) > np.random.rand():
            mask = new_mask
            current_energy = new_energy

        # Update the best mask if necessary
        if current_energy < best_energy:
            best_mask = mask.copy()
            best_energy = current_energy

        # Decrease the temperature
        temperature *= cooling_rate

    return best_mask

# Load and preprocess the image
image = plt.imread('image.jpg')
image = image.mean(axis=2)  # Convert to grayscale

# Apply Gaussian smoothing to reduce noise
image_smoothed = gaussian_filter(image, sigma=1.5)

# Set the parameters for simulated annealing
initial_temperature = 1000
cooling_rate = 0.99

# Run the simulated annealing algorithm
best_mask = simulated_annealing(image_smoothed, initial_temperature, cooling_rate)

# Visualize the segmentation result
plt.figure(figsize=(8, 4))
plt.subplot(121)
plt.imshow(image, cmap='gray')
plt.title('Original Image')
plt.axis('off')
plt.subplot(122)
plt.imshow(image, cmap='gray')
plt.imshow(best_mask, alpha=0.5)
plt.title('Segmentation Result')
plt.axis('off')
plt.show()
``` 



