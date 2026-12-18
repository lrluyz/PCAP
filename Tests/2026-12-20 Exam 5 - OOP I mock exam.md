---
tags: [pcap, exam, oop]
date: 2026-12-20
time: 30 min
questions: 20
score: 
---

# Exam 5 · OOP I mock exam (hard level)

Mixes this week's topics with combined traps, like the hardest questions on the real exam. Question 19 has two correct answers.

**Time:** 30 min · **Questions:** 20 · **Target:** 80% or more (16 of 20)

How to use it: answer every question in order, write your letter after `My answer`, and only when you finish open each folded **Answer** block. Do not run the code before answering.

---

## Question 1

What is the output of the following code?

```python
class A:
    n = 0
    def __init__(self):
        self.n += 1
        A.n += 2

a = A()
b = A()
print(a.n, b.n, A.n)
```

- **A.** `1 3 4`
- **B.** `3 3 4`
- **C.** `1 3 2`
- **D.** `1 1 4`

My answer: 

> [!success]- Answer
> **A**
>
> For `a`: `self.n` reads `A.n` (0) and creates `a.n = 1`; then `A.n` becomes 2. For `b`: it reads `A.n` (2) and creates `b.n = 3`; then `A.n` becomes 4.

---

## Question 2

What is the output of the following code?

```python
class A:
    __x = 1
    def get(self):
        return self.__x

class B(A):
    __x = 2

print(B().get())
```

- **A.** `AttributeError` is raised
- **B.** `1`
- **C.** `2`
- **D.** `None`

My answer: 

> [!success]- Answer
> **B**
>
> `get` is defined in `A`, so `self.__x` becomes `self._A__x`. `B`'s variable is called `_B__x` and plays no part.

---

## Question 3

What is the output of the following code?

```python
class A:
    def __init__(self):
        self.__d = {}
    def add(self, k, v):
        self.__d[k] = v

a = A()
a.add("x", 1)
a._A__d["y"] = 2
print(len(a._A__d))
```

- **A.** `0`
- **B.** `AttributeError` is raised
- **C.** `1`
- **D.** `2`

My answer: 

> [!success]- Answer
> **D**
>
> `_A__d` is the dictionary's real name, so both writes go to the same object.

---

## Question 4

What is the output of the following code?

```python
class A:
    x = [1]
    def __init__(self):
        self.x = self.x * 2

a = A()
print(A.x, a.x)
```

- **A.** `[1] [1, 1]`
- **B.** `[1] [2]`
- **C.** `[2] [2]`
- **D.** `[1, 1] [1, 1]`

My answer: 

> [!success]- Answer
> **A**
>
> `self.x * 2` builds a new list (it does not mutate the original). The assignment creates an instance attribute.

---

## Question 5

What is the output of the following code?

```python
class A:
    def __init__(self, v):
        self.v = v
    def __str__(self):
        return str(self.v)

l = [A(1), A(2)]
l[0].v, l[1] = 5, A(9)
print(l[0], l[1])
```

- **A.** `1 9`
- **B.** `5 9`
- **C.** `5 2`
- **D.** `1 2`

My answer: 

> [!success]- Answer
> **B**
>
> Multiple assignment: the first object's `v` attribute becomes 5 and the second element is replaced with a new object.

---

## Question 6

What is the output of the following code?

```python
class P:
    def __init__(self):
        self.v = "P"

class H(P):
    def __init__(self):
        self.v = "H"
        super().__init__()

print(H().v)
```

- **A.** `P`
- **B.** `H`
- **C.** `AttributeError` is raised
- **D.** `HP`

My answer: 

> [!success]- Answer
> **A**
>
> Order matters: `super().__init__()` runs **after** `H` is assigned and overwrites it with `P`.

---

## Question 7

What is the output of the following code?

```python
class A:
    v = 1
    def m(self):
        return v

v = 9
print(A().m())
```

- **A.** `1`
- **B.** `UnboundLocalError` is raised
- **C.** `NameError` is raised
- **D.** `9`

My answer: 

> [!success]- Answer
> **D**
>
> Inside a method, a name without `self.` is looked up in the local scope and then the global one, never in the class body. It finds the global `v`, which is already 9 when the method is called.

---

## Question 8

What is the output of the following code?

```python
class A:
    items = []
    def add(self, x):
        self.items = self.items + [x]

a, b = A(), A()
a.add(1)
b.add(2)
a.add(3)
print(A.items, a.items, b.items)
```

- **A.** `[] [1, 2, 3] [2]`
- **B.** `[1, 2, 3] [1, 2, 3] [1, 2, 3]`
- **C.** `[] [1, 3] [2]`
- **D.** `[1, 3] [1, 3] [2]`

My answer: 

> [!success]- Answer
> **C**
>
> Each `add` builds a new list and assigns it to the instance. The class list stays empty.

---

## Question 9

What is the output of the following code?

```python
class A:
    def __init__(self):
        self.__v = 1

a = A()
a.__v = 2
print(a.__v, a._A__v)
```

- **A.** `AttributeError` is raised
- **B.** `2 2`
- **C.** `2 1`
- **D.** `1 1`

My answer: 

> [!success]- Answer
> **C**
>
> Outside the class, `a.__v = 2` creates a new attribute literally named `__v`. The original `_A__v` is still 1.

---

## Question 10

What is the output of the following code?

