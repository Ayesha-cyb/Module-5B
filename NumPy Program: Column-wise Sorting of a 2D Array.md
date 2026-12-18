# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
import numpy as np

# Get input from the user
rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

print("Enter the elements row by row:")
arr = np.array([
    list(map(int, input().split())) for _ in range(rows)
])

# Sort each column in ascending order
sorted_arr = np.sort(arr, axis=0)

# Display output
print("\nOriginal array:")
print(arr)
print("\nColumn-wise sorted array:")
print(sorted_arr)

## Output
<img width="1080" height="675" alt="image" src="https://github.com/user-attachments/assets/cc41b337-6cde-465c-8d38-e7c12c6455d8" />

## Result

The program has been executed successfully
