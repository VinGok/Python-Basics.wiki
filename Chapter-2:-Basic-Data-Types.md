## Identifiers
Variable names given for data type values. Identifiers point to the memory location that hold the data.

**Rules to follow while naming identifiers**
- The start character can be any alphabet ("a", "b", ..., "z", "A", "B", ..., "Z"), the underscore ("_"), as well as the alphabets from most non-English languages.
- Avoid using Python’s keywords, function names.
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

**Indentations have strict meaning. Do not use them unnecessarily!**

***
## Data types

Data type specifies the form of data. Examples: integer, floating, boolean, etc.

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
|**x** // **y**| Divides **x** by **y**; truncates any fractional part so always produces an integer result|
|**x** % **y**| Produces the modulus (remainder) of dividing **x** by **y**|
|**x** ** **y**| Raises **x** to the power of **y**; see also the **pow()** functions|
|abs(**x**)| Returns the absolute value of **x**|
|pow(**x**, **y**)  | Raises **x** to the power of **y** ; the same as the ** operator|


```diff
->>> a=120
->>> b=80
->>> c=50

->>> type(a)
<class 'int'>

->>> a+b/c
121.6

->>> a+b//c
121

->>> a = 3
->>> a += 2
->>> print(a)
5

->>> a = 3
->>> a *= 2
->>> print(a)
6

->>> a = 30
->>> b = 50
->>> print(a, "plus", b, "equals to", a+b)
30 plus 50 equals to 80


## Convert user-input to integer 
->>> a = int(input("Enter a number "))
Enter a number 12
->>> print(a)
12
```

**Example**: Write a Python program to add the two digits of a 2-digit user-input integer.

***
**Programming Practice**

**1.** Find out the sum of individual digits in a 6-digit integer.

**2.** Compute the Euclidean distance between the points (2, 2) and (3, 5).
***

## Boolean
- Generates a truth value - *True* or *False*
- Examples: 1 > 2 - False, 10 > 5 - True.

**Boolean Operators**
- and - True only if all operands are True; else False
- or - False only if all operands are False; else True
- not - invert the operand's value

```diff
->>> a=True
->>> type(a)
<class 'bool'>

->>> a = 1
->>> a == 1
True

->>> num1 = 13
->>> num2 = 25
->>> num1 > num2
False

->>> num1 <= num2
True


## Checking for equality
->>> num1 = -25
->>> num2 = num1
->>> num1 == num2
True

->>> not (num1+num2 <= 0)
False

## Not equal to condition
->>> 26.55 != 26.555
True 

->>> (1 <= 2) and (10 == 10.0)
True 

->>> (2+3 == 6) or (5//2 == 2)
True
```
***

