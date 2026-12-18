---
tags: [pcap, exam, oop]
date: 2026-12-18
time: 30 min
questions: 20
score: 
---

# Exam 3 · OOP I: instance and class variables

The most tested OOP topic: shared versus own attributes, shadowing, counters and mutable class attributes.

**Time:** 30 min · **Questions:** 20 · **Target:** 80% or more (16 of 20)

How to use it: answer every question in order, write your letter after `My answer`, and only when you finish open each folded **Answer** block. Do not run the code before answering.

---

## Question 1

What is the output of the following code?

```python
class A:
    c = []

a, b = A(), A()
a.c.append(1)
print(b.c)
```

- **A.** `[]`
- **B.** `None`
- **C.** `AttributeError` is raised
- **D.** `[1]`

My answer: 

> [!success]- Answer
> **D**
>
> `a.c.append(1)` **mutates** the class list (nothing is reassigned), so every instance sees the change.

---

## Question 2

What is the output of the following code?

```python
class A:
    c = 0

a, b = A(), A()
a.c += 1
print(a.c, b.c, A.c)
```

- **A.** `0 0 0`
- **B.** `1 1 1`
- **C.** `1 0 1`
- **D.** `1 0 0`

My answer: 

> [!success]- Answer
> **D**
>
> `a.c += 1` reads 0 from the class and **assigns** 1 to a new attribute on instance `a`. The class does not change.

---

## Question 3

What is the output of the following code?

```python
class A:
    c = 0

a = A()
A.c = 5
b = A()
print(a.c, b.c)
```

- **A.** `0 5`
- **B.** `0 0`
- **C.** `5 5`
- **D.** `5 0`

My answer: 

> [!success]- Answer
> **C**
>
> Changing the class variable affects every instance that does not shadow it, including those created earlier.

---

## Question 4

What is the output of the following code?

```python
class A:
    c = 0

a = A()
a.c = 3
A.c = 7
print(a.c)
```

- **A.** `7`
- **B.** `10`
- **C.** `0`
- **D.** `3`

My answer: 

> [!success]- Answer
> **D**
>
> `a` has its own attribute `c`, which shadows the class one. The change to `A.c` does not affect it.

---

## Question 5

What is the output of the following code?

```python
class A:
    c = 1

a = A()
a.c = 2
del a.c
print(a.c)
```

- **A.** `None`
- **B.** `2`
- **C.** `1`
- **D.** `AttributeError` is raised

My answer: 

> [!success]- Answer
> **C**
>
> Once the instance attribute is deleted, the class attribute becomes visible again.

---

## Question 6

What is the result of running the following code?

```python
class A:
    c = 1

a = A()
del a.c
```

- **A.** NameError is raised
- **B.** AttributeError is raised
- **C.** Nothing happens
- **D.** `A.c` is deleted

My answer: 

> [!success]- Answer
> **B**
>
> `del a.c` only looks in the instance's `__dict__`. `c` lives in the class, so `AttributeError` is raised.

---

## Question 7

What is the output of the following code?

```python
class C:
    total = 0
    def __init__(self):
        self.total += 1

C()
C()
print(C.total)
```

- **A.** `0`
- **B.** `AttributeError` is raised
- **C.** `2`
- **D.** `1`

My answer: 

> [!success]- Answer
> **A**
>
> `self.total += 1` creates an instance attribute. The class counter never changes. To count, use `C.total += 1`.

---

## Question 8

What is the output of the following code?

```python
class C:
    total = 0
    def __init__(self):
        type(self).total += 1

class D(C):
    pass

C()
D()
D()
print(C.total, D.total)
```

- **A.** `3 2`
- **B.** `3 3`
- **C.** `1 3`
- **D.** `1 2`

My answer: 

> [!success]- Answer
> **C**
>
> `type(self)` is the instance's actual class. When the first `D` is created, `D.total` is read (inherited, 1) and 2 is assigned **on `D`**, which from then on has its own variable. `C.total` stays at 1.

---

## Question 9

What is the output of the following code?

```python
class P:
    x = 1

class H(P):
    pass

H.x = 2
print(P.x, H.x)
```

- **A.** `2 2`
- **B.** `1 2`
- **C.** `1 1`
- **D.** `2 1`

My answer: 

> [!success]- Answer
> **B**
>
> `H.x = 2` creates `x` on the subclass and shadows the one in `P`. The base class does not change.

---

## Question 10

What is the output of the following code?

```python
class P:
    x = 1

class H(P):
    pass

P.x = 5
print(H.x)
```

- **A.** `5`
- **B.** `1`
- **C.** `AttributeError` is raised
- **D.** `None`

My answer: 

> [!success]- Answer
> **A**
>
> `H` has no `x` of its own, so it looks it up in `P`, which is now 5.

---

## Question 11

