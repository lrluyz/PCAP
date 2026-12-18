---
tags: [pcap, exam, diagnostic]
date: 2026-12-16
time: 65 min
questions: 40
score: 
---

# Exam 1 · PCAP general diagnostic

Covers every section of the syllabus with weights close to the real exam. The goal is not to pass but to find your weak topics before moving on with OOP.

**Time:** 65 min · **Questions:** 40 · **Target:** 70% or more (28 of 40)

How to use it: answer every question in order, write your letter after `My answer`, and only when you finish open each folded **Answer** block. Do not run the code before answering.

---

## Question 1

What is the result of running the following code?

```python
import math as m
print(math.sqrt(16))
```

- **A.** `4`
- **B.** `ModuleNotFoundError` is raised
- **C.** `4.0`
- **D.** `NameError` is raised

My answer: 

> [!success]- Answer
> **D** · _Topic: Modules and packages_
>
> With `import math as m`, only the name `m` exists in the namespace. `math` is not defined, so `NameError` is raised.

---

## Question 2

What is the output of the following code?

```python
from math import pi as PI
print('PI' in dir(), 'pi' in dir())
```

- **A.** `True False`
- **B.** `True True`
- **C.** `False False`
- **D.** `False True`

My answer: 

> [!success]- Answer
> **A** · _Topic: Modules and packages_
>
> `from ... import ... as` only adds the alias `PI` to the current namespace. `dir()` with no arguments lists the names in the current scope, and `pi` is not there.

---

## Question 3

A file `util.py` contains `print(__name__)`. What is printed when you run `python main.py`, if `main.py` contains `import util`?

- **A.** `__main__`
- **B.** `main`
- **C.** `util.py`
- **D.** `util`

My answer: 

> [!success]- Answer
> **D** · _Topic: Modules and packages_
>
> When a module is imported, `__name__` holds the module name (`util`). It is `"__main__"` only in the file that is run directly.

---

## Question 4

What happens the second time a program runs `import util` (after it was already imported once)?

- **A.** `ImportError` is raised because the module is already loaded
- **B.** The code in `util.py` runs again in full
- **C.** It does not run again: Python reuses the module already loaded in `sys.modules`
- **D.** The `.pyc` file is recompiled and run again

My answer: 

> [!success]- Answer
> **C** · _Topic: Modules and packages_
>
> A module runs only once per process. Later `import` statements reuse the object stored in `sys.modules`.

---

## Question 5

Which statement about `sys.path` is correct?

- **A.** It only contains the folder where Python is installed
- **B.** It is a list of paths that Python scans in order to find a module, and it can be modified at runtime
- **C.** It is an immutable tuple of module search paths
- **D.** It contains the names of modules already imported

My answer: 

> [!success]- Answer
> **B** · _Topic: Modules and packages_
>
> `sys.path` is a (mutable) list. Python uses the first path where it finds the module. Already imported modules live in `sys.modules`, not in `sys.path`.

---

## Question 6

What is the output of the following code?

```python
try:
    print(1 / 0)
except ArithmeticError:
    print("A")
except ZeroDivisionError:
    print("Z")
```

- **A.** `ZeroDivisionError` is raised
- **B.** `Z`
- **C.** `A`
- **D.** `A Z`

My answer: 

> [!success]- Answer
> **C** · _Topic: Exceptions_
>
> `ZeroDivisionError` is a subclass of `ArithmeticError`. The **first** matching branch wins, even if a more specific one comes later.

---

## Question 7

What is the output of the following code?

```python
def f():
    try:
        return "t"
    finally:
        print("f", end=" ")

print(f())
```

- **A.** `t f`
- **B.** `f t`
- **C.** `f`
- **D.** `t`

My answer: 

> [!success]- Answer
> **B** · _Topic: Exceptions_
>
> `finally` runs before the function hands back control, even with a `return` in the `try`. First `f ` is printed, then the returned value `t`.

---

## Question 8

What is the output of the following code?

```python
try:
    raise ValueError("x", 2)
except ValueError as e:
    print(len(e.args))
```

