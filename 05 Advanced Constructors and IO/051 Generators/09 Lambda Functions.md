
# Lambda Functions (PCAP)

> [!summary] TL;DR
> A `lambda` is an **anonymous function made of one expression**. Its value is returned automatically. It is a normal function object (`type` is `function`), it just has no name (`__name__ == '<lambda>'`) and can't contain statements.

## 1. Syntax

```python
lambda parameters: expression
```

```python
square = lambda x: x ** 2        # same as: def square(x): return x ** 2
square(4)                         # 16

no_args = lambda: "hi"            # zero parameters is fine
no_args()                         # 'hi'

(lambda x, y: x + y)(2, 3)        # 5  -> called immediately (IIFE)
```

Everything a `def` parameter list accepts, a lambda accepts too (except annotations):

```python
h = lambda a, b=1, *c: (a, b, c)
h(5)            # (5, 1, ())
h(5, 6, 7, 8)   # (5, 6, (7, 8))

(lambda *args: sum(args))(1, 2, 3)   # 6
(lambda **kw: kw)(a=1)               # {'a': 1}
```

## 2. Rules and limits

| Allowed ✅ | Not allowed ❌ (SyntaxError) |
|---|---|
| Any **expression**: arithmetic, calls, comparisons | `return` → `lambda x: return x` |
| Conditional expression `a if cond else b` | Assignment → `lambda x: x = 1` |
| Default values, `*args`, `**kwargs` | `pass`, `if` statement, `for`, `while`, `try`, `raise` |
| Calling functions, even `print()` (returns `None`) | Type annotations → `lambda x: int: x` |
| Walrus `:=` inside parentheses (3.8+) | Parenthesized params → `lambda (x): x` |
| Nested lambdas | Multiple lines / multiple expressions |

> [!warning] Key points that show up on the exam
> - The body is **exactly one expression**, and its value **is** the return value. No `return` keyword.
> - A lambda with `print()` inside returns `None`: `(lambda x: print(x))("hi")` prints `hi`, evaluates to `None`.
> - `lambda` is a keyword; you can't name a variable `lambda`.
> - Assigning a lambda to a name (`f = lambda ...`) works fine, but PEP 8 prefers `def` for that. The exam only cares that it works.

**Conditional logic** goes through the ternary operator (can be chained):

```python
sign = lambda x: 'pos' if x > 0 else 'zero' if x == 0 else 'neg'
sign(0)                                  # 'zero'
bigger = lambda x, y: x if x > y else y
bigger(2, 7)                             # 7
```

## 3. Lambdas with built-ins

### `map(function, iterable, ...)`

```python
list(map(lambda x: x * 2, [1, 2, 3]))                # [2, 4, 6]
list(map(lambda a, b: a + b, [1, 2, 3], [10, 20]))   # [11, 22]  -> stops at the SHORTEST
```

> [!danger] `map` returns an iterator, not a list
> ```python
> m = map(lambda x: x + 1, [1, 2])
> print(m)              # <map object at 0x...>
> list(m)               # [2, 3]
> list(m)               # []   <- already consumed!
> ```
> The same applies to `filter`.

### `filter(function, iterable)`

Keeps items where the function returns a **truthy** value.

```python
list(filter(lambda x: x % 2, range(6)))         # [1, 3, 5]
list(filter(lambda s: s.isupper(), "PyCAP"))     # ['P', 'C', 'A', 'P']
list(filter(None, [0, 1, '', None, 'a', []]))   # [1, 'a']  -> None = keep truthy
```

Combining both (and the list comprehension equivalent):

```python
list(map(lambda x: x ** 2, filter(lambda x: x % 2, range(6))))  # [1, 9, 25]
[x ** 2 for x in range(6) if x % 2]                              # [1, 9, 25]
```

### `sorted()`, `list.sort()`, `max()`, `min()` with `key=`

The `key` function is applied to each element; elements are ordered by the result.

```python
sorted(['bb', 'a', 'ccc'], key=lambda s: -len(s))       # ['ccc', 'bb', 'a']
sorted([3, 1, 2], key=lambda v: v * -1)                 # [3, 2, 1]
max(['apple', 'Fig', 'banana'], key=lambda s: s.lower())  # 'Fig'

data = {'b': 2, 'a': 3, 'c': 1}
sorted(data.items(), key=lambda kv: kv[1])     # [('c', 1), ('b', 2), ('a', 3)]
sorted(data, key=lambda k: data[k], reverse=True)  # ['a', 'b', 'c']

pts = [(1, 'b'), (0, 'a'), (1, 'a')]
sorted(pts, key=lambda p: (p[0], p[1]))        # [(0, 'a'), (1, 'a'), (1, 'b')]
```

> [!tip] `sorted()` returns a **new list**; `list.sort()` sorts **in place** and returns `None`. Sorting is **stable**.

### `functools.reduce(function, iterable[, initial])`

Not a built-in in Python 3: it must be imported.

```python
from functools import reduce

reduce(lambda a, b: a * b, [1, 2, 3, 4])      # 24  -> ((1*2)*3)*4
reduce(lambda acc, ch: ch + acc, "abc", "")   # 'cba'
reduce(lambda a, b: a + b, [], 0)             # 0
reduce(lambda a, b: a + b, [])                # TypeError: empty iterable with no initial value
```

