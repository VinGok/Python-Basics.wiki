## Identifiers
Variable names given for data type values. Identifiers point to the memory location that hold the data.

**Rules to follow while naming identifiers**
- The start character can be any alphabet ("a", "b", ..., "z", "A", "B", ..., "Z"), the underscore ("_"), as well as the alphabets from most non-English languages.
- Avoid using Python’s keywords, function names, data types (int, float, string, etc).
>**and, continue, except, global, lambda, pass, while,**\
**as, def, False, if, None, raise, with,**\
**assert, del, finally, import, nonlocal, return, yield,**\
**break, elif, for, in, not, True, class, else, from, is, or, try**

**Important**: Identifiers are *case-sensitive*.

```diff
## data pointed by the identifier
->>> a=120
->>> print(a)
120

## address of the memory location
->>> print(id(a))
1346189584

## input data from keyboard
->>> x = input ('Enter an integer: ')
Enter an integer: 135

->>> print(x)
135


## using function name as identifier
->>> input = 200
->>> print(input)
TypeError: 'int' object is not callable
```
***
## Data types

Data type deals with the form of data. Example: integer, floating, boolean, etc.

1. Basic
- **Integer**: integral values; Examples: 2, 100, -1000, etc.
- **Float**: fractional values; Examples: 2.0, 100.9999, -999.12, etc.
- **String**: single/multiple characters; Examples: 'python', 'basics', 'python-basics', etc.
2. Collection
- **List**: modifiable, ordered group of basic data types
- **Tuple**: un-modifiable, ordered group of basic data types
- **Set**: modifiable, unordered group of basic data types
- **Dictionary**: modifiable, unordered group of name-value pairs

***

No need to declare the data type of a identifier.

## Integer
- int: 10, 35, -499
- boolean: True, False

**Integer Operators and Functions**

|Syntax |Description|
|------------------------|----------------------------------------------------------------------------------|
|**x** + **y** |Adds number **x** and number **y**|
|**x** - **y** |Subtracts **y** from **x**|
|**x** * **y**|Multiplies **x** by **y**|
|**x** / **y**|Divides **x** by **y**; always produces a fractional quotient|
|**x** // **y**| Divides **x** by **y**; truncates any fractional part so always produces an integer result; see also the **round()** function|
|**x** % **y**| Produces the modulus (remainder) of dividing **x** by **y**|
|**x** ** **y**| Raises **x** to the power of **y**; see also the **pow()** functions|
|-**x**| Negates **x**; changes **x**'s sign if nonzero, does nothing if zero|
|abs(**x**)| Returns the absolute value of **x**|
|divmod(**x**, **y**)     |Returns the quotient and remainder of dividing **x** by **y** as a tuple of two integers|
|pow(**x**, **y**)  | Raises **x** to the power of **y** ; the same as the ** operator|


```diff
->>> a=120
->>> b=80
->>> c=50

->>> type(a)
<class 'int'>

->>> divmod(a, b)
(1, 40)

->>> a+b/c
121.6

->>> a = 30
->>> b = 50
->>> print("{0} plus {1} equals {2}".format(a, b, a+b))
30 plus 50 equals 80

## Accept integer input from keyboard 
->>> a = int(input("Enter a number "))
Enter a number 12
->>> print(a)
12
```

**Indentations have strict meaning. Do not use them unnecessarily!**

***
**Programming Practice**

**1.** Find out the sum of individual digits in a 6-digit integer.

**2.** Take four integers as inputs from keyboard: **integer1**, **integer2**, **integer3**, and **integer4**. Print the quotient and remainder when **integer1** raised to **integer2** is the dividend, and **integer4** raised to **integer3** is the divisor.

**3.** Write a program which will find all such numbers which are **divisible by 7 but are not a multiple of 5,between 2000 and 3200 (both included)**.
The numbers obtained should be printed in a comma-separated sequence on a single line.

***


##
**Integer Conversion Functions**

|Syntax |Description|
|-------------------|---------------------------------------------------------------------------------------|
|bin(i)| Returns the binary representation of int i as a string|
|hex(i)|Returns the hexadecimal representation of i as a string |
|int(x)| Converts object x to an integer; raises ValueError on failure—or TypeError if x ’s data type does not support integer conversion. If x is a floating-point number it is truncated.|
|int(s, base)| Converts str s to an integer; raises ValueError on failure. If the optional base argument is given it should be an integer between 2 and 36 inclusive. Returns the octal representation of i as a string|

