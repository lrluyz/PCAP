---
tags: [pcap, python, lambda, map, filter]
created: 2026-12-05
---

# `map()`, `filter()` and `lambda`

Back to [[00 - PCAP Generators MOC]] · Prev: [[03 - Generator Expressions]]

They belong to the same PCAP module because `map()` and `filter()` return **lazy iterators**, just like generators.

## `lambda`
An anonymous, one-expression function.
```python
sqr = lambda x: x * x
print(sqr(4))              # 16

add = lambda a, b: a + b
print(add(2, 3))           # 5

nothing = lambda: None      # no parameters is allowed
```
> [!note] Rules
> - Only **one expression**, no statements (`return`, `if` blocks, loops)
> - The value of the expression is returned automatically

## `map(function, iterable, ...)`
Applies the function to **every** element.
```python
nums = [1, 2, 3]
m = map(lambda x: x * 10, nums)
print(m)          # <map object at 0x...>
print(list(m))    # [10, 20, 30]
print(list(m))    # []  ← exhausted, like a generator!
```
With several iterables (stops at the shortest):
```python
print(list(map(lambda a, b: a + b, [1, 2, 3], [10, 20])))  # [11, 22]
```

## `filter(function, iterable)`
Keeps the elements for which the function returns a **truthy** value.
```python
print(list(filter(lambda x: x % 2 == 0, range(7))))   # [0, 2, 4, 6]
```

## Combined
```python
data = [1, 2, 3, 4]
result = list(map(lambda x: x ** 2, filter(lambda x: x > 2, data)))
print(result)    # [9, 16]
```

## Equivalent generator expressions
| `map` / `filter` | Generator expression |
|---|---|
| `map(lambda x: x*2, d)` | `(x*2 for x in d)` |
| `filter(lambda x: x>0, d)` | `(x for x in d if x>0)` |

## Closures (often asked alongside generators)
An inner function that **remembers** variables from the enclosing scope, even after the outer function has finished.
```python
def make_multiplier(n):
    def inner(x):
        return x * n
    return inner

triple = make_multiplier(3)
print(triple(5))   # 15
```

Next: [[05 - Exam Traps Cheat Sheet]]
