**Modules**
- Chunks of code that can be used by any Python program
- They can be thought of as being similar to functions except for their scope. While functions can be used anywhere in the program it is defined in, modules can be used by any program.
- Already used modules like _math_ and _decimal_ for mathematical operations with _float_ and _decimal_ data types, respectively.
- Accessed using _import_ command that executes the codes in the imported module, and makes the entire module available to the importing program.
- Specific objects can be imported using _from_.

Example:

```diff
## sys module stores all python interpreter related information
->>> import sys
->>> print(sys.path)


->>> import math
->>> print(math.floor(3.45))
3

## importing a specific function
->>> from math import floor
->>> print(floor(3.45))
3

## importing all objects 
->>> from math import *
->>> print(factorial(5))
120
```

**Important note**: Import the entire module not specific objects to avoid name clashes.

 