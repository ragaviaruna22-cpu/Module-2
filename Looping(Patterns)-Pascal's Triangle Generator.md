# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```python
from math import factorial

rows = int(input("Enter the number of rows: "))

for n in range(rows):
  # Print leading spaces to shape the triangle
  for space in range(rows - n - 1):
    print(" ", end="")

  # Compute and print values using C(n, k) = n! / (k! * (n - k)!)
  for k in range(n + 1):
    value = factorial(n) // (factorial(k) * factorial(n - k))
    print(value, end=" ")

  print()
```

## Sample Output
```text
Enter the number of rows: 5
    1 
   1 1 
  1 2 1 
 1 3 3 1 
1 4 6 4 1
```
## Result
The Python program to generate Pascal's Triangle for a user-specified number of rows using nested loops and the combination formula was written and executed successfully.
