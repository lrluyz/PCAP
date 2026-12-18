
# PCAP: Standard Library Modules and Main Functions

> [!info] Which exam lists what
> | Module | PCAP-31-03 | PCAP-31-04 |
> |---|---|---|
> | `math` | Yes | Not named |
> | `random` | Yes | Not named |
> | `platform` | Yes | Not named |
> | `sys` (`path`, `stdin`, `stdout`, `stderr`) | Yes | Yes |
> | `pathlib` | No | Yes |
>
> Functions marked **Syllabus** are named in the official 31-03 objectives. Functions marked **Course** appear in the Python Essentials 2 course material, but not in the objective list. Related: [[PCAP-31-04-cheatsheet]].

## Quick reference

| Module | Syllabus functions |
|---|---|
| `math` | `ceil()`, `floor()`, `trunc()`, `factorial()`, `hypot()`, `sqrt()` |
| `random` | `random()`, `seed()`, `choice()`, `sample()` |
| `platform` | `platform()`, `machine()`, `processor()`, `system()`, `version()`, `python_implementation()`, `python_version_tuple()` |
| `sys` | `sys.path`, `sys.stdin`, `sys.stdout`, `sys.stderr` |
| `pathlib` | `Path`, `/`, `iterdir()`, `read_text()`, `write_text()`, `read_bytes()`, `write_bytes()` |

---

## `math`

```python
import math
```

| Function | Source | Returns | Example |
|---|---|---|---|
| `ceil(x)` | Syllabus | Smallest integer `>= x` | `math.ceil(4.1)` → `5` |
| `floor(x)` | Syllabus | Largest integer `<= x` | `math.floor(4.9)` → `4` |
| `trunc(x)` | Syllabus | Integer part (toward zero) | `math.trunc(-4.9)` → `-4` |
| `factorial(x)` | Syllabus | `x!` for integer `x >= 0` | `math.factorial(5)` → `120` |
| `hypot(x, y)` | Syllabus | `sqrt(x² + y²)` as float | `math.hypot(3, 4)` → `5.0` |
| `sqrt(x)` | Syllabus | Square root, always a **float** | `math.sqrt(64)` → `8.0` |
| `pow(x, y)` | Course | `x ** y` as a **float** | `math.pow(2, 3)` → `8.0` |
| `pi`, `e` | Course | Constants | `math.pi` → `3.141592653589793` |

### The `ceil` / `floor` / `trunc` trap (negative numbers)

| x | `floor` | `ceil` | `trunc` |
|---|---|---|---|
| `3.7` | `3` | `4` | `3` |
| `3.2` | `3` | `4` | `3` |
| `-3.2` | `-4` | `-3` | `-3` |
| `-3.7` | `-4` | `-3` | `-3` |

- `floor` → toward **negative infinity**
- `ceil` → toward **positive infinity**
- `trunc` → toward **zero** (drops the decimals)

> [!warning] Errors
> - `math.sqrt(-1)` raises `ValueError` (math domain error).
> - `math.factorial(-1)` raises `ValueError`; a non-integer argument is also an error.
> - `math.sqrt()` and `math.hypot()` return floats even for perfect squares.

---

## `random`

```python
import random
```

| Function | Source | Returns | Example |
|---|---|---|---|
| `random()` | Syllabus | Float in `[0.0, 1.0)` | `random.random()` → `0.6394...` |
| `seed(n)` | Syllabus | Sets the generator state (returns `None`) | `random.seed(42)` |
| `choice(seq)` | Syllabus | **One** random element of a sequence | `random.choice("abc")` → `'b'` |
| `sample(seq, k)` | Syllabus | List of `k` **unique** elements | `random.sample([1,2,3,4], 2)` → `[3, 1]` |
| `randrange(stop)` | Course | Integer in `[0, stop)` | `random.randrange(10)` |
| `randrange(start, stop, step)` | Course | Integer, **excludes `stop`** | `random.randrange(0, 10, 2)` |
| `randint(a, b)` | Course | Integer in `[a, b]`, **includes both ends** | `random.randint(1, 6)` |
| `shuffle(list)` | Course | Shuffles **in place**, returns `None` | `random.shuffle(cards)` |

