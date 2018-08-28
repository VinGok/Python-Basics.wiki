## Control Structures

Control structures are used for any deviation from conventional top-down style of executing commands. Python provides three types of control structures.
- if-elif-else
- for
- while

## if-elif-else statement
```diff
if boolean_expression1:
    block 1
elif boolean_expression2:
    block 2
...
elif boolean_expressionN:
    block N
else:
    else_suite
```

*Example*: Score to grade conversion

```diff
score = int(input("Enter the score: "))

if (score > 90):
    print ("Grade: A")
elif (score > 75):
    print ("Grade: B")
elif (score > 60):
    print ("Grade: C")
elif (score > 45):
    print ("Grade: D")
else:
    print ("Grade: F")
```

***

## for statement
Useful when the number of times a certain task is to be executed is predetermined
```diff
for variable in iterable:
    for_suite
else:
    else_suite
```

*Example*: Score to grade conversion for 6 courses

```diff
for i in range(1,7):
    score = int(input("Enter the score: "))

    if (score > 90):
        print ("Grade: A")
    elif (score > 75):
        print ("Grade: B")
    elif (score > 60):
        print ("Grade: C")
    elif (score > 45):
        print ("Grade: D")
    else:
        print ("Grade: F")

print("End of the score to grade conversion")

->>> Enter the score: 10
Grade: F
Enter the score: 30
Grade: F
Enter the score: 40
Grade: F
Enter the score: 68
Grade: C
Enter the score: 95
Grade: A
Enter the score: 34
Grade: F

```

**Nested for loop**: Print multiplication tables for 1 and 2
```diff
for i in range (1, 3):
    for j in range (1, 11):
        print ("{0} X {1} = {2}".format( i, j, i*j))
    print ("\n")

->>> 1 X 1 = 1
1 X 2 = 2
1 X 3 = 3
1 X 4 = 4
1 X 5 = 5
1 X 6 = 6
1 X 7 = 7
1 X 8 = 8
1 X 9 = 9
1 X 10 = 10


2 X 1 = 2
2 X 2 = 4
2 X 3 = 6
2 X 4 = 8
2 X 5 = 10
2 X 6 = 12
2 X 7 = 14
2 X 8 = 16
2 X 9 = 18
2 X 10 = 20
```
***


## while statement
Useful when the number of times a certain task is to be executed is unknown, but the termination condition is predetermined
```diff
while boolean_expression:
    while_suite
else:
    else_suite
```


*Example*: Convert the scores to grades until an invalid score (higher than 100) is entered

```diff
score = int(input("Enter the score: "))
while (score <= 100):
    
    if (score > 90):
        print ("Grade: A")
    elif (score > 75):
        print ("Grade: B")
    elif (score > 60):
        print ("Grade: C")
    elif (score > 45):
        print ("Grade: D")
    else:
        print ("Grade: F")

    score = int(input("Enter the score: "))
        
print("Ending the conversion since an invalid score was entered")

->>> Enter the score: 12
Grade: F
Enter the score: 34
Grade: F
Enter the score: 90
Grade: B
Enter the score: 100
Grade: A
Enter the score: 64
Grade: C
Enter the score: 122
Ending the conversion since an invalid score was entered
```

***

## In-loop control statements
These statements are used to control execution inside a loop. There are three types:
- break
- continue
- pass

***

## break statement
It is used to abruptly break out of a loop

Print all integers between two entered numbers until the first number divisible by 10 is encountered
```diff
x = int(input("Enter first number "))
y = int(input("Enter second number "))

for i in range(x, y+1):
    if (i%10 == 0):
        break
    print(i, end = " ")


->>> 12 13 14 15 16 17 18 19 
```

***

## continue statement
It is used to skip a block of statements

Print all integers from 0 to 100 which are not divisible by 5
```diff
for i in range(0,101):
    if (i%5 == 0):
        continue
    print(i, end = "  ")

->>> 1  2  3  4  6  7  8  9  11  12  13  14  16  17  18  19  21  22  23  24  26  27  28  29
31  32  33  34  36  37  38  39  41  42  43  44  46  47  48  49  51  52  53  54  56  57  58
59  61  62  63  64  66  67  68  69  71  72  73  74  76  77  78  79  81  82  83  84  86  87
88  89  91  92  93  94  96  97  98  99
```
***

## pass statement
It is used as a filler to be replaced by a functionality at a later point in time

```diff
x = int(input("Enter first number "))
y = int(input("Enter second number "))

for i in range(x, y+1):
   pass
```
***

