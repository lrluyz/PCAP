---
tags: [pcap, python, generators, cheatsheet]
created: 2026-12-05
---

# Exam Traps Cheat Sheet: Generators

Back to [[00 - PCAP Generators MOC]]

| # | Code | Result | Why |
|---|---|---|---|
| 1 | `g = gen()` | Nothing runs | The body starts only at the first `next()` |
| 2 | `list(g); list(g)` | `[...]`, then `[]` | Generators are single-use |
| 3 | `len(g)` | `TypeError` | Generators have no length |
| 4 | `g[0]` | `TypeError` | Not subscriptable |
| 5 | `type((x for x in "ab"))` | `<class 'generator'>` | Not a tuple! |
| 6 | `next(g)` when exhausted | `StopIteration` | `for` hides it; `next()` doesn't |
| 7 | `next([1, 2])` | `TypeError` | A list is iterable, not an iterator |
| 8 | `return` inside a generator | Stops it (`StopIteration`) | No value reaches `list()`/`for` |
| 9 | `3 in g` then `next(g)` | `True`, then the item **after** 3 | `in` consumes up to the match |
| 10 | `map(...)`, `filter(...)` | Lazy iterator objects | Wrap in `list()` to see the values |
| 11 | `range(5)` | Not a generator | Reusable, has `len()`, supports indexing |
| 12 | `sum(x for x in r)` | Valid | Parentheses optional when it's the only argument |
| 13 | `[x for x in d if c else y]` | `SyntaxError` | `if/else` must go **before** `for` |
| 14 | `gen()` called twice | Two independent generators | Each call starts fresh |

> [!tip] How to trace a generator question
> 1. Mark where each `next()` / loop step happens.
> 2. Run the body **only** up to the next `yield`.
> 3. Write down each `print()` **in the order it really executes**: prints outside the generator may come *before* prints inside it.
> 4. Ask yourself: has it already been consumed?

Next: [[06 - Practice Questions]]
