---
tags: [pcap, python, generators, comprehensions]
created: 2026-12-05
---

# Generator Expressions

Back to [[00 - PCAP Generators MOC]] · Prev: [[02 - Generator Functions and yield]]

## Syntax
Same as a list comprehension, but with **parentheses** instead of square brackets.

```python
lst = [x ** 2 for x in range(5)]     # list comprehension → list
gen = (x ** 2 for x in range(5))     # generator expression → generator

print(lst)    # [0, 1, 4, 9, 16]
print(gen)    # <generator object <genexpr> at 0x...>
print(list(gen))  # [0, 1, 4, 9, 16]
```

## Comparison
| | List comprehension `[...]` | Generator expression `(...)` |
|---|---|---|
| Result type | `list` | `generator` |
| Evaluation | **Eager**: everything is computed right away | **Lazy**: computed on demand |
| Memory | Stores all elements | Stores one element at a time |
| `len()` / indexing | ✅ | ❌ TypeError |
| Reusable | ✅ many times | ❌ only once |

> [!danger] There is no "tuple comprehension"
> `(x for x in range(3))` is a **generator**, **not** a tuple.
> To get a tuple, use `tuple(x for x in range(3))` → `(0, 1, 2)`.

## With a condition (filter)
```python
odd = (x for x in range(10) if x % 2 != 0)
print(list(odd))   # [1, 3, 5, 7, 9]
```

## With a conditional expression (transform)
`if ... else` goes **before** the `for`:
```python
bits = [1 if x % 2 == 0 else 0 for x in range(6)]
print(bits)        # [1, 0, 1, 0, 1, 0]
```

> [!tip] Position matters
> - `[x for x in data if cond]`: **filters** items (no `else` allowed here)
> - `[a if cond else b for x in data]`: **transforms** every item

## Parentheses can be dropped
When the generator expression is the **only argument** of a function call:
```python
print(sum(x * x for x in range(4)))   # 14
print(max(len(w) for w in ["a", "abc", "ab"]))  # 3
```

## Nested comprehensions
```python
pairs = [(i, j) for i in range(2) for j in range(2)]
# [(0, 0), (0, 1), (1, 0), (1, 1)]

matrix = [[i * j for j in range(3)] for i in range(3)]
# [[0, 0, 0], [0, 1, 2], [0, 2, 4]]
```

Next: [[04 - map, filter and lambda]]
