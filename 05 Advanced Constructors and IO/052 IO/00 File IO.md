
# File I/O (PCAP)

> [!summary] TL;DR
> `open()` returns a **stream** (file object). The **mode** decides what you can do: read (`r`), write and wipe (`w`), append at the end (`a`) or create only if missing (`x`), in **text** (`t`, the default, works with `str`) or **binary** (`b`, works with `bytes`/`bytearray`). Always close with `close()` or, better, with `with`. Every failure is an `OSError` (alias `IOError`) with a code in `.errno`.

## 1. Streams and `open()`

A program never touches the file directly: it works with a **stream** (a *handle*) that the operating system links to the file. The steps are always: **open → read/write → close**.

```python
stream = open(file, mode='r', encoding=None)
print(stream.read())
```

- `file`: file name or path (`'data.txt'`, `'C:/dir/a.txt'`, `'/home/k/a.txt'`).
- `mode`: a string with the mode (default `'r'` = `'rt'`).
- `encoding`: text mode only, e.g. `'utf-8'`. If omitted, it depends on the system.

> [!tip] Windows paths
> In a normal string `'C:\dir\file.txt'` the `\` can form escape sequences (`\f`, `\n`...). Use `'C:\\dir\\file.txt'`, `r'C:\dir\file.txt'` or forward slashes `'C:/dir/file.txt'` (Python accepts them on Windows too).

If `open()` fails, it **raises an exception** (it does not return `None`).

### Stream types

| | Text | Binary |
|---|---|---|
| Unit | characters (`str`) | bytes (`bytes`/`bytearray`) |
| Structure | lines, separated by `\n` | no structure: blocks of bytes |
| End-of-line translation | yes (`\r\n` on Windows is read as `\n`) | no, read as is |
| Read/write with | `read`, `readline`, `readlines`, `write`, `writelines` | `read`, `readinto`, `write` |

## 2. Open modes

| Mode | Read | Write | If it **doesn't exist** | If it **exists** | Start position |
|---|---|---|---|---|---|
| `r` | ✅ | ❌ | `FileNotFoundError` | uses it | start |
| `w` | ❌ | ✅ | creates it | **empties it** (truncates) | start |
| `a` | ❌ | ✅ | creates it | keeps it | **end** |
| `x` | ❌ | ✅ | creates it | `FileExistsError` | start |
| `r+` | ✅ | ✅ | `FileNotFoundError` | keeps it (overwrites from the start) | start |
| `w+` | ✅ | ✅ | creates it | **empties it** | start |
| `a+` | ✅ | ✅ | creates it | keeps it | end |

Add `t` (text, default) or `b` (binary): `rt`, `rb`, `wb`, `ab`, `r+b`, `xb`... Letter order doesn't matter (`'br'` = `'rb'`).

> [!warning] Invalid combinations → `ValueError`
> - Exactly **one** of `r`, `w`, `a`, `x`: `'rw'`, `'wa'` → `ValueError`.
> - Text and binary at once is not allowed: `'rbt'` → `ValueError`.
> - Default mode: `'r'` in text. `open('a.txt')` is `open('a.txt', 'rt')`.

## 3. Standard streams: `sys.stdin`, `sys.stdout`, `sys.stderr`

They are opened **automatically** when the program starts; no `open()` needed, just `import sys`.

| Stream | Linked to | Mode | Used by |
|---|---|---|---|
| `sys.stdin` | keyboard | read | `input()` |
| `sys.stdout` | screen | write | `print()` |
| `sys.stderr` | screen (errors) | write | error messages, tracebacks |

```python
import sys
sys.stdout.write("hello\n")            # like print, but returns 6 and adds no \n
print("something went wrong", file=sys.stderr)
line = sys.stdin.readline()            # similar to input(), but keeps the \n
```

> [!note] Keeping `stdout` and `stderr` separate lets you redirect normal output to a file while still seeing errors on screen.

## 4. Closing: `close()` and `with`

```python
f = open('a.txt')
# ... work ...
f.close()          # releases the file and flushes buffers to disk
f.closed           # True
f.close()          # closing twice is NOT an error
f.read()           # ValueError: I/O operation on closed file.
```

With `with` the file closes **by itself**, even if an exception happens inside the block:

```python
with open('a.txt', 'w') as f:
    f.write('hello')
