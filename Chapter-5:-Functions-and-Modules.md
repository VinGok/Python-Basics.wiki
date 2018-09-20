**Modules**
- Chunks of code that can be used by any Python program
- They can be thought of as being similar to functions except for their scope. While functions can be used anywhere in the program it is defined in, modules can be used by any program.
- Already used built-in modules like _math_ and _decimal_ for mathematical operations with _float_ and _decimal_ data types, respectively.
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

## import multiple modules
->>> import math, sys

## module aliasing
->>> import math as m
->>> m.floor(16.59)
16

## import multiple modules with aliasing
->>> import math as m, sys as s
```


**Important note**: Import the entire module not specific objects to avoid name clashes.

 **Rules for creating custom modules**
- File with .py extension can be used as module, and should be loaded in system path (_sys.path_)
- Module name = file name (without the extension)

 ```diff
## file name sum_digits.py saved in system path
->>> def sum_of_digits(num):
->>>     total = 0
->>>     for i in str(num):
->>>         total += int(i)
->>>     return total

## another file
->>> import sum_digits
->>> print(sum_digits.sum_of_digits(1345))
13
```
***

## Programming Practice

**1.** Create a module named _prime_ that consists of a function to generate **n** prime numbers where n is the function parameter. From another program, generate prime numbers by importing _prime_ module.

**2.** Create a module for matrix multiplication, and display the resultant matrix from the importing program.

**3.** Create a module containing a functions for each of the below operations.
- Finding whether a string is palindrome,
- Finding whether two strings are anagrams,
- Finding all non-alphabetic characters in a string.