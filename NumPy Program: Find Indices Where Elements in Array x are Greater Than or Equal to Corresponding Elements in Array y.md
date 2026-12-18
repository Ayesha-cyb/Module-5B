# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program

import numpy as np

# Define two arrays with the same shape
x = np.array([1, 5, 3, 8, 2, 7])
y = np.array([2, 5, 1, 9, 2, 4])

# Boolean indexing: x > y or x == y
condition = (x > y) | (x == y)   # same as x >= y

# Find the indices where the condition is true
indices = np.where(condition)[0]

# Print the indices
print("Array x:", x)
print("Array y:", y)
print("Indices where x >= y:", indices)

## Output
<img width="1080" height="426" alt="image" src="https://github.com/user-attachments/assets/6dd11d39-9a5f-4dc0-898e-64b368ef53d2" />

## Result
The program has been executed successfully