print(f.closed)    # True
```

> [!danger] If you don't close a file opened for writing, the data can stay in the buffer and **never reach the disk**.

## 5. Reading text files

Assume `a.txt` contains `'hello\nworld\n'`.

| Method | Returns | At end of file (EOF) |
|---|---|---|
| `read()` | the rest of the file as one `str` | `''` |
| `read(n)` | up to `n` **characters** | `''` |
| `readline()` | one line **with** its `\n` | `''` |
| `readlines()` | list with all remaining lines | `[]` |
| `readlines(n)` | whole lines until about `n` characters are exceeded | `[]` |

```python
f = open('a.txt')
f.read(3)        # 'hel'
f.readline()     # 'lo\n'     <- continues where it stopped
f.readline()     # 'world\n'
f.readline()     # ''         <- EOF: empty string, NOT an error
f.close()
```

Counting characters and lines (typical pattern):

```python
lines = chars = 0
with open('a.txt') as f:
    line = f.readline()
    while line != '':
        lines += 1
        chars += len(line)
        line = f.readline()
```

### Iterating over a file

A file object is **iterable**: each loop gives one line (with `\n`). It's the simplest way.

```python
for line in open('a.txt'):
    print(line, end='')      # end='' because the line already has \n
```

> [!note] The Python Institute course says iterating closes the file automatically at EOF. In real CPython it does **not** (`f.closed` is still `False` after the `for`), but if it comes up on the exam, answer what the course says. In your own code, use `with`.

## 6. Writing text files

| Method | Does | Returns |
|---|---|---|
| `write(s)` | writes the `str` `s` | number of characters written |
| `writelines(list)` | writes each string in the list | `None` |

```python
with open('b.txt', 'w') as f:
    f.write('line 1\n')             # 7
    f.writelines(['a', 'b', 'c\n']) # writes 'abc\n'  <- does NOT add newlines
```

> [!warning] Writing traps
> - `write()` does **not** add `\n` (unlike `print`).
> - `write()` only accepts `str` in text mode: `f.write(5)` → `TypeError`. Use `str(5)`.
> - Opening with `'w'` **wipes** the content even if you write nothing.
> - `'a'` always writes at the end.

## 7. Binary files and `bytearray`

### `bytearray`

A **mutable** sequence of bytes: each element is an `int` from `0` to `255`. It's the mutable version of `bytes`.

```python
ba = bytearray(10)        # 10 zero bytes: bytearray(b'\x00\x00...')
len(ba)                   # 10
ba[0] = 65                # mutable
ba[0]                     # 65  <- an int, not a character
bytearray(b'AB')          # from bytes
list(bytearray(b'AB'))    # [65, 66]
bytearray('é', 'utf-8')   # from str: needs an encoding -> bytearray(b'\xc3\xa9')

ba[0] = 256               # ValueError: byte must be in range(0, 256)
ba[0] = -1                # ValueError
ba[0] = 'a'               # TypeError: not an int
```

| | `bytes` | `bytearray` |
|---|---|---|
| Mutable | ❌ | ✅ |
| Elements | `int` 0–255 | `int` 0–255 |
| Literal | `b'abc'` | none; `bytearray(b'abc')` |

### Writing binary

```python
data = bytearray(10)
for i in range(len(data)):
    data[i] = 10 + i

with open('f.bin', 'wb') as f:
    f.write(data)          # 10  -> returns number of BYTES
```

### Reading binary

```python
data = bytearray(10)
with open('f.bin', 'rb') as f:
    count = f.readinto(data)    # fills data, returns how many bytes it read (10)

with open('f.bin', 'rb') as f:
    b = f.read()                # whole file -> bytes (immutable)
    ba = bytearray(b)           # convert it if you need to modify it

