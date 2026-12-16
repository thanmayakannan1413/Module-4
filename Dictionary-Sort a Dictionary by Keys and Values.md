# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
~~~
my_dict = {'a': 5, 'c': 2, 'b': 8, 'd': 1}
sort_keys = dict(sorted(my_dict.items()))
sort_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))
print("Original Dictionary:", my_dict)
print("Dictionary sorted by keys:", sort_keys)
print("Dictionary sorted by values:", sort_values)
~~~
## Sample Output
<img width="622" height="97" alt="image" src="https://github.com/user-attachments/assets/e5797c47-0aa6-4dcc-b404-06e352e72377" />

## Result
Thus, the Python program to sort a dictionary by keys and values was executed successfully, and the original and sorted dictionaries were displayed.
