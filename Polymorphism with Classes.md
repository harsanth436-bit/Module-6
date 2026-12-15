# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
```
# Program to demonstrate Polymorphism

class Beans:
    def type(self):
        return "Vegetable"

    def color(self):
        return "Green"


class Mango:
    def type(self):
        return "Fruit"

    def color(self):
        return "Yellow"


# Generic function
def show_details(item):
    print("Type :", item.type())
    print("Color:", item.color())


# Creating objects
b = Beans()
m = Mango()

show_details(b)
print()

show_details(m)
```
## Output
```
Type : Vegetable
Color: Green

Type : Fruit
Color: Yellow
```
## Result
Thus, the Python program to create the classes Beans and Mango and use a generic function to determine their type and color through polymorphism was executed successfully, and the expected output was obtained.
