# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```

import pandas as pd

# Create the first DataFrame
student_data1 = {
    'Name': ['Anu', 'Bala', 'Charan'],
    'Age': [20, 21, 19],
    'Marks': [85, 90, 78]
}

df1 = pd.DataFrame(student_data1)

# Create the second DataFrame
student_data2 = {
    'Name': ['Divya', 'Ezhil', 'Farhan'],
    'Age': [20, 22, 21],
    'Marks': [88, 95, 80]
}

df2 = pd.DataFrame(student_data2)

# Join DataFrames row-wise
result = pd.concat([df1, df2], axis=0, ignore_index=True)

# Display the combined DataFrame
print("First DataFrame:")
print(df1)

print("\nSecond DataFrame:")
print(df2)

print("\nCombined DataFrame:")
print(result)
```
## Output
```
First DataFrame:
     Name  Age  Marks
0     Anu   20     85
1    Bala   21     90
2  Charan   19     78

Second DataFrame:
     Name  Age  Marks
0   Divya   20     88
1   Ezhil   22     95
2  Farhan   21     80

Combined DataFrame:
     Name  Age  Marks
0     Anu   20     85
1    Bala   21     90
2  Charan   19     78
3   Divya   20     88
4   Ezhil   22     95
5  Farhan   21     80
```
## Result
Thus, the Pandas program to join two DataFrames along rows using pd.concat() with axis=0 was successfully executed, and the combined data was stored in a new DataFrame.


