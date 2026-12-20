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
```

import numpy as np

# Create a 2D array
arr = np.array([[1, 2, 3],
                [4, 5, 6],
                [7, 8, 9]])

# Define the new column
new_col = np.array([10, 20, 30])

# Delete the second column (index 1)
arr1 = np.delete(arr, 1, axis=1)

# Insert the new column at the second position
result = np.insert(arr1, 1, new_col, axis=1)

# Display the updated array
print("Original Array:")
print(arr)

print("\nArray after replacing the second column:")
print(result)
```
## Output
```
Original Array:
[[1 2 3]
 [4 5 6]
 [7 8 9]]

Array after replacing the second column:
[[ 1 10  3]
 [ 4 20  6]
 [ 7 30  9]]
 ```
## Result
Thus, the NumPy program to delete the second column of a given 2D array and insert a new column at the same position was successfully executed using np.delete() and np.insert().