```python
class A:
    pass

a = A()
A.x = 1
a.y = 2
print(sorted(a.__dict__), hasattr(a, "x"))
```

- **A.** `['y'] False`
- **B.** `['x', 'y'] True`
- **C.** `['y'] True`
- **D.** `['x', 'y'] False`

My answer: 

> [!success]- Answer
> **C**
>
> `x` was added to the class, not to the instance, although the instance can see it.

---

## Question 11

What is the output of the following code?

```python
class A:
    def __init__(self, x):
        if x < 0:
            raise ValueError("neg")
        self.x = x

try:
    a = A(-1)
except ValueError as e:
    print(e, end=" ")
print("a" in dir())
```

- **A.** `neg False`
- **B.** `('neg',) False`
- **C.** `neg True`
- **D.** `ValueError: neg False`

My answer: 

> [!success]- Answer
> **A**
>
> If `__init__` raises an exception, the assignment `a = ...` never happens. `print(e)` shows the message.

---

## Question 12

What is the output of the following code?

```python
class A:
    v = 1

class B(A):
    pass

b = B()
B.v = 2
del B.v
print(b.v)
```

- **A.** `1`
- **B.** `AttributeError` is raised
- **C.** `None`
- **D.** `2`

My answer: 

> [!success]- Answer
> **A**
>
> Once `B.v` is deleted, the lookup goes back up to `A.v`.

---

## Question 13

What is the output of the following code?

```python
class A: pass
class B(A): pass

b = B()
print(type(b) is A, isinstance(b, A), type(b).__bases__[0] is A)
```

- **A.** `True True True`
- **B.** `False True False`
- **C.** `False False True`
- **D.** `False True True`

My answer: 

> [!success]- Answer
> **D**
>
> `type` gives the exact class (`B`), while `isinstance` accepts subclasses.

---

## Question 14

What is the output of the following code?

```python
class A:
    count = 0
    def __init__(self):
        A.count += 1
        self.id = A.count

objs = [A() for _ in range(3)]
del objs[0]
print(A.count, objs[0].id)
```

- **A.** `2 2`
- **B.** `3 2`
- **C.** `2 1`
- **D.** `3 1`

My answer: 

> [!success]- Answer
> **B**
>
> Deleting an element from the list does not change the counter. The new first element is the second object created (id 2).

---

## Question 15

What is the output of the following code?

```python
class A:
    def __init__(self):
        self.x = 1
    def x(self):
        return 2

a = A()
print(a.x)
```

- **A.** `TypeError` is raised
- **B.** `<bound method A.x>`
- **C.** `1`
- **D.** `2`

My answer: 

> [!success]- Answer
> **C**
>
> An instance attribute shadows a class method with the same name. `a.x` is the integer 1.

---

## Question 16

What is the output of the following code?

```python
class A:
    def __init__(self):
        self.x = 1
    def x(self):
        return 2

a = A()
print(A.x(a) + a.x)
```

- **A.** `2`
- **B.** `3`
- **C.** `4`
- **D.** `TypeError` is raised

My answer: 

> [!success]- Answer
> **B**
>
> `A.x` goes straight to the class, where the method lives (it returns 2). `a.x` is the instance attribute (1).

---

## Question 17

What is the output of the following code?

```python
class Point:
    def __init__(self, x=0, y=0):
        self.x, self.y = x, y
    def __str__(self):
        return f"({self.x}, {self.y})"

p = Point(y=3)
print(p)
```

- **A.** `TypeError` is raised
- **B.** `(3, 3)`
- **C.** `(3, 0)`
- **D.** `(0, 3)`

My answer: 

> [!success]- Answer
> **D**
>
> Keyword argument: `x` takes its default value and `y` gets 3.

---

## Question 18

What is the output of the following code?

```python
class A:
    def __init__(self, **kw):
        for k, v in kw.items():
            setattr(self, k, v)

a = A(n=1, m=2)
print(sorted(a.__dict__))
```

- **A.** `[]`
- **B.** `['m', 'n']`
- **C.** `['n', 'm']`
- **D.** `['kw']`

My answer: 

> [!success]- Answer
> **B**
>
> `setattr` creates one attribute per keyword argument. `sorted` orders the keys alphabetically.

---

## Question 19

Which **two** statements about class variables are correct?

- **A.** They exist even if no instance has been created
- **B.** `obj.v = x` modifies the class variable `v`
- **C.** They are stored in the class's `__dict__`
- **D.** Each instance has its own independent copy

My answer: 

> [!success]- Answer
> **A, C**
>
> A class variable exists from the moment the class is defined and lives in its `__dict__`. Assigning `obj.v` creates an instance attribute that shadows it, and instances share it instead of copying it.

---

## Question 20

What is the output of the following code?

```python
class A:
    v = 0
    def __init__(self, v):
        self.v = v
        A.v = max(A.v, v)

for i in (3, 7, 5):
    A(i)
print(A.v)
```

- **A.** `15`
- **B.** `7`
- **C.** `0`
- **D.** `5`

My answer: 

> [!success]- Answer
> **B**
>
> `A.v` keeps the maximum seen so far. `self.v` is independent and does not affect the class variable.

---

## Score

| Questions | Correct |
| --- | --- |
| 1–20 | |

Compare with exams 2 to 4. If you score 16 or more here, OOP I is ready and next week you move on to inheritance and MRO.
