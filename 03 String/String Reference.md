
## 1. String
>[!definition]
>immutable [sequences](https://docs.python.org/3/builtins/stdtypes.html#typesseq) of Unicode code points.

## 2. Tipos de string
```python
# Single quotes
single = 'Hola'

# Double quotes
double = "Hola"

# Triple quoted
triple = ''' Este tipo 
			 de cadenas 
			 permite multilineas 
		'''
```

## 3. Strings for PCAP

> [!abstract] How to use this note
> Read each section, then try the exercises **before** opening the foldable answers. Run the code yourself to check.
>
> Legend: **Exam** = named in the PCAP-31-04 objectives. **31-03** = in the previous exam version's method list (also good practice). Related: [[PCAP-31-04-cheatsheet]].
---
### 3.1. Core ideas

| Idea | Rule |
|---|---|
| Indexing | `s[0]` first, `s[-1]` last |
| Slicing | `s[start:stop:step]`, `stop` is **excluded** |
| Immutable | A string can't be changed; methods return a **new** string |
| `in` / `not in` | Substring test: `"an" in "banana"` → `True` |
| `+` / `*` | Concatenate / repeat: `"ab" * 3` → `'ababab'` |
| `len(s)` | Number of characters |

```python
s = "Python"
s[0]       # 'P'
s[-1]      # 'n'
s[1:4]     # 'yth'
s[:2]      # 'Py'
s[2:]      # 'thon'
s[::2]     # 'Pto'
s[::-1]    # 'nohtyP'
```

> [!warning] Immutability
> ```python
> s = "Python"
> s[0] = "J"        # TypeError: 'str' object does not support item assignment
> s.upper()         # returns 'PYTHON', but...
> print(s)          # 'Python'  (unchanged)
> ```

---
### 3.2. Characters and encoding (Exam)

| Name | Purpose | Example |
|---|---|---|
| `ord(c)` | Character → Unicode code point | `ord("A")` → `65` |
| `chr(n)` | Code point → character | `chr(97)` → `'a'` |
| `str.encode()` | `str` → `bytes` | `"é".encode("utf-8")` → `b'\xc3\xa9'` |
| `bytes.decode()` | `bytes` → `str` | `b"abc".decode()` → `'abc'` |

Useful code points: `ord("0")` = 48, `ord("A")` = 65, `ord("a")` = 97.

- **ASCII**: 128 characters. **Unicode**: a code point for (almost) every character. **UTF-8**: stores each code point in 1 to 4 bytes.
- `str` is text, `bytes` is binary data. They are **different types**: `"a" == b"a"` is `False`.

```python
len("é")                    # 1  (one character)
len("é".encode("utf-8"))    # 2  (two bytes)
chr(ord("a") + 1)           # 'b'
```

---
### 3.3. Comparing strings (Exam)

Strings are compared **character by character, by code point**.

| Expression | Result | Why |
|---|---|---|
| `"a" < "b"` | `True` | 97 < 98 |
| `"A" < "a"` | `True` | 65 < 97 (uppercase first) |
| `"abc" < "abd"` | `True` | `'c'` < `'d'` |
| `"abc" < "abcd"` | `True` | Shorter prefix is smaller |
| `"10" < "9"` | `True` | `'1'` < `'9'` (text, not numbers) |
| `"10" == 10` | `False` | Different types, no error |
| `"10" < 10` | `TypeError` | Ordering `str` against `int` is not allowed |

---
### 3.4. Case, trimming and splitting (31-03 / useful)

| Method                  | Purpose                            | Example → Result                               |
| ----------------------- | ---------------------------------- | ---------------------------------------------- |
| `upper()`               | All uppercase                      | `"hi".upper()` → `'HI'`                        |
| `lower()`               | All lowercase                      | `"HI".lower()` → `'hi'`                        |
| `capitalize()`          | First letter upper, **rest lower** | `"hELLO wORLD".capitalize()` → `'Hello world'` |
| `title()`               | First letter of each word upper    | `"hello world".title()` → `'Hello World'`      |
| `swapcase()`            | Swap upper and lower               | `"Hello".swapcase()` → `'hELLO'`               |
| `strip()`               | Remove whitespace both ends        | `"  hi  ".strip()` → `'hi'`                    |
| `lstrip()` / `rstrip()` | Remove from left / right           | `"  hi  ".lstrip()` → `'hi  '`                 |
| `strip(chars)`          | Remove given characters            | `"xxhixx".strip("x")` → `'hi'`                 |
| `center(w, fill)`       | Center in width `w`                | `"hi".center(6, "*")` → `'**hi**'`             |
| `replace(old, new)`     | Replace all matches                | `"a-b-c".replace("-", "+")` → `'a+b+c'`        |
| `replace(old, new, n)`  | Replace first `n` matches          | `"a-b-c".replace("-", "+", 1)` → `'a+b-c'`     |
| `split()`               | Split on whitespace runs           | `"a b  c".split()` → `['a', 'b', 'c']`         |
| `split(sep)`            | Split on a separator               | `"a,b,c".split(",")` → `['a', 'b', 'c']`       |
| `split(sep, n)`         | At most `n` splits                 | `"a,b,c".split(",", 1)` → `['a', 'b,c']`       |
| `join(iterable)`        | Glue strings together              | `"-".join(["a", "b"])` → `'a-b'`               |

> [!warning] Traps
> - `",".join([1, 2])` raises `TypeError`: every item must be a `str`.
> - `split()` with no argument collapses repeated whitespace; `split(" ")` does **not**.
> - `join` is called on the **separator**, not on the list.

### 3.5. Validation: `is...()` methods (Exam)

| Method | `True` when |
|---|---|
| `isalpha()` | Only letters |
| `isdigit()` | Only digits |
| `isalnum()` | Only letters or digits |
| `isspace()` | Only whitespace |
| `islower()` | Has at least one cased letter and **all** cased letters are lowercase |
| `isupper()` | Has at least one cased letter and **all** cased letters are uppercase |

```python
"abc".isalpha()      # True
"abc1".isalpha()     # False
"12.5".isdigit()     # False  (the dot is not a digit)
"a b".isalnum()      # False  (space)
"   ".isspace()      # True
"abc1".islower()     # True   (digits are ignored)
"123".islower()      # False  (no cased letters)
```

> [!warning] Empty string
> Every `is...()` method returns `False` for `""`.

Also exists: `isdecimal()` and `isnumeric()`. They are **not** the same as `isdigit()` (for example `"²".isdigit()` is `True`, `"²".isdecimal()` is `False`).

---
### 3.6. Searching (Exam)

| Method | Returns | If not found |
|---|---|---|
| `find(sub)` | Index of the **first** match | `-1` |
| `rfind(sub)` | Index of the **last** match | `-1` |
| `index(sub)` | Index of the first match | **`ValueError`** |
| `rindex(sub)` | Index of the last match | **`ValueError`** |
| `count(sub)` | Number of non-overlapping matches | `0` |
| `startswith(prefix)` | `True` / `False` | `False` |
| `endswith(suffix)` | `True` / `False` | `False` |
| `sorted(s)` | **List** of the characters, in order | n/a |

`find`, `rfind`, `index`, `rindex` and `count` accept optional `start` and `stop` arguments.

```python
s = "banana"
s.find("an")            # 1
s.rfind("an")           # 3
s.find("x")             # -1
s.index("x")            # ValueError
s.find("a", 2)          # 3        (search starts at index 2)
s.find("a", 2, 3)       # -1       (only s[2:3] = 'n' is searched)
s.count("a")            # 3
s.count("an")           # 2
s.startswith("ban")     # True
s.endswith("na")        # True
sorted("banana")        # ['a', 'a', 'a', 'b', 'n', 'n']
sorted("bAc")           # ['A', 'b', 'c']   (uppercase sorts first)
```

---

## 7. Exercises

> [!tip]
> Predict the output on paper first. Then open the answer and run the code.

### Level 1: warm-up

**Exercise 1.** What is printed?
```python
s = "Certification"
print(s[2:6])
print(s[-3:])
print(s[::-1])
```
> [!success]- Answer
> ```text
> rtif
> ion
> noitacifitreC
> ```

**Exercise 2.** What is printed?
```python
x = "hello"
x.upper()
print(x)
```
> [!success]- Answer
> `hello`. Strings are immutable and `upper()` returns a new string that was discarded.

**Exercise 3.** What is printed?
```python
print(ord("a") - ord("A"))
print(chr(ord("a") + 2))
```
> [!success]- Answer
> ```text
> 32
> c
> ```

**Exercise 4.** What is printed?
```python
print("a b  c".split())
print("-".join(["x", "y", "z"]))
```
> [!success]- Answer
> ```text
> ['a', 'b', 'c']
> x-y-z
> ```

### Level 2: exam style

**Exercise 5.** What is printed?
```python
print("a" < "B")
print("10" < "9")
print(int("10") < int("9"))
```
> [!success]- Answer
> ```text
> False
> True
> False
> ```
> `"a"` is 97 and `"B"` is 66. `"10" < "9"` compares text. The last line compares numbers.

**Exercise 6.** What is printed?
```python
print("2024".isdigit(), "20.24".isdigit(), "".isdigit())
```
> [!success]- Answer
> `True False False`

**Exercise 7.** What is printed?
```python
s = "Mississippi"
print(s.find("ss"), s.rfind("ss"), s.count("ss"))
```
> [!success]- Answer
> `2 5 2`. The first `"ss"` starts at index 2, the last at index 5, and there are 2 matches.

**Exercise 8.** What is printed?
```python
print("hello".find("z"))
print("hello".index("z"))
```
> [!success]- Answer
> The first line prints `-1`. The second raises `ValueError: substring not found`.

**Exercise 9.** What is printed?
```python
print("-".join(sorted("dcba")))
```
> [!success]- Answer
> `a-b-c-d`. `sorted()` returns a list of characters, and `join` glues them back together.

### Level 3: traps

**Exercise 10.** This code fails. Why, and how do you fix it?
```python
s = "abc"
s[1] = "X"
```
> [!success]- Answer
> It raises `TypeError` because strings are immutable. Build a new string:
> ```python
> s = s[:1] + "X" + s[2:]   # 'aXc'
> ```

**Exercise 11.** What is printed?
```python
print("abc1".islower(), "123".islower(), "ABC".isupper())
```
> [!success]- Answer
> `True False True`. Digits are ignored, but at least one cased letter is required.

**Exercise 12.** What is printed?
```python
s = "banana"
print(s.find("a", 2, 3))
print(s.startswith("nan", 2))
print(s.count("an"))
```
> [!success]- Answer
> ```text
> -1
> True
> 2
> ```
> `s[2:3]` is just `'n'`, so no `"a"` is found. `startswith("nan", 2)` checks from index 2, which is `'nan'`.

**Exercise 13.** What is printed?
```python
print("hELLO wORLD".capitalize())
print("hello world".title())
print("Hello".swapcase())
```
> [!success]- Answer
> ```text
> Hello world
> Hello World
> hELLO
> ```

**Exercise 14.** What happens?
```python
print(",".join([1, 2, 3]))
```
> [!success]- Answer
> `TypeError`. `join` needs strings: `",".join(["1", "2", "3"])` or `",".join(map(str, [1, 2, 3]))`.

---

## 8. Quick checklist

- [x] Strings are **immutable**; methods return new strings.
- [ ] Comparison is by **code point**: uppercase before lowercase, text before numbers.
- [ ] `find` returns `-1`; `index` raises `ValueError`.
- [ ] `sorted(s)` returns a **list**.
- [ ] `is...()` methods return `False` on `""`.
- [ ] `join` needs an iterable of **strings**.
- [ ] `str` and `bytes` are different types.

## Source
- Python Institute, [PCAP-31-04 Exam Syllabus](https://pythoninstitute.org/pcap-exam-syllabus)
