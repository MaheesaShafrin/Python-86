# Python-86
Python program to implement a calculator to do basic operations
def add(x, y):
    print(x + y)

def subtract(x, y):
    print(x - y)

def multiply(x, y):
    print(x * y)

def divide(x, y):
    if y != 0:
        print(x / y)
    else:
        print("Error: Division by zero")

print("Enter two numbers")
n1 = float(input())
n2 = float(input())

print("Enter the operation +, -, *, /")
op = input()

if op == '+':
    add(n1, n2)
elif op == '-':
    subtract(n1, n2)
elif op == '*':
    multiply(n1, n2)
elif op == '/':
    divide(n1, n2)
else:
    print("Invalid entry")

Output:

Enter two numbers
8
4
Enter the operation +, -, *, /
*
32.0
