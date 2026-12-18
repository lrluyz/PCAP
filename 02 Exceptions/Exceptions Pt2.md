# 1. Built-in Exceptions

Python 3 defines **63 built-in exceptions**, and all of them form a **tree-shaped hierarchy**. We can say that **the closer to the root an exception is located, the more general (abstract) it is**. In turn, the exceptions located at the branches' ends (we can call them **leaves**) are concrete.

![[BaseExceptions.png|500]]

# 2. Exception branch order

> [!important]
> The order of `except` branches matters: always place **more concrete exceptions before more general ones**.

## 2.1. Key Takeaways
- **General before concrete:** Doing this makes specific exception handlers unreachable and useless.
- **Code quality:** It makes your code messy and inconsistent.
- **Silent pitfall:** Python will not raise any error messages about this issue.

>[!warning]
>The **exception raised can cross function and module boundaries**, and travel through the invocation chain looking for a matching `except` clause able to handle it.

# 3. `raise`keyword

The instruction enables you to:
- Simulate raising exceptions
- Partially handle an exception and make another part of the code responsible for completing the handling (separation of concerns).
- Sintaxis: `raise [nombreExcepcion]`
* The `raise` instruction may also be utilized **inside the `except` branch** only; using it in any other context causes an error.

```python
# raise con exception definida
def retirar_dinero(monto):
    if monto <= 0:
        raise ValueError("ERRORRR!!")
        

try:
    retirar_dinero(-150)
except ValueError as e:
	print(e)
    print("Monto incorrecto")
    
```

# 4. `assert` keyword

How does it work?
* It evaluates the expression;
- ==🟡If the expression evaluates to `True`, or a non-zero numerical value, or a non-empty string, or any other value different than `None`, it won't do anything else.==
- Otherwise, it automatically and immediately raises an exception named AssertionError (in this case, we say that the assertion has failed)
- Sintaxis: `assert` `[expression a evaluar]`

>[!warning]
>**Assertions don't supersede exceptions or validate the data**

```python
import math

x = float(input("Enter a number: "))

# Si la evaluacion falla se dispara AssertionError y termina el programa
assert x >= 0.0

x = math.sqrt(x)

print(x)
```

# 5. Some useful locations

| Exception         | Location                                                    |
| ----------------- | ----------------------------------------------------------- |
| ArithmeticError   | BaseException ← Exception ← ArithmeticError                 |
| AssertionError    | BaseException ← Exception ← AssertionError                  |
| BaseException     | The most general (abstract) of all Python exceptions.       |
| IndexError        | BaseException ← Exception ← LookupError ← IndexError        |
| KeyboardInterrupt | BaseException ← KeyboardInterrupt                           |
| LookupError       | BaseException ← Exception ← LookupError                     |
| MemoryError       | BaseException ← Exception ← MemoryError                     |
| OverflowError     | BaseException ← Exception ← ArithmeticError ← OverflowError |
| ImportError       | BaseException ← Exception ← LookupError ← KeyError          |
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

### 5.1. Tree exceptions
```Python
def print_exception_tree(thisclass, nest = 0):
    if nest > 1:
        print("   |" * (nest - 1), end="")
    if nest > 0:
        print("   +---", end="")

    print(thisclass.__name__)

    for subclass in thisclass.__subclasses__():
        print_exception_tree(subclass, nest + 1)


print_exception_tree(BaseException)
```

