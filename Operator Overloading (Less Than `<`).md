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
class Number:
    def __init__(self, x):
        self.x = x

    def __lt__(self, other):
        return self.x < other.x

a = Number(10)
b = Number(20)

if a < b:
    print("a is less than b")
else:
    print("a is greater than b")
```
## Output
<img width="192" height="111" alt="image" src="https://github.com/user-attachments/assets/ce385d3d-341d-4abc-9761-679608c73968" />

## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