- **A.** `1`
- **B.** `TypeError` is raised
- **C.** `0`
- **D.** `2`

My answer: 

> [!success]- Answer
> **D** · _Topic: Exceptions_
>
> Every argument passed to the exception constructor is stored in the `args` tuple: `('x', 2)`.

---

## Question 9

What is the output of the following code?

```python
try:
    int("3.5")
except (TypeError, ValueError) as e:
    print(type(e).__name__)
else:
    print("ok")
```

- **A.** `ValueError`
- **B.** `ok`
- **C.** `3`
- **D.** `TypeError`

My answer: 

> [!success]- Answer
> **A** · _Topic: Exceptions_
>
> `int("3.5")` raises `ValueError` (the string is not an integer literal). A tuple in `except` catches any of those types. `else` does not run because an exception occurred.

---

## Question 10

What is the output of the following code?

```python
class MyErr(Exception):
    pass

try:
    raise MyErr
except Exception as e:
    print(isinstance(e, BaseException), e.args)
```

- **A.** `False ()`
- **B.** `True ()`
- **C.** `True None`
- **D.** `True ('MyErr',)`

My answer: 

> [!success]- Answer
> **B** · _Topic: Exceptions_
>
> `raise MyErr` instantiates the class with no arguments, so `args` is the empty tuple. Every exception inherits from `BaseException`.

---

## Question 11

What is the output of the following code?

```python
print(ord("a") - ord("A"))
```

- **A.** `1`
- **B.** `26`
- **C.** `32`
- **D.** `-32`

My answer: 

> [!success]- Answer
> **C** · _Topic: Strings_
>
> `ord('a')` is 97 and `ord('A')` is 65. In ASCII, lowercase and uppercase letters are 32 apart.

---

## Question 12

What is the result of running the following code?

```python
s = "abc"
s[0] = "x"
print(s)
```

- **A.** `IndexError` is raised
- **B.** `xbc`
- **C.** `abc`
- **D.** `TypeError` is raised

My answer: 

> [!success]- Answer
> **D** · _Topic: Strings_
>
> Strings are immutable: they do not support item assignment, so `TypeError` is raised.

---

## Question 13

What is the output of the following code?

```python
print("banana".rfind("a"), "banana".count("an"))
```

- **A.** `1 2`
- **B.** `5 2`
- **C.** `5 3`
- **D.** `-1 2`

My answer: 

> [!success]- Answer
> **B** · _Topic: Strings_
>
> `rfind` searches from the right and returns the index of the last `a` (5). `count` counts non-overlapping occurrences: `an` appears 2 times.

---

## Question 14

What is the output of the following code?

```python
print("".isdigit(), " ".isspace(), "Ab1".isalnum())
```

- **A.** `False True True`
- **B.** `True True True`
- **C.** `False False True`
- **D.** `False True False`

My answer: 

> [!success]- Answer
> **A** · _Topic: Strings_
>
> Every `is...()` method returns `False` on an empty string. A space is whitespace, and `Ab1` contains only letters and digits.

---

## Question 15

What is the output of the following code?

```python
print(sorted("bAc"))
```

- **A.** `['b', 'A', 'c']`
- **B.** `['A', 'b', 'c']`
- **C.** `['A', 'c', 'b']`
- **D.** `Abc`

My answer: 

> [!success]- Answer
> **B** · _Topic: Strings_
>
> `sorted` on a string returns a **list** of characters, ordered by code point: uppercase (65–90) comes before lowercase (97–122).

---

## Question 16

What is the output of the following code?

```python
print("10" < "9", "abc" < "abd", "Z" < "a")
```

- **A.** `False True False`
- **B.** `True True True`
- **C.** `True True False`
- **D.** `False True True`

My answer: 

> [!success]- Answer
> **B** · _Topic: Strings_
>
> Strings are compared character by character by code point. `'1'` (49) is less than `'9'` (57), so `"10" < "9"` is `True`. `'Z'` (90) is less than `'a'` (97).

---

## Question 17

What is the output of the following code?