with open('f.bin', 'rb') as f:
    chunk = bytearray(f.read(3))   # read(n) in binary reads n BYTES
```

> [!danger] `readinto()` doesn't create the buffer
> - The `bytearray` must **exist beforehand**, and its size sets the maximum amount read.
> - It returns the **number of bytes read** (not the data). At EOF it returns `0`.
> - If fewer bytes remain than the buffer size, only the first ones are overwritten; the rest keep their old values.

> [!warning] Text vs binary
> - Binary mode: `read()` returns `bytes`, never `str`.
> - `f.write('hello')` in `'wb'` → `TypeError: a bytes-like object is required, not 'str'`.
> - `f.write(b'x')` in `'w'` → `TypeError: write() argument must be str, not bytes`.
> - `readline()` and iteration do exist in binary mode, but on the exam binary files are handled with `read`/`readinto`/`write`.

### Copying a file (classic course pattern)

```python
buffer = bytearray(65536)
with open('source.bin', 'rb') as src, open('copy.bin', 'wb') as dst:
    count = src.readinto(buffer)
    while count > 0:
        dst.write(buffer[:count])    # only the bytes actually read
        count = src.readinto(buffer)
```

## 8. Errors: `OSError`, `errno` and `strerror`

All I/O errors are `OSError`. In Python 3, **`IOError` is exactly `OSError`** (`IOError is OSError` → `True`).

The exception object carries:
- `e.errno`: the numeric error code.
- `e.strerror`: the error text.

```python
import errno

try:
    s = open('missing.txt', 'rt')
    s.close()
except IOError as e:
    if e.errno == errno.ENOENT:
        print('The file does not exist')
    else:
        print('Other error:', e.errno)
