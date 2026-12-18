---
title: Name Mangling
tags: [python, pcap, oop, cheatsheet]
aliases: [Python Name Mangling, double underscore]
---

# Name Mangling

> [!abstract] Rule
> Inside the body of a class, any name that **starts with two underscores** (and does not end with two) is rewritten by Python as:
>
> `__name` → `_ClassName__name`
>
> Purpose: avoid **accidental** name collisions between a class and its subclasses. It is **not** real privacy.

Related: [[PCAP-31-04-cheatsheet]] (exam objective 4.2.2: inspect namespaces with `__dict__` and apply name mangling).

---

## Which names change

| Name written in class `A` | Stored as | Mangled?                               |
| ------------------------- | --------- | -------------------------------------- |
| `x`                       | `x`       | No                                     |
| `_x`                      | `_x`      | No (only a convention: "internal use") |
| `__x`                     | `_A__x`   | **Yes**                                |
| `__x__`                   | `__x__`   | No (special "dunder" names)            |

It applies to instance attributes, class variables and methods.

---

## Example

```python
class A:
    def __init__(self):
        self.x = 1
        self._y = 2
        self.__z = 3

a = A()
print(a.__dict__)    # {'x': 1, '_y': 2, '_A__z': 3}
print(a._A__z)       # 3     (works, but avoid it)
a.__z                # AttributeError
```

---

## Why it exists: subclasses don't collide

```python
class A:
    def __init__(self):
        self.__x = 1          # _A__x
    def get(self):
        return self.__x       # reads _A__x

class B(A):
    def __init__(self):
        super().__init__()
        self.__x = 2          # _B__x  (a different attribute)

b = B()
print(b.get(), sorted(b.__dict__))   # 1 ['_A__x', '_B__x']
```

> [!note]
> The prefix uses the class where the code is **written**, not the class of the object. That is why `get()` (written in `A`) reads `_A__x` even when called on a `B` object.

### Methods too

```python
class A:
    def __secret(self):
        return "A"
    def call(self):
        return self.__secret()       # self._A__secret()

class B(A):
    def __secret(self):
        return "B"                   # _B__secret, does NOT override A's

print(B().call())                    # A
```

---

## Exam traps

> [!warning] Traps
> - `hasattr(obj, "__z")` is `False`: it looks for the **literal** string `"__z"`. Use `hasattr(obj, "_A__z")`.
> - Mangling happens only **inside a class body**. Outside, the name is left alone:
>   ```python
>   a.__w = 5
>   print(a.__dict__)    # {'_A__z': 3, '__w': 5}   <- stored as "__w", not mangled
>   ```
> - `__dict__` shows the **mangled** names.
> - Names that end with two underscores (`__v__`) are never mangled.
> - It does **not** prevent access: anyone can use `obj._A__z`.

---

## Quick checklist

- [ ] Starts with `__` and does not end with `__` → mangled to `_Class__name`.
- [ ] The class name comes from where the code is written.
- [ ] Applies to attributes, class variables and methods.
- [ ] Look at `obj.__dict__` to see the real names.
- [ ] Not true privacy; it only avoids accidental collisions.

## Source
- Python Institute, [PCAP-31-04 Exam Syllabus](https://pythoninstitute.org/pcap-exam-syllabus)
- Python Tutorial, *Classes*, section "Private Variables"
