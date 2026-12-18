
# 1. Class
The definition begins with the keyword `class`, followed by an **identifier** which will name the class. Next, you add a **colon** (:). The content inside the block define all the class's properties and activities.

The `pass` keyword fills the class with nothing. It doesn't contain any methods or properties.
```python
class TheSimplestClass:
	# This is an empty class; Doesn´t contain any methods or properties
pass
```

## 1.1. Constructor method
The constructor should know everything about the object's structure, and must perform all the needed initializations.

```python
class Stack:
	def __init__(self):
		print("Hi!")

stack_object = Stack()
```

>[!important]
>- the constructor's name is always `__init__`;
>- it has to have **at least one parameter**

## 1.2. Methods
All methods have to have a parameter named `self` at the first position of the parameters list.
**It allows the method to access entities (properties and activities/methods) carried out by the actual object**.

>[!warning]
>Omitting the `self`keyboard will raise a TypeError exception. 
>TypeError: print_list() takes 0 positional arguments but 1 was given.

```python
class Stack:
    def __init__(self):
        self.__stack_list = []

	def print_list(self):
		print(self.__stack_list)

stack_object = Stack()

print(len(stack_object.print_list()))

```

# 2. Encapsulation
When any class component has a **name starting with two underscores (`__`), it becomes private** - this means that it can be accessed only from within the class.

```python
class Stack:
    def __init__(self):
        self.__stack_list = []


stack_object = Stack()

# AttributeError: 'Stack' object has no attribute '__stack_list' or 'stack_list'
print(len(stack_object.stack_list))
print(len(stack_object.__stack_list))

```


# 3.  Inheritance
>[!Definition]
>Passing attributes and methods from the superclass (defined and existing) to a newly created class, called the subclass. In other words, inheritance is a way of building a new class, not from scratch, but by using an already defined repertoire of traits.

Just define a new subclass pointing to the class which will be used as the superclass. ==🟢**Each class is considered to be a subclass of itself**.==

```python
class DerivedClassName(modname.BaseClassName):
	pass
```

Python forces you to **explicitly invoke a superclass's constructor**.
```python
class AddingStack(Stack):
    def __init__(self):
	    # Superclass constructor
        Stack.__init__(self)
        self.__sum = 0
```