**Programming Practice**
1. Print all the prime numbers from 0 to 1000.
2. Generate Fibonacci series upto 1000: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987
3. Input an integer **m** from the user. Print a matrix consisting of **m** rows as shown below. For example, if m = 5 print the following.

```diff
1
12
123
1234
12345
```


***

** Exception Handling
Python indicates errors and exceptional conditions by raising exceptions, although some third-party Python libraries use more old-fashioned techniques, such as “error” return values.
The built-in exception classes can be subclassed to define new exceptions; programmers are encouraged to derive new exceptions from the Exception class or one of its subclasses, and not from BaseException. More information on defining exceptions is available in the Python Tutorial under User-defined Exceptions.

*** Catching and Raising Exceptions
```diff
try:
   try_suite
except exception_group1 as variable1:
   except_suite1
...
except exception_groupN as variableN:
   except_suiteN
else:
   else_suite
finally:
   finally_suite

->>> while True print('It is True')
SyntaxError: invalid syntax
->>> 
Raising new exception

->>>raise new_exc from original_exc
e.g
raise ValueError('A very specific bad thing happened')
```
[[https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/Error_hierarchy.png]]

There must be at least one except block, but both the else and the finally blocks are optional. The else block’s suite is executed when the try block’s suite has finished normally—but it is not executed if an exception occurs. If there is a finally block, it is always executed at the end. Each except clause’s exception group can be a single exception or a parenthesized tuple of exceptions. For each group, the as variable part is optional; if used, the variable contains the exception that occurred, and can be accessed in the exception block’s suite.
If an exception occurs in the try block’s suite, each except clause is tried in turn. If the exception matches an exception group, the corresponding suite is executed. To match an exception group, the exception must be of the same type as the (or one of the) exception types listed in the group, or the same type as the (or one of the) group’s exception types’ subclasses. 
For example, if a KeyError exception occurs in a dictionary lookup, the first except clause that has an Exception class will match since KeyError is an (indirect) subclass of Exception . If no group lists Exception (as is normally the case), but one did have a LookupError , the KeyError will match, because KeyError is a subclass of LookupError . And if no group lists Exception or LookupError , but one does list KeyError , then that group will match. 

[[https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/ErrorHierarchy2.png]]
```diff
->>> 10 * (1/0)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ZeroDivisionError: division by zero
->>> 4 + spam*3
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'spam' is not defined
->>> '2' + 2
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: Can't convert 'int' object to str implicitly

->>> try:
-	10/0
-except ZeroDivisionError:
-	print("Zero division forbidden")

	
Zero division forbidden

->>> try:
-	10/0
-except Exception:
-	print("Zero division forbidden")

	
Zero division forbidden
->>> 

->>> try:
-	10/0
-except Exception as err:
-	print(err.args)

	
-('division by zero',)

In Python 3, you can chain Exceptions, which preserve tracebacks:

->>> raise RuntimeError('specific message') from error

->>> if 0 < distance <= RADIUS:
    #Do something.
->>> elif RADIUS < distance:
    #Do something.
->>> else:
+    raise AssertionError("Unexpected value of 'distance'!", distance)
```
*** Traceback
This method sets tb as the new traceback for the exception and returns the exception object. It is usually used in exception handling code like this:
```diff
try:
    ...
except SomeException:
    tb = sys.exc_info()[2]
    raise OtherException(...).with_traceback(tb)

->>> import sys, traceback
->>> def run_user_code(envdir):
-    source = input(">>> ")
-    try:
-        exec(source, envdir)
-    except:
-        print("Exception in user code:")
-        print("-"*60)
-        traceback.print_exc(file=sys.stdout)
-        print("-"*60)

->>> envdir = {}
->>> while True:
-	    run_user_code(envdir)

	    
+>>> def another_function():
-Exception in user code:
+------------------------------------------------------------
+Traceback (most recent call last):
+  File "<pyshell#8>", line 4, in run_user_code
+  File "<string>", line 1
+    def another_function():
                          ^
+SyntaxError: unexpected EOF while parsing
+------------------------------------------------------------
->>> pi()
+Exception in user code:
+------------------------------------------------------------
+Traceback (most recent call last):
+  File "<pyshell#8>", line 4, in run_user_code
+  File "<string>", line 1, in <module>
+NameError: name 'pi' is not defined
+------------------------------------------------------------
+>>> import math
+>>> math.pi()
+Exception in user code:
+------------------------------------------------------------
+Traceback (most recent call last):
+  File "<pyshell#8>", line 4, in run_user_code
+  File "<string>", line 1, in <module>
+TypeError: 'float' object is not callable
+------------------------------------------------------------
+>>> 

Choose right exception or more common

->>> a=[1,2,3]
->>> try:
-	print(a[5])
-except IndexError as err:
-	print(err.args)

	
('list index out of range',)
->>> try:
-	print(a[5])
-except Exception as err:
-	print(err.args)

	
('list index out of range',)
->>> try:
-	print(a[5])
-except ValueError as err:
-	print(err.args)

	
Traceback (most recent call last):
  File "<pyshell#65>", line 2, in <module>
    print(a[5])
IndexError: list index out of range
->>> try:
-	print(a[5])
-except LookupError as err:
-	print(err.args)

	
('list index out of range',)

->>> try:
-	print(a[5])
-except LookupError as err:
-	print("Be careful, the index is {}".format(err.args))

	
Be careful, the index is ('list index out of range',)

```
*** Nice exception-handling example
```diff
def read_data(filename):
    lines = []
    fh = None
    try:
       fh = open(filename, encoding="utf8")
       for line in fh:
           if line.strip():
               lines.append(line)
     except (IOError, OSError) as err:
        print(err)
        return []
     finally:
        if fh is not None:
           fh.close()
     return lines
```
***Raising exceptions
Exceptions provide a useful means of changing the flow of control. We can take advantage of this either by using the built-in exceptions, or by creating our own, raising either kind when we want to. Examples

