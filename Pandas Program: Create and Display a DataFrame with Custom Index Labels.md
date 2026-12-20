# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program
```
import pandas as pd

data = {
    'Name': ['Arun', 'Bala', 'Charan'],
    'Age': [20, 21, 22],
    'Mark': [85, 90, 95]
}

df = pd.DataFrame(data, index=['a', 'b', 'c'])

print(df)
```
## Output
```
     Name  Age  Mark
a    Arun   20    85
b    Bala   21    90
c  Charan   22    95
```
## Result
Thus, the Python program to create and display a DataFrame using the Pandas library from a given dictionary and apply specific index labels to the rows was executed successfully.
