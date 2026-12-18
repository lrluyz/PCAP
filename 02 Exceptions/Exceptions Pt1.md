
## 1. Definición

> [!quote] The rule
> *"it's better to handle an error when it happens than to try to avoid it"*

> [!tip] EAFP: Easier to Ask Forgiveness than Permission
> 
> Try the operation first and handle the exception if it fails, instead of
> checking every condition beforehand. It is usually more Pythonic and avoids
> race conditions between the check and the action.
>
> ```python
> # LBYL (Look Before You Leap)        # EAFP (preferred in Python)
> if key in data:                      try:
>     value = data[key]                    value = data[key]
> else:                                except KeyError:
>     value = None                         value = None
> ```
>
> **Exception:** if the check is cheap and the failure is expected often
> (e.g. `dict.get()`), checking first can be clearer and faster.

---
## 1.1. Errors

| Type              | Description                                                                                                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Syntax errors** | Parsing errors, which occur when the parser comes across a statement that is incorrect.                                                                                                  |
| **Exceptions**    | Occur even when a statement/expression is syntactically correct. These are the errors detected during execution when your code results in an error which is not *unconditionally fatal*. |

---
### 1.2. Ejemplo

```python
value = int(input('Enter a natural number: '))
print('The reciprocal of', value, 'is', 1 / value)

# AQUI EMPIEZA LA EXCEPCION
Traceback (most recent call last):
  File "code.py", line 1, in <module>
    value = int(input('Enter a natural number: '))
ValueError: invalid literal for int() with base 10: ''
```

> [!note] Reading the traceback
> All the lines Python shows you are meaningful and important, but the last line seems to be the most valuable. The first word in the line is the name of the **exception** which causes your code to stop. It's `ValueError` here. The rest of the line is just a brief explanation which more precisely specifies the cause of the occurred exception.

---
## 2. The `try-except` branch

```python
try:
    # It's a place where you can do something without asking for permission.
    # The place where you put the code you suspect is risky and may be terminated in case of error.
except:
    # It's a spot dedicated to solemnly begging for forgiveness.
    # designed to handle the exception; it's up to you what you want to do here.
```

> [!note]
> This kind of error is called an **exception**, while the exception occurrence is called **raising**. We can say that an exception is (or was) raised.
### 2.1. More than one exception after one `try`

In this variant, each of the expected exceptions has its own **name** and **way** of handling the error. Only one of all branches can intercept the control.

> [!note]
> If one of the branches is executed, all the other branches remain idle.

Additionally, the number of `except` branches is not limited. You can specify as many or as few of them as you need, but don't forget that **none of the exceptions can be specified more than once**.

> [!warning]
> The default `except` branch must be the last `except` branch. **Always!**

### 2.2. Keywords

| Keyword   | Description                                                               |
| --------- | ------------------------------------------------------------------------- |
| `try`     | Defines a block of code that may raise an exception.                      |
| `except`  | Catches and handles a specific exception.                                 |
| `else`    | Executed when ==🔴and only when== no exception occurs in the `try` block. |
| `finally` | Executes a block of code regardless of whether an exception occurs.       |
| `raise`   | Explicitly raises an exception.                                           |

```python
try:
    numero = int(input("Introduce un número: "))
    resultado = 100 / numero

except ValueError:
    print("Debes introducir un número válido")
except ZeroDivisionError:
    print("No puedes dividir entre cero")
else:
    print(f"Resultado: {resultado}")
finally:
    print("Fin del programa")
```

```python
# Ejemplo de RAISE
def registrar_usuario(edad):
    if edad < 18:
        raise ValueError("The user must be at least 18 years old")

    print("User registered successfully")
```

---
## 3. Some useful exceptions

| Exception                          | Typical trigger                  | Minimal example                      | Usual fix                               |
| ---------------------------------- | -------------------------------- | ------------------------------------ | --------------------------------------- |
| `ZeroDivisionError`                | Dividing by zero                 | `10 / 0`                             | Check the divisor first                 |
| `ValueError`                       | Right type, invalid value        | `int("abc")`                         | Validate input, wrap in `try`           |
| `TypeError`                        | Operation on the wrong type      | `"5" + 5`                            | Convert types: `int("5") + 5`           |
| `KeyError`                         | Missing dict key                 | `d["age"]`                           | `d.get("age")` or `"age" in d`          |
| `IndexError`                       | List index out of range          | `[1, 2, 3][5]`                       | Check `len()` or use slicing            |
| `AttributeError`                   | Object lacks that attribute      | `None.append(1)`                     | Find why the value is `None`            |
| `NameError`                        | Variable not defined             | `print(total)`                       | Define it first, check typos            |
| `UnboundLocalError`                | Local var used before assignment | see [[#Gotchas]]                     | Use `global` or pass as parameter       |
| `FileNotFoundError`                | File path does not exist         | `open("nope.txt")`                   | Check path, use `pathlib.Path.exists()` |
| `PermissionError`                  | No access to file or folder      | `open("/etc/shadow")`                | Check permissions or path               |
| `ModuleNotFoundError`              | Package not installed or typo    | `import requessts`                   | `pip install` it or fix the name        |
| `ImportError`                      | Name not found inside module     | `from os import nope`                | Check the module's real API             |
| `StopIteration`                    | Iterator exhausted               | `next(iter([]))`                     | `next(it, default)`                     |
| `RecursionError`                   | Recursion without a base case    | `def f(): f()`                       | Add a base case or use a loop           |
| `AssertionError`                   | `assert` condition is false      | `assert x > 0`                       | Fix the data or the assumption          |
| `NotImplementedError`              | Abstract method not overridden   | `raise NotImplementedError`          | Implement it in the subclass            |
| `JSONDecodeError`                  | Invalid JSON text                | `json.loads("{bad")`                 | Validate the source, log the raw text   |
| `UnicodeDecodeError`               | Wrong file encoding              | `open(f).read()` on a non-UTF-8 file | `open(f, encoding="latin-1")`           |
| `ConnectionError` / `TimeoutError` | Network failure                  | `requests.get(url)` offline          | Retry with backoff, set `timeout=`      |
| `IndentationError`                 | Inconsistent indentation         | mixed tabs/spaces                    | Use 4 spaces everywhere                 |
| `KeyboardInterrupt`                | User pressed Ctrl+C              | long loop                            | Clean up in `finally`                   |

---
### Gotchas

> [!warning] `UnboundLocalError`
>
> ```python
> count = 0
> def inc():
>     count += 1      # UnboundLocalError: assignment makes `count` local
> ```
>
> Fix: pass `count` in and return it, or declare `global count` (avoid if possible).