1. raise exception(args)
1. raise exception(args) from original_exception
1. raise

When the third syntax is used, that is, when no exception is specified, raise will reraise the currently active exception—and if there isn’t one it will raise a TypeError .

*** Custom exceptions
Custom exceptions are custom data types (classes).
The syntax is
```diff
class exceptionName(baseException): pass

class FoundException(Exception): pass
try:
   for row, record in enumerate(table):
       for column, field in enumerate(record):
            for index, item in enumerate(field):
                if item == target:
                    raise FoundException()
except FoundException:
   print("found at ({0}, {1}, {2})".format(row, column, index))
else:
   print("not found")

```
*** More error types together
[[https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/exceptions.png]]

More see [[http://stackoverflow.com/questions/2052390/manually-raising-throwing-an-exception-in-python][here]] 
Description of all exceptions see [[https://docs.python.org/3/library/exceptions.html#bltin-exceptions][here]]

** Custom functions
Four kinds of functions can be created in Python: 
1. global functions - most common
1. local functions - (also called nested functions) are functions that are defined inside other functions. These functions are visible only to the function where they are defined
1. lambda functions -functions are expressions, so they can be created at their point of use; however, they are much more limited than normal functions.
1. methods - are functions that are associated with a particular data type and can be used only in conjunction with the data type

The general syntax for creating a (global or local) function is:
```diff
def functionName(parameters):
   suite

example

def heron(a, b, c):
   s = (a + b + c) / 2
   return math.sqrt(s * (s - a) * (s - b) * (s - c))

->>> import string
->>> letters=string.ascii_letters
->>> print(letters)
abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ

def letter_count(text, letters=string.ascii_letters):
   letters = frozenset(letters)
   count = 0
   for char in text:
       if char in letters:
           count += 1
   return count

->>> a
'vghsagdufg 67235hjsahsfa6dsa0-9023-5jksajkfbJ@$%^&&'
->>> def shorten(a, length=25, indicator="..."):

	text=a
	if len(text) > length:
		text = text[:length - len(indicator)] + indicator
	return text

the rest is defined by default

->>> shorten(a)
'vghsagdufg 67235hjsahs...'
->>> def shorten(text, length=25, indicator="..."):

	if len(text) > length:
		text = text[:length - len(indicator)] + indicator
	return text

->>> shorten(a)
'vghsagdufg 67235hjsahs...'

all is defined, order is followed

->>> shorten(a,12,"-")
'vghsagdufg -'

all is defined, order is different

->>> shorten(length=12,text=a,indicator="-")
'vghsagdufg -'

->>> shorten(length=12,text=a,"-")
-SyntaxError: positional argument follows keyword argument

->>> shorten(indicator="-",length=12,text=a)
'vghsagdufg -'

->>> shorten(a,12,"-")
'vghsagdufg -'
->>> 

```
This is followed also normally in Python and we do not realized it.
```diff
-open(filename, encoding="utf8")

but all parameters are
open(file, mode='r', buffering=-1, encoding=None, errors=None, newline=None, closefd=True, opener=None)

-open(filename, "r", None, "utf8", None, None, True)

but we keep the by default, so if no encoding - by default utf8

In text mode, if encoding is not specified the encoding used is platform dependent: --locale.getpreferredencoding(False) 
is called to get the current locale encoding. (For reading and writing raw bytes use binary mode and leave encoding unspecified.) 

** Lambda functions
The lambda operator or lambda function is a way to create small anonymous functions, i.e. functions without a name. These functions are throw-away functions, i.e. they are just needed where they have been created. Lambda functions are mainly used in combination with the functions /filter()/, /map()/ and /reduce()/.  

The general syntax of a lambda function is quite simple: 

/lambda argument_list: expression /

The argument list consists of a comma separated list of arguments and the expression is an arithmetic expression using these arguments. You can assign the function to a variable to give it a name. 

The following example of a lambda function returns the sum of its two arguments:

```diff
->>> l=lambda a,b,c,d: 2*a+3*b-5*c+5*d
->>> l(1,2,3,4)
13
->>> 
It is the same as
->>> def l(a,b,c,d):
-...     return 2*a+3*b-5*c+5*d
-... 
->>> l(1,2,3,4)
13
->>>

BUT
->>> 1(1,2,3,4) * l(5,6,9,7)
Traceback (most recent call last):
  File "<pyshell#28>", line 1, in <module>
    1(1,2,3,4) * l(5,6,9,7)
TypeError: 'int' object is not callable
->>> type(l)
<class 'function'>
->>> 
```
** Map
Lambda can be combined with e.g. map.
```diff
->>> C = [39.2, 36.5, 37.3, 38, 37.8]
->>> F = list(map(lambda x: (float(9)/5)*x + 32, C))
->>> F
[102.56, 97.7, 99.14, 100.4, 100.03999999999999]

->>> 9/5 * 39.2 + 32
102.56
->>> 
->>> a = [1,2,3,4]
->>> b = [17,12,11,10]
->>> c = [-1,-4,5,9]
->>> list(map(lambda x,y:x+y, a,b))
[18, 14, 14, 14]
->>> list(map(lambda x,y,z:x+y+z, a,b,c))
[17, 10, 19, 23]
->>> list(map(lambda x,y,z : 2.5*x + 2*y - z, a,b,c))
[37.5, 33.0, 24.5, 21.0]
->>> 
->>> a=[1,2,3,4]
->>> b=[8,9,1,3]
->>> f = list(map(lambda a,b: a if (a > b) else b,a,b))
->>> f
[8, 9, 3, 4]

```

** Filtering
The function 

/filter(function, sequence)/ 

```diff
->>> fibonacci = [0,1,1,2,3,5,8,13,21,34,55]
->>> odd_numbers = list(filter(lambda x: x % 2, fibonacci))
->>> print(odd_numbers)
[1, 1, 3, 5, 13, 21, 55]
->>> even_numbers = list(filter(lambda x: x % 2 == 0, fibonacci))
->>> print(even_numbers)
[0, 2, 8, 34]
->>> 

->>> even_numbers = list(filter(lambda x: x % 2 -1, fibonacci))
->>> print(even_numbers)
[0, 2, 8, 34]
->>> 
```
** Reducing
```diff
->>> import functools as f
->>> q=[47,11,42,13]
->>> f.reduce(lambda x,y: x+y, q)
113
->>> sum([47,11,42,13])
113
->>> q=[47,11,42,13]
->>> functools.reduce(lambda x,y: x+y, q)
113
->>> q=[[12,6],[19,22]]
->>> functools.reduce(lambda x,y: x+y, q)
[12, 6, 19, 22]
->>> q=[[[12,6],[55,16]],[19,22]]
->>> functools.reduce(lambda x,y: x+y, q)
[[12, 6], [55, 16], 19, 22]

while
->>> sum(q)
Traceback (most recent call last):
  File "<pyshell#49>", line 1, in <module>
    sum(q)
TypeError: unsupported operand type(s) for +: 'int' and 'list'
->>> 
```
Examples
```diff
->>> from functools import reduce
->>> f = lambda a,b: a if (a > b) else b
->>> reduce(f, [47,11,42,102,13])
102
->>> 
```
The logic of reduce
[[https://www.python-course.eu/images/reduce_diagram.png]]


