---
tags: [pcap, exam, oop]
date: 2026-12-19
time: 30 min
questions: 20
score: 
---

# Exam 4 · OOP I: __dict__, name mangling and introspection

What each `__dict__` holds, how Python transforms double-underscore names, and `hasattr`, `getattr`, `__name__`, `__module__` and `__bases__`.

**Time:** 30 min · **Questions:** 20 · **Target:** 80% or more (16 of 20)

How to use it: answer every question in order, write your letter after `My answer`, and only when you finish open each folded **Answer** block. Do not run the code before answering.

---

## Question 1

What is the output of the following code?

```python
class A:
    def __init__(self):
        self.a = 1
        self._b = 2
        self.__c = 3

print(list(A().__dict__))
```

- **A.** `['a', '_b', '_A__c']`
- **B.** `['a', '_b', '__c']`
- **C.** `['a', '_A__b', '_A__c']`
- **D.** `['a']`

My answer: 

> [!success]- Answer
> **A**
>
> Only a leading double underscore triggers name mangling. A single underscore is just a convention for internal use.

---

## Question 2

What is the output of the following code?

```python
class A:
    def __init__(self):
        self._b = 2

print(A()._b)
```

- **A.** `None`
- **B.** `NameError` is raised
- **C.** `AttributeError` is raised
- **D.** `2`

My answer: 

> [!success]- Answer
> **D**
>
> `_b` is accessible from outside. A single underscore only signals "internal use".

---

## Question 3

What is the result of running the following code?

```python
class A:
    def __init__(self):
        self.__c = 3

print(A().__c)
```

- **A.** `3`
- **B.** `AttributeError` is raised
- **C.** `None`
- **D.** `NameError` is raised

My answer: 

> [!success]- Answer
> **B**
>
> Outside the class, `__c` is looked up as is. The real attribute is called `_A__c`.

---

## Question 4

What is the output of the following code?

```python
class A:
    def __init__(self):
        self.__c = 3
    def get(self):
        return self.__c

print(A().get())
```

- **A.** `AttributeError` is raised
- **B.** `_A__c`
- **C.** `None`
- **D.** `3`

My answer: 

> [!success]- Answer
> **D**
>
> Inside the class, `self.__c` becomes `self._A__c` both when assigning and when reading.

---

## Question 5

What is the result of running the following code?

```python
class A:
    def __init__(self):
        self.__v = 1

class B(A):
    def get(self):
        return self.__v

print(B().get())
```

- **A.** `NameError` is raised
- **B.** `AttributeError` is raised
- **C.** `1`
- **D.** `None`

My answer: 

> [!success]- Answer
> **B**
>
> In `B`, `self.__v` becomes `self._B__v`, which does not exist. The attribute created by `A` is `_A__v`.

---

## Question 6

What is the output of the following code?

```python
class A:
    def __init__(self):
        self.__v = "A"

class B(A):
    def __init__(self):
        super().__init__()
        self.__v = "B"

print(sorted(B().__dict__))
```

- **A.** `['__v']`
- **B.** `['_A__v', '_B__v']`
- **C.** `['_A__v']`
- **D.** `['_B__v']`

My answer: 

> [!success]- Answer
> **B**
>
> Name mangling prevents collisions: each class gets its own name and both attributes coexist.

---

## Question 7

What is the output of the following code?

```python
class A:
    def __init__(self):
        self.__v__ = 1

print(list(A().__dict__))
```

- **A.** `['_A__v__']`
- **B.** `[]`
- **C.** `['_A__v']`
- **D.** `['__v__']`

My answer: 

> [!success]- Answer
> **D**
>
> Names that also **end** with two underscores (dunder style) are not mangled.

---

## Question 8

What is the output of the following code?

```python
class A:
    def __m(self):
        return "m"

print(hasattr(A, "__m"), hasattr(A, "_A__m"))
```

- **A.** `True False`
- **B.** `False False`
- **C.** `True True`
- **D.** `False True`

My answer: 

> [!success]- Answer
> **D**
>
> Name mangling applies to every name in the class, methods included.

---

## Question 9

What is the output of the following code?

```python
class A:
    pass

a = A()
a.__x = 1
print(list(a.__dict__))
```

- **A.** `['__x']`
- **B.** `['x']`
- **C.** `['_A__x']`
- **D.** `AttributeError` is raised

My answer: 

> [!success]- Answer
> **A**
>
> Name mangling only happens **inside** a class body. This code is at module level, so the name stays literal.

---

## Question 10

What is the output of the following code?

```python
class A:
    x = 1
    def m(self):
        pass

print("x" in A.__dict__, "m" in A.__dict__, "x" in A().__dict__)
```

