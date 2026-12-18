
> [!note] Definition
> Packages are a way of structuring Python’s module namespace by using “dotted module names”. 

Enables the coupling of several related modules under one common name. Such a container can be distributed as-is (as a batch of files deployed in a directory sub-tree) or it can be packed inside a zip file.

For example, The module name `A.B` designates a submodule named `B` in a package named `A`.

> [!example] 
>
> ```python
> import urllib.request                 # package urllib, submodule request
>
> print(urllib.request.__name__)        # 'urllib.request'
> ```
>
> Names can nest more than one level:
>
> ```python
> import xml.etree.ElementTree as ET    # xml (package) → etree (subpackage) → ElementTree (module)
> ```

## 1. \_\_pycache\__

When Python imports a module for the first time, it **translates its contents into a somewhat compiled shape**. The file doesn't contain machine code - it's internal Python **semi-compiled code**, ready to be executed by Python's interpreter. 

This file name is (more or less) ==🟠moduleName.cpython-xy.pyc== where x and y are digits derived from the Python version (e.g., they will be 3 and 8 if you use Python 3.8).

>[!note]
>The name of the file is the same as your module's name. The part after the first dot says which Python implementation has created the file (CPython here) and its version number. The last part (pyc) comes from the words _Python_ and _compiled_.

This file is placed nside the folder named \_\_pycache\_\_

## 2. \_\_main\_\_

- when you run a file directly, its `__name__` variable is set to `__main__`;
- when a file is imported as a module, its `__name__` variable is set to the file's name (excluding .py)
## 3. \_\_init.py\__

**Packages, like modules, may require initialization**. 

>[!important]
>Python expects that there is a file with a very unique name inside the package's folder: \_\_init\_\.py. **The presence of the \_\_init.py\_\_ file finally makes up the package**.
>

- The content of the file is executed when any of the package's modules is **imported**. 
- You can put it anyway in the tree folders, but Python expects that there is only a file with a very unique \_\_init.py\_\_



