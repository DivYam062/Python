# Python

Notes covering core Python concepts.

---

## 1. Comments and Variables

**Comments** — not executed, used for explanation.
```python
# single line comment
"""
multi-line comment
(actually a string literal, but used as docstring/comment)
"""
```

**Variables**
- No need to declare type explicitly (dynamically typed).
- Created when a value is assigned: `x = 10`
- Naming rules: start with letter/underscore, can't start with digit, case-sensitive, no keywords/spaces.
- Multiple assignment: `a, b, c = 1, 2, 3` or `a = b = c = 10`
- Convention: `snake_case` for variables/functions.
- `id(x)` → memory address, `type(x)` → data type.
- Constants: no true constants in Python; convention is `UPPER_CASE` names.

---

## 2. Data Types

| Category | Types |
|---|---|
| Numeric | `int`, `float`, `complex` |
| Sequence | `str`, `list`, `tuple`, `range` |
| Mapping | `dict` |
| Set | `set`, `frozenset` |
| Boolean | `bool` (True/False) |
| None | `NoneType` |
| Binary | `bytes`, `bytearray`, `memoryview` |

- Python is **dynamically typed** (type decided at runtime) and **strongly typed** (no implicit unsafe conversions, e.g. `"a" + 1` fails).
- Mutable types: `list`, `dict`, `set`, `bytearray`.
- Immutable types: `int`, `float`, `str`, `tuple`, `bool`, `frozenset`.
- `type()` returns type; `isinstance(x, int)` checks type.

---

## 3. String and Type Conversion

**Strings**
- Immutable sequence of characters. Can use `'single'`, `"double"`, `'''triple'''`.
- Indexing: `s[0]`, slicing: `s[1:4]`, `s[::-1]` (reverse).
- Common methods: `upper()`, `lower()`, `strip()`, `split()`, `join()`, `replace()`, `find()`, `startswith()`, `endswith()`, `format()`, `len(s)`.
- f-strings (preferred): `f"Name: {name}, Age: {age}"`
- Concatenation: `+`, repetition: `*`

**Type Conversion**
- *Implicit*: Python auto-converts in safe cases (e.g., `int + float → float`).
- *Explicit (Type Casting)*: using functions
  - `int("10")`, `float("3.14")`, `str(100)`, `list("abc")`, `tuple([1,2])`, `set([1,1,2])`, `bool(0)` → `False`
- Invalid conversions raise `ValueError` (e.g., `int("abc")`).

---

## 4. Input and Output

**Input**
```python
name = input("Enter name: ")   # always returns string
age = int(input("Enter age: "))  # must cast manually
```

**Output**
```python
print("Hello", "World", sep=", ", end="\n")
print(f"Value: {x}")
```
- `print()` default separator is space, default end is newline.
- `sep` and `end` parameters customize output formatting.

---

## 5. Operators

| Type | Operators |
|---|---|
| Arithmetic | `+ - * / // % **` |
| Comparison | `== != > < >= <=` |
| Logical | `and or not` |
| Assignment | `= += -= *= /= //= %= **=` |
| Bitwise | `& \| ^ ~ << >>` |
| Identity | `is`, `is not` |
| Membership | `in`, `not in` |

- `/` always returns float; `//` floor division; `%` modulus.
- `**` exponentiation.
- `is` compares identity (memory location), `==` compares value.
- Operator precedence: `()` > `**` > `* / // %` > `+ -` > comparisons > `not` > `and` > `or`.

---

## 6. Conditional Statements

```python
if condition:
    ...
elif condition2:
    ...
else:
    ...
```
- No `switch` statement in older Python; Python 3.10+ has `match-case`:
```python
match value:
    case 1:
        ...
    case 2 | 3:
        ...
    case _:
        ...
```
- Ternary (conditional expression): `x = "even" if n % 2 == 0 else "odd"`
- Truthy/Falsy: `0, 0.0, "", [], {}, (), None, False` are falsy; everything else truthy.

---

## 7. Loops

```python
for i in range(5):      # 0 to 4
    ...

while condition:
    ...
```
- `range(start, stop, step)` — stop excluded.
- `break` → exits loop immediately.
- `continue` → skips to next iteration.
- `pass` → does nothing (placeholder).
- `else` on loops: executes if loop completes **without** `break`.
```python
for i in range(5):
    ...
else:
    print("completed without break")
```
- Nested loops allowed; `break` only exits innermost loop.