## 4. Closures

A lambda can capture variables from the enclosing function. Each call to the outer function creates a new closure.

```python
def make_multiplier(n):
    return lambda x: x * n

double = make_multiplier(2)
triple = make_multiplier(3)
double(triple(2))     # 12
```

> [!note] Lambdas can **read** enclosing variables but can't rebind them (no `nonlocal`, no assignment). For a counter that changes state, use a nested `def` with `nonlocal`.

## 5. Late binding: the #1 trick

Variables in a lambda body are looked up **when the lambda is called**, not when it is created.

```python
fs = [lambda: i for i in range(3)]
[f() for f in fs]        # [2, 2, 2]   <- all see the final i
```

**Fix:** freeze the current value with a **default argument** (defaults are evaluated once, at definition time):

```python
fs = [lambda i=i: i for i in range(3)]
[f() for f in fs]        # [0, 1, 2]
```

Same idea with globals:

```python
g = lambda: x
x = 5
g()                      # 5  -> x didn't exist when g was created, but exists when called
```

## 6. Common PCAP trick questions

| Code | Output / result | Why |
|---|---|---|
| `f = lambda x, y=2: x ** y; print(f(3))` | `9` | default `y=2` |
| `print((lambda: None)())` | `None` | returns the expression's value |
| `print((lambda x: print(x))("hi"))` | `hi` then `None` | `print()` returns `None` |
| `print(type(lambda: 0) is type(len))` | `False` | `len` is `builtin_function_or_method`; a lambda is `function` |
| `print((lambda: 0).__name__)` | `<lambda>` | anonymous |
| `print(list(map(lambda a, b: a + b, [1,2,3], [10,20])))` | `[11, 22]` | shortest iterable wins |
| `m = map(str, [1]); list(m); print(list(m))` | `[]` | iterator exhausted |
| `lambda x: return x` | `SyntaxError` | statements not allowed |
| `[f() for f in [lambda: i for i in range(3)]]` | `[2, 2, 2]` | late binding |
| `reduce(lambda a, b: a + b, [])` | `TypeError` | no initial value |
| `print(list(filter(None, [0, '', 'x', 3])))` | `['x', 3]` | `None` keeps truthy items |

## 7. Lambda vs `def`

| | `lambda` | `def` |
|---|---|---|
| Name | anonymous (`<lambda>`) | has a name |
| Body | one expression | any statements |
| Return | implicit | explicit `return` (else `None`) |
| Docstring / annotations | no | yes |
| Type | `function` | `function` |
| Best use | short throwaway functions passed as args (`key=`, `map`, `filter`) | everything else |

---

## 8. Quiz

> [!question]- Q1. What is printed?
> ```python
> f = lambda a, b=3: a * b
> print(f(2), f(2, 5))
> ```
> > [!success]- Answer
> > `6 10`

> [!question]- Q2. What is printed?
> ```python
> nums = [1, 2, 3, 4, 5, 6]
> print(list(filter(lambda n: n % 3 == 0, nums)))
> ```
> > [!success]- Answer
> > `[3, 6]`

> [!question]- Q3. Which of these is a valid lambda?
> A. `lambda x: return x + 1`
> B. `lambda x: x += 1`
> C. `lambda x: x + 1 if x else 0`
> D. `lambda x: int: x + 1`
> > [!success]- Answer
> > **C**. A uses `return`, B is an assignment, D is an annotation: all `SyntaxError`.

> [!question]- Q4. What is printed?
> ```python
> funcs = [lambda x: x * i for i in range(1, 4)]
> print(funcs[0](10))
> ```
> > [!success]- Answer
> > `30`. Late binding: when called, `i` is `3` for every lambda. Fix with `lambda x, i=i: x * i` → `10`.

> [!question]- Q5. What is printed?
> ```python
> words = ['kiwi', 'fig', 'banana']
> print(sorted(words, key=lambda w: len(w))[0])
> ```
> > [!success]- Answer
> > `fig`

> [!question]- Q6. What is printed?
> ```python
> m = map(lambda x: x * x, [1, 2, 3])
> print(sum(m), sum(m))
> ```
> > [!success]- Answer
> > `14 0`. The first `sum()` consumes the iterator.

> [!question]- Q7. What is printed?
> ```python
> def outer(n):
>     return lambda m: n + m
> add5 = outer(5)
> print(add5(outer(1)(1)))
> ```
> > [!success]- Answer
> > `7`. `outer(1)(1)` is `2`, then `5 + 2`.

> [!question]- Q8. What is the result?
> ```python
> from functools import reduce
> print(reduce(lambda a, b: a if a > b else b, [4, 9, 2]))
> ```
> > [!success]- Answer
> > `9`. It's a hand-made `max()`.

> [!question]- Q9. What is printed?
> ```python
> print((lambda: 'a' * 3)())
> ```
> > [!success]- Answer
> > `aaa`

> [!question]- Q10. What is printed?
> ```python
> f = lambda x: print(x * 2)
> r = f(4)
> print(r)
> ```
> > [!success]- Answer
> > `8` then `None`.

---

**Related:** [[Functions]] · [[Closures]] · [[Iterators and Generators]] · [[List Comprehensions]]
