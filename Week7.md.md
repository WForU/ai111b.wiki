# Week 7

## ChatGPT

* Say Hi

```py
import openai

openai.api_key = 'YOUR_API_KEY'

prompt = "Hello, how are you?"

response = openai.Completion.create(
    engine="text-davinci-003",
    prompt=prompt,
    max_tokens=50
)

print(response.choices[0].text.strip())
```

* Slot Filling

```py
# Define slots and their corresponding prompts
slots = {
    "name": "What is your name?",
    "age": "How old are you?",
    "location": "Where are you from?"
}

# Initialize an empty dictionary to store slot values
slot_values = {}

# Iterate through each slot
for slot, prompt in slots.items():
    # Ask the user for input based on the prompt
    value = input(prompt + " ")
    # Store the slot value
    slot_values[slot] = value

# Print the extracted slot values
print("Slot values:")
for slot, value in slot_values.items():
    print(f"{slot}: {value}")
```
