
# `pathlib` Reference

> [!abstract] What it is
> `pathlib` represents filesystem paths as **objects** instead of plain strings. A `Path` object knows how to join, inspect, read and write paths, on any operating system.
>
> ```python
> from pathlib import Path
> ```
>


---

## Exam essentials

| Name | Level | Purpose | Example |
|---|---|---|---|
| `Path(...)` | Exam | Create a path object | `Path("docs/a.txt")` |
| `/` | Exam | Combine paths | `Path("docs") / "a.txt"` |
| `is_absolute()` | Exam | `True` if the path starts from the root | `Path("/tmp").is_absolute()` → `True` |
| `iterdir()` | Exam | Iterate over the contents of a directory | `for p in Path(".").iterdir():` |
| `read_text()` | Exam | Read a file as `str` | `p.read_text()` |
| `write_text(s)` | Exam | Write a `str` to a file | `p.write_text("hi")` |
| `read_bytes()` | Exam | Read a file as `bytes` | `p.read_bytes()` |
| `write_bytes(b)` | Exam | Write `bytes` to a file | `p.write_bytes(b"\x00")` |

```python
from pathlib import Path

p = Path("notes") / "todo.txt"     # relative path
p.write_text("buy milk")           # creates/overwrites the file
print(p.read_text())               # 'buy milk'

for item in Path("notes").iterdir():
    print(item)                    # notes/todo.txt
```

### Relative vs absolute
| Type | Starts from | Example |
|---|---|---|
| Relative | The **current working directory** | `Path("data/a.txt")` |
| Absolute | The filesystem root | `Path("/Users/ana/data/a.txt")` |

```python
Path("data/a.txt").is_absolute()          # False
Path("/Users/ana/a.txt").is_absolute()    # True
```

### Text vs binary
| Method | Returns / accepts |
|---|---|
| `read_text()` | `str` |
| `read_bytes()` | `bytes` |
| `write_text(data)` | Takes `str`; returns number of characters written |
| `write_bytes(data)` | Takes `bytes`; returns number of bytes written |

> [!warning] Exam traps
> - `write_text()` and `write_bytes()` **overwrite** the file (like mode `"w"`). To append, use `open(..., "a")`.
> - `write_text(b"...")` with `bytes` raises `TypeError`; `write_bytes("...")` with `str` also raises `TypeError`.
> - `read_text()` on a missing file raises `FileNotFoundError`.
> - `iterdir()` is **not recursive** and its order is **not guaranteed**.
> - `Path` objects are not strings: `"dir/" + Path("a")` raises `TypeError`. Use `/` or `str(path)`.
> - `Path` only touches the disk when you call a method that needs it. Creating `Path("nope.txt")` never fails.

---

## Useful beyond the exam

### Building and navigating paths
| Name               | Returns                                        | Example                           |
| ------------------ | ---------------------------------------------- | --------------------------------- |
| `Path.cwd()`       | Current working directory                      | `Path.cwd()`                      |
| `Path.home()`      | User's home directory                          | `Path.home()`                     |
| `joinpath(*parts)` | Same as `/`                                    | `Path("a").joinpath("b", "c")`    |
| `resolve()`        | Absolute path, with `..` and symlinks resolved | `Path("../x").resolve()`          |
| `absolute()`       | Absolute path, **without** resolving `..`      | `Path("x").absolute()`            |
| `Path(__file__)`   | Path of the running script                     | `Path(__file__).resolve().parent` |

### Path parts
For `p = Path("/Users/ana/report.final.txt")`:

| Attribute | Value |
|---|---|
| `p.name` | `'report.final.txt'` |
| `p.stem` | `'report.final'` |
| `p.suffix` | `'.txt'` |
| `p.suffixes` | `['.final', '.txt']` |
| `p.parent` | `Path('/Users/ana')` |
| `p.parents[1]` | `Path('/Users')` |
| `p.parts` | `('/', 'Users', 'ana', 'report.final.txt')` |

### Checking and finding
| Name | Purpose |
|---|---|
| `exists()` | `True` if the path exists |
| `is_file()` | `True` if it is a regular file |
| `is_dir()` | `True` if it is a directory |
| `glob("*.py")` | Match files in **one** directory |
| `rglob("*.py")` | Match files **recursively** |
| `stat().st_size` | File size in bytes |

```python
for py in Path("src").rglob("*.py"):    # every .py file under src/
    print(py.name)
```

### Creating, changing, deleting
| Name | Purpose |
|---|---|
| `mkdir(parents=False, exist_ok=False)` | Create a directory |
| `touch()` | Create an empty file |
| `rename(target)` | Rename or move |
| `with_suffix(".md")` | New path with another extension |
| `with_name("b.txt")` | New path with another file name |
| `unlink()` | Delete a file |
| `rmdir()` | Delete an **empty** directory |
| `open(mode)` | Same as the built-in `open()` |

```python
out = Path("output")
out.mkdir(parents=True, exist_ok=True)       # no error if it already exists
(out / "log.txt").write_text("ok")
```

> [!warning] Useful traps
> - `mkdir()` raises `FileExistsError` if the directory exists, unless `exist_ok=True`.
> - `rmdir()` fails on a non-empty directory.
> - Joining with an absolute path **replaces** everything before it: `Path("a") / "/b"` gives `Path("/b")`.

---

## Fixing the "file not found" problem

Relative paths depend on where you **run** the script, not where the file lives. Build paths from the script's own location instead:

```python
from pathlib import Path

BASE = Path(__file__).resolve().parent     # folder containing this script
data = BASE / "data" / "input.txt"
print(data.read_text())                    # works from any working directory
```

---

## `pathlib` vs older tools

| Task | Old style | `pathlib` |
|---|---|---|
| Join paths | `os.path.join("a", "b")` | `Path("a") / "b"` |
| File name | `os.path.basename(p)` | `p.name` |
| Parent folder | `os.path.dirname(p)` | `p.parent` |
| Extension | `os.path.splitext(p)[1]` | `p.suffix` |
| Exists? | `os.path.exists(p)` | `p.exists()` |
| List a folder | `os.listdir(p)` | `p.iterdir()` |
| Read a file | `open(p).read()` | `p.read_text()` |
| Current dir | `os.getcwd()` | `Path.cwd()` |

---

## Class hierarchy (just to recognize the names)

```text
PurePath             (path logic only, no disk access)
└── Path             (adds disk operations)
    ├── PosixPath    (macOS, Linux)
    └── WindowsPath  (Windows)
```
`Path(...)` automatically gives you the right concrete class for your system.

## Source
- Python Institute, [PCAP-31-04 Exam Syllabus](https://pythoninstitute.org/pcap-exam-syllabus)
- Python documentation: https://docs.python.org/3/library/pathlib.html