Python has two built-in functions that work with inheritance, and a operator
- Use [`isinstance()`](https://docs.python.org/3/builtins/functions.html#isinstance "isinstance") to check an instance’s type.
- Use [`issubclass()`](https://docs.python.org/3/builtins/functions.html#issubclass "issubclass") to check class inheritance.
- The `is` operator checks whether two variables (`object_one` and `object_two` here) refer to the same object.

```Python
class A:
	def __str__(self):
		return "objA"

class B(A):
	def __str__(self):
		return "objB"

objA = A()
objB = B()
objC = objB

# Logica similar para issubclass e is
print("---isinstance---")
print("\tA\t", end="")
print("B\t")
for obj in[objA, objB]:
	print(obj, end="\t")
	for clas in[A, B]:
		print(isinstance(obj, clas), end="\t")
	print()

--isinstance---
        A       B
objA    True    False
objB    True    True

---issubclass(clas1, clas2)---
        A       B
A       True    False
B       True    True

---obj1 is obj2---
        objA    objB    objC
objA    True    False   False
objB    False   True    True
objC    False   True    True
```

## 3.1.   Name mangling

> [!abstract] Rule
> Inside the body of a class, any name that **starts with two underscores** (and does not end with two) is rewritten by Python as:
>
> `__name` → `_ClassName__name`
>
> Purpose: avoid **accidental** name collisions between a class and its subclasses. It is **not** real privacy.

### 3.1.1. Ejemplos

| Name written in class `A` | Stored as | Mangled?                               |
| ------------------------- | --------- | -------------------------------------- |
| `x`                       | `x`       | No                                     |
| `_x`                      | `_x`      | No (only a convention: "internal use") |
| `__x`                     | `_A__x`   | **Yes**                                |
| `__x__`                   | `__x__`   | No (special "dunder" names)            |



# 4.  Method Reference Order (MRO)

A **method reference** is resolved by searching for an attribute in the corresponding class.

Python follows these steps:
1. Search for the attribute in the current class.
2. If not found, search in its base classes following the **Method Resolution Order (MRO)**.
3. The reference is valid if the result is a **function object**.

> [!important] Core Rule
> When resolving `instance.method`, Python searches the **class** of the object first, then walks through its **base classes** following the. The reference is valid if the found attribute is a **function object** (which becomes bound to `instance`).

## 4.1. Lookup Order
1. **Current class** (`Perro`)
2. **Base classes from left to right** (`Terrestre`, then `Mamifero`)
3. **Shared ancestors** (`Animal`, then `object`)
4. ==🟠Use `ClassName.__mro__` or `ClassName.mro()` to inspect the exact search sequence.==

---
## 4.2 Example

### 4.2.1. Single Inheritance & Non-Function Attributes
```python
class Animal:
    def sleep(self):
        return "Zzz..."


class Dog(Animal):
    legs = 4  # Data attribute, NOT a function


buddy = Dog()

ref = buddy.sleep  # Found in Animal (function) -> valid bound method
print(ref())       # Zzz...
print(buddy.legs)  # 4 (valid attribute, but calling buddy.legs() raises TypeError)
```

### 4.2.2. Multiple Inheritance (Left-to-Right Priority)
```python
class Animal:
    def move(self):
        return "General movement"


class Terrestrial(Animal):
    def move(self):
        return "Walks on land"


class Mammal(Animal):
    def move(self):
        return "Moves as a mammal"


class Dog(Terrestrial, Mammal):
    pass


buddy = Dog()
print(buddy.move())  # Walks on land (Terrestrial comes before Mammal)
print(Dog.__mro__)   # (Dog, Terrestrial, Mammal, Animal, object)
```
## 4.3. Quick Notes
- **Missing attribute:** Raises `AttributeError` after exhausting the MRO.
- **Not a function:** Finding an `int`/`str` attribute succeeds as an attribute lookup, but calling it with `()` raises `TypeError: '...' object is not callable`.
- **Order matters:** Swapping bases to `class Dog(Mammal, Terrestrial):` reverses priority between those two classes.

## 5. Attributes
In contrast to other programming languages, **you may not expect that all objects of the same class have the same sets of properties**.

Python provides a function which is able to safely check if any object/class contains a specified property:`hasattr`.

```Python
class ExampleClass:
    a = 1
    def __init__(self, val):
        if val % 2 != 0:
            self.b = 1
        else:
            self.c = 1

example_object = ExampleClass(1)

print(example_object.a) # 1
print(example_object.b) # 1
#print(example_object.c) #`AttributeError: 'ExampleClass' object has no attribute 'c'`

print(hasattr(example_object, 'a')) # True 
print(hasattr(example_object, 'b')) # True
print(hasattr(example_object, 'c')) # False

print(hasattr(ExampleClass, 'a')) # True
print(hasattr(ExampleClass, 'b')) #False, solo existe en la instancia
print(hasattr(ExampleClass, 'c')) #False, solo existe en la instancia

```

## 6. Methods
```Python
class Classy:
    def visible(self):
        print("visible")
    
    def __hidden(self):
        print("hidden")


obj = Classy()
obj.visible()

try:
    obj.__hidden()
except:
    print("failed")

obj._Classy__hidden()

# visible
# failed
# hidden

```

### 6.1. Some attributes
The `__name__` attribute is absent from the object - **it exists only inside classes**.
```Python
class Classy:
    pass

print(Classy.__name__)

obj = Classy()
print(type(obj).__name__)
print(obj.__name__) # AttributeError: 'Classy' object has no attribute '__name__'

```

`__module__` is a string, too - it **stores the name of the module which contains the definition of the class**.

```Python
print(Classy.__module__)
```

`__bases__` is a tuple. The **tuple contains classes** (not class names) which are direct superclasses for the class. **only classes have this attribute** - objects don't.

```Python
class SuperOne:
    pass


class SuperTwo:
    pass


class Sub(SuperOne, SuperTwo):
    pass


def printBases(cls):
    print('( ', end='')

    for x in cls.__bases__:
        print(x.__name__, end=' ')
    print(')')


printBases(SuperOne)
printBases(SuperTwo)
printBases(Sub)
```

# 7. Composition
>[!Definition]
>Is the process of composing an object using other different objects. Pprojects a class as a container able to store and use other objects (derived from other classes) where each of the objects implements a part of a desired class's behavior.
>==🔴It models a **"has-a"** relationship.==

- Inheritance → **"is-a"** (`class Dog(Animal)`)
- Composition → **"has-a"** (`class Car` has an `Engine`)

### 7.1. Basic Example
```python
class Engine:
    def __init__(self, hp):
        self.hp = hp

    def start(self):
        return "Engine started"


class Car:
    def __init__(self, brand, hp):
        self.brand = brand
        self.engine = Engine(hp)   # composition: Car HAS an Engine

    def start(self):
        return f"{self.brand}: {self.engine.start()}"


c = Car("Ford", 150)
print(c.start())        # Ford: Engine started
print(c.engine.hp)      # 150
```

### 7.2. Key Points
- The contained object is stored in an **instance attribute** (`self.engine`).
- Access is done by **chaining**: `car.engine.hp`.
- The container **delegates** work to the contained object (`self.engine.start()`).
- Contained objects can be created **inside** `__init__` (strong ownership) or **passed in** as an argument (looser coupling).

```python
class Car:
    def __init__(self, engine):   # injected
        self.engine = engine
```

### 7.3. Composition vs Inheritance
|                       | Inheritance           | Composition                    |
| --------------------- | --------------------- | ------------------------------ |
| Relationship          | is-a                  | has-a                          |
| Syntax                | `class B(A)`          | `self.a = A()`                 |
| Coupling              | Tight                 | Loose                          |
| `isinstance(b, A)`    | `True`                | `False`                        |
| Access to A's methods | Direct (`b.method()`) | Via attribute (`b.a.method()`) |

### 7.4. PCAP Traps
1. **Composition does NOT create an is-a link:**
   ```python
   isinstance(Car("Ford", 150), Engine)   # False
   ```
2. **Methods are not inherited:** `car.hp` raises `AttributeError`; you need `car.engine.hp`.
3. **Shared mutable objects:** if the same object is passed to two containers, both see the changes.
   ```python
   e = Engine(100)
   a, b = Car2(e), Car2(e)
   a.engine.hp = 200
   print(b.engine.hp)   # 200  (same object!)
   ```
4. **Private attributes (name mangling):** `self.__engine` becomes `_Car__engine`.
5. `vars(obj)` / `obj.__dict__` shows the contained object as an attribute (as a reference, not a copy).