### Reproducibility
```python
random.seed(42)
a = random.random()
random.seed(42)
b = random.random()
print(a == b)          # True: same seed, same sequence
```

### `randint` vs `randrange`
```python
random.randint(0, 2)       # 0, 1 or 2     (inclusive)
random.randrange(0, 2)     # 0 or 1        (stop excluded)
random.randrange(0, 10, 2) # 0, 2, 4, 6, 8 (never 10)
```

> [!warning] Traps
> - `random.shuffle(x)` returns `None`, so `x = random.shuffle(x)` makes `x` equal to `None`.
> - `sample(seq, k)` never repeats elements; `k` larger than `len(seq)` raises `ValueError`.
> - `choice([])` on an empty sequence raises `IndexError`.
> - Exam questions with random output ask about the **type or range**, not the exact value, unless `seed()` is used.

---

## `platform`

```python
import platform
```

| Function | Returns | Typical value |
|---|---|---|
| `platform()` | One string describing the underlying platform | `'Linux-6.1.0-x86_64-with-glibc2.36'` |
| `machine()` | Machine type (hardware architecture) | `'x86_64'`, `'AMD64'`, `'arm64'` |
| `processor()` | Processor name (may be an empty string on some systems) | `'Intel64 Family 6...'`, `''` |
| `system()` | Operating system name | `'Linux'`, `'Windows'`, `'Darwin'` |
| `version()` | OS version string | `'#1 SMP ...'` |
| `python_implementation()` | Interpreter implementation | `'CPython'`, `'PyPy'`, `'Jython'`, `'IronPython'` |
| `python_version_tuple()` | `(major, minor, patch)` as **strings** | `('3', '12', '1')` |

```python
print(platform.system())                  # 'Windows'
print(platform.python_implementation())   # 'CPython'
print(platform.python_version_tuple())    # ('3', '12', '1')   <- strings, not ints
```

> [!warning] Traps
> - Output depends on the machine, so questions test **what kind of value** each function returns.
> - `python_version_tuple()` returns a tuple of **strings**; `int()` them before comparing.
> - `platform()` is a **function** inside the module `platform`: `platform.platform()`.

---

## `sys`

```python
import sys
```

| Name | Type | Purpose |
|---|---|---|
| `sys.path` | `list` of `str` | Directories searched when importing modules |
| `sys.stdin` | stream | Standard input |
| `sys.stdout` | stream | Standard output (`print()` writes here) |
| `sys.stderr` | stream | Standard error |

```python
sys.path.append("/my/modules")     # add a search location for this process only
sys.stdout.write("hello\n")        # similar to print("hello")
sys.stderr.write("error!\n")
```

---

## `pathlib` (31-04)

```python
from pathlib import Path
```

| Name | Purpose | Example |
|---|---|---|
| `Path(...)` | Create a path object | `Path("docs")` |
| `/` | Combine paths | `Path("docs") / "a.txt"` |
| `iterdir()` | Iterate directory contents | `for p in Path(".").iterdir():` |
| `read_text()` / `write_text()` | Text I/O | `p.write_text("hi")` |
| `read_bytes()` / `write_bytes()` | Binary I/O | `p.write_bytes(b"\x00")` |

Also in the objectives: distinguish **relative** paths (from the current directory) and **absolute** paths (from the root).

---

## Inspecting any module

```python
import math
dir(math)               # list of all names in the module
math.__name__           # 'math'
```

```python
import platform as pf   # alias
pf.system()
```

```python
from math import sqrt   # import one name; call it without the prefix
sqrt(16)                # 4.0
```

> [!warning] `import *`
> `from math import *` brings in every public name, which can overwrite your own names (collisions).

---

## Sources
- [PCAP-31-04 Exam Syllabus (Python Institute)](https://pythoninstitute.org/pcap-exam-syllabus)
- PCAP-31-03 syllabus function lists (via exam-prep summaries of the official objectives)
- Python Essentials 2 course material for `randrange`, `randint`, `shuffle`, `pow`