```python
class A:
    x = 1

a = A()
b = A()
a.x = 2
print(A.x, b.x)
```

- **A.** `2 1`
- **B.** `2 2`
- **C.** `1 2`
- **D.** `1 1`

My answer: 

> [!success]- Answer
> **D** · _Topic: OOP_
>
> `a.x = 2` creates an **instance** attribute on `a` that shadows the class one. `A.x` and `b.x` still see the class variable, which is 1.

---

## Question 18

What is the output of the following code?

```python
class A:
    def __init__(self):
        self.__v = 1

a = A()
print(a._A__v)
```

- **A.** `1`
- **B.** `NameError` is raised
- **C.** `None`
- **D.** `AttributeError` is raised

My answer: 

> [!success]- Answer
> **A** · _Topic: OOP_
>
> Because of name mangling, `self.__v` is stored as `_A__v`. It can be accessed from outside under that name.

---

## Question 19

What is the result of running the following code?

```python
class A:
    def __init__(self):
        self.__v = 1

a = A()
print(a.__v)
```

- **A.** `1`
- **B.** `NameError` is raised
- **C.** `AttributeError` is raised
- **D.** `None`

My answer: 

> [!success]- Answer
> **C** · _Topic: OOP_
>
> Outside the class there is no name mangling, so Python looks up `__v` literally. That attribute does not exist (it was stored as `_A__v`).

---

## Question 20

What is the output of the following code?

```python
class A:
    def f(self): return "A"
class B(A):
    def f(self): return "B"
class C(A):
    def f(self): return "C"
class D(B, C):
    pass

print(D().f(), [k.__name__ for k in D.__mro__])
```

- **A.** `A ['D', 'B', 'C', 'A', 'object']`
- **B.** `C ['D', 'C', 'B', 'A', 'object']`
- **C.** `B ['D', 'B', 'A', 'C', 'object']`
- **D.** `B ['D', 'B', 'C', 'A', 'object']`

My answer: 

> [!success]- Answer
> **D** · _Topic: OOP_
>
> In a diamond, the MRO goes left to right and leaves the common base (`A`) last: D → B → C → A → object. `f` is found first in `B`.

---

## Question 21

What is the result of running the following code?

```python
class P:
    def __init__(self):
        self.p = 1

class Q(P):
    def __init__(self):
        self.q = 2

print(Q().p)
```

- **A.** `2`
- **B.** `None`
- **C.** `1`
- **D.** `AttributeError` is raised

My answer: 

> [!success]- Answer
> **D** · _Topic: OOP_
>
> `Q` overrides `__init__` and does not call `super().__init__()`, so `self.p` is never created.

---

## Question 22

What is the output of the following code?

```python
class A:
    v = 0
    def m(self):
        pass

print(hasattr(A, "m"), hasattr(A(), "v"), hasattr(A, "w"))
```

- **A.** `False True False`
- **B.** `True True True`
- **C.** `True True False`
- **D.** `True False False`

My answer: 

> [!success]- Answer
> **C** · _Topic: OOP_
>
> Methods are class attributes. An instance can see class variables. `w` does not exist.

---

## Question 23

What is the output of the following code?

```python
class A:
    def __str__(self):
        return "a"
    def __repr__(self):
        return "r"

print(A(), [A()])
```

- **A.** `r [a]`
- **B.** `a [a]`
- **C.** `r [r]`
- **D.** `a [r]`

My answer: 

> [!success]- Answer
> **D** · _Topic: OOP_
>
> `print` uses `__str__` for a standalone object. When printing a list, each element is shown with `__repr__`.

---

## Question 24

What is the output of the following code?

```python
class A: pass
class B(A): pass

print(isinstance(B(), A), issubclass(A, B), B.__bases__[0].__name__)
```

- **A.** `True False A`
- **B.** `False False B`
- **C.** `True True A`
- **D.** `True False object`

My answer: 

> [!success]- Answer
> **A** · _Topic: OOP_
>
> An instance of `B` is also an instance of `A`. `A` is not a subclass of `B`. `__bases__` is the tuple of direct base classes: `(A,)`.

