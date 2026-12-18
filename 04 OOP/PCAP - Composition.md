---
tags: [pcap, python, oop, composition]
exam: PCAP-31-03
section: Classes, Objects and Exceptions
---

# Composition (PCAP)

## Definition
**Composition** = an object is built by **containing other objects** as attributes. It models a **"has-a"** relationship.

- Inheritance → **"is-a"** (`class Dog(Animal)`)
- Composition → **"has-a"** (`class Car` has an `Engine`)

> Rule of thumb: *favor composition over inheritance* when the relationship is not truly "is-a".

## Basic Example
```python
class Engine:
    def __init__(self, hp):
        self.hp = hp

    def start(self):
        return "Engine started"


class Car:
    def __init__(self, brand, hp):
        self.brand = brand
        self.engine = Engine(hp)   # composition: Car HAS an Engine

    def start(self):
        return f"{self.brand}: {self.engine.start()}"


c = Car("Ford", 150)
print(c.start())        # Ford: Engine started
print(c.engine.hp)      # 150
```

## Key Points
- The contained object is stored in an **instance attribute** (`self.engine`).
- Access is done by **chaining**: `car.engine.hp`.
- The container **delegates** work to the contained object (`self.engine.start()`).
- Contained objects can be created **inside** `__init__` (strong ownership) or **passed in** as an argument (looser coupling).

```python
class Car:
    def __init__(self, engine):   # injected
        self.engine = engine
```

## Composition vs Inheritance
| | Inheritance | Composition |
|---|---|---|
| Relationship | is-a | has-a |
| Syntax | `class B(A)` | `self.a = A()` |
| Coupling | Tight | Loose |
| `isinstance(b, A)` | `True` | `False` |
| Access to A's methods | Direct (`b.method()`) | Via attribute (`b.a.method()`) |

## PCAP Traps
1. **Composition does NOT create an is-a link:**
   ```python
   isinstance(Car("Ford", 150), Engine)   # False
   ```
2. **Methods are not inherited:** `car.hp` raises `AttributeError`; you need `car.engine.hp`.
3. **Shared mutable objects:** if the same object is passed to two containers, both see the changes.
   ```python
   e = Engine(100)
   a, b = Car2(e), Car2(e)
   a.engine.hp = 200
   print(b.engine.hp)   # 200  (same object!)
   ```
4. **Private attributes (name mangling):** `self.__engine` becomes `_Car__engine`.
5. `vars(obj)` / `obj.__dict__` shows the contained object as an attribute (as a reference, not a copy).

## Mini Exercises

### Ex. 1 — What is the output?
```python
class A:
    def hi(self):
        return "A"

class B:
    def __init__(self):
        self.a = A()

print(B().a.hi())
```
**Answer:** `A`

### Ex. 2 — What is the output?
```python
class A: pass
class B:
    def __init__(self):
        self.a = A()

print(isinstance(B(), A))
```
**Answer:** `False` (has-a, not is-a)

### Ex. 3 — What is the output?
```python
class Wheel:
    def __init__(self):
        self.size = 15

class Bike:
    def __init__(self, w):
        self.wheel = w

w = Wheel()
b1, b2 = Bike(w), Bike(w)
b1.wheel.size = 20
print(b2.wheel.size)
```
**Answer:** `20` (same object shared)

### Ex. 4 — Complete the code
Make `Library` contain several `Book` objects and print their titles.
```python
class Book:
    def __init__(self, title):
        self.title = title

class Library:
    def __init__(self):
        self.books = []

    def add(self, book):
        self.books.append(book)

lib = Library()
lib.add(Book("Python"))
lib.add(Book("OOP"))
for b in lib.books:
    print(b.title)
```
**Output:** `Python` / `OOP`

## Quick Summary
- Composition = object **inside** object.
- "has-a" → attribute; "is-a" → inheritance.
- Access with `outer.inner.member`.
- `isinstance` is `False` between container and contained.
- Watch out for **shared references**.
