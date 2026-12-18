# 🐍 Conditional Statements in Python – Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether a given number is **Even** or **Odd** using `if...else` conditional statements.

## 🧠 Algorithm

1. Start the program.
2. Get a number as input from the user.
3. Convert the input into an integer using `int()`.
4. Store the number in a variable `a`.
5. Check whether `a % 2 == 0` using the modulo operator.
6. If the condition is true, print `EVEN`.
7. Otherwise, print `ODD`.
8. Stop the program.

## 💻 Python Program

```python
# Program to check whether a number is Even or Odd

a = int(input("Enter a number: "))

if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")
