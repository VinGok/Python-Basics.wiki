## Functions

Suppose we want to execute the same block of code multiple time from different parts of a program.

```diff
## 20 lines of code
.
.

if (number1 > 0):
    print("positive number")
elif (number1 < 0):
    print("negative number")
else:
    print("zero")



## 30 lines of code
.
.

if (number2 > 0):
    print("positive number")
elif (number2 < 0):
    print("negative number")
else:
    print("zero")

## 20 lines of code
.
.

if (number3 > 0):
    print("positive number")
elif (number3 < 0):
    print("negative number")
else:
    print("zero")

```

Function is a block of code that can be reused any number of times in the program.

**Functions examples:**

```diff
def sign (number):
    if (number > 0):
        print(number, "is positive number")
    elif (number < 0):
        print(number, "is negative number")
    else:
        print("zero")


sign (20)
sign (30)
sign (-10)
```

We have already used built-in functions like print(), len(), etc.

**More examples:**

```diff
def addition (x, y):
    return x + y

c = addition (-3, +15)
print (c)
```

```diff
def prime (x):
    for i in range (2,x//2+1):
        if (x%i == 0):
            print (x, "is non-prime")
            break
    print (x, "is prime")

prime (31)
prime (28)
```

```diff
def consonants (x):
    count = 0
    for i in x:
        if i.lower() not in "aeiou" and i.isalpha():
            count = count + 1
    return count

a = "function example"
num = consonants (a)

print ("Number of consonants is ", num)
```

**General syntax**

```diff
## function definition
def function_name(parameters):
    block of codes 
    _return_ return_value

## function calling
value = function_name (arguments)
```

**Positional arguments** - Assignment of arguments based on positions of parameters in function definition.

```diff
def func(a, b, c, d):
    return a*b-c+d

num = func (1,2,3,4)
print(num)

num = func (4, 3, 1, 2)
print(num)

num = func (4, 3, 1)
print(num)
```

**Examples of Built-in functions with positional arguments:**

```diff
print(pow(2,3))

print(pow(3,2))
```  

```diff
x = [1, 2, 3]
y = ["a", "b", "c"]

print(list(zip(x, y)))

print(list(zip(y, x)))
```  

**Keyword arguments** - In certain scenarios, the arguments can be passed using the _same variable names_ as parameters. By doing so, one need not bother about the order of arguments.

```diff
def func(a, b, c, d):
    return a*b-c+d

num = func (b=1, d=2, a=3, c=4)
print(num)

num = func (d=2, a=3, b=1, c=4)
print(num)
```

**Examples of Built-in functions/methods with keyword arguments:**

```diff
x = ["this", "is", "python", "language"]
x.sort(reverse = True, key = len)
print(x)

x = ["this", "is", "python", "language"]
x.sort(key = len, reverse = True)
print(x)
```

**Hybrid positional-keyword arguments:** A combination of positional and keywords arguments can also be used. However, in  such cases, the positional arguments should always precede keyword arguments.

```diff
def func(a, b, c, d):
    return a*b-c+d

num = func (1, 2, c=3, d=4)
print(num)

num = func (c=3, d=4, 1, 2)
print(num)
```

**Examples of Built-in functions/methods with hybrid arguments:**

```diff
x = ("this", "is", "python", "language")
x_sort = sorted(x, reverse = True, key = len)
print(x_sort)

x = ("this", "is", "python", "language")
x_sort = sorted(x, key = len, reverse = True)
print(x_sort)
```

**Default parameters** - In many scenarios, it is convenient to provide default values to parameters in function definition. Passing arguments for default parameters can be skipped during function call. If an argument is passed for a default parameter, then the default value of parameter is overwritten. 

```diff
def func(a, b=2):
    return a+b

print(func(3))

print(func(3, 3))

print(func(a = 5))

print(func(3, b=4))

print(func(b=5, a=5))
```

In function definition, when a combination of default and non-default parameters is used, the non-default parameters should always precede the default ones.

```diff
def func(b=2, a):
    return a+b

print(func(5))
```

**Examples of Built-in functions/methods with default parameters:**

```diff
x = ("this", "is", "python", "language")

print(sorted (x))

print(sorted(x, reverse = True))

print(sorted(x, key = len))
```

**Scope of variables**

