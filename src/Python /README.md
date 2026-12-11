# Python — concept notebooks

| Notebook | Topic |
|---|---|
| `01_Python_Basics.ipynb` | Setup, variables, data types, strings, input and casting, operators, Task 2 |
| `02_Python_Data_Structures.ipynb` | Lists, tuples, sets, dictionaries, Session-2 assignment and Codewars |
| `03_Python_Control_Flow_and_Loops.ipynb` | if / elif / else, for / while, break / continue, practical applications |
| `04_Python_Functions_Modules_Files.ipynb` | Functions, arguments, scope, recursion, lambda, modules, files, exceptions, workshop tasks |
| `05_Python_OOP.ipynb` | Classes, the four OOP pillars, dunder methods, MRO, final project tasks |

## Folder layout

`helpers/` holds the four class modules that `04_Python_Functions_Modules_Files.ipynb` imports in its *Modules* section: `info.py`, `countWords.py`, `passwordChange.py` and `math_basic.py`. The other notebooks need no files: file-handling examples write to a temporary folder.

The original `Session-*` folders were removed to keep the repo lean. Everything in them is covered by the notebooks, and the files are still in git history (for example commit `1afe902`): `git show 1afe902:"src/Python /Session-1/materials/Python.pdf" > Python.pdf`.
