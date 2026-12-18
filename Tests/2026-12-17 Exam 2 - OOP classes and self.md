---
tags: [pcap, exam, oop]
date: 2026-12-17
time: 30 min
questions: 20
score: 
---

# Exam 2 · OOP I: classes, objects, constructor and self

Classes and objects, `__init__`, `self`, attributes created at runtime, references and identity.

**Time:** 30 min · **Questions:** 20 · **Target:** 80% or more (16 of 20)

How to use it: answer every question in order, write your letter after `My answer`, and only when you finish open each folded **Answer** block. Do not run the code before answering.

---

## Question 1

What is the output of the following code?

```python
class A:
    def __init__(self, v=3):
        self.v = v

a = A()
b = A(5)
print(a.v + b.v)
```

- **A.** `8`
- **B.** `6`
- **C.** `10`
- **D.** `TypeError` is raised

My answer: 

> [!success]- Answer
> **A**
>
> `a` uses the default value (3) and `b` gets 5. The sum is 8.

---

## Question 2

What is the result of running the following code?

```python
class A:
    def __init__(self, x):
        self.x = x

a = A()
print(a.x)
```

- **A.** `None`
- **B.** `TypeError` is raised
- **C.** `0`
- **D.** `AttributeError` is raised

My answer: 

> [!success]- Answer
> **B**
>
> `__init__` requires the argument `x` and it has no default. A positional argument is missing, so `TypeError` is raised.

---

## Question 3

What is the output of the following code?

```python
class A:
    pass

a = A()
a.z = 1
b = A()
print(hasattr(a, "z"), hasattr(b, "z"))
```

- **A.** `True False`
- **B.** `AttributeError` is raised
- **C.** `True True`
- **D.** `False False`

My answer: 

> [!success]- Answer
> **A**
>
> You can create an attribute on an instance at any time, but it only exists on that instance.

---

## Question 4

What is the output of the following code?

```python
class A:
    def __init__(this, v):
        this.v = v

print(A(4).v)
```

- **A.** `None`
- **B.** `4`
- **C.** `NameError` is raised
- **D.** `TypeError` is raised

My answer: 

> [!success]- Answer
> **B**
>
> `self` is only a convention. The first parameter receives the instance, whatever its name.

---

## Question 5

What is the output of the following code?

```python
class C:
    def __init__(self):
        self.n = 0
    def inc(self):
        self.n += 1
        return self

print(C().inc().inc().n)
```

- **A.** `1`
- **B.** `0`
- **C.** `AttributeError` is raised
- **D.** `2`

My answer: 

> [!success]- Answer
> **D**
>
> `inc` returns the same instance, so calls can be chained. It is incremented twice.

---

## Question 6

What is the output of the following code?

```python
class A:
    pass

a = A()
b = a
b.x = 7
print(a.x, a is b)
```

- **A.** `7 True`
- **B.** `AttributeError` is raised
- **C.** `7 False`
- **D.** `None True`

My answer: 

> [!success]- Answer
> **A**
>
> `b = a` does not copy the object: both variables point to the same one. An attribute added through `b` is visible through `a`.

---

## Question 7

What is the output of the following code?

```python
class A:
    def __init__(self):
        self.v = 1

print(A() == A(), A().v == A().v)
```

- **A.** `True False`
- **B.** `False False`
- **C.** `False True`
- **D.** `True True`

My answer: 

> [!success]- Answer
> **C**
>
> Without `__eq__`, `==` compares identity, and these are two different objects. The values of `v` are equal, though.

---

## Question 8

What is the result of running the following code?

```python
class A:
    def __init__(self):
        return 1

a = A()
print("ok")
```

- **A.** `SyntaxError` is raised
- **B.** `1`
- **C.** `ok`
- **D.** `TypeError` is raised

My answer: 

> [!success]- Answer
> **D**
>
> `__init__` must return `None`. Returning any other value raises `TypeError` when the instance is created.

---

## Question 9

What is the output of the following code?

```python
class A:
    def m(self, x):
        return x * 2

a = A()
print(A.m(a, 3))
```

- **A.** `TypeError` is raised
- **B.** `33`
- **C.** `3`
- **D.** `6`

My answer: 

> [!success]- Answer
> **D**
>
> Calling the method through the class means passing the instance explicitly. `A.m(a, 3)` is equivalent to `a.m(3)`.

---

## Question 10

What is the output of the following code?

```python
class A:
    def m(self):
        return 1
    def m(self, x=5):
        return x

print(A().m())
```

- **A.** `TypeError` is raised
- **B.** `None`
- **C.** `5`
- **D.** `1`

