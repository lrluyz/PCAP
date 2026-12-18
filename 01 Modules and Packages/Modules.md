
# 1. Module

>[!note]  Definition
> A module is a file containing Python definitions and statements. The file name is the module name with the suffix `.py` appended. Within a module, the module’s name (as a string) is available as the value of the global variable `__name__`.
> 
> [`Python Libray`](https://docs.python.org/3/library/index.html)
> [`Module Index`](https://docs.python.org/3/py-modindex.html)

Each module consists of entities (like a book consists of chapters). These entities can be functions, variables, constants, classes, and objects.

## 1.1. Importing a module
- The `import` keyword lets you import modules into Python.
- The instruction may be located anywhere, but it must be placed **before the first use of any of the module's entities**.
### 1.1.1. Import entire module
```python
# Import a module
import math

# Import more than one module
import math, sys
```
### 1.1.2. Import some names
- The name or list of names of the entity/entities which are being imported into the namespace.
```python
from math import sin, pi
```
### 1.1.3. Import *
imports all entities from the indicated module, ==🟠except those beginning with an underscore (`_`)==.
```python
from math import *
```
### 1.1.4 Alias keyword (as)
- If you don´t like a particular name you can give it any name you like - this is called **aliasing**.
- After successful execution of an aliased import, the **original module name becomes inaccessible** and must not be used.
- ==🔴`as` Es el keyword==.

```python
import math as matematicas
from math import pi as CONSTANT_PI, sin as sine
```

# 2. Namespace
>[!note] Definition
> Space (understood in a non-physical context) in which some names exist and the names don't conflict with each other.

If the module of a specified name **exists and is accessible** (a module is in fact a **Python source file**), Python imports its contents, i.e., **all the names defined in the module become known**, but they don't enter your code's namespace.

This means that you can have your own entities named sin or pi and they won't be affected by the import in any way.

```python
import math

pi = 3.14

def sin(x):
    if 2 * x == pi:
        return 0.99999999
    else:
        return None

print(sin(pi/2))
print(math.sin(math.pi/2))
```

## 3. The dir function

The built-in function [`dir()`](https://docs.python.org/3/tutorial/modules.html#the-dir-function) is used to find out which names a module defines. 
- you can execute the function **directly in the Python console** (IDLE), without needing to write and run a separate script.
- It returns an alphabetically sorted list

```python
import math
dir(math)

>>> ['__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', 'acos', 'acosh', 'asin', 'asinh', 'atan', 'atan2', 'atanh', 'cbrt', 'ceil', 'comb', 'copysign', 'cos', 'cosh', 'degrees', 'dist', 'e', 'erf', 'erfc', 'exp', 'exp2', 'expm1', 'fabs', 'factorial', 'floor', 'fma', 'fmod', 'frexp', 'fsum', 'gamma', 'gcd', 'hypot', 'inf', 'isclose', 'isfinite', 'isinf', 'isnan', 'isqrt', 'lcm', 'ldexp', 'lgamma', 'log', 'log10', 'log1p', 'log2', 'modf', 'nan', 'nextafter', 'perm', 'pi', 'pow', 'prod', 'radians', 'remainder', 'sin', 'sinh', 'sqrt', 'sumprod', 'tan', 'tanh', 'tau', 'trunc', 'ulp']

```

## 4. Modulos importantes
Mas informacion en ➡️ [[Standard Library Modules]]
 
## 5. Anatomy of a module file

> [!abstract] Idea
> A module is a normal `.py` file. Four parts give it structure: a **shebang**, a **docstring**, **functions** to import, and a **`__name__` guard** for self-tests.

```python
#!/usr/bin/env python3                      # ① shebang

"""module.py: sums and products of lists"""  # ② docstring

def suml(the_list):                          # ③ importable function
    total = 0
    for element in the_list:
        total += element
    return total

def prodl(the_list):                         # ③ importable function
    prod = 1
    for element in the_list:
        prod *= element
    return prod

if __name__ == "__main__":                   # ④ runs only when executed directly
    print(suml([1, 2, 3]))                   # 6
    print(prodl([1, 2, 3]))                  # 6
```

| #   | Part             | Role                                                                        | Remember                                                                    |
| --- | ---------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| ①   | `#!` line        | Tells Unix-like systems (including macOS) which program interprets the file | For Python it's just a **comment**. Missing it can break web-server setups  |
| ②   | Docstring        | Briefly explains the module's purpose and contents                          | Goes **before** any instruction, imports included                           |
| ③   | Functions        | `suml()` and `prodl()` are available for `import`                           | `import module` → `module.suml(...)`                                        |
| ④   | `__name__` guard | Detects stand-alone execution and runs simple tests                         | `__name__` is `"__main__"` when run directly, the module name when imported |
|     |                  |                                                                             |                                                                             |

> [!tip] Other names for `#!`
> Shebang, shabang, hashbang, poundbang and even hashpling.