Variables initiated outside a function can be accessed from inside the function. However, variables initiated inside a function have no accessibility outside that function.

**Local** variables are those variables whose validity is only inside a function. On the other hand, **global** variables have identity both inside as well as outside a function.

Accessing global variables in a function
```diff
total = 100

def func(a):
    a = a + total
    return a

print(func(50))
```

Attempt to accessing local variables outside a function
```diff
def func(a):
    total = 100    
    
print(total)
```

Example of local and global variables with same variable names  
```diff
total = 100
print('Value before function {0}'.format(total))

def func():
    total = 200
    print ('Value inside function is {0}'.format(total))

func()
print ('Value outside function is {0}'.format(total))
```

Accessing globalizing variables inside a function 
```diff
total = 100
print('Value before function {0}'.format(total))

def func():
    global total
    total = 200
    print ('Value inside function is {0}'.format(total))

func()
print ('Value outside function is {0}'.format(total))
```

**Variable length arguments**
At times, one would need to have a variable length arguments in which case the asterisk operator * can be utilized. For example, *variable as a parameter refers to all arguments from the start (subjective) to end of arguments list.

```diff
## Using variable length arguments 
->>> def func (*a):
->>> 	for i in a:
->>> 		print (i)

->>> func (1, 2, 3, [4, 5, 'a', 'b'])
1
2
3
[4, 5, 'a', 'b']

->>> def func (a, *b):
->>> 	for i in b:
->>> 		print (i)

->>> func (1, 2, 3, [4, 5, 'a', 'b'])
2
3
[4, 5, 'a', 'b']

->>> def func (*a, *b):
->>> 	for i in b:
->>> 		print (i)
SyntaxError: invalid syntax

def func (*a, b):
->>> 	for i in b:
->>> 		print (i)

->>> func (1, 2, 3, [4, 5, 'a', 'b'])
TypeError: func() missing 1 required keyword-only argument: 'b'

->>> func (1, 2, 3, [4, 5, 'a', 'b'], b=36)
1
2
3
[4, 5, 'a', 'b']

## Using * operator while calling a function
->>> def func(arg1, arg2, arg3):
->>>     return arg1+arg2+arg3

->>> var = [1, 2, 3]
->>> func (*var)
6
```
**Lambda functions** - Quite often, simple (for example, without loops) operations can be implemented inline without using separate functions using lambda functions.

**General syntax**
## definition
func = lambda _parameter_: _operation_

## calling
func(_argument_)

```diff
## find square of a number
## using standard function
->>> def func (num):
->>>     return pow(num, 2)
->>> print(func(3))
9

## using lambda function
->>> func = lambda num: pow(num, 2)
->>> print(func(3))
9

## sort a list of strings in increasing order based on last character 
## using standard function
->>> def func (item):
->>>     return item[-1]
->>> print(sorted(['basics', 'of', 'python', 'lecture'], key = func))

## using lambda function
->>> print(sorted(['basics', 'of', 'python', 'lecture'], key = lambda e: e[-1]))
['lecture', 'of', 'python', 'basics']
```

## Programming Practice
**1.** Write a function that generates **n** integers based on the following values of **m**.

|Code |Pattern|
|-------|---------------------------------------------------------------------------------------|
|'P' |first **n** positive prime numbers|
|'O' |first **n** negative odd numbers|
|'E' |first **n** positive even numbers|
|'I' |first **n** negative integers|

If the inputted value of **m** does not match any of the values in the table, display appropriate message to the user.

**Example function calling**: _function_name_ (n = 15, m = 'P')

**2.** Write a function to print the Pascal triangle, where the number of rows in inputted from user (from 1 to 5). Below is the Pascal triangle with 5 rows. Please do not mess up with the shape of triangle :-) 
```diff
    1
   1 1
  1 2 1
 1 3 3 1
1 4 6 4 1
```

***

## Modules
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

**3.** Create a module named _prime_ that consists of a function to generate **n** prime numbers where n is the function parameter. From another program, generate prime numbers by importing _prime_ module.

**4.** Create a module for matrix multiplication, and display the resultant matrix from the importing program.

**5.** Create a module containing a functions for each of the below operations.
- Finding whether a string is palindrome,
- Finding whether two strings are anagrams,
- Finding all non-alphabetic characters in a string.