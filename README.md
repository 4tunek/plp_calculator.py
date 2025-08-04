# 🧮 Simple Calculator Program

This is a basic command-line calculator written in Python. It prompts the user to enter two numbers and a mathematical operation (`+`, `-`, `*`, `/`) and then displays the result.

---

## 🚀 Features

- Supports the four basic arithmetic operations:
  - Addition
  - Subtraction
  - Multiplication
  - Division (with zero-division error handling)
- Takes user input from the terminal
- Displays the result clearly using formatted output

---

## 📄 Code Overview

```python
# Get user input
num1 = float(input("Enter the first number: "))
num2 = float(input("Enter the second number: "))
operation = input("Enter an operation (+, -, *, /): ")

# Perform the operation
if operation == '+':
    print(f"{num1} + {num2} = {num1 + num2}")
elif operation == '-':
    print(f"{num1} - {num2} = {num1 - num2}")
elif operation == '*':
    print(f"{num1} * {num2} = {num1 * num2}")
elif operation == '/':
    if num2 != 0:
        print(f"{num1} / {num2} = {num1 / num2}")
    else:
        print("Error: Division by zero is not allowed.")

🧪 How to Run
Make sure you have Python installed. (Python 3.x recommended)

Save the code to a file named, for example, calculator.py

Open your terminal or command prompt.

Follow the prompts and enter:

First number

Second number

Operation (+, -, *, /)

Enter the first number: 10
Enter the second number: 5
Enter an operation (+, -, *, /): *
10.0 * 5.0 = 50.0

else:
    print("Invalid operation. Please use +, -, *, or /.")
