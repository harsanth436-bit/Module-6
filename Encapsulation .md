# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
```
# Program to demonstrate Encapsulation

class Rectangle:
    def __init__(self, length, breadth):
        self.__length = length      # Private variable
        self.__breadth = breadth    # Private variable

    def area(self):
        return self.__length * self.__breadth

    def display(self):
        print("Length =", self.__length)
        print("Breadth =", self.__breadth)

# Creating an object
rect = Rectangle(10, 5)

rect.display()
print("Area of Rectangle =", rect.area())
```
## Output
```
Length = 10
Breadth = 5
Area of Rectangle = 50
```
## Result
Thus, the Python program to implement Encapsulation using a class Rectangle with private member variables __length and __breadth was executed successfully, and the rectangle's dimensions and area were displayed correctly.
