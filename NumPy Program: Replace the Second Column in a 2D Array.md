# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program

import numpy as np

# Get the 2D array from the user
rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

print("Enter the elements row by row:")
arr = np.array([
    list(map(int, input().split())) for _ in range(rows)
])

# Get the new column from the user
new_col = np.array(list(map(int, input(f"Enter the new column ({rows} values): ").split())))

# Delete the second column (index 1)
temp = np.delete(arr, 1, axis=1)

# Insert the new column at the same position
result = np.insert(temp, 1, new_col, axis=1)

# Display the output
print("\nOriginal array:")
print(arr)
print("\nArray after replacing the second column:")
print(result)

## Output
<img width="1080" height="902" alt="image" src="https://github.com/user-attachments/assets/14a048dc-c65e-4bfc-a7a8-0611568b8e96" />

## Result

The program has been executed successfully
