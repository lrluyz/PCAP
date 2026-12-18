---
tags: [pcap, python, generators, yield]
created: 2026-12-05
---

# Generator Functions and `yield`

Back to [[00 - PCAP Generators MOC]] · Prev: [[01 - Iterator Protocol]]

## Definition
A **generator function** is any function that contains the keyword `yield`.
Calling it **does not run the body**. It returns a **generator object**, which is an iterator (see [[01 - Iterator Protocol]]).

```python
def powers_of_2(n):
    power = 1
    for i in range(n):
        yield power
        power *= 2

g = powers_of_2(5)
print(type(g))          # <class 'generator'>
print(list(g))          # [1, 2, 4, 8, 16]
```

## `yield` vs `return`
| `return` | `yield` |
|---|---|
| Ends the function for good | **Pauses** the function and keeps its state (local variables, position) |
| Gives back one value | Gives back one value **each time `next()` is called** |
| Function runs when called | Function body runs only when `next()` asks for a value |

> [!important] Execution flow
> 1. `g = gen()`: nothing in the body runs yet
> 2. `next(g)`: the body runs until the first `yield`, then pauses
> 3. `next(g)`: execution resumes **right after** that `yield` and runs to the next one
> 4. The function ends (or reaches `return`): **`StopIteration`** is raised

```python
def demo():
    print("start")
    yield 1
    print("middle")
    yield 2
    print("end")

d = demo()          # prints nothing!
print(next(d))      # start  → 1
print(next(d))      # middle → 2
print(next(d))      # end    → StopIteration
```

## `return` inside a generator
`return` (with or without a value) simply **stops** the generator and raises `StopIteration`.
```python
def first_two(n):
    for i in range(n):
        if i == 2:
            return
        yield i

print(list(first_two(10)))   # [0, 1]
```

## Ways to consume a generator
```python
for v in gen(): ...          # for loop (stops cleanly)
list(gen())                  # build a list
next(g)                      # one value at a time
sum(gen()), max(gen())       # functions that accept iterables
x in gen()                   # membership test: consumes up to the match!
```

## Classic examples
```python
def fibonacci(n):
    p = pp = 1
    for i in range(n):
        if i in [0, 1]:
            yield 1
        else:
            n = p + pp
            pp, p = p, n
            yield n

print(list(fibonacci(8)))    # [1, 1, 2, 3, 5, 8, 13, 21]
```

```python
def evens(limit):
    for i in range(0, limit, 2):
        yield i

print([x for x in evens(10)])   # [0, 2, 4, 6, 8]
```

## Why use generators?
- **Memory**: values are produced on demand, not stored all at once
- **Lazy evaluation**: work happens only when a value is requested
- Can represent **infinite sequences**:
```python
def naturals():
    n = 0
    while True:
        yield n
        n += 1
```

> [!warning] Exam traps
> - `len(g)` → **TypeError** (generators have no length)
> - `g[0]` → **TypeError** (not subscriptable)
> - A generator can be consumed **only once**: a second `list(g)` gives `[]`
> - Each call `gen()` creates a **new, independent** generator

Next: [[03 - Generator Expressions]]