What is the output of the following code?

```python
class A:
    n = 2
    def m(self):
        return self.__class__.n * self.n

a = A()
a.n = 5
print(a.m())
```

- **A.** `AttributeError` is raised
- **B.** `4`
- **C.** `25`
- **D.** `10`

My answer: 

> [!success]- Answer
> **D**
>
> `self.__class__.n` is the class variable (2) and `self.n` is the instance variable (5).

---

## Question 12

What is the output of the following code?

```python
class A:
    def __init__(self):
        A.v = 1

print(hasattr(A, "v"), end=" ")
A()
print(hasattr(A, "v"))
```

- **A.** `AttributeError` is raised
- **B.** `False True`
- **C.** `True True`
- **D.** `False False`

My answer: 

> [!success]- Answer
> **B**
>
> A class variable can be created at runtime from any method. Before instantiation, it does not exist.

---

## Question 13

What is the output of the following code?

```python
class A:
    l = [1]

a = A()
a.l = a.l + [2]
print(A.l, a.l)
```

- **A.** `[1, 2] [1, 2]`
- **B.** `[1] [1, 2]`
- **C.** `[1] [1]`
- **D.** `[1, 2] [1]`

My answer: 

> [!success]- Answer
> **B**
>
> `a.l + [2]` builds a **new** list, which is assigned as an instance attribute. The class list does not change.

---

## Question 14

What is the output of the following code?

```python
class A:
    l = [1]

a = A()
a.l += [2]
print(A.l, a.l is A.l)
```

- **A.** `[1, 2] True`
- **B.** `[1, 2] False`
- **C.** `[1] False`
- **D.** `[1] True`

My answer: 

> [!success]- Answer
> **A**
>
> Trap: `+=` on lists **mutates** the existing list and then assigns the same object to `a.l`. The class list changes and the instance points to it.

---

## Question 15

What is the output of the following code?

```python
class Car:
    count = 0
    def __init__(self, brand):
        self.brand = brand
        Car.count += 1

cars = [Car(b) for b in "xyz"]
print(Car.count, cars[0].count)
```

- **A.** `3 3`
- **B.** `1 3`
- **C.** `3 1`
- **D.** `1 1`

My answer: 

> [!success]- Answer
> **A**
>
> Three instances are created (one per letter). An instance sees the class variable because it has none of its own.

---

## Question 16

Inside `__init__`, `self.x = 1` runs. Where is `x` stored?

- **A.** In the class's `__dict__`
- **B.** In `__slots__`
- **C.** In a global variable
- **D.** In the instance's `__dict__`

My answer: 

> [!success]- Answer
> **D**
>
> Anything assigned with `self.something` is an instance attribute and lives in its `__dict__`.

---

## Question 17

What is the output of the following code?

```python
class A:
    v = "c"

a = A()
setattr(a, "v", "i")
print(getattr(A, "v"), getattr(a, "v"))
```

- **A.** `c i`
- **B.** `i i`
- **C.** `c c`
- **D.** `i c`

My answer: 

> [!success]- Answer
> **A**
>
> `setattr` on the instance is equivalent to `a.v = "i"`: it creates an instance attribute. The class keeps its value.

---

## Question 18

What is the output of the following code?

```python
class A:
    x = 1
    y = 2

a = A()
a.x = 10
print(a.x + a.y, A.x + A.y)
```

- **A.** `12 3`
- **B.** `11 3`
- **C.** `12 12`
- **D.** `3 3`

My answer: 

> [!success]- Answer
> **A**
>
> `a` only shadows `x`. `a.y` is still the class variable.

---

## Question 19

What is the output of the following code?

```python
class A:
    unit = "cm"
    def __init__(self, v, unit=None):
        self.v = v
        if unit:
            self.unit = unit
    def __str__(self):
        return f"{self.v}{self.unit}"

A.unit = "m"
print(A(1), A(2, "km"))
```

- **A.** `1m 2km`
- **B.** `1cm 2km`
- **C.** `1m 2m`
- **D.** `1cm 2cm`

My answer: 

> [!success]- Answer
> **A**
>
> The class variable works as a shared default. Changing it affects instances that did not set their own `unit`.

---

## Question 20

What is the output of the following code?

```python
class A:
    d = {}
    def __init__(self, k):
        self.d[k] = k

A("a")
A("b")
print(len(A.d))
```

- **A.** `1`
- **B.** `2`
- **C.** `0`
- **D.** `KeyError` is raised

My answer: 

> [!success]- Answer
> **B**
>
> `self.d[k] = k` mutates the class dictionary; it does not reassign `self.d`. Both instances write to the same dictionary.

---

## Score

| Questions | Correct |
| --- | --- |
| 1–20 | |

Target: 16 of 20 (80%). Add every missed question to your error log with one line on why you missed it.