**Base conversion**

1. Decimal to binary 
- Go on **dividing** decimal number **d** by 2 until it is no more divisible
- After each division, note down the reminders (1 or 0)
- At the end, write the reminders in reverse chronological order to get the binary equivalent of **d** </br></br>


2. Binary to decimal
- Associate each digit of binary number with 2<sup>x</sup>, where x = 0 for the rightmost digit and increases by 1 per digit to it's left
- **Multiply** each digit with the corresponding pow(2, x)
- Add all products to get the decimal number

3. Decimal to any
- Replace 2 in (1) by the current base

4. Any to decimal
- Replace 2 in (2) by the current base

5. ANY (non-decimal) to any (non-decimal)
- Convert ANY to decimal
- Convert decimal to any


```diff
->>> bin(10)
'0b1010'

->>> int('1010', 2)
10

->>> int('1010')
1010

->>> hex(14600926)
'0XDECADE'

```
##

**Integer Bitwise Operators**

|Syntax |Description|
|-------------------|---------------------------------------------------------------------------------------|
|i \| j | Bitwise OR of int i and int j ; negative numbers are assumed to be represented using 2’s complement|
|i ^ j| Bitwise XOR (exclusive or) of i and j|
|i & j| Bitwise AND of i and j|
|i << j| Shifts i left by j bits; like i * (2 <sup>j</sup>)|
|i >> j| Shifts i right by j bits; like i // (2<sup>j</sup>)|
##

**Boolean**
- Generates a truth value - *True* or *False*
- Examples: 1 > 2 - False, 10 > 5 - True.

**Boolean Operators**
- and - True only if all operands are True; else False
- or - False only if all operands are False; else True
- not - invert the operand's value

**Important**: Every data type is associated with a boolean value.
False - 0, 0.0, '', [], {}, (); True - all others

```diff
->>> a=True
->>> type(a)
<class 'bool'>

->>> a == 1
True

->>> b = 0.0
->>> not b
True

->>> b = 0.00000000000001
->>> not b
False
```

**Programming Practice**
4. Find out if a number is even or odd by extracting the unit digit.
5. 
***

## Floating point
Python provides three kinds of floating-point values
- the built-in *float* 
- *complex* - real and imaginary parts can be floating; Example: 1.1 + 4.5j
- *decimal* - higher precision than built-in float

```diff
->>> a = 1.1=4.5j
->>> type(a)
<class 'complex'>

->>> import math as m
->>> from decimal import Decimal as d
->>> m.pi
3.141592653589793

->>> d(m.pi)
Decimal('3.141592653589793115997963468544185161590576171875')

->>> type(d(m.pi))
<class 'decimal.Decimal'>

->>> 23/2.22
10.36036036036036

->>> d(23)/d(2.22)
Decimal('10.36036036036035944846546472')
```

**Math Module’s Functions and Constants**

|Syntax |Description|
|------------|-------------------------------------------------------------------------------|
|math.ceil(x) |Returns ⎡ x ⎤ , i.e., the smallest integer greater than or equal to x as an int|
|math.e| The constant e; approximately 2.718 281 828 459 045 1|
|math.exp(x)| Returns e<sup>x</sup>|
|math.floor(x) |Returns ⎣ x ⎦ , i.e., the largest integer less than or equal to x as an int|
|math.isinf(x) |Returns True if float x is ± inf (± ∞)|
|math.isnan(x) |Returns True if float x is nan (“not a number”)|
|math.pi |The constant π; approximately 3.141 592 653 589 793 1|
|math.sqrt(x) |Returns square root of x|

**Additional functions**

