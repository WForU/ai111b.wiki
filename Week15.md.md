# Week 15

## Classification

```py
import torch
import torch.nn as nn
import torch.optim as optim
import numpy as np

# Example input features
input_features = torch.randn(100, 10)  # Assuming 100 samples with 10 input features

# Example labels
labels = torch.randint(0, 3, (100,))  # Assuming 3 classes (0, 1, 2)

# Define the classification model
class Classifier(nn.Module):
    def __init__(self, input_size, hidden_size, num_classes):
        super(Classifier, self).__init__()
        self.fc1 = nn.Linear(input_size, hidden_size)
        self.relu = nn.ReLU()
        self.fc2 = nn.Linear(hidden_size, num_classes)

    def forward(self, x):
        x = self.fc1(x)
        x = self.relu(x)
        x = self.fc2(x)
        return x

# Set the hyperparameters
input_size = 10
hidden_size = 16
num_classes = 3
learning_rate = 0.001
num_epochs = 10

# Create an instance of the classification model
model = Classifier(input_size, hidden_size, num_classes)

# Define the loss function and optimizer
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=learning_rate)

# Train the model
for epoch in range(num_epochs):
    optimizer.zero_grad()
    outputs = model(input_features)
    loss = criterion(outputs, labels)
    loss.backward()
    optimizer.step()
    print(f"Epoch {epoch+1}/{num_epochs}, Loss: {loss.item()}")

# Generate predictions
with torch.no_grad():
    predictions = model(input_features)
    _, predicted_labels = torch.max(predictions, 1)
    print(predicted_labels)
```

## Cluster

```py
import torch
from sklearn.datasets import make_blobs
from sklearn.preprocessing import StandardScaler

# Generate example data
data, _ = make_blobs(n_samples=1000, centers=3, random_state=42)

# Scale the data
scaler = StandardScaler()
data = scaler.fit_transform(data)

# Convert data to PyTorch tensor
data_tensor = torch.tensor(data, dtype=torch.float32)

# Perform K-means clustering
num_clusters = 3
centroids = data_tensor[:num_clusters, :].clone()  # Initialize centroids
prev_centroids = torch.zeros_like(centroids)

while torch.norm(centroids - prev_centroids) > 1e-5:
    # Assign data points to the nearest centroid
    distances = torch.cdist(data_tensor, centroids)
    _, assignments = torch.min(distances, dim=1)

    # Update centroids
    prev_centroids = centroids.clone()
    for i in range(num_clusters):
        cluster_points = data_tensor[assignments == i]
        centroids[i] = cluster_points.mean(dim=0)

_, final_assignments = torch.min(distances, dim=1)

print(final_assignments)
```

## Softmax

```py
softmax(x_i) = exp(x_i) / sum(exp(x_j)), for all elements x_i in the input vector x
```

```py
import numpy as np

# Example input vector
input_vector = np.array([2.0, 1.0, 0.5])

# Apply softmax function
output_vector = np.exp(input_vector) / np.sum(np.exp(input_vector))

print(output_vector)
```