- **A.** `True False False`
- **B.** `False True False`
- **C.** `True True False`
- **D.** `True True True`

My answer: 

> [!success]- Answer
> **C**
>
> The class's `__dict__` holds its variables and methods. The instance's holds only its own attributes.

---

## Question 11

What is the output of the following code?

```python
class P:
    x = 1

class H(P):
    pass

print("x" in H.__dict__, hasattr(H, "x"))
```

- **A.** `True True`
- **B.** `True False`
- **C.** `False False`
- **D.** `False True`

My answer: 

> [!success]- Answer
> **D**
>
> Inherited names do not appear in the subclass's `__dict__`, but `hasattr` does walk the hierarchy.

---

## Question 12

What is the output of the following code?

```python
class A:
    pass

a = A()
a.__dict__["z"] = 9
print(a.z)
```

- **A.** `9`
- **B.** `None`
- **C.** `KeyError` is raised
- **D.** `AttributeError` is raised

My answer: 

> [!success]- Answer
> **A**
>
> The instance's `__dict__` is the real store of its attributes. Writing to it is the same as creating the attribute.

---

## Question 13

What is the output of the following code?

```python
class A:
    pass

print(A.__name__, A.__module__)
```

- **A.** `A __main__`
- **B.** `A main`
- **C.** `__main__ A`
- **D.** `A A`

My answer: 

> [!success]- Answer
> **A**
>
> `__name__` is the class name and `__module__` the module where it was defined. When the file is run directly, that is `__main__`.

---

## Question 14

What is the result of running the following code?

```python
class A:
    pass

print(A().__name__)
```

- **A.** `A`
- **B.** `None`
- **C.** `AttributeError` is raised
- **D.** `__main__`

My answer: 

> [!success]- Answer
> **C**
>
> `__name__` is an attribute of the class, not of its instances. To get it from an object, use `type(obj).__name__`.

---

## Question 15

What is the output of the following code?

```python
class A: pass
class B: pass
class C(A, B): pass

print([c.__name__ for c in C.__bases__])
```

- **A.** `['A', 'B', 'object']`
- **B.** `['B', 'A']`
- **C.** `['C', 'A', 'B']`
- **D.** `['A', 'B']`

My answer: 

> [!success]- Answer
> **D**
>
> `__bases__` is the tuple of **direct** base classes, in declaration order. `object` does not appear because it is not a direct base of `C`.

---

## Question 16

What is the output of the following code?

```python
class A:
    pass

print(A.__bases__)
```

- **A.** `()`
- **B.** `None`
- **C.** `[<class 'object'>]`
- **D.** `(<class 'object'>,)`

My answer: 

> [!success]- Answer
> **D**
>
> Every class with no explicit bases inherits from `object`. `__bases__` is a tuple, hence the trailing comma.

---

## Question 17

What is the output of the following code?

```python
class A:
    v = 1

print(getattr(A(), "w", 0) + getattr(A, "v"))
```

- **A.** `AttributeError` is raised
- **B.** `2`
- **C.** `1`
- **D.** `0`

My answer: 

> [!success]- Answer
> **C**
>
> With three arguments, `getattr` returns the default value if the attribute does not exist.

---

## Question 18

What is the result of running the following code?

```python
class A:
    v = 1

print(getattr(A(), "w"))
```

- **A.** `0`
- **B.** `NameError` is raised
- **C.** `AttributeError` is raised
- **D.** `None`

My answer: 

> [!success]- Answer
> **C**
>
> Without a default value, `getattr` raises `AttributeError` if the attribute does not exist.

---

## Question 19

What is the output of the following code?

```python
class Calc:
    def add(self, a, b):
        return a + b
    def sub(self, a, b):
        return a - b

op = "sub"
print(getattr(Calc(), op)(5, 2))
```

- **A.** `sub`
- **B.** `7`
- **C.** `3`
- **D.** `TypeError` is raised

My answer: 

> [!success]- Answer
> **C**
>
> `getattr` with a name in a string returns the method bound to the instance, which can be called right away.

---

## Question 20

Which statement about name mangling is correct?

- **A.** It only works on methods, not on attributes
- **B.** It renames `__name` to `_Class__name` to avoid collisions with subclasses, but the attribute is still accessible
- **C.** It applies to every name that starts with one underscore
- **D.** It makes the attribute fully private and unreachable from outside the class

My answer: 

> [!success]- Answer
> **B**
>
> Python has no truly private attributes. Name mangling only prevents name clashes in inheritance.

---

## Score

| Questions | Correct |
| --- | --- |
| 1–20 | |

Target: 16 of 20 (80%). Add every missed question to your error log with one line on why you missed it.