|Syntax |Description|
|------------|-------------------------------------------------------------------------------|
|math.acos(x)| Returns the arc cosine of x in radians|
|math.acosh(x) | Returns the arc hyperbolic cosine of x in radians|
|math.asin(x) |Returns the arc sine of x in radians|
|math.asinh(x) |Returns the arc hyperbolic sine of x in radians|
|math.atan(x) |Returns the arc tangent of x in radians|
|math.atan2(y, x) |Returns the arc tangent of y / x in radians|
|math.atanh(x) |Returns the arc hyperbolic tangent of x in radians|
|math.copysign(x,y) |Returns x with y's sign|
|math.cos(x) |Returns the cosine of x in radians|
|math.cosh(x) |Returns the hyperbolic cosine of x in radians|
|math.degrees(r) |Converts float r from radians to degrees|
|math.factorial(x) |Returns x!|
|math.fmod(x, y) |Produces the modulus (remainder) of dividing x by y ; this produces better results than % for float s|
|math.frexp(x)| Returns a 2-tuple with the mantissa (as a float) and n the exponent (as an int) so, x= m×2<sup>n</sup> ; see math.ldexp()|
|math.fsum(i) |Returns the sum of the values in iterable i as a float|
|math.hypot(x, y) |Returns square root of x<sup>2</sup> + y<sup>2</sup>|
|math.ldexp(m, n) |Returns m×2<sup>n</sup>|
|math.log(x, b) |Returns log x to the base b; b is optional and defaults to math.e|
|math.log10(x)| Returns log x to the base 10|
|math.log1p(x) |Returns log (1 + x) to the base e|
|math.modf(x) |Returns x's fractional and whole parts as two floats|
|math.pow(x, y) |Returns x<sup>y</sup> as a float|
|math.radians(d) |Converts float d from degrees to radians|
|math.sin(x) |Returns the sine of x in radians|
|math.sinh(x)| Returns the hyperbolic sine of x in radians|
|math.tan(x)| Returns the tangent of x in radians|
|math.tanh(x) |Returns the hyperbolic tangent of x in radians|
|math.trunc(x) |Returns the whole part of x as an int ; same as int(x)|

**Programming Practice**
3. Find out which of these has larger area: (i) circle with radius 10 units, (ii) square with side of 18 units.

## Complex Numbers
```diff
->>> i = 0.5j
->>> i.real
0.0

->>> i.imag
0.5

>>> i.conjugate()
-0.5j
```

## Decimal Numbers
Higher precision. Imported module, try _dir(decimal)_
```diff
->>> import decimal as d
->>> import math
->>> m.pi
3.141592653589793
->>> d.Decimal(math.pi)
Decimal('3.141592653589793115997963468544185161590576171875')

Decimal and e.g. float cannot be mixed.

->>> from decimal import Decimal as dd
->>> dd(23) / dd("1.05")
Decimal('21.9047619047619047619047619047619047619047619047619047619047619048')
->>> dd(23.15 / math.pi)
Decimal('7.3688738651547538438535411842167377471923828125')
```
***

**Start control functions and then continue from here**

## Strings
String is enclosed within single quote (**' '**) or double quote (**" "**) or triple quotes (**""" """**).
If you want to use the same quotes as a part of the string, the escape sequence **\** must precede the quotes.


```diff
->>> a = "This is Python Basics course"
->>> print(a)
This is Python Basics course

->>> print(len(a))
28

->>> a = 'It's a Thursday'
SyntaxError: invalid syntax

->>> a = 'It\'s a Thursday'
->>> print(a)
It's a Thursday

->>> b = "This is "Python Basics" course"
SyntaxError: invalid syntax

->>> b = "This is \"Python Basics\" course"
This is "Python Basics" course

->>> c = "This is Python Basics Course.
It runs every Thursday"
SyntaxError: EOL while scanning string literal

->>> c = """This is Python Basics Course.
It runs every Thursday"""
->>> print(c)
This is Python Basics Course.
It runs every Thursday
```

**Accessing characters**: Indexing in Python begins from 0 and not 1. Negative indexes also exist.

```diff
->>> a = "This is Python Basics course"
->>> print(a[5])
i

->>> print(a[-2])
s

->>> print(a[len(a)])
IndexError: string index out of range

->>> print(a[len(a)-1])
e

->>> print(a[-len(a)])
T
```

## Slicing and Striding
Slicing - extracting a continuous portion of the string

```diff
->>> a = "This is Python Basics course"
->>> print(a[5:10])
is Py

->>> print(a[-5:-2])
our

->>> print(a[:])
This is Python Basics course

->>> print(a[2:])
is is Python Basics course

->>> a[:8]
'This is '

->>> a[-2:7]
''

->>> print(a[9:2:-1])
yP si s

->>> print(::)
This is Python Basics course

->>> print(a[::-1])
esruoc scisaB nohtyP si sihT

->>> print(a[2::-1])
ihT
```

Striding - extracting a discontinuous portion of the string