**Jump to [Control Structures](https://github.com/VinGok/Python-Basics/wiki/Chapter-4:-Control-Structures) and return to this point** 

**Base Conversion Functions**

|Syntax |Description|
|-------------------|---------------------------------------------------------------------------------------|
|bin(i)| Returns the binary representation of int **i** as a string|
|hex(i)|Returns the hexadecimal representation of **i** as a string |
|oct(i)|Returns the octal representation of **i** as a string |
|int(i)| Converts object **i** to an integer; raises ValueError on failure—or TypeError if **i**'s data type does not support integer conversion. If **i** is a floating-point number, the fractional part it is truncated.|
|int(i, base)         | Converts string **i** to an integer; raises ValueError on failure. The base argument should be an integer between 2 and 36 inclusive.|

**Steps for base conversion**

1. Decimal to binary 
- Go on **dividing** decimal number **d** by 2 until it is no more divisible
- After each division, note down the remainders (1 or 0)
- At the end, write the remainders in reverse chronological order to get the binary equivalent of **d** </br></br>


2. Binary to decimal
- Associate each digit of binary number with 2<sup>x</sup>, where x = 0 for the rightmost digit and increases by 1 per digit to it's left
- **Multiply** each digit with the corresponding pow(2, x)
- Add all products to get the decimal number

3. Decimal to any
- Replace 2 in (1) by the current base

4. Any to decimal
- Replace 2 in (2) by the current base


```diff
->>> bin(10)
'0b1010'

->>> int('1010', 2)
10

->>> int('1010')
1010

->>> int('giraffe',20)
ValueError: invalid literal for int() with base 20: 'giraffe'

->>> int('giraffe',28)
8036858914
```

##Programming Practice 
3. Convert 120 in octal to hexadecimal number system.
 
***

## Floating point
Python provides different types of floating-point values
- the built-in *float* 
- *decimal* - higher precision than built-in float

```diff
->>> a = 1.1
->>> type(a)
<class 'float'>

->>> a = 1.1 + 3
->>> print(a)
4.1

->>> a = 1.1/2
->>> print(a)
0.55

->>> a = float(input("Enter a number: "))
->>> Enter a number: 12.456
->>> print(a)
12.456

->>> int(2.333)
2

->>> float(2)
2.0
```


**Math Module’s Functions and Constants**

All functions and operations used with integers can be used with float: **+**, **-**, *, **/**, **//**, **%**, **abs**, **pow**.

|Syntax |Description|
|------------|-------------------------------------------------------------------------------|
|math.ceil(x) |Returns the smallest integer greater than or equal to x as an int|
|math.floor(x) |Returns the largest integer less than or equal to x as an int|
|math.sqrt(x) |Returns square root of x|

```diff
->>> import math
->>> math.ceil(2.3)
3

->>>math.floor(2.3)
2

->>> math.sqrt(9)
3.0
```

**Additional functions**

|Syntax |Description|
|------------|-------------------------------------------------------------------------------|
|math.pi |The constant π; approximately 3.141 592 653 589 793 1|
|math.e| The constant e; approximately 2.718 281 828 459 045 1|
|math.exp(x)| Returns e<sup>x</sup>|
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
|math.isinf(x) |Returns True if float x is ± inf (± ∞)|
|math.isnan(x) |Returns True if float x is nan (“not a number”)|

## Decimal Numbers

Used to work with higher precision floating point numbers.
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

## Strings
String is enclosed within single quotes (**' '**) or double quotes (**" "**) or triple quotes (**""" """**).
If you want to use the same quotes as a part of the string, use escape sequence **\\** preceding the quotes in the text.


```diff
->>> a = "This is Python Basics course"
->>> print(a)
This is Python Basics course

->>> type(a)
<class 'str'>

->>> a = "Python"
->>> print(len(a))
6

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
->>> print(a[1])
h

->>> a = "This is Python Basics course"
->>> print(a[len(a)])
IndexError: string index out of range

->>> print(a[len(a)-1])
e

->>> print(a[-2])
s

->>> print(a[-len(a)])
T
```

**Conversion**: String conversion to and from int, and float.

```diff
->>> a = float('12.34')
->>> print(a, type(a))
12.34 <class 'float'>

->>> a = str(12.34)
->>> print(a, type(a))
12.34 <class 'str'>

->>> a = int('12')
->>> print(a, type(a))
12 <class 'int'>

->>> a = str(12)
->>> print(a, type(a))
12 <class 'str'>

->>> a = int('12.34')
ValueError: invalid literal for int() with base 10: '12.34'
```



Accessing digits from integers through strings:

```diff
->>> a = 150
->>> int(str(a)[0]) + int(str(a)[1]) + int(str(a)[2])
6
```


**for loop with strings**
```diff
text = "This is Python Basics course"
for i in text:
    print (i)
```

**Output:**
```diff
T
h
i
s
 
i
s
 
P
y
t
h
o
n
 
B
a
s
i
c
s
 
c
o
a
r
s
e
```

```diff
text = "This is Python Basics course"
for i in range (0, len(text)):
    print (text[i])
```

**Output:**
```diff
T
h
i
s
 
i
s
 
P
y
t
h
o
n
 
B
a
s
i
c
s
 
c
o
a
r
s
e
```

**Examples:**

Write a Python program to count the number of words in a user-input sentence.

```diff
text = "This is Python Basics course"
spaces = 0

for i in text:
    if (i == " "):
        spaces = spaces+1

print("Word count: ",spaces+1)
```

**Output:**
```diff
5
```

**Programming Practice**

**5.** Print the count of user-input character in a user-input string.


**String Operators and Methods**

1. join
2. \+
3. \*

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
->>> a = a + " running in winter semester"
->>> print(a)
this is Python Basics course running in winter semester

->>> a = "this is Python Basics course"
->>> a = a * 2
->>> print(a)
this is Python Basics coursethis is Python Basics course

->>> a = "this is Python Basics course"
->>> print(len(a))
28
```

Write a Python program to extract only the last word of a string.

```diff
text = input("Enter the text: ")
last_word = ""
for i in range (-1,-len(text),-1):
    if (text[i] == " "):
        break

for j in range(i+1,0):
    last_word = last_word + text[j]

print(last_word)
```

**Programming Practice**

**5.** Write a program to eliminate the characters with divisible-by-5 index from a user-input string.

**6.** Write a Python program to replace all vowels by * from a user-input string.

***

**Immutability** - Once assigned, the value of an object cannot be altered. Int, float, boolean, and strings are all immutable.

```diff
->>> a = "Python"
->>> a[1] = "m"
TypeError: 'str' object does not support item assignment

->>> a = "Python"
->>> a = a + " Basics"
->>> print(a)
Python Basics

->>> a = "Python"
->>> id(a)

->>> a = a + " Basics"
->>> id(a)
``` 

**ASCII representation**: How computer understands characters in a string? 

Every character (numeric and non-numeric) is represented using a number.

|Character |ASCII Code|Character |ASCII|
|------------|-------------------------|------------|-------------------------|
|A |65| a | 97|
|B |66| b | 98|
|C |67| c | 99|
|: |:| : | :|
|Z |90| z | 122|

```diff
->>> print(ord('A'))
65

->>> print(ord('!'))
33

->>> print(ord(':'))
58

->>> print(chr(97))
a

->>> print(chr(125))
}
```

**Example:** Count the number of vowels in a string.

```diff
text = "This is Python Basics course"
vowels = 0

for i in text:
    if (i in ('a','e','i','o','u','A','E','I','O','U')):
        vowels = vowels + 1

print("Number of vowels is ", vowels)
```

**Example:** Count the number of upper-case characters in a string 

```diff
text = "This is Python Basics course"
count = 0

for i in text:
    if (ord(i) >= 65 and ord(i) <= 90):
        count = count + 1

print("Number of upper-case characters is ", count)
```

**Example:** Change the case of a user-input character in a user-input string.

```diff
text = input ("Enter a string: ")
char = input ("Enter a character: ")

text_changed = ""

if ((ord(char) < ord('A')) or (ord(char) > ord('Z')) and (ord(char) < ord('a')) or (ord(char) > ord('z'))):
    print("Case-changed statement: ", text)

else:
    for i in text:
        if (i == char):
            if (ord('A') <= ord(i) <= ord('Z')):
                text_changed = text_changed + chr(ord(i)+32)
            else:
                text_changed = text_changed + chr(ord(i)-32)
        else:
            text_changed = text_changed + i
                
print("Case-changed statement: ", text_changed)

```

**Example:** Change the case of a user-input character in a user-input string while prompting the user to enter only one character if many are entered.

```diff
text = input ("Enter a string: ")
text_changed = ""
while(True):
    char = input ("Enter a character: ")
    if (len(char) == 1):
        break
    else:
        print("Please enter only one character")

if ((ord(char) < ord('A')) or (ord(char) > ord('Z')) and (ord(char) < ord('a')) or (ord(char) > ord('z'))):
    print("Case-changed statement: ", text)

else:
    for i in text:
        if (i == char):
            if (ord('A') <= ord(i) <= ord('Z')):
                text_changed = text_changed + chr(ord(i)+32)
            else:
                text_changed = text_changed + chr(ord(i)-32)
        else:
            text_changed = text_changed + i
                
print("Case-changed statement: ", text_changed)
```


**Programming Exercise**

**6.** Segregate the vowels, consonants, and other characters (excluding white space character) contained in a user-input string.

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

->>> print(a[::])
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

**4.** From the following statement, choose every 3<sup>rd</sup> character starting from the 5<sup>th</sup> character until the end. **This is Python basics course running in Winter semester!**

**5.** From the above statement, choose every 2<sup>nd</sup> character between starting and 40<sup>th</sup> characters in the reverse order. 

**6.** Extract only the last word from a string. 

***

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