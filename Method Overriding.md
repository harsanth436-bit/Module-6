# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 📋 ALGORITHM:

1. Define the `Fish` class with a method named `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish`, and override the `type()` method to print `"shark"`.
3. Create an instance of the `Fish` class named `obj_goldfish`.
4. Create an instance of the `Shark` class named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Within the loop, call the `type()` method using the loop variable.
7. Output will demonstrate method overriding: printing `"fish"` and `"shark"` accordingly.

## 💻 PROGRAM:
```
# Program to demonstrate inheritance and method overriding

class Fish:
    def type(self):
        print("I am a Fish")

class Shark(Fish):
    def type(self):
        print("I am a Shark")

# Creating objects
f = Fish()
s = Shark()

f.type()
s.type()
```
## OUTPUT
```
I am a Fish
I am a Shark
```
## RESULT

Result: Thus, the Python program to demonstrate class inheritance by creating a parent class Fish and a child class Shark that overrides the type() method was executed successfully, and the expected output was obtained.
