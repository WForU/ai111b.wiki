# Week 13

## RNN (Recurrent Neural Network)

```py
import numpy as np
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import SimpleRNN, Dense

# Example input sequence
input_sequence = np.array([[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]])

# Reshape the input sequence to match the RNN input shape
input_sequence = np.reshape(input_sequence, (1, 10, 1))

# Create the RNN model
model = Sequential()
model.add(SimpleRNN(units=32, input_shape=(10, 1)))  # 32 is the number of hidden units
model.add(Dense(units=1))

# Compile the model
model.compile(optimizer='adam', loss='mean_squared_error')

# Train the model
model.fit(input_sequence, input_sequence, epochs=100, batch_size=1)

# Generate predictions
predictions = model.predict(input_sequence)
print(predictions)
```