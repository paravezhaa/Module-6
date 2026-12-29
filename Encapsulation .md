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
class Rectangle:

    def __init__(self):
        self.__length = 10
        self.__breadth = 5

        print(f"The length of the rectangle is: {self.__length}")
        print(f"The breadth of the rectangle is: {self.__breadth}")

obj = Rectangle()
```
## Output

<img width="927" height="187" alt="image" src="https://github.com/user-attachments/assets/75fde3a8-0401-496b-86c3-fcba6f63e709" />


## Result
Thus, the Python program to implement encapsulation using private member variables in a class was successfully implemented and executed, and the output was verified.