---

## 8. Functions

```python
def greet(name, msg="Hello"):   # default parameter
    return f"{msg}, {name}"
```
- `return` sends back a value; function without `return` returns `None`.
- **Positional vs Keyword arguments**: `greet("Tom", msg="Hi")`
- **Default arguments**: must come after non-default ones.
- **Variable scope**: local vs global; `global` keyword to modify global var inside function.
- **Recursion**: function calling itself (needs base case).
- **Anonymous function**: `lambda x: x*2` (see Advanced section).
- Functions are first-class objects: can be passed as arguments, returned, stored in variables.
- Type hints (optional): `def add(a: int, b: int) -> int:`

---

## 9. Data Structures

### List
- Ordered, mutable, allows duplicates: `lst = [1, 2, 3]`
- Methods: `append()`, `insert()`, `remove()`, `pop()`, `sort()`, `reverse()`, `extend()`, `clear()`, `index()`, `count()`
- Slicing: `lst[1:3]`, list comprehension: `[x*2 for x in lst]`

### Tuple
- Ordered, **immutable**, allows duplicates: `t = (1, 2, 3)`
- Faster than list, used for fixed data.
- Single element tuple needs comma: `t = (1,)`
- Methods: `count()`, `index()` only (since immutable).
- Tuple unpacking: `a, b = (1, 2)`

### Set
- Unordered, mutable, **no duplicates**, unindexed: `s = {1, 2, 3}`
- Methods: `add()`, `remove()`, `discard()`, `union()`, `intersection()`, `difference()`, `symmetric_difference()`
- `frozenset` → immutable version of set.
- Useful for removing duplicates and membership testing (fast `in` lookup).

### Dictionary
- Key-value pairs, mutable, unordered (insertion-ordered since 3.7), keys unique & immutable: `d = {"a": 1}`
- Methods: `keys()`, `values()`, `items()`, `get()`, `update()`, `pop()`, `setdefault()`
- Access: `d["a"]` (KeyError if missing) vs `d.get("a")` (returns None if missing)
- Iterate: `for k, v in d.items():`

| Structure | Ordered | Mutable | Duplicates | Indexed |
|---|---|---|---|---|
| List | Yes | Yes | Yes | Yes |
| Tuple | Yes | No | Yes | Yes |
| Set | No | Yes | No | No |
| Dict | Yes (3.7+) | Yes | Unique keys | By key |

---

## 10. Exception Handling

```python
try:
    x = 10 / 0
except ZeroDivisionError as e:
    print("Error:", e)
except (TypeError, ValueError):
    ...
else:
    print("runs if no exception")
finally:
    print("always runs")
```
- `raise Exception("message")` → manually raise an exception.
- Custom exceptions: subclass `Exception`.
```python
class MyError(Exception):
    pass
```
- Common built-in exceptions: `ValueError`, `TypeError`, `KeyError`, `IndexError`, `ZeroDivisionError`, `FileNotFoundError`, `AttributeError`.
- `finally` block always executes (cleanup code, closing files/connections).

---

## 11. File Handling

```python
f = open("file.txt", "r")   # modes: r, w, a, r+, w+, a+, rb, wb
content = f.read()
f.close()

# preferred way (auto-closes file)
with open("file.txt", "r") as f:
    content = f.read()
    lines = f.readlines()   # list of lines
    line = f.readline()     # one line
```
- Modes: `r` read, `w` write (overwrite), `a` append, `x` create, `b` binary, `+` read/write.
- Writing: `f.write("text")`, `f.writelines(list_of_strings)`
- `with` statement (context manager) auto-closes file even if exception occurs.
- Check existence: `os.path.exists("file.txt")`

---

## 12. OOP (Object-Oriented Programming)

**Class & Object**
```python
class Car:
    wheels = 4                      # class attribute

    def __init__(self, brand):      # constructor
        self.brand = brand          # instance attribute

    def drive(self):                # method
        return f"{self.brand} is driving"

c = Car("Toyota")   # object/instance
```

- **Constructor** `__init__`: called automatically when object created; used to initialize attributes.
- **`self`**: refers to current instance; must be first parameter of instance methods.
- **Attributes**: *instance attributes* (unique per object) vs *class attributes* (shared across all instances).
- **Methods**: instance methods (use `self`), class methods (`@classmethod`, use `cls`), static methods (`@staticmethod`, no `self`/`cls`).

