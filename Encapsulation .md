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
    def __init__(self, length=5, breadth=3):
        self.__length = length
        self.__breadth = breadth
        print(f"Length: {self.__length}")
        print(f"Breadth: {self.__breadth}")


if __name__ == "__main__":
    rect = Rectangle()
```

## Output

```
Length: 5
Breadth: 3
```

## Result

The Python program demonstrating **encapsulation** using private member variables (`__length` and `__breadth`) inside the `Rectangle` class was successfully implemented and executed. Instantiating the class invoked `__init__()` and displayed the private attribute values (`Length: 5` and `Breadth: 3`) from within the class.
