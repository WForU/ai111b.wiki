# Week 16

## Q-Learning

```py
import numpy as np

# Define the environment
# Let's consider a simple grid-world environment
# with a 3x3 grid, where the agent starts at (0, 0) and
# the goal is to reach the terminal state at (2, 2)
# The agent can move in four directions: up, down, left, right

# Define the reward matrix
R = np.array([
    [-1, -1, -1],
    [-1, -1, -1],
    [-1, -1, 10]
])

# Define the Q-table
Q = np.zeros_like(R)

# Set hyperparameters
learning_rate = 0.1
discount_factor = 0.9
num_episodes = 1000

# Q-learning algorithm
for episode in range(num_episodes):
    # Reset the environment to the starting state
    state = 0

    # Run an episode until reaching the terminal state
    while state != 2:
        # Select an action using an epsilon-greedy policy
        if np.random.rand() < 0.1:
            action = np.random.randint(0, 4)
        else:
            action = np.argmax(Q[state, :])

        # Perform the selected action and observe the next state and reward
        next_state = action
        reward = R[state, action]

        # Update the Q-value of the current state-action pair
        Q[state, action] += learning_rate * (reward + discount_factor * np.max(Q[next_state, :]) - Q[state, action])

        # Transition to the next state
        state = next_state

# Print the learned Q-table
print(Q)
```