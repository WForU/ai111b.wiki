``` py
import matplotlib.pyplot as plt
import numpy as np

x = np.array([0, 1, 2, 3, 4], dtype=np.float32)
y = np.array([1.9, 3.1, 3.9, 5.0, 6.2], dtype=np.float32)

def predict(a, b, x):
    return a + b * x

def loss(a, b):
    return np.mean((y - predict(a, b, x))**2)

def optimize():
    # Starting point for hill climbing algorithm
    a, b = 0.0, 0.0
    step_size = 0.01
    num_steps = 1000
    best_loss = loss(a, b)

    for i in range(num_steps):
        # Generate random perturbation
        da = (np.random.rand()-0.5) * step_size
        db = (np.random.rand()-0.5) * step_size

        # Evaluate loss at new point
        new_a, new_b = a + da, b + db
        new_loss = loss(new_a, new_b)

        # If loss improved, update best loss and point
        if new_loss < best_loss:
            a, b = new_a, new_b
            best_loss = new_loss

    return a, b

a, b = optimize()
print("Best values for a, b:", a, b)

# Plot the graph
y_predicted = predict(a, b, x)
plt.plot(x, y, 'ro', label='Original data')
plt.plot(x, y_predicted, label='Fitted line')
plt.legend()
plt.show()

```
