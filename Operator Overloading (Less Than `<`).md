# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
```
class A:
    def __init__(self, a):
        self.a = a

    def __lt__(self, o):
        if self.a < o.a:
            return "ob1 is less than ob2"
        else:
            return "ob2 is less than ob1"


if __name__ == "__main__":
    ob1 = A(2)
    ob2 = A(3)
    print(ob1 < ob2)
```

## Output

```
ob1 is less than ob2
```

## Result

The Python program demonstrating **operator overloading** by overloading the less-than (`<`) operator via the `__lt__()` special method in class `A` was successfully implemented and executed. Comparing `ob1` (`a = 2`) and `ob2` (`a = 3`) with `ob1 < ob2` invoked `__lt__()` and returned the expected output (`ob1 is less than ob2`).

