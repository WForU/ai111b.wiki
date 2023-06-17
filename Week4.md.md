# Week 4

## Enumeration Method

```py
def find_two_numbers(numbers, target):
    for i in range(len(numbers)):
        for j in range(i + 1, len(numbers)):
            if numbers[i] + numbers[j] == target:
                return numbers[i], numbers[j]
    return None

numbers = [2, 7, 11, 15]
target = 9

result = find_two_numbers(numbers, target)
if result:
    print(f"The two numbers that sum up to {target} are: {result[0]} and {result[1]}")
else:
    print("No two numbers sum up to the target.")
```

* To get random binary

```py
import random

def generate_random_binary(length):
    binary = ""
    for _ in range(length):
        bit = random.randint(0, 1)
        binary += str(bit)
    return binary

random_binary = generate_random_binary(8)
print(random_binary)
```
