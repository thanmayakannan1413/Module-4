## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
~~~
dict1 = {'a': 10, 'b': 20, 'c': 30}
dict2 = {'c': 40, 'd': 50, 'e': 60}
def merge():
    dict3 = {**dict1, **dict2}
    print("Merged Dictionary:", dict3)
merge()
~~~

## Output
<img width="792" height="47" alt="image" src="https://github.com/user-attachments/assets/e0233e6e-1873-4530-9ecb-8cfaa82bbbaf" />


## Result
Thus, the Python program to merge two dictionaries using the ** unpacking operator was executed successfully.