### 4 Pillars of OOP

1. **Encapsulation** — bundling data + methods, restricting direct access.
   - Public: `name`, Protected: `_name` (convention), Private: `__name` (name mangling).
   - Access via getter/setter methods or `@property`.

2. **Inheritance** — child class acquires properties of parent class.
```python
class Animal:
    def sound(self): print("some sound")

class Dog(Animal):          # single inheritance
    def sound(self): print("bark")
```
   - Types: single, multiple, multilevel, hierarchical, hybrid.
   - `super()` — calls parent class's method/constructor.

3. **Polymorphism** — same interface, different implementation.
   - Method overriding (child redefines parent method).
   - Duck typing (object usable if it has required method, regardless of type).
   - Python doesn't support true method overloading (last definition wins).

4. **Abstraction** — hiding implementation details, showing only essentials.
   - Done via `abc` module:
```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self): pass
```
   - Abstract classes can't be instantiated directly; subclasses must implement abstract methods.

---

## 13. Dunder (Magic/Special) Methods

- Double underscore methods invoked implicitly by Python syntax (`__name__`).

| Method | Purpose |
|---|---|
| `__init__` | constructor |
| `__str__` | string shown by `print()` / `str()` |
| `__repr__` | developer-facing representation (`repr()`) |
| `__len__` | enables `len(obj)` |
| `__add__` | enables `obj1 + obj2` |
| `__eq__` | enables `==` comparison |
| `__lt__`, `__gt__` | enables `<`, `>` comparison |
| `__getitem__` | enables indexing `obj[i]` |
| `__setitem__` | enables `obj[i] = val` |
| `__iter__` / `__next__` | makes object iterable |
| `__call__` | makes object callable like a function |
| `__del__` | destructor, called on object deletion |
| `__enter__` / `__exit__` | context manager protocol (`with` statement) |

```python
class Point:
    def __init__(self, x, y): self.x, self.y = x, y
    def __str__(self): return f"({self.x}, {self.y})"
    def __add__(self, other): return Point(self.x+other.x, self.y+other.y)
```

---

## 14. Advanced Topics

### Decorators
- Function that wraps another function to extend behavior without modifying it.
```python
def my_decorator(func):
    def wrapper(*args, **kwargs):
        print("Before")
        result = func(*args, **kwargs)
        print("After")
        return result
    return wrapper

@my_decorator
def say_hello():
    print("Hello")
```
- Common built-ins: `@staticmethod`, `@classmethod`, `@property`.

### *args and **kwargs
- `*args` → collects extra positional arguments as a tuple.
- `**kwargs` → collects extra keyword arguments as a dict.
```python
def func(*args, **kwargs):
    print(args)     # (1, 2, 3)
    print(kwargs)   # {'a': 1, 'b': 2}
func(1, 2, 3, a=1, b=2)
```

### Comprehensions
```python
[x*2 for x in range(5)]                    # list comprehension
{x: x*2 for x in range(5)}                 # dict comprehension
{x for x in range(5) if x % 2 == 0}        # set comprehension
(x*2 for x in range(5))                    # generator expression (lazy)
```
- Syntax: `[expression for item in iterable if condition]`

### Lambda Functions
- Anonymous, single-expression function: `lambda arguments: expression`
```python
add = lambda a, b: a + b
sorted(lst, key=lambda x: x[1])
```
- No `return` keyword needed; limited to one expression.

### Map, Filter, Zip
```python
map(func, iterable)        # applies func to each item → map object
filter(func, iterable)     # keeps items where func returns True
zip(iter1, iter2)          # pairs elements from multiple iterables

list(map(lambda x: x*2, [1,2,3]))        # [2, 4, 6]
list(filter(lambda x: x%2==0, [1,2,3,4])) # [2, 4]
list(zip([1,2], ['a','b']))               # [(1,'a'), (2,'b')]
```

### Modules and Packages
- **Module**: single `.py` file containing functions/classes; import with `import module_name` or `from module_name import func`.
- **Package**: directory of modules containing `__init__.py` (marks it as a package).
- Import variants:
```python
import math
from math import sqrt
from math import sqrt as s
import numpy as np
```
- `pip install package_name` → installs third-party packages.
- `__name__ == "__main__"` → checks if script run directly vs imported.
- `dir(module)` → lists available attributes/functions.
