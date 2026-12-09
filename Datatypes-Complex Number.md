#  Datatypes-Complex Number Creation in Python

##  Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

##  Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## Program

a = int(input("Enter the real part: "))
b = int(input("Enter the imaginary part: "))

x = complex(a, b)

print(x)
print(x.real)
print(x.imag)

## Output
<img width="417" height="310" alt="image" src="https://github.com/user-attachments/assets/e6ee43fd-5f71-43f8-abeb-2f9893201e46" />

## Result
The program creates a complex number from two integers and prints the number, its real part, and its imaginary part.
