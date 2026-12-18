
# Iterator Protocol

Back to [[00 - PCAP Generators MOC]]

## Key terms
| Term                | Meaning                                                                         | Example                                 |
| ------------------- | ------------------------------------------------------------------------------- | --------------------------------------- |
| **Iterable**        | An object you can loop over; it has `__iter__()`                                | `list`, `str`, `tuple`, `dict`, `range` |
| **Iterator**        | An object that returns the next value; it has `__iter__()` **and** `__next__()` | `iter([1, 2])`, a generator             |
| **`StopIteration`** | Exception raised by `__next__()` when no values are left                        | —                                       |

> [!important] The protocol
> An iterator must implement **two** methods:
> - `__iter__(self)` → returns the iterator itself (`return self`)
> - `__next__(self)` → returns the next value, or raises `StopIteration` when finished

## Built-ins
- `iter(obj)` calls `obj.__iter__()`
- `next(it)` calls `it.__next__()`

```python
nums = [10, 20]
it = iter(nums)
print(next(it))   # 10
print(next(it))   # 20
print(next(it))   # StopIteration
```

## What a `for` loop really does
```python
for x in [1, 2, 3]:
    print(x)
```
is roughly:
```python
it = iter([1, 2, 3])
while True:
    try:
        x = next(it)
    except StopIteration:
        break          # for handles StopIteration silently
    print(x)
```

## Class-based iterator (classic PCAP example)
```python
class Fib:
    def __init__(self, nn):
        self.__n = nn
        self.__i = 0
        self.__p1 = self.__p2 = 1

    def __iter__(self):
        return self

    def __next__(self):
        self.__i += 1
        if self.__i > self.__n:
            raise StopIteration
        if self.__i in [1, 2]:
            return 1
        ret = self.__p1 + self.__p2
        self.__p1, self.__p2 = self.__p2, ret
        return ret

for i in Fib(10):
    print(i, end=" ")   # 1 1 2 3 5 8 13 21 34 55
```

> [!warning] Exam notes
> - A **list is iterable but NOT an iterator**: `next([1, 2])` → `TypeError`
> - `range()` is **not** a generator: it is a lazy, *reusable* sequence. `len(range(5))` works, and you can loop over it many times.
> - An iterator is **single-use**: after `StopIteration` it stays exhausted.

Next: [[02 - Generator Functions and yield]]
