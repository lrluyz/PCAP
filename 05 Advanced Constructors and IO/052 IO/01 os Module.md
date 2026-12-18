
# The `os` Module (PCAP)

> [!summary] TL;DR
> `os` lets Python talk to the **operating system**: get info about it (`os.name`, `os.uname()`), work with **directories** (`mkdir`, `makedirs`, `listdir`, `chdir`, `getcwd`, `rmdir`, `removedirs`) and run **shell commands** (`os.system`). Every failure raises a subclass of `OSError` (`FileExistsError`, `FileNotFoundError`, `NotADirectoryError`, `PermissionError`...), each with an `.errno` code.

```python
import os
```

## 1. Info about the operating system

### `os.name`

A **string attribute** (not a function!) with the name of the OS family.

| Value | System |
|---|---|
| `'posix'` | Linux, macOS, other Unix |
| `'nt'` | Windows |
| `'java'` | Jython |

```python
print(os.name)       # 'posix' on Linux/macOS, 'nt' on Windows
os.name()            # TypeError: 'str' object is not callable
```

### `os.uname()`

A **function** that returns an object with **5 attributes** (it's also a tuple-like object, so indexing works):

| Attribute | Meaning | Example |
|---|---|---|
| `sysname` | OS name | `'Linux'` |
| `nodename` | machine name on the network | `'my-pc'` |
| `release` | OS release | `'6.8.0'` |
| `version` | OS version | `'#1 SMP ...'` |
| `machine` | hardware identifier | `'x86_64'` |

```python
info = os.uname()
print(info.sysname)      # 'Linux'
print(info[0])           # 'Linux'  -> same thing, index 0 = sysname
print(info.machine)      # 'x86_64'
```

> [!warning] `os.uname()` is **Unix only**
> On Windows, `os.uname` doesn't exist → `AttributeError`. The portable alternative is `platform.uname()` (from the `platform` module), which works everywhere and has 6 fields.

> [!tip] Remember: `os.name` → attribute, short family name (`'posix'`). `os.uname()` → function, detailed info (`'Linux'`).

## 2. Creating directories

### `os.mkdir(path, mode=0o777)`

Creates **one** directory. Returns `None`.

```python
os.mkdir('my_dir')            # relative to the current working directory
os.mkdir('/tmp/my_dir')       # absolute path
os.mkdir('./my_dir/sub')      # OK only if my_dir already exists
```

| Situation | Result |
|---|---|
| Directory already exists | `FileExistsError` (errno 17, `EEXIST`) |
| A **parent** in the path doesn't exist | `FileNotFoundError` (errno 2, `ENOENT`) |
| No permissions | `PermissionError` (errno 13, `EACCES`) |

`mode` sets permissions (e.g. `0o700`); on Windows it's ignored. PCAP rarely tests it beyond "it exists".

### `os.makedirs(path, mode=0o777, exist_ok=False)`

Creates a directory **recursively**: it creates every missing intermediate directory (like `mkdir -p`).

```python
os.makedirs('a/b/c')                 # creates a, a/b and a/b/c
os.makedirs('a/b/c')                 # FileExistsError: the leaf already exists
os.makedirs('a/b/c', exist_ok=True)  # no error
```

> [!danger] `exist_ok=True` only forgives an existing **directory**
> If the path exists but is a **file**, `makedirs` still raises `FileExistsError`.

| | `mkdir` | `makedirs` |
|---|---|---|
| Creates | one directory | the whole path |
| Missing parent | `FileNotFoundError` | creates it |
| Already exists | `FileExistsError` | `FileExistsError` (unless `exist_ok=True`) |

## 3. Listing: `os.listdir(path='.')`

Returns a **list of strings** with the names of the entries (files **and** directories) inside `path`.

```python
os.makedirs('a/b/c')
os.listdir('a')       # ['b']   -> only direct children, NOT recursive
os.listdir()          # contents of the current working directory
```

> [!warning] Exam details
> - Only **names**, not full paths: `'b'`, not `'a/b'`.
> - **Not recursive**: `os.listdir('a')` doesn't show `c`.
> - Does **not** include the special entries `'.'` and `'..'`.
> - Order is **arbitrary** (not guaranteed sorted). Wrap in `sorted()` if order matters.
> - Missing directory → `FileNotFoundError`. Passing a file → `NotADirectoryError`.

## 4. Current working directory: `os.getcwd()` and `os.chdir(path)`

- `os.getcwd()` → returns the **absolute path** of the current working directory as a `str`.
- `os.chdir(path)` → changes it. Returns `None`. Relative paths used afterwards are resolved from the new location.

```python
os.makedirs('project/src')
os.chdir('project')
print(os.getcwd())        # '/home/karen/project'
os.chdir('src')
print(os.getcwd())        # '/home/karen/project/src'
os.chdir('..')            # '..' = parent directory
print(os.getcwd())        # '/home/karen/project'
os.chdir('nope')          # FileNotFoundError
```

> [!note] `'.'` is the current directory and `'..'` is the parent. Both work in any function that takes a path.

## 5. Removing directories

### `os.rmdir(path)`

Removes **one empty** directory.

| Situation | Result |
|---|---|
| Directory is empty | removed |
| Directory is **not empty** | `OSError` (errno 39 on Linux, `ENOTEMPTY`) |
| Doesn't exist | `FileNotFoundError` |
| `path` is a **file** | `NotADirectoryError` (use `os.remove()` for files) |

### `os.removedirs(path)`

Removes the leaf directory, then **walks up** removing each parent **while it is empty**. It stops silently at the first non-empty parent.

```python
os.makedirs('a/b/c')
os.removedirs('a/b/c')     # removes c, then b, then a (all became empty)
print(os.path.exists('a')) # False
```

```python
os.makedirs('x/y/z')
open('x/keep.txt', 'w').close()
os.removedirs('x/y/z')     # removes z and y; stops at x (it has keep.txt), no error
os.listdir('x')            # ['keep.txt']
```

> [!warning] The **leaf** must be empty, or `removedirs` raises `OSError` just like `rmdir`. Only the "going up" part is silent.

> [!tip] Mnemonic: `mkdir` ↔ `rmdir` (one level), `makedirs` ↔ `removedirs` (whole path).

## 6. Running commands: `os.system(command)`

Runs `command` (a string) in the system shell. Its output goes **straight to the screen**, not into Python. It **returns the exit status** as an `int`.

```python
result = os.system('mkdir demo')    # Linux/Windows shell command
print(result)                       # 0 -> success
```

| Platform | Return value |
|---|---|
| Windows | the command's exit code |
| Unix | a "wait status": exit code **× 256** (e.g. `exit 3` → `768`) |

> [!danger] `os.system()` does **not** return the command's text output
> `x = os.system('echo hi')` prints `hi` on screen and `x` is `0`, not `'hi'`.

**What PCAP wants you to know:** `0` means success; anything else means an error.

## 7. Errors: the `OSError` family

All `os` failures raise `OSError` or a subclass. `IOError` is just an alias: `IOError is OSError` → `True`.

| Exception | errno | When (in `os`) |
|---|---|---|
| `FileExistsError` | 17 `EEXIST` | `mkdir`/`makedirs` on an existing path |
| `FileNotFoundError` | 2 `ENOENT` | `mkdir` with missing parent, `rmdir`/`chdir`/`listdir` on missing path |
| `NotADirectoryError` | 20 `ENOTDIR` | `rmdir`/`listdir`/`chdir` on a file |
| `PermissionError` | 13 `EACCES` | no rights |
| `OSError` (plain) | 39 `ENOTEMPTY` | `rmdir` on a non-empty directory |

```python
import errno

try:
    os.mkdir('a')
    os.mkdir('a')
except FileExistsError as e:
    print(e.errno)                     # 17
    print(e.errno == errno.EEXIST)     # True
    print(e)                           # [Errno 17] File exists: 'a'
```

> [!warning] `except` order matters
> Put subclasses **before** `OSError`. If `except OSError` comes first it catches everything and the `except FileExistsError` branch is unreachable.

```python
try:
    os.mkdir('a')
except OSError:
    print('OS')             # <- always this one
except FileExistsError:
    print('exists')         # never reached
```

## 8. Common PCAP trick questions

| Code | Output / result | Why |
|---|---|---|
| `print(type(os.name))` | `<class 'str'>` | attribute, not function |
| `os.name()` | `TypeError` | a `str` isn't callable |
| `print(os.uname()[0])` on Linux | `Linux` | index 0 = `sysname` |
| `os.uname()` on Windows | `AttributeError` | Unix only |
| `os.mkdir('d'); os.mkdir('d')` | `FileExistsError` | already exists |
| `os.mkdir('p/q')` (no `p`) | `FileNotFoundError` | `mkdir` doesn't create parents |
| `os.makedirs('p/q'); print(os.listdir('p'))` | `['q']` | direct children only |
| `os.makedirs('p/q'); os.rmdir('p')` | `OSError` | `p` not empty |
| `print(os.mkdir('z'))` | `None` | returns nothing |
| `x = os.system('echo hi'); print(x)` | `hi` then `0` | returns status, not output |
| `print(os.listdir().count('.'))` | `0` | `.` and `..` are never listed |
| `print(issubclass(FileExistsError, OSError))` | `True` | all are `OSError` |

## 9. Quick reference

| Function | Does | Returns |
|---|---|---|
| `os.name` | OS family | `str` |
| `os.uname()` | OS details (Unix) | `uname_result` |
| `os.mkdir(p)` | create one dir | `None` |
| `os.makedirs(p, exist_ok=False)` | create full path | `None` |
| `os.listdir(p='.')` | list names | `list[str]` |
| `os.getcwd()` | current dir | `str` (absolute) |
| `os.chdir(p)` | change current dir | `None` |
| `os.rmdir(p)` | remove one empty dir | `None` |
| `os.removedirs(p)` | remove leaf + empty parents | `None` |
| `os.system(cmd)` | run shell command | `int` (exit status) |

---

## 10. Quiz

> [!question]- Q1. What is printed on a Linux machine?
> ```python
> import os
> print(os.name, os.uname().sysname)
> ```
> > [!success]- Answer
> > `posix Linux`

> [!question]- Q2. What happens? (the directory `data` does **not** exist)
> ```python
> import os
> os.mkdir('data/2026')
> ```
> A. Creates `data` and `data/2026`
> B. Creates only `data`
> C. `FileNotFoundError`
> D. `FileExistsError`
> > [!success]- Answer
> > **C**. `mkdir` doesn't create missing parents. `os.makedirs('data/2026')` would work.

> [!question]- Q3. What is printed? (empty working directory)
> ```python
> import os
> os.makedirs('a/b/c')
> os.makedirs('a/d')
> print(sorted(os.listdir('a')))
> ```
> > [!success]- Answer
> > `['b', 'd']`. Not recursive, so `c` doesn't appear.

> [!question]- Q4. What is printed?
> ```python
> import os
> try:
>     os.mkdir('test')
>     os.mkdir('test')
> except FileExistsError as e:
>     print(e.errno)
> except OSError:
>     print('OSError')
> ```
> > [!success]- Answer
> > `17` (`errno.EEXIST`). The first `mkdir` works, the second raises `FileExistsError`, caught by the first branch.

> [!question]- Q5. What is printed? (empty working directory)
> ```python
> import os
> os.makedirs('x/y')
> try:
>     os.rmdir('x')
>     print('removed')
> except OSError:
>     print('error')
> print(os.listdir())
> ```
> > [!success]- Answer
> > `error` then `['x']`. `x` contains `y`, so it isn't empty.

> [!question]- Q6. Which function removes `a/b/c` **and** `a/b` and `a` if they end up empty?
> A. `os.rmdir('a/b/c')`
> B. `os.removedirs('a/b/c')`
> C. `os.remove('a/b/c')`
> D. `os.rmdir('a')`
> > [!success]- Answer
> > **B**. `rmdir` removes only one level; `remove` is for files; `rmdir('a')` fails because `a` isn't empty.

> [!question]- Q7. What is printed? (current directory is `/home/k`, `docs` exists)
> ```python
> import os
> os.chdir('docs')
> os.chdir('..')
> os.chdir('docs')
> print(os.getcwd())
> ```
> > [!success]- Answer
> > `/home/k/docs`

> [!question]- Q8. What is the value of `r`?
> ```python
> import os
> r = os.system('mkdir newdir')   # the command succeeds
> ```
> A. `'newdir'`
> B. `None`
> C. `True`
> D. `0`
> > [!success]- Answer
> > **D**. `os.system()` returns the exit status; `0` means success.

> [!question]- Q9. What is printed?
> ```python
> import os
> os.makedirs('m/n', exist_ok=True)
> os.makedirs('m/n', exist_ok=True)
> print(len(os.listdir('m')))
> ```
> > [!success]- Answer
> > `1`. The second call doesn't fail and creates nothing new.

> [!question]- Q10. What is printed?
> ```python
> import os
> try:
>     os.chdir('does_not_exist')
> except OSError:
>     print('A')
> except FileNotFoundError:
>     print('B')
> ```
> > [!success]- Answer
> > `A`. `FileNotFoundError` is a subclass of `OSError`, so the first `except` catches it and the second is unreachable.

> [!question]- Q11. Which statement about `os.listdir()` is **true**?
> A. It returns full paths.
> B. It includes `'.'` and `'..'`.
> C. Without an argument it lists the current working directory.
> D. It lists subdirectories recursively.
> > [!success]- Answer
> > **C**.

> [!question]- Q12. What is printed?
> ```python
> import os
> print(os.mkdir('tmp_dir') is None)
> os.rmdir('tmp_dir')
> print('tmp_dir' in os.listdir())
> ```
> > [!success]- Answer
> > `True` then `False`.

---

**Related:** [[00 File IO]] · [[Exceptions]] · [[Modules and Packages]] · [[platform Module]]
