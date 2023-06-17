# Week 12

## Artificial Grammar

```py
import random

def generate_sentence():
    subjects = ['The cat', 'The dog', 'The bird']
    verbs = ['jumped', 'ran', 'flew']
    objects = ['over the fence', 'on the mat', 'through the window']

    subject = random.choice(subjects)
    verb = random.choice(verbs)
    object = random.choice(objects)

    sentence = f"{subject} {verb} {object}."
    return sentence

# Generate multiple sentences
for _ in range(5):
    sentence = generate_sentence()
    print(sentence)
```

## MinGPT

```py
import torch
import torch.nn as nn
from mingpt.model import GPT, GPTConfig
from mingpt.trainer import Trainer, TrainerConfig

# Set model configuration
model_config = GPTConfig(
    vocab_size=100,  # Vocabulary size
    block_size=10,   # Maximum length of input sequence
    n_layer=2,       # Number of transformer layers
    n_head=2,        # Number of attention heads
    n_embd=32        # Dimensionality of the embedding vectors
)

# Initialize the GPT model
model = GPT(model_config)

# Define training configuration
trainer_config = TrainerConfig(
    max_epochs=10,       # Maximum number of training iterations
    batch_size=16,       # Training batch size
    learning_rate=1e-3,  # Learning rate
    lr_decay=True,       # Whether to use learning rate decay
    warmup_tokens=100,   # Number of warmup steps
    final_tokens=50      # Number of steps to end training
)

trainer = Trainer(model, trainer_config)

trainer.train()
```