---

## Question 25

What is the output of the following code?

```python
class C:
    n = 0
    def __init__(self):
        C.n += 1
        self.n = C.n

a = C()
b = C()
print(a.n, b.n, C.n)
```

- **A.** `1 2 2`
- **B.** `2 2 2`
- **C.** `0 0 2`
- **D.** `1 1 2`

My answer: 

> [!success]- Answer
> **A** · _Topic: OOP_
>
> `C.n` counts instances. Each object stores in its own `self.n` the counter value at the moment it was created.

---

## Question 26

What is the result of running the following code?

```python
class A: pass
class B(A): pass
class C(A, B): pass

print("ok")
```

- **A.** `TypeError` is raised
- **B.** `Nothing is printed`
- **C.** `NameError` is raised
- **D.** `ok`

My answer: 

> [!success]- Answer
> **A** · _Topic: OOP_
>
> `C(A, B)` asks to check `A` before `B`, but `B` is a subclass of `A` and must come first. There is no consistent MRO, so the class definition raises `TypeError`.

---

## Question 27

What is the output of the following code?

```python
class A:
    x = 1
    def __init__(self):
        self.y = 2

print(list(A().__dict__))
```

- **A.** `['x']`
- **B.** `['y']`
- **C.** `['x', 'y']`
- **D.** `[]`

My answer: 

> [!success]- Answer
> **B** · _Topic: OOP_
>
> An instance's `__dict__` holds only its own attributes. `x` lives in `A.__dict__`.

---

## Question 28

What is the result of running the following code?

```python
class A:
    def m():
        return 1

print(A().m())
```

- **A.** `1`
- **B.** `None`
- **C.** `TypeError` is raised
- **D.** `AttributeError` is raised

My answer: 

> [!success]- Answer
> **C** · _Topic: OOP_
>
> When calling `A().m()`, Python passes the instance as the first argument. `m` accepts none, so `TypeError` is raised.

---

## Question 29

What is the output of the following code?

```python
print([x * y for x in range(3) for y in range(2) if x])
```

- **A.** `[0, 1, 0, 2]`
- **B.** `[0, 0, 1, 2]`
- **C.** `[1, 2]`
- **D.** `[0, 1, 2, 0, 2, 4]`

My answer: 

> [!success]- Answer
> **A** · _Topic: Advanced constructs and I/O_
>
> The outer `for` is `x`. `if x` drops `x = 0`. For x=1: 0, 1; for x=2: 0, 2.

---

## Question 30

What is the output of the following code?

```python
fs = [lambda: i for i in range(3)]
print([f() for f in fs])
```

- **A.** `NameError` is raised
- **B.** `[0, 1, 2]`
- **C.** `[2, 2, 2]`
- **D.** `[0, 0, 0]`

My answer: 

> [!success]- Answer
> **C** · _Topic: Advanced constructs and I/O_
>
> The lambdas capture the **variable** `i`, not its value. When they are called, the comprehension has already finished with `i = 2`.

---

## Question 31

What is the output of the following code?

```python
def mk(n):
    def f(x):
        return x * n
    return f

d = mk(3)
print(d(d(2)))
```

- **A.** `18`
- **B.** `12`
- **C.** `9`
- **D.** `6`

My answer: 

> [!success]- Answer
> **A** · _Topic: Advanced constructs and I/O_
>
> `d` is a closure that remembers `n = 3`. `d(2)` gives 6 and `d(6)` gives 18.

---

## Question 32

What is the output of the following code?

```python
print(list(map(lambda x: x * 2, filter(lambda x: x % 2, range(5)))))
```

- **A.** `[0, 4, 8]`
- **B.** `[2, 6]`
- **C.** `[0, 2, 4, 6, 8]`
- **D.** `[1, 3]`

My answer: 

> [!success]- Answer
> **B** · _Topic: Advanced constructs and I/O_
>
> `filter` keeps the odd numbers (1, 3), because `x % 2` is 1 (truthy) for them. `map` doubles them.

---

## Question 33

What is the output of the following code?

