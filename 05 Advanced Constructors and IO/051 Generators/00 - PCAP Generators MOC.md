
# PCAP – Generators (Map of Content)

> [!abstract] What the exam expects
> - Know the **iterator protocol**: `__iter__()`, `__next__()`, `StopIteration`
> - Write and trace **generator functions** with `yield`
> - Tell **list comprehensions** `[...]` from **generator expressions** `(...)`
> - Predict output when a generator is **exhausted**, **partially consumed**, or **never started**
> - Use `lambda`, `map()`, `filter()` (they return lazy iterators too)

## Notes
1. [[01 - Iterator Protocol]]: the foundation; how `for` really works
2. [[02 - Generator Functions and yield]]: the "lazy function"
3. [[03 - Generator Expressions]]: one-line generators, compared with list comprehensions
4. [[04 - map, filter and lambda]]: related lazy iterators
5. [[05 - Exam Traps Cheat Sheet]]: the tricky stuff, summarized
6. [[06 - Practice Questions]]: exam-style questions with hidden answers

## One-sentence summary
> [!tip] Remember
> A **generator** is an **iterator** you build with a function that uses `yield`. It produces values **one at a time, on demand**, remembers where it stopped, and can be consumed **only once**.

## Mental model
```
iterable ──iter()──▶ iterator ──next()──▶ value, value, value … StopIteration
                        ▲
generator function ─────┘  (calling it returns a generator = an iterator)
```
