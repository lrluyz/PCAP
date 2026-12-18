---
tags: [pcap, python, generators, practice]
created: 2026-12-05
---

# Practice Questions: Generators

Back to [[00 - PCAP Generators MOC]] · Review: [[05 - Exam Traps Cheat Sheet]]

> Click an answer to reveal it. Try to predict the output first!

> [!question] Q1: What is the output?
> ```python
> def gen():
>     for i in range(3):
>         yield i * 2
> g = gen()
> print(next(g), next(g))
> ```
> > [!success]- Answer
> > `0 2`

> [!question] Q2: What is the output?
> ```python
> g = (x for x in range(4))
> print(list(g))
> print(list(g))
> ```
> > [!success]- Answer
> > ```
> > [0, 1, 2, 3]
> > []
> > ```
> > The generator is exhausted after the first `list()`.

> [!question] Q3: What is the output?
> ```python
> t = (x for x in range(3))
> print(type(t))
> ```
> > [!success]- Answer
> > `<class 'generator'>`: there is no tuple comprehension.

> [!question] Q4: What happens?
> ```python
> print(len((x for x in range(3))))
> ```
> > [!success]- Answer
> > `TypeError`: generators have no `len()`.

> [!question] Q5: What is the output?
> ```python
> def f(n):
>     for i in range(n):
>         yield i
>         if i == 1:
>             return
> print(list(f(5)))
> ```
> > [!success]- Answer
> > `[0, 1]`: `return` stops the generator after yielding 1.

> [!question] Q6: What is the output (in order)?
> ```python
> def g():
>     print("A")
>     yield 1
>     print("B")
>     yield 2
> x = g()
> print("C")
> print(next(x))
> ```
> > [!success]- Answer
> > ```
> > C
> > A
> > 1
> > ```
> > Calling `g()` runs nothing. `"B"` is never printed because `next()` is called only once.

> [!question] Q7: What is the output?
> ```python
> print(sum(x for x in range(5) if x % 2))
> ```
> > [!success]- Answer
> > `4` (1 + 3). `x % 2` is truthy for odd numbers.

> [!question] Q8: What happens?
> ```python
> it = iter([1, 2])
> next(it)
> next(it)
> next(it)
> ```
> > [!success]- Answer
> > `StopIteration` is raised on the third `next()`.

> [!question] Q9: What is the output?
> ```python
> g = (i for i in range(5))
> print(3 in g)
> print(next(g))
> ```
> > [!success]- Answer
> > ```
> > True
> > 4
> > ```
> > `in` consumed 0, 1, 2, 3, so the next value is 4.

> [!question] Q10: What is the output?
> ```python
> r = list(map(lambda x: x * 2, filter(lambda x: x > 1, [1, 2, 3])))
> print(r)
> ```
> > [!success]- Answer
> > `[4, 6]`

> [!question] Q11: Which line raises an error?
> ```python
> a = [x for x in range(3)]          # line 1
> b = (x for x in range(3))          # line 2
> print(a[1])                        # line 3
> print(b[1])                        # line 4
> ```
> > [!success]- Answer
> > **Line 4**: `TypeError: 'generator' object is not subscriptable`.

> [!question] Q12: What is the output?
> ```python
> def countdown(n):
>     while n > 0:
>         yield n
>         n -= 1
> for v in countdown(3):
>     print(v, end=" ")
> ```
> > [!success]- Answer
> > `3 2 1 `

> [!question] Q13: What is the output?
> ```python
> m = map(lambda x: x + 1, [1, 2])
> print(list(m), list(m))
> ```
> > [!success]- Answer
> > `[2, 3] []`: `map` objects are single-use iterators.

> [!question] Q14: What is the output?
> ```python
> print([1 if x > 1 else 0 for x in range(4)])
> ```
> > [!success]- Answer
> > `[0, 0, 1, 1]`

> [!question] Q15: Which of these is a valid iterator class? (it needs which two methods?)
> > [!success]- Answer
> > It needs `__iter__()` (returning `self`) and `__next__()` (returning the next value or raising `StopIteration`).