```python
g = (x for x in range(3))
print(sum(g), sum(g))
```

- **A.** `StopIteration` is raised
- **B.** `0 3`
- **C.** `3 0`
- **D.** `3 3`

My answer: 

> [!success]- Answer
> **C** · _Topic: Advanced constructs and I/O_
>
> A generator is exhausted after one pass. The second sum receives an empty iterator and returns 0.

---

## Question 34

What is the output of the following code?

```python
def gen():
    for i in range(3):
        yield i * i

print(list(gen())[-1])
```

- **A.** `2`
- **B.** `[0, 1, 4]`
- **C.** `4`
- **D.** `9`

My answer: 

> [!success]- Answer
> **C** · _Topic: Advanced constructs and I/O_
>
> `gen()` yields 0, 1, 4. The last element is 4.

---

## Question 35

What is the output of the following code?

```python
for i in range(3):
    if i == 5:
        break
else:
    print("else", end=" ")
print(i)
```

- **A.** `else 3`
- **B.** `3`
- **C.** `2`
- **D.** `else 2`

My answer: 

> [!success]- Answer
> **D** · _Topic: Advanced constructs and I/O_
>
> A `for` loop's `else` runs when the loop ends without `break`. After the loop, `i` keeps its last value: 2.

---

## Question 36

Which `open()` mode raises `FileExistsError` if the file already exists?

- **A.** `'r+'`
- **B.** `'w'`
- **C.** `'a'`
- **D.** `'x'`

My answer: 

> [!success]- Answer
> **D** · _Topic: Advanced constructs and I/O_
>
> `'x'` is exclusive creation: it fails if the file exists. `'w'` truncates it, `'a'` appends to the end, and `'r+'` requires the file to exist.

---

## Question 37

What is the output of the following code?

```python
with open("t.txt", "w") as f:
    f.write("a\nb\n")

print(open("t.txt").readlines())
```

- **A.** `['a\n', 'b\n']`
- **B.** `['a\n', 'b\n', '']`
- **C.** `a\nb\n`
- **D.** `['a', 'b']`

My answer: 

> [!success]- Answer
> **A** · _Topic: Advanced constructs and I/O_
>
> `readlines()` returns a list with each line **including** its newline character.

---

## Question 38

What is the output of the following code?

```python
def add(x, l=[]):
    l.append(x)
    return l

add(1)
print(add(2))
```

- **A.** `[1]`
- **B.** `[1, 2]`
- **C.** `TypeError` is raised
- **D.** `[2]`

My answer: 

> [!success]- Answer
> **B** · _Topic: Advanced constructs and I/O_
>
> The default value is evaluated only once, when the function is defined. Every call shares the same list.

---

## Question 39

What is the result of running the following code?

```python
x = 1
def f():
    print(x)
    x = 2

f()
```

- **A.** `2`
- **B.** `NameError` is raised
- **C.** `UnboundLocalError` is raised
- **D.** `1`

My answer: 

> [!success]- Answer
> **C** · _Topic: Advanced constructs and I/O_
>
> Because `x` is assigned inside `f`, it is local throughout the **whole** function. Reading it before assignment raises `UnboundLocalError`. Fix it with `global x`.

---

## Question 40

A function is modified and the existing test suite is run again to confirm that what used to work still works. What is this practice called?

- **A.** Smoke testing
- **B.** Regression testing
- **C.** Load testing
- **D.** Acceptance testing

My answer: 

> [!success]- Answer
> **B** · _Topic: Testing and development (31-04)_
>
> Regression tests catch failures introduced into functionality that used to work. This topic only appears in PCAP-31-04 (section 6), so you can skip it for 31-03.

---

## Score

| Section | Questions | Correct |
| --- | --- | --- |
| Modules and packages | 1–5 | |
| Exceptions | 6–10 | |
| Strings | 11–16 | |
| OOP | 17–28 | |
| Advanced constructs and I/O | 29–39 | |
| Testing and development (31-04 only, optional) | 40 | |
| **Total** | **40** | |

Any section below 70% goes into your error log and gets reviewed first.