```diff
->>> a = "This is Python Basics course"
->>> print(a[2:14:2])
i sPto

->>> print(a[-2:-14:-3])
soss

->>> print(a[-2:len(a):5])
s

->>> print(a[::2])
ti sPto aiscus
```

**Programming Practice**
4. From the following statement, choose every 3<sup>rd</sup> character starting from the 5<sup>th</sup> character until the end. **This is Python basics course running in Winter semester!**
5. From the above statement, choose every 2<sup>nd</sup> character between starting and 40<sup>th</sup> characters in the reverse order. 

**String Operators and Methods**

1. join
2. \+
3. \*
4. len

```diff
->>> a = "this is Python Basics course"
->>> print("-".join(a))
t-h-i-s- -i-s- -P-y-t-h-o-n- -B-a-s-i-c-s- -c-o-u-r-s-e

->>> print(a)
this is Python Basics course

->>> a = a + " running in winter semester"
->>> print(a)
this is Python Basics course running in winter semester

->>> a = "this is Python Basics course"
->>> a += " running in winter semester"
->>> print(a)
this is Python Basics course running in winter semester

->>> a = "this is Python Basics course"
->>> a *= 2
->>> print(a)
this is Python Basics coursethis is Python Basics course

->>> a = "this is Python Basics course"
->>> print(len(a))
28
```

|Syntax |Description|
|-----------------------------|------------------------------------------------------------------------------|
|s.count(t,start, end)|Returns the number of occurrences of string t in string s (or in the start:end slice of s)|
|s.index(t, start, end)| Returns the leftmost position of  t in s (or in the start:end slice of s ) or raises ValueError if not found. Use str.rindex() to search from the right. See str.find()|
|s.join(seq)| Returns the concatenation of every item in the sequence seq , with string s (which may be empty) between each one|
|s.lower() | Returns a lowercased copy of s ; see also str.upper()|
|s.strip(chars) | Returns a copy of s with leading and trailing whitespace (or the characters in str chars ) removed; str.lstrip() strips only at the start, and str.rstrip() strips only at the end|
|s.swapcase() | Returns a copy of string s with uppercase characters lowercased and lowercase characters uppercased; see also str.lower() and str.upper()|
|s.upper() | Returns an uppercased copy of s ; see also str.lower()|
|s.isalpha() |Returns True if s is nonempty and every character in s is alphabetic|
|s.replace(t, u, n) | Returns a copy of s with every (or a maximum of n if given) occurrences of string t replaced with string u|

**Additional Functions**

|Syntax |Description|
|-----------------------------|------------------------------------------------------------------------------|
|s.find(t,start, end) |Returns the leftmost position of t in s (or in the start:end slice of s ) or -1 if not found. Use str.rfind() to find the rightmost position. See also str.index()|
|s.capitalize() |Returns a copy of str s with the first letter capitalized; see also the str.title() method
|s.center(width,char)|Returns a copy of s centered in a string of length width padded with spaces or optionally with char (a string of length 1); see str.ljust() , str.rjust() , and str.format()__|
|s.encode(encoding,err)|Returns a bytes object that represents the string using the default encoding or using the specified encoding and handling errors according to the optional err argument bytes |
|s.endswith(x,start, end) |Returns True if s (or the start:end slice of s ) ends with str x or with any of the strings in tuple x ; otherwise, returns False . See also str.startswith(). |
|s.expandtabs(size) | Returns a copy of s with tabs replaced with spaces in multiples of 8 or of size if specified| 
|s.format(...) |Returns a copy of s formatted according to the given arguments. This method and its arguments are covered in the next subsection.|
|s.isalnum() |Returns True if s is nonempty and every character in s is alphanumeric|
|s.isdecimal() |Returns True if s is nonempty and every character in s is a Unicode base 10 digit|
|s.isdigit() |Returns True if s is nonempty and every character in s is an ASCII digit|
|s.isidentifier() |Returns True if s is nonempty and is a valid identifier|
|s.islower() |Returns True if s has at least one lowercaseable character and all its lowercaseable characters are lowercase; see also str.isupper()|
|s.isnumeric() |Returns True if s is nonempty and every character in s is a numeric Unicode character such as a digit or fraction|
|s.isprintable() |Returns True if s is empty or if every character in s is considered to be printable, including space, but not newline|
|s.isspace() |Returns True if s is nonempty and every character in s is a whitespace character|
|s.istitle() |Returns True if s is a nonempty title-cased string; see also str.title()|
|s.isupper() |Returns True if str s has at least one uppercaseable character and all its uppercaseable characters are uppercase; see also str.islower()|
|s.ljust(width,char) |Returns a copy of s left-aligned in a string of length width padded with spaces or optionally with char (a string of length 1). Use str.rjust() to right-align and str.center() to center. See also str.format()|
|s.maketrans() | Companion of str.translate() ; see text for details|
|s.partition(t) | Returns a tuple of three strings—the part of str s before the leftmost str t , t , and the part of s after t ; or if t isn’t in s returns s and two empty strings. Use str.rpartition() to partition on the rightmost occurrence of t .|
|s.split(t, n) |Returns a list of strings splitting at most n times on str t ; if n isn’t given, splits as many times as possible; if t isn’t given, splits on whitespace. Use str.rsplit() to split from the right—this makes a difference only if n is given and is less than the maximum number of splits possible.|
|s.splitlines(f) | Returns the list of lines produced by splitting s on line terminators, stripping the terminators unless f is True|
|s.startswith( x, start, end) | Returns True if s (or the start:end slice of s ) starts with str x or with any of the strings in tuple x ; otherwise, returns False . See also str.endswith() .|
|s.title() | Returns a copy of s where the first letter of each word is uppercased and all other letters are lowercased; see str.istitle()|
|s.translate() | Companion of str.maketrans() ; see text for details |
|s.zfill(w) | Returns a copy of s , which if shorter than w is padded with leading zeros to make it w characters long|