```

`os.strerror(code)` turns a code into its message:

```python
import os, errno
os.strerror(errno.ENOENT)   # 'No such file or directory'
```

### `errno` codes the course asks for

| Constant | Value (Linux) | Meaning | When |
|---|---|---|---|
| `errno.EACCES` | 13 | Permission denied | no permission (e.g. writing to a read-only file) |
| `errno.EBADF` | 9 | Bad file number | operating on a stream that isn't open |
| `errno.EEXIST` | 17 | File exists | renaming/creating over something that exists (`'x'`) |
| `errno.EFBIG` | 27 | File too large | the file exceeds the maximum size |
| `errno.EISDIR` | 21 | Is a directory | opening a directory as a file |
| `errno.EMFILE` | 24 | Too many open files | too many files open at once |
| `errno.ENOENT` | 2 | No such file or directory | opening a missing file for reading |
| `errno.ENOSPC` | 28 | No space left on device | disk full |

> [!tip] Don't memorize the numbers: the exam compares against the **constants** (`errno.ENOENT`). Do know that `ENOENT` is the typical one when opening a missing file with `'r'`.

### Useful `OSError` subclasses

| Exception | `errno` |
|---|---|
| `FileNotFoundError` | `ENOENT` |
| `FileExistsError` | `EEXIST` |
| `PermissionError` | `EACCES` |
| `IsADirectoryError` | `EISDIR` |

Other errors that are **not** `errno` errors:
- Working with a closed file → `ValueError: I/O operation on closed file.`
- Reading from a file opened only for writing → `io.UnsupportedOperation: not readable` (inherits from both `OSError` and `ValueError`).
- Invalid mode → `ValueError`.

## 9. Common PCAP trick questions

| Code | Result | Why |
|---|---|---|
| `open('a.txt')` | mode `'rt'` | default mode |
| `open('missing.txt', 'r')` | `FileNotFoundError` (errno 2) | `r` doesn't create |
| `open('missing.txt', 'a')` | creates the file | `a`, `w`, `x` create |
| `open('exists.txt', 'x')` | `FileExistsError` | `x` = create only |
| `open('a.txt', 'rw')` | `ValueError` | one base mode only |
| `f.readline()` at EOF | `''` | EOF doesn't raise |
| `f.readlines()` at EOF | `[]` | |
| `print(f.write('hola'))` | `4` | characters written |
| `f.writelines(['a','b'])` | writes `ab` | no `\n` added |
| `open(...,'wb').write('x')` | `TypeError` | binary needs bytes |
| `type(open(...,'rb').read())` | `bytes` | not `bytearray` |
| `bytearray(3)` | `bytearray(b'\x00\x00\x00')` | 3 zeros, not `[3]` |
| `bytearray(3)[0]` | `0` (an `int`) | elements are ints |
| `ba[0] = 300` | `ValueError` | range 0–255 |
| `f.readinto(buf)` | number of bytes | doesn't return the data |
| `IOError is OSError` | `True` | alias |
| `f.close(); f.close()` | no error | closing is idempotent |
| `f.close(); f.read()` | `ValueError` | closed file |
| `sys.stdout.write('hi')` | writes `hi`, returns `2` | no `\n` |

---

## 10. Quiz

> [!question]- Q1. Which mode opens a file to append text at the end and creates it if it doesn't exist?
> A. `'r+'`  B. `'w'`  C. `'a'`  D. `'x'`
> > [!success]- Answer
> > **C**. `'w'` would wipe the content; `'r+'` fails if it doesn't exist; `'x'` fails if it exists.

> [!question]- Q2. What is printed? (`a.txt` contains `'ab\ncd\n'`)
> ```python
> f = open('a.txt')
> print(len(f.readline()), f.read(1))
> f.close()
> ```
> > [!success]- Answer
> > `3 c`. The line `'ab\n'` has length 3, then `read(1)` reads `'c'`.

> [!question]- Q3. What is printed?
> ```python
> ba = bytearray(4)
> print(len(ba), ba[1])
> ```
> > [!success]- Answer
> > `4 0`

> [!question]- Q4. What does `readinto()` return?
> A. A new `bytearray`  B. A `bytes` object  C. The number of bytes read  D. `None`
> > [!success]- Answer
> > **C**. It fills the `bytearray` you pass in and returns how many bytes it read.

> [!question]- Q5. What is printed if `x.txt` doesn't exist?
> ```python
> import errno
> try:
>     open('x.txt', 'r')
> except IOError as e:
>     print(e.errno == errno.ENOENT)
> ```
> > [!success]- Answer
> > `True`

> [!question]- Q6. What is the result?
> ```python
> with open('b.txt', 'w') as f:
>     f.writelines(['one', 'two'])
> print(open('b.txt').read())
> ```
> > [!success]- Answer
> > `onetwo`. `writelines` doesn't add newlines.

> [!question]- Q7. Which exception is raised?
> ```python
> with open('c.bin', 'wb') as f:
>     f.write('hello')
> ```
> > [!success]- Answer
> > `TypeError`: in binary mode you must write `bytes`/`bytearray`, e.g. `b'hello'`.

> [!question]- Q8. Which stream does `print()` use by default, and which does `input()` use?
> > [!success]- Answer
> > `print()` → `sys.stdout`; `input()` → `sys.stdin`. Errors go to `sys.stderr`.

> [!question]- Q9. What is printed?
> ```python
> import os, errno
> print(os.strerror(errno.EEXIST))
> ```
> > [!success]- Answer
> > `File exists`

> [!question]- Q10. What is printed?
> ```python
> f = open('d.txt', 'w')
> n = f.write('PCAP\n')
> f.close()
> print(n, f.closed)
> ```
> > [!success]- Answer
> > `5 True`. The `\n` counts as one character.

> [!question]- Q11. What happens?
> ```python
> data = bytearray(b'xyz')
> data[0] = 'X'
> ```
> > [!success]- Answer
> > `TypeError`. You must assign an `int`: `data[0] = ord('X')`.

> [!question]- Q12. Which mode is invalid?
> A. `'rb'`  B. `'br'`  C. `'r+b'`  D. `'rbt'`
> > [!success]- Answer
> > **D**. Text and binary at once is not allowed → `ValueError`.

---

**Related:** [[PCAP - Lambda Functions]] · [[Exceptions]] · [[Strings]] · [[Modules (sys, os)]]
