---
title: PCAP-31-04 Cheatsheet
tags: [python, pcap, certification, cheatsheet]
aliases: [PCAP, PCAP Study Notes]
source: https://pythoninstitute.org/pcap-exam-syllabus
syllabus-revised: 2026-11-02
---

# PCAP-31-04: Modules, Names and Concepts to Know

> [!warning] Check the exam version before booking
> The official syllabus page lists **PCAP-31-04** (blueprint 1.5, revised Nov 2, 2026). Python Institute's certification page and third-party sources disagree on when 31-03 retires and 31-04 starts. Confirm which code your voucher is for. This note covers **31-04**.

## Exam facts

| Item | Value |
|---|---|
| Questions | 42 |
| Duration | 65 min |
| Passing score | 72% |
| Validity | 5 years |
| Focus | Code analysis: *"what does this code print / raise?"* |

## Weights

| #   | Section                             | Questions | Weight    |
| --- | ----------------------------------- | --------- | --------- |
| 1   | [[#1. Modules and Packages]]        | 5         | 12%       |
| 2   | [[#2. Exceptions]]                  | 5         | 12%       |
| 3   | [[#3. Strings]]                     | 4         | 9.5%      |
| 4   | [[#4. Object-Oriented Programming]] | 12        | **28.5%** |
| 5   | [[#5. Advanced Constructs and I/O]] | 10        | **24%**   |
| 6   | [[#6. Testing, Collaboration, AI]]  | 6         | 14%       |

> [!tip] Priority
> OOP + Advanced Constructs/I/O = **52.5%** of the exam. Start there.

---

## 1. Modules and Packages

### Names to know

| Name | What to know |
|---|---|
| `import m` / `from m import x` | Loads the module / only the selected name |
| `import m as a`, `from m import x as a` | Aliases; the original name is **not** bound with `as` on `import m as a` |
| `from m import *` | Wildcard: pollutes namespace, causes name collisions |
| `dir(obj)` | Lists names (attributes, functions, classes) of a module or object |
| `sys.path` | List of directories searched on import; can be modified at runtime |
| `__name__` | `"__main__"` when run directly, module name when imported |
| `if __name__ == "__main__":` | Runs code only when the file is executed directly |
| `__pycache__` | Folder with compiled bytecode (`.pyc`) |
| `__init__.py` | Marks and initializes a package directory |
| `pip`, `python -m pip` | Install, list, remove external packages (from PyPI) |
| `requirements.txt` | Pinned dependencies for reproducible environments |

### Import search order (simplified)
1. Current directory / script directory
2. Standard library
3. Installed packages (site-packages)
4. Other configured paths in `sys.path`

### pip commands
```bash
pip install requests
pip list
pip uninstall requests
python -m pip install requests
pip freeze > requirements.txt        # record dependencies
pip install -r requirements.txt      # reproduce environment
```

### Package structure
```text
mypkg/
├── __init__.py
├── utils.py
└── sub/
    ├── __init__.py
    └── tools.py
```
```python
import mypkg.sub.tools            # fully qualified name
from mypkg.sub import tools
mypkg.sub.tools.run()
```

> [!warning] Traps
> - Same name imported from two modules: the **last import wins** (collision).
> - `ModuleNotFoundError`: wrong name, wrong package structure, or path not in `sys.path`.
> - Circular imports: A imports B and B imports A.

---

## 2. Exceptions

See also [[Exceptions]].

### Names to know

| Name | What to know |
|---|---|
| `try / except / else / finally` | `else` runs if **no** exception; `finally` **always** runs |
| `except (A, B) as e:` | Tuple handles several types in one branch; `e` is the exception object |
| `e.args` | Tuple with the arguments passed to the exception |
| `raise X("msg")` | Raise explicitly |
| `raise` (bare) | Re-raise the **current** exception (inside `except`) |
| `BaseException` | Root of all exceptions |
| `Exception` | Parent of nearly all regular errors |
| `SystemExit`, `KeyboardInterrupt` | Inherit from `BaseException`, **not** `Exception` |

### Order matters: specific before general
```python
try:
    int("x")
except Exception:        # catches it first
    print("general")
except ValueError:       # never reached
    print("specific")
```

### Hierarchy pieces you should recognize
```text
BaseException
├── SystemExit
├── KeyboardInterrupt
└── Exception
    ├── ArithmeticError ── ZeroDivisionError
    ├── LookupError ────── KeyError, IndexError
    ├── OSError ────────── FileNotFoundError, PermissionError
    ├── ValueError
    ├── TypeError
    ├── AttributeError
    ├── NameError
    └── ImportError ────── ModuleNotFoundError
```
> [!note]
> The syllabus says "selected subclasses". The ones above are the ones most likely to appear in code-tracing questions.

### Flow tracing
```python
def f():
    try:
        return "try"
    finally:
        print("finally")     # still runs before returning

print(f())   # finally / try
```

### Raise vs bare raise
```python
try:
    1 / 0
except ZeroDivisionError as e:
    raise          # re-raises the current exception, same traceback
    # raise e      # raises the captured object explicitly
```

### Propagation
An unhandled exception moves **up the call stack** (inner function → caller → ... → interpreter) until some `except` catches it.

### Custom exceptions
```python
class AppError(Exception):
    pass

class InvalidAgeError(AppError):
    def __init__(self, age):
        super().__init__(f"Invalid age: {age}")
        self.age = age

try:
    raise InvalidAgeError(-5)
except AppError as e:        # parent class catches child
    print(e.args)            # ('Invalid age: -5',)
```

---

## 3. Strings

### Names to know

| Name | What to know |
|---|---|
| `ord(c)` / `chr(n)` | Character ↔ Unicode code point |
| `str` vs `bytes` | Text vs binary data; not interchangeable |
| ASCII / Unicode / UTF-8 | ASCII = 128 chars; Unicode = code points; UTF-8 = **variable** 1 to 4 bytes per code point |
| Immutability | String methods return **new** strings; the original is unchanged |
| `==`, `<`, `>` | Compared by code point, so `"A" < "a"` is `True` |
| `sorted(s)` | Returns a **list** of characters, not a string |

### Validation methods
| Method | `True` when |
|---|---|
| `isalpha()` | All letters |
| `isdigit()` | All digits |
| `isalnum()` | All letters or digits |
| `isspace()` | Only whitespace |
| `islower()` / `isupper()` | Cased letters are all lower / upper |

> [!warning] Trap
> `isdecimal()`, `isdigit()` and `isnumeric()` are **not** equivalent (e.g. `"²".isdigit()` is `True`, `"²".isdecimal()` is `False`).

### Search methods
| Method | If not found |
|---|---|
| `find()`, `rfind()` | Returns `-1` |
| `index()`, `rindex()` | Raises `ValueError` |
| `count(sub)` | Returns `0` |
| `startswith()`, `endswith()` | Return `False` |

```python
s = "banana"
s.find("an")          # 1
s.rfind("an")         # 3
s.find("an", 2)       # 3   (start argument)
s.index("x")          # ValueError
s.count("a")          # 3
sorted("cab")         # ['a', 'b', 'c']
```

---

## 4. Object-Oriented Programming

### Names to know

| Name | What to know |
|---|---|
| `class`, `self` | `self` = instance, first parameter of instance methods |
| `__init__(self, ...)` | Initializer; assigns instance attributes |
| `__str__(self)` | Human-readable string; used by `print()` / `str()` |
| `super()` | Access the parent; `super().__init__(...)` |
| `__dict__` | Namespace (dict) of a class or instance |
| `__name__` | Name of a class, function or module |
| `__module__` | Module where the class was defined |
| `__bases__` | Tuple of **direct** base classes |
| `__mro__` / `Class.mro()` | Method Resolution Order |
| `hasattr(obj, "name")` | `True` if attribute exists |
| `getattr(obj, "name")` | Gets attribute by string name |
| `isinstance(obj, Cls)` | `True` for the class **and its subclasses** |
| `is` / `is not` | Identity (same object); `==` is value equality |

### Four pillars
| Pillar | Meaning |
|---|---|
| Abstraction | Hide unnecessary implementation details |
| Encapsulation | Bundle and protect data with behavior |
| Inheritance | Specialize and reuse code |
| Polymorphism | Same call, different implementations |

### Class vs instance variables
```python
class Dog:
    species = "canine"            # class variable (shared)

    def __init__(self, name):
        self.name = name          # instance variable

a, b = Dog("Rex"), Dog("Max")
Dog.species = "wolf"              # affects all instances
a.species = "mutt"                # creates an instance attribute that HIDES the class one
print(b.species)                  # wolf
print(a.__dict__)                 # {'name': 'Rex', 'species': 'mutt'}
```

### Name mangling
```python
class A:
    def __init__(self):
        self.__secret = 1

a = A()
a.__secret                # AttributeError
a._A__secret              # 1   (mangled, NOT truly private)
```

### Inheritance and `super()`
```python
class Animal:
    def __init__(self, name):
        self.name = name
    def speak(self):
        return "..."

class Cat(Animal):
    def __init__(self, name, color):
        super().__init__(name)
        self.color = color
    def speak(self):               # override
        return "Meow"
```

### Multiple inheritance and MRO (diamond)
```python
class A:
    def hi(self): print("A")
class B(A):
    def hi(self): print("B")
class C(A):
    def hi(self): print("C")
class D(B, C):
    pass

D().hi()               # B
print(D.__mro__)       # D, B, C, A, object
```
> [!note]
> MRO goes left to right through the bases, and each class appears **once**, with a parent always after its children.

### Initialization best practices
- Use keyword arguments and defaults.
- Validate inside `__init__` and `raise` appropriate exceptions.
- Never use a mutable default value:

```python
def __init__(self, items=[]):      # BAD: shared between all instances
    self.items = items

def __init__(self, items=None):    # GOOD
    self.items = [] if items is None else items
```

> [!warning] Traps
> - Instance method called without `self` in the signature raises `TypeError`.
> - `isinstance(Cat(), Animal)` is `True`; `type(obj) == Animal` is not the same check.
> - `is` compares identity, so two equal lists are `==` but not `is`.

---

## 5. Advanced Constructs and I/O

### Comprehensions
```python
[x * 2 for x in range(5)]                    # list
{x for x in "hello"}                         # set
{k: v for k, v in zip("ab", [1, 2])}         # dict
[x for x in range(10) if x % 2 == 0]         # filter
["even" if x % 2 == 0 else "odd" for x in range(3)]   # conditional expression

# Nested: loops read left to right, same order as nested for-loops
[(i, j) for i in range(2) for j in range(2)] # [(0,0),(0,1),(1,0),(1,1)]
[x for row in [[1, 2], [3]] for x in row]    # flatten: [1, 2, 3]
[*[1, 2], *[3]]                              # flatten with unpacking: [1, 2, 3]
```

### `match-case`
```python
match command:
    case "start":
        ...
    case "stop":
        ...
    case _:                # default
        ...
```
Compares a value against patterns; more than a chain of `==` checks like `if-elif-else`.

### Loop `else`
```python
for n in [1, 2, 3]:
    if n == 5:
        break
else:
    print("no break")      # runs only if the loop did NOT break
```
Same for `while-else`.

### Lambda, `map`, `filter`
```python
sq = lambda x: x * x                 # single expression, implicit return
list(map(sq, [1, 2, 3]))             # [1, 4, 9]
list(filter(lambda x: x > 1, [1, 2, 3]))   # [2, 3]
```
> [!warning] Trap
> In Python 3, `map()` and `filter()` return **iterators**. Wrap them with `list()` to see values, and they are consumed after one pass.

### Closures
```python
def multiplier(n):
    def inner(x):
        return x * n        # remembers n from the enclosing scope
    return inner

double = multiplier(2)
double(5)                   # 10
```

### I/O terminology
| Term | Meaning |
|---|---|
| Stream | Flow of data |
| File handle | Object returned by `open()` |
| `sys.stdin` / `sys.stdout` / `sys.stderr` | Standard input / output / error streams |

### File modes
| Mode | Meaning |
|---|---|
| `r` | Read (default); error if missing |
| `w` | Write; **truncates** existing file |
| `a` | Append to the end |
| `x` | Create exclusively; error if it exists |
| `+` | Read and write |
| `t` / `b` | Text (default) / binary |

### Read and write
```python
with open("data.txt", "w") as f:        # `with` closes the file automatically
    f.write("line1\nline2\n")

with open("data.txt") as f:
    f.read()          # whole content as str
    # f.readline()    # one line
    # f.readlines()   # list of lines
```
Common errors: `FileNotFoundError`, `PermissionError`, `IsADirectoryError`, `FileExistsError` (mode `x`).

### `bytearray`
```python
b = bytearray(b"abc")      # mutable binary buffer
b[0] = 65                  # bytearray(b'Abc')
```

### `pathlib`
```python
from pathlib import Path

p = Path("docs") / "notes.txt"      # combine paths with /
p.is_absolute()                     # False (relative); True for absolute paths

p.write_text("hello")               # write text
p.read_text()                       # read text
p.write_bytes(b"\x00\x01")          # write binary
p.read_bytes()                      # read binary

for item in Path(".").iterdir():    # iterate directory contents
    print(item)
```

---

## 6. Testing, Collaboration, AI

### Testing and debugging
| Concept | Know this |
|---|---|
| Unit test | Tests one small unit (function/class) |
| Test case / suite | One scenario / a group of cases |
| Expected vs actual | The comparison a test makes |
| Test inputs | Typical, **boundary** and **invalid** values |
| `assert cond` | Raises `AssertionError` if `cond` is false |
| Isolation | One test checks one specific behavior |
| Regression | Old behavior breaks after a change, so rerun tests |

```python
assert add(2, 3) == 5, "add() is broken"
```

| Error type | When it appears |
|---|---|
| Syntax error | Before running (parser) |
| Runtime error | During execution (exception) |
| Logic error | Runs fine but gives the wrong result |

**Reading a traceback:** read the **last line** first (exception type and message), then go up the stack to find the location.

### Collaboration
| Term | Meaning |
|---|---|
| Repository | Shared project history |
| Branch | Isolated line of work |
| Commit | Recorded change (write a clear message) |
| Pull / merge request | Proposal to integrate a branch |
| Merge conflict | Two changes touch the same code; resolve by reviewing both |
| Code review | Constructive feedback on proposed changes |
| CI (continuous integration) | Automatic checks (tests) on shared code |

### AI-assisted development
- Give clear **requirements, context, examples and constraints** in prompts.
- **Human-in-the-loop (HITL):** review, test and approve AI-generated code before use.
- Verify that referenced modules, functions and APIs **actually exist**.
- Check correctness, readability, security and compliance.
- **Never** paste passwords, credentials, personal data or proprietary code into AI tools.
- A human stays responsible for the final result.

---

## Quick index of names

| Area | Names |
|---|---|
| Built-ins | `dir`, `ord`, `chr`, `sorted`, `hasattr`, `getattr`, `isinstance`, `super`, `open`, `map`, `filter` |
| Dunders | `__name__`, `__main__`, `__init__`, `__str__`, `__dict__`, `__module__`, `__bases__`, `__mro__`, `__pycache__` |
| Modules | `sys` (`path`, `stdin`, `stdout`, `stderr`), `pathlib` (`Path`) |
| `pathlib` | `iterdir`, `read_text`, `write_text`, `read_bytes`, `write_bytes` |
| Exceptions | `BaseException`, `Exception`, `ValueError`, `ZeroDivisionError`, `KeyError`, `IndexError`, `TypeError`, `FileNotFoundError`, `AssertionError`, `.args` |
| Keywords | `try`, `except`, `else`, `finally`, `raise`, `with`, `match`, `case`, `lambda`, `assert`, `is` |
| Tools | `pip`, `python -m pip`, `requirements.txt`, PyPI |

> [!note] Not in the 31-04 syllabus
> The previous version (31-03) explicitly listed the `math` and `random` modules. The 31-04 syllabus does not name them, so treat them as low priority.

## Source
- Python Institute, [PCAP-31-04 Exam Syllabus](https://pythoninstitute.org/pcap-exam-syllabus)
