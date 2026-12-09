# Conditional Statements in Python: Even or Odd Checker

##  Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

##  Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## Program
a = int(input("Enter a number: "))

if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")

## Output
<img width="270" height="177" alt="image" src="https://github.com/user-attachments/assets/62147f08-11ee-4553-92a6-30755b401273" />

## Result
The program checks whether a number is even or odd using an if...else statement.