My answer: 

> [!success]- Answer
> **C**
>
> Python has no overloading. The second definition replaces the first in the class body.

---

## Question 11

What is the output of the following code?

```python
class A:
    pass

print(type(A).__name__, type(A()).__name__)
```

- **A.** `type A`
- **B.** `class A`
- **C.** `A A`
- **D.** `object A`

My answer: 

> [!success]- Answer
> **A**
>
> Classes are objects of type `type`. An instance is of type `A`.

---

## Question 12

What is the output of the following code?

```python
class A:
    print("x", end=" ")
    def __init__(self):
        print("y", end=" ")

a = A()
b = A()
```

- **A.** `x y y`
- **B.** `y y`
- **C.** `x y x y`
- **D.** `x x y y`

My answer: 

> [!success]- Answer
> **A**
>
> The class body runs only once, when the class is defined. `__init__` runs on every instantiation.

---

## Question 13

What is the result of running the following code?

```python
class A:
    def __str__(self):
        return 1

print(A())
```

- **A.** `1`
- **B.** `<__main__.A object>`
- **C.** `TypeError` is raised
- **D.** `None`

My answer: 

> [!success]- Answer
> **C**
>
> `__str__` must return a `str`. If it returns another type, `print` raises `TypeError`.

---

## Question 14

What is the output of the following code?

```python
class A:
    def set(self):
        self.v = 1

a = A()
print(hasattr(a, "v"), end=" ")
a.set()
print(hasattr(a, "v"))
```

- **A.** `AttributeError` is raised
- **B.** `True True`
- **C.** `False True`
- **D.** `False False`

My answer: 

> [!success]- Answer
> **C**
>
> An instance attribute can be created in any method, not only in `__init__`. It exists from the moment that method runs.

---

## Question 15

Which OOP principle consists of hiding an object's internal state and exposing it only through its methods?

- **A.** Polymorphism
- **B.** Encapsulation
- **C.** Inheritance
- **D.** Abstraction

My answer: 

> [!success]- Answer
> **B**
>
> Encapsulation: the object controls access to its state. Abstraction is about exposing only what is essential, and polymorphism about using different objects through the same interface.

---

## Question 16

Which statement about `self` is correct?

- **A.** It can only be used inside `__init__`
- **B.** It refers to the class, not the instance
- **C.** It is a Python keyword
- **D.** It is the conventional name of an instance method's first parameter, and Python passes the instance to it automatically

My answer: 

> [!success]- Answer
> **D**
>
> `self` is not a keyword. It is the convention for the parameter that receives the instance in every method.

---

## Question 17

What is the result of running the following code?

```python
class A:
    x = 10
    def m(self):
        return x

print(A().m())
```

- **A.** `AttributeError` is raised
- **B.** `10`
- **C.** `None`
- **D.** `NameError` is raised

My answer: 

> [!success]- Answer
> **D**
>
> The class body is **not** a scope that methods can see. Inside `m`, `x` is looked up in the local and global scopes, where it does not exist. You must write `self.x` or `A.x`.

---

## Question 18

What is the output of the following code?

```python
class A:
    def __init__(self):
        self.v = 1

a = A()
del a.v
print(hasattr(a, "v"))
```

- **A.** `True`
- **B.** `AttributeError` is raised
- **C.** `False`
- **D.** `None`

My answer: 

> [!success]- Answer
> **C**
>
> `del` removes the attribute from the instance.

---

## Question 19

What is the output of the following code?

```python
class A:
    def __init__(self, items=[]):
        self.items = items
        self.items.append(1)

a = A()
b = A()
print(len(a.items), a.items is b.items)
```

- **A.** `1 True`
- **B.** `2 True`
- **C.** `1 False`
- **D.** `2 False`

My answer: 

> [!success]- Answer
> **B**
>
> The default list is created only once and both instances share it. Each `__init__` appends a 1. Fix it with `items=None`.

---

## Question 20

What is the output of the following code?

```python
class Cat:
    def sound(self):
        return "meow"

class Dog:
    def sound(self):
        return "woof"

print(*[x.sound() for x in (Dog(), Cat())])
```

- **A.** `AttributeError` is raised
- **B.** `woof meow`
- **C.** `meow woof`
- **D.** `['woof', 'meow']`

My answer: 

> [!success]- Answer
> **B**
>
> Polymorphism through compatible behavior: objects of different classes respond to the same method without inheriting from a common base.

---

## Score

| Questions | Correct |
| --- | --- |
| 1–20 | |

Target: 16 of 20 (80%). Add every missed question to your error log with one line on why you missed it.