```diff
->>> a
'Tyrion Lanister'

->>> a.index("i")
3

->>> a.find("i")
3

->>> a.rfind("i")
10

->>> a.count("i")
2

->>> a.split(" ")
['Tyrion', 'Lanister']

```



```diff
->>> s="I have a cat her name is Tit and on the mat she loves to sit"
->>> s.count("m", 6) == s[6:].count("m")
True
->>> s.count("m", 6)
2
->>> s.count("m", 5, -3) == s[5:-3].count("m")
True

->>> s.split(" ")
['I', 'have', 'a', 'cat', 'her', 'name', 'is', 'Tit', 'and', 'on', 'the', 'mat', 'she', 'loves', 'to', 'sit']
```

**Program Examples**
1. Segregate upper case alphabets, lower case alphabets, and non-alphabets in a string.

```diff
name = "This is Python Basics course; it runs every Thursday."

lower = ""
upper = ""
special = ""

for i in name:
    if (i.isupper()):
        lower += i
    elif (i.islower()):
        upper += i
    else:
        special += i

print ("""Upper case alphabets: {0}
Lower case alphabets: {1}
Special characters: {2}""".format(upper, lower, special))

- >>> Upper case alphabets: hisisythonasicscourseitrunseveryhursday
Lower case alphabets: TPBT
Special characters:     ;    .
```

2. Print the word with the maximum length in a string.

```diff
name = """This is a very short paragraph which gives no useful information.
The point of this statement is to only make the paragraph long. However,
it's time to end it here!"""

higher = 0
count = 0
index = 0

for i in name:
    if (i.isupper() or i.islower()):
        count = count + 1
    else:
        if (count > higher):
            higher = count
            word = name[index-count: index]
        count = 0
    index = index+1

print("The word '{0}' consists of maximum number of {1} characters".format(word,higher))
                 
->>> The word 'information' consists of maximum number of 11 characters
```

**Programming Practice**

6. Find out which of these pairs form anagrams: (**mars**, **arms**), (**rite**, **tire**), (**goods**, **dogs**),
(**tan**, **train**)

7. Which of the following words are palindromes: **racecar**, **malayalam**, **study**, **civic**, **garnish**, **paternal**, **noon** 

8. ### two teams

You have to divide all your crew members into 2 teams with the next rules: those who are elder than 40 y.o. or younger than 20, should be on the first ship and all the others - on the second. It will helps the young sailors gain the experience of the elder colleagues. The input data will be the dictionary where keys will be the surnames of the sailors and the values will be their ages. After the crew formatting, you should sort all of the sailors in the alphabetical order in the each list of surnames.
Input: Dictionary with the sailors and their ages.
Output: List of the lists with 2 teams.

Example:
```diff
two_teams({
    'Smith': 34,
    'Wesson': 22,
    'Coleman': 45,
    'Abrahams': 19}) 
```