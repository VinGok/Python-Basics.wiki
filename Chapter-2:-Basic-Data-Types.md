Data type deals with the form of data. Example: integer, floating, boolean, etc.

Data types
1. **Basic**
- **Integer**: integral values; Examples: 2, 100, -1000, etc.
- **Float**: fractional values; Examples: 2.0, 100.9999, -999.12, etc.
- **String**: single/multiple characters; Examples: 'python', 'basics', 'python-basics', etc.
2. Collection
- **List**: 
- **Tuple**: 
- **Set**: 
- **Dictionary**: 


** Identifiers and Keywords
*** 1st rule
The names we give to our object references are called _identifiers_ or just plain _names_. The start char-
acter can be anything that Unicode considers to be a letter, including the ASCII
letters (“a”, “b”, ..., “z”, “A”, “B”, ..., “Z”), the underscore (“_”), as well as the let-
ters from most non-English languages. Identifiers are case-sensitive - _mCipher, MCIPHER, Mcipher_ are different identifiers. 

*** 2nd rule
No identifier can have the same name as one of Python’s keywords.


|Python’s |keywords ||||||
| -----|------|------|-----|---- |------|------|
| and |continue| except |global |lambda |pass |while|
|as |def |False| if |None |raise| with|
|assert |del |finally |import |nonlocal |return |yield|
|break |elif |for |in |not |True |class| else |from| is |or| try | 

Avoid using _NotImplemented_ and _Ellipsis_ , and the name of any of Python’s built-in data types (such as _int_ , _float_ , _list_ , _str_ , _tuple_ )

Built-in function called _dir()_ returns a list of an object’s attributes. Those that begin with a capital letter are _Python’s built-in exceptions_; others are _function_ and _data type_ names. Names that begin with one or two leading underscores __ (and that don’t end with two underscores) are treated specially in some contexts.
```diff
->>> dir()
['__builtins__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', 'a', 'i', 'q']

->>> dir('__builtins__')
['__add__', '__class__', '__contains__', '__delattr__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__getitem__', '__getnewargs__', '__gt__', '__hash__', '__init__', '__iter__', '__le__', '__len__', '__lt__', '__mod__', '__mul__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__rmod__', '__rmul__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', 'capitalize', 'casefold', 'center', 'count', 'encode', 'endswith', 'expandtabs', 'find', 'format', 'format_map', 'index', 'isalnum', 'isalpha', 'isdecimal', 'isdigit', 'isidentifier', 'islower', 'isnumeric', 'isprintable', 'isspace', 'istitle', 'isupper', 'join', 'ljust', 'lower', 'lstrip', 'maketrans', 'partition', 'replace', 'rfind', 'rindex', 'rjust', 'rpartition', 'rsplit', 'rstrip', 'split', 'splitlines', 'startswith', 'strip', 'swapcase', 'title', 'translate', 'upper', 'zfill']

->>> a="124567"
->>> a.__contains__("7")
True

->>> a.index("45")
2

->>> "A".islower()
False
```
_ is used in _for ... in_ loops, when content of variable has no meaning. But is has content.
```diff
->>> _ = "Madonna"
->>> _
'Madonna'

all Unicode
->>> import math as m
->>> π = m.pi
->>> π
3.141592653589793
```

*** Integral Types
1. int
1. boolean

```diff
coding
->>> import locale
->>> locale.getpreferredencoding()
'UTF-8'
```
*** Numeric Operators and Functions

|Syntax |Description|
|-------------------|---------------------------------------------------------------------------------------|
|x + y |Adds number x and number y|
|x - y |Subtracts y from x|
|x * y |Multiplies x by y|
|x / y |Divides x by y ; always produces a float (or a complex if x or y is complex )|
|x // y| Divides x by y ; truncates any fractional part so always produces an int result; see also the round() function|
|x % y| Produces the modulus (remainder) of dividing x by y|
|x ** y| Raises x to the power of y ; see also the pow() functions|
|-x| Negates x ; changes x ’s sign if nonzero, does nothing if zero|
|+x |Does nothing; is sometimes used to clarify code|
|abs(x)| Returns the absolute value of x|
|divmod(x, y) |Returns the quotient and remainder of dividing x by y as a tuple of two integers|
|pow(x, y)| Raises x to the power of y ; the same as the ** operator|
|pow(x, y, z)|faster alternative to (x ** y) % z|
|round(x, n)| Returns x rounded to n integral digits if n is a negative int or returns x rounded to n decimal places if n is a positive int, the returned value has the same type as x|

** Integer Conversion Functions

|Syntax |Description|
|-------------------|---------------------------------------------------------------------------------------|
|bin(i)| Returns the binary representation of int i as a string|
|hex(i)|Returns the hexadecimal representation of i as a string |
|int(x)| Converts object x to an integer; raises ValueError on failure—or TypeError if x ’s data type does not support integer conversion. If x is a floating-point number it is truncated.|
|int(s, base)| Converts str s to an integer; raises ValueError on failure. If the optional base argument is given it should be an integer between 2 and 36 inclusive. Returns the octal representation of i as a string|

** Integer Bitwise Operators

|Syntax |Description|
|-------------------|---------------------------------------------------------------------------------------|
|i \| j | Bitwise OR of int i and int j ; negative numbers are assumed to be represented using 2’s complement|
|i ^ j| Bitwise XOR (exclusive or) of i and j|
|i & j| Bitwise AND of i and j|
|i << j| Shifts i left by j bits; like i * (2 <sup>j</sup>) without overflow checking|
|i >> j| Shifts i right by j bits; like i // (2<sup>j</sup>) without overflow checking|
|~i| Inverts i ’s bits|

*** Boolean
_and or not_

```diff
->>> a=True
->>> type(a)
<class 'bool'>
->>> a is 1
False
->>> a == 1
True
->>> a is True
True
```
*** Floating point
Python provides three kinds of floating-point values: the built-in _float_ and _complex_ types, and the _decimal_. If an operation is attempted using incompatible types, a _TypeError_ exception is raised.

```diff
->>> for i in [0.00089, 8.9e-05, 8.9, -0.89,2,1+4j,True,"ab",[1,2,5]]:
-	print(i,type(i))
	
0.00089 <class 'float'>
8.9e-05 <class 'float'>
8.9 <class 'float'>
-0.89 <class 'float'>
2 <class 'int'>
(1+4j) <class 'complex'>
True <class 'bool'>
ab <class 'str'>
[1, 2, 5] <class 'list'>
```

** Try it practically
```diff
->>> import math as m
->>> from decimal import Decimal as d
->>> m.pi
3.141592653589793
->>> d(m.pi)
Decimal('3.141592653589793115997963468544185161590576171875')
->>> type(d(m.pi))
<class 'decimal.Decimal'>
->>> type(m.pi)
<class 'float'>
->>> round(d(m.pi),13)
Decimal('3.1415926535898')

```
*** Math Module’s Functions and Constants

|Syntax |Description|
|------------|-------------------------------------------------------------------------------|
|math.acos(x)| Returns the arc cosine of x in radians|
|math.acosh(x) | Returns the arc hyperbolic cosine of x in radians|
|math.asin(x) |Returns the arc sine of x in radians|
|math.asinh(x) |Returns the arc hyperbolic sine of x in radians|
|math.atan(x) |Returns the arc tangent of x in radians|
|math.atan2(y, x) |Returns the arc tangent of y / x in radians|
|math.atanh(x) |Returns the arc hyperbolic tangent of x in radians|
|math.ceil(x) |Returns ⎡ x ⎤ , i.e., the smallest integer greater than or equal to x as an int|
|math.copysign(x,y) |Returns x with y's sign|
|math.cos(x) |Returns the cosine of x in radians|
|math.cosh(x) |Returns the hyperbolic cosine of x in radians|
|math.degrees(r) |Converts float r from radians to degrees|
|math.e| The constant e; approximately 2.718 281 828 459 045 1|
|math.exp(x)| Returns e<sup>x</sup>|
|math.fabs(x) |Returns the absolute value of x as a float|
|math.factorial(x) |Returns x!|
|math.floor(x) |Returns ⎣ x ⎦ , i.e., the largest integer less than or equal to x as an int|
|math.fmod(x, y) |Produces the modulus (remainder) of dividing x by y ; this produces better results than % for float s|
|math.frexp(x)| Returns a 2-tuple with the mantissa (as a float) and n the exponent (as an int) so, x= m×2<sup>n</sup> ; see math.ldexp()|
|math.fsum(i) |Returns the sum of the values in iterable i as a float|
|math.hypot(x, y) |Returns square root of x<sup>2</sup> + y<sup>2</sup>|
|math.isinf(x) |Returns True if float x is ± inf (± ∞)|
|math.isnan(x) |Returns True if float x is nan (“not a number”)|
|math.ldexp(m, n) |Returns m×2<sup>n</sup>|
|math.log(x, b) |Returns log x to the base b; b is optional and defaults to math.e|
|math.log10(x)| Returns log x to the base 10|
|math.log1p(x) |Returns log (1 + x) to the base e|
|math.modf(x) |Returns x's fractional and whole parts as two floats|
|math.pi |The constant π; approximately 3.141 592 653 589 793 1|
|math.pow(x, y) |Returns x<sup>y</sup> as a float|
|math.radians(d) |Converts float d from degrees to radians|
|math.sin(x) |Returns the sine of x in radians|
|math.sinh(x)| Returns the hyperbolic sine of x in radians|
|math.sqrt(x) |Returns square root of x|
|math.tan(x)| Returns the tangent of x in radians|
|math.tanh(x) |Returns the hyperbolic tangent of x in radians|
|math.trunc(x) |Returns the whole part of x as an int ; same as int(x)|


*** Complex Numbers
```diff
->>> for i in [3.5+2j , 0.5j , 4+0j , -1-3.7j]:
-	print(i,type(i))
	
(3.5+2j) <class 'complex'>
0.5j <class 'complex'>
(4+0j) <class 'complex'>
(-1-3.7j) <class 'complex'>

->>> i = 0.5j
->>> i.real
0.0
->>> i.imag
0.5
>>> i.conjugate()
-0.5j

```
*** Decimal Numbers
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
** Strings
String is surrounded by **"'** or **"""**
If "text" is used, you can use ' inside and opposite. If you want to use the same quotas **\** must precede.

_a = "Single 'quotes' are fine; \"doubles\" must be escaped."_
_b = 'Single \'quotes\' must be escaped; "doubles" are fine.'_
```diff
text = """A triple quoted string like this can include 'quotes' and
"quotes" without formality. We can also escape newlines \
so this particular string is actually only two lines long."""
```
|Escape |Meaning|
|------------|-------------------------------------------------------------------------------| 
|\newline| Escape (i.e., ignore) the newline|
|\\ |Backslash (\)|
|\' |Single quote (’)|
|\" |Double quote (")|
|\a |ASCII bell (BEL)|
|\b |ASCII backspace (BS)|
|\f |ASCII formfeed (FF)|
|\n |ASCII linefeed (LF)|
|\N{name} |Unicode character with the given name [see list of Unicode names](https://en.wikipedia.org/wiki/List_of_Unicode_characters)|
|\ooo |Character with the given octal value|
|\r |ASCII carriage return (CR)|
|\t |ASCII tab (TAB)|
|\uhhhh |Unicode character with the given 16-bit hexadecimal value|
|\Uhhhhhhhh |Unicode character with the given 32-bit hexadecimal value|
|\v |ASCII vertical tab (VT)|
|\xhh |Character with the given 8-bit hexadecimal value|

**Try it**
```diff
->>> print("\N{colon}")
:
```
If we need more sophisticated formatting and more escape sequences - use

*** Raw formatting
```diff
->>> phone2 = re.compile(r"^((?:[(]\d+[)])?\s*\d+(?:-\d+)?)$")
->>> print(phone2.pattern)
'^((?:[(]\d+[)])?\s*\d+(?:-\d+)?)$'
->>> type(phone2)
<class '_sre.SRE_Pattern'>
->>> 
->>> phone2[3]
Traceback (most recent call last):
  File "<pyshell#52>", line 1, in <module>
    phone2[3]
TypeError: '_sre.SRE_Pattern' object is not subscriptable
->>> len(phone2)
Traceback (most recent call last):
  File "<pyshell#53>", line 1, in <module>
    len(phone2)
TypeError: object of type '_sre.SRE_Pattern' has no len()


->>> a=("e""f")
->>> print(a,type(a))
ef <class 'str'>
->>> a=("e","f")
->>> print(a,type(a))
('e', 'f') <class 'tuple'>
->>> a="e" +\
-   "f"
->>> a
'ef'

->>> euros = " \N{euro sign} \u20AC \U000020AC"
->>> euros
' € € €'
>>> euros = " \N{Circle with vertical fill}"
>>> euros
' ◍ '

->>> ord("\N{Circle with vertical fill}")
9677

You can combine

->>> hex(ord("\N{Circle with vertical fill}"))
'0x25cd'

>>> "I need some \u26FE"
'I need some ⛾'
```
*** Comparing Strings
**** Problems
*** Various representations in Unicode and UTF-8. 
One of solution is **normalization** 
(this is a normalization method—three others are also available,** "NFC" , "NFD" , and "NFKD"** )
```diff
->>> import unicodedata
->>> unicodedata.normalize('NFD', u'\u26FE')
'⛾'
```

*** Sorting
Different alphabetic order for national alphabets. By default, Python using Unicode code points. Late we will see other options.
The whole issue of sorting Unicode strings is explained in detail in the Unicode Collation Algorithm document ( unicode.org/reports/tr10 ).

*** Slicing and Striding and Sorting Strings
|||||||||||||||
|------|------|------|------|------|------|------|------|------|------|------|------|------|------|------|------|------|
|s[-14] |s[-13] |s[-12] |s[-11] |s[-10] |s[-9] |s[-8] |s[-7] |s[-6] |s[-5] |s[-4] |s[-3] |s[-2] |s[-1]|
|T|y|r|i|o|n| |L|a|n|i|s|t|e|r|
|s[0] |s[1] |s[2] |s[3] |s[4] |s[5] |s[6] |s[7] |s[8] |s[9] |s[10] |s[11] |s[12] |s[13] |s[14] |

```diff
->>> a="Tyrion Lanister"
->>> a[5]
'n'
->>> a[5:10]
'n Lan'
->>> a[2:14:2]
'ro ait'
->>> 
->>> sorted([ord(i) for i in a])
[32, 76, 84, 97, 101, 105, 105, 110, 110, 111, 114, 114, 115, 116, 121]

->>> sorted([ord(a[i]) for i in range(0,len(a),2)])
[32, 84, 97, 105, 111, 114, 114, 116]

->>> sorted(a.upper())
[' ', 'A', 'E', 'I', 'I', 'L', 'N', 'N', 'O', 'R', 'R', 'S', 'T', 'T', 'Y']
->>> "".join(sorted(a.upper()))
' AEIILNNORRSTTY'

or :-)

->>> "\"],[\"".join(sorted(a.upper()))
' "],["A"],["E"],["I"],["I"],["L"],["N"],["N"],["O"],["R"],["R"],["S"],["T"],["T"],["Y'

Try
->>> a
'Tyrion Lanister'
->>> a[5]
'n'
->>> a[4:5]
'o'
->>> a[-1:1:-2]
'rtia or'
```

*** Sorting
[see](https://docs.python.org/3/howto/sorting.html#sortinghowto)
```diff
->>> "".join(sorted(a,reverse=True))
'ytsrronniieaTL '
```
*** String Operators and Methods
try 

1.  join
1.  \+
1.  \*

*** ValueError - exception on failure


|Syntax |Description|
|-----------------------------|------------------------------------------------------------------------------|
|s.capitalize() |Returns a copy of str s with the first letter capitalized; see also the str.title() method
|s.center(width,char)|Returns a copy of s centered in a string of length width padded with spaces or optionally with char (a string of length 1); see str.ljust() , str.rjust() , and str.format()__|
|s.count(t,start, end)|Returns the number of occurrences of str t in str s (or in the start:end slice of s)|
|s.encode(encoding,err)|Returns a bytes object that represents the string using the default encoding or using the specified encoding and handling errors according to the optional err argument bytes |
|s.endswith(x,start, end) |Returns True if s (or the start:end slice of s ) ends with str x or with any of the strings in tuple x ; otherwise, returns False . See also str.startswith(). |
|s.expandtabs(size) | Returns a copy of s with tabs replaced with spaces in multiples of 8 or of size if specified| 
|s.find(t,start, end) |Returns the leftmost position of t in s (or in the start:end slice of s ) or -1 if not found. Use str.rfind() to find the rightmost position. See also str.index()|
|s.format(...) |Returns a copy of s formatted according to the given arguments. This method and its arguments are covered in the next subsection.|
|s.index(t, start, end)| Returns the leftmost position of t in s (or in the start:end slice of s ) or raises ValueError if not found. Use str.rindex() to search from the right. See str.find()|
|s.isalnum() |Returns True if s is nonempty and every character in s is alphanumeric|
|s.isalpha() |Returns True if s is nonempty and every character in s is alphabetic|
|s.isdecimal() |Returns True if s is nonempty and every character in s is a Unicode base 10 digit|
|s.isdigit() |Returns True if s is nonempty and every character in s is an ASCII digit|
|s.isidentifier() |Returns True if s is nonempty and is a valid identifier|
|s.islower() |Returns True if s has at least one lowercaseable character and all its lowercaseable characters are lowercase; see also str.isupper()|
|s.isnumeric() |Returns True if s is nonempty and every character in s is a numeric Unicode character such as a digit or fraction|
|s.isprintable() |Returns True if s is empty or if every character in s is considered to be printable, including space, but not newline|
|s.isspace() |Returns True if s is nonempty and every character in s is a whitespace character|
|s.istitle() |Returns True if s is a nonempty title-cased string; see also str.title()|
|s.isupper() |Returns True if str s has at least one uppercaseable character and all its uppercaseable characters are uppercase; see also str.islower()|
|s.join(seq)| Returns the concatenation of every item in the sequence seq , with str s (which may be empty) between each one|
|s.ljust(width,char) |Returns a copy of s left-aligned in a string of length width padded with spaces or optionally with char (a string of length 1). Use str.rjust() to right-align and str.center() to center. See also str.format()|
|s.lower() | Returns a lowercased copy of s ; see also str.upper()|
|s.maketrans() | Companion of str.translate() ; see text for details|
|s.partition(t) | Returns a tuple of three strings—the part of str s before the leftmost str t , t , and the part of s after t ; or if t isn’t in s returns s and two empty strings. Use str.rpartition() to partition on the rightmost occurrence of t .|
|s.replace(t, u, n) | Returns a copy of s with every (or a maximum of n if given) occurrences of str t replaced with str u|
|s.split(t, n) |Returns a list of strings splitting at most n times on str t ; if n isn’t given, splits as many times as possible; if t isn’t given, splits on whitespace. Use str.rsplit() to split from the right—this makes a difference only if n is given and is less than the maximum number of splits possible.|
|s.splitlines(f) | Returns the list of lines produced by splitting s on line terminators, stripping the terminators unless f is True|
|s.startswith( x, start, end) | Returns True if s (or the start:end slice of s ) starts with str x or with any of the strings in tuple x ; otherwise, returns False . See also str.endswith() .|
|s.strip(chars) | Returns a copy of s with leading and trailing whitespace (or the characters in str chars ) removed; str.lstrip() strips only at the start, and str.rstrip() strips only at the end|
|s.swapcase() | Returns a copy of s with uppercase characters lowercased and lowercase characters uppercased; see also str.lower() and str.upper()|
|s.title() | Returns a copy of s where the first letter of each word is uppercased and all other letters are lowercased; see str.istitle()|
|s.translate() | Companion of str.maketrans() ; see text for details |
|s.upper() | Returns an uppercased copy of s ; see also str.lower()|
|s.zfill(w) | Returns a copy of s , which if shorter than w is padded with leading zeros to make it w characters long|

```diff
->>> a
'Tyrion Lanister'
->>> a.zfill(28)
'0000000000000Tyrion Lanister'
->>> a.index("i")
3
->>> a.find("i")
3
->>> a.rfind("i")
10
->>> [i for i in range(len(a)) if a.startswith('i', i)]
[3, 10]
->>> a.count("i")
2

->>> a.split(" ")
['Tyrion', 'Lanister']

->>>if filename.lower().endswith((".jpg", ".jpeg")):
          print(filename, "is a JPEG image")
```
example - get rid of metadata from ABBY OCR reading 
[[https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/IOS%20655%20Python%20a%20Bash/diveintopython3-master/examples/strip_metadata_final.py][strip_metadata_final.py]]strip_metadata_final.py

The methods str.count() , str.endswith() , str.find() , str.rfind() , str.index() ,
str.rindex() , and str.startswith() all accept up to two optional arguments: a
start position and an end position.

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
->>> ss=s
->>> for i in ss:
	ss=ss.lstrip(i)
	print(ss)

	
 have a cat her name is Tit and on the mat she loves to sit
have a cat her name is Tit and on the mat she loves to sit
ave a cat her name is Tit and on the mat she loves to sit
ve a cat her name is Tit and on the mat she loves to sit
e a cat her name is Tit and on the mat she loves to sit
 a cat her name is Tit and on the mat she loves to sit
a cat her name is Tit and on the mat she loves to sit
 cat her name is Tit and on the mat she loves to sit
cat her name is Tit and on the mat she loves to sit
at her name is Tit and on the mat she loves to sit
t her name is Tit and on the mat she loves to sit
 her name is Tit and on the mat she loves to sit
her name is Tit and on the mat she loves to sit
er name is Tit and on the mat she loves to sit
r name is Tit and on the mat she loves to sit
 name is Tit and on the mat she loves to sit
name is Tit and on the mat she loves to sit
ame is Tit and on the mat she loves to sit
me is Tit and on the mat she loves to sit
e is Tit and on the mat she loves to sit
 is Tit and on the mat she loves to sit
is Tit and on the mat she loves to sit
s Tit and on the mat she loves to sit
 Tit and on the mat she loves to sit
Tit and on the mat she loves to sit
it and on the mat she loves to sit
t and on the mat she loves to sit
 and on the mat she loves to sit
and on the mat she loves to sit
nd on the mat she loves to sit
d on the mat she loves to sit
 on the mat she loves to sit
on the mat she loves to sit
n the mat she loves to sit
 the mat she loves to sit
the mat she loves to sit
he mat she loves to sit
e mat she loves to sit
 mat she loves to sit
mat she loves to sit
at she loves to sit
t she loves to sit
 she loves to sit
she loves to sit
he loves to sit
e loves to sit
 loves to sit
loves to sit
oves to sit
ves to sit
es to sit
s to sit
 to sit
to sit
o sit
 sit
sit
it
t

->>> 
```
The is*() methods such as isalpha() and isspace() return True if the string
they are called on has at least one character, and every character in the string
meets the criterion. For example:
```diff
->>> "917.5".isdigit(), "".isdigit(), "-2".isdigit(), "203".isdigit()
(False, False, False, True)

->>> "\N{circled digit two}".isdigit()
True
->>> int("\N{circled digit two}")
Traceback (most recent call last):
  File "<pyshell#62>", line 1, in <module>
    int("\N{circled digit two}")
ValueError: invalid literal for int() with base 10: '②'
->>> "\N{circled digit two}"
'②'
```

*** String Formatting with the str.format() Method
**** Formats
The replacement field can have any of the following general syntaxes:
1. {field_name}
1. {field_name!conversion}
1. {field_name:format_specification}
1. {field_name!conversion:format_specification}

[See](https://pyformat.info/)

```diff
->>> "The novel '{0}' was published in {1}".format("Hard Times", 1854)
"The novel 'Hard Times' was published in 1854"
->>> "{2} The novel '{0}' was published in {1}".format("Hard Times", 1854,"opposite direction:")
"opposite direction: The novel 'Hard Times' was published in 1854"

With variables

->>> s=[12,25,26,28,145]
->>> s1=[0,158,457,12,25,26,28,145]
->>> "It is {0[1]} and {0[3]} formating {1[2]} example".format(s,s1)
'It is 25 and 28 formating 457 example'

or

->>> "It is {0[1]} and {0[3]} formating {1[2]} example".format([12,25,26,28,145],[0,158,457,12,25,26,28,145])
'It is 25 and 28 formating 457 example'


->>> e="elephat"
->>> f="biggest"
->>> g="animal"
->>> "{e} is the {f} {g} in the World".format(**locals())
'elephat is the biggest animal in the World'

->>> "{0:-^25}".format("I have a cat")
'------I have a cat-------'
->>> "{0:*<25}".format("I have a cat")
'I have a cat*************'
->>> "{0:+>25}".format("I have a cat")
'+++++++++++++I have a cat'

->>> "{0:b} {0:o} {0:x} {0:X}".format(14613198)
'110111101111101011001110 67575316 deface DEFACE'

->>> grades['Solmaz'],grades['Mark'] = 'A','C'
->>> grades
{'Stephan': 'F', 'Alexander': 'A', 'Solmaz': 'A', 'Mira': 'C', 'Mark': 'C'}
->>> sorted(students, key=grades.__getitem__)
['Alexander', 'Mira', 'Stephan']

->>> "{0}{1}".format("The amount due is $", 200)
'The amount due is $200'
->>> "The amount due is {0}{1}".format("$", 200)
'The amount due is $200'
->>> 

->>> x="{0.real:.3f}{0.imag:+.3f}j".format(4.75917+1.2042j)
->>> type(x)
<class 'str'>

->>> z=complex(x)
->>> z
(4.759+1.204j)
->>> type(z)
<class 'complex'>
->>> 

Delimeters
->>> "{:,.4f}".format(3.59284e6-8.984327843e6j)
'3,592,840.0000-8,984,327.8430j'

Biteorder

->>> v = list(memoryview(b'Marta Vohnoutova'))
->>> v
[77, 97, 114, 116, 97, 32, 86, 111, 104, 110, 111, 117, 116, 111, 118, 97]
->>> 
```
*** Table of Contents - formatting

1. Basic formatting
1. Value conversion
1. Padding and aligning strings
1. Truncating long strings
1. Combining truncating and padding
1. Numbers
1. Padding numbers
1. Signed numbers
1. Named placeholders
1. Getitem and Getattr
1. Datetime
1. Parametrized formats
1. Custom objects

*** Basic formatting - new formula
```diff
->>> a='{} {}'.format('one', 'two')
->>> a
'one two'
->>> print('{} {}'.format('one', 'two'))
one two

->>> '{1} {0}'.format('one', 'two')
'two one'

Old formula also works
->>> '%s %s' % ('one', 'two')
'one two'
```

*** Value conversion
data.py
```diff
class Data(object):

    def __repr__(self):
        return "\N{circled digit two}"


->>> '{0!r} {0!a}'.format(Data())
'② \\u2461'

->>> s ="{0} {1} {2}"
->>> s
'{0} {1} {2}'
->>> ss=s.format("one","two","three")
->>> ss
'one two three'
```
The new-style simple formatter calls by default the `__format__()` method of an object for its representation. If you just want to render the output of str(...) or repr(...) you can use the `!s` or `!r` conversion flags.

*** Padding and aligning strings, truncating
```diff
->>> '{:>10}'.format('test')
'      test'
->>> '{:<10}'.format('test')
'test      '
->>> '{:^10}'.format('test')
'   test   '
->>> '{:.3}'.format('test')
'tes'
->>> '{:<10.3}'.format('test')
'tes       '
->>> '{:+>10.3}'.format('test')
'+++++++tes'
```
*** Numbers, padding numbers
```diff
- >>> '{:d}'.format(42) #integers
'42'
->>> '{:4d}'.format(42)
'  42'
->>> '{:04d}'.format(42) # only zeros or + or - ... still is a number
'0042'
->>> '{:f}'.format(3.141592653589793)  #floats
'3.141593'
->>> '{:06.2f}'.format(3.141592653589793)
'003.14'
->>> '{:d}'.format((- 23))
'-23'
->>> '{:-d}'.format((23))
'23'
->>> from decimal import Decimal as d
->>> "{0} {0!s} {0!r} {0!a}".format(d("93.4"))
"93.4 93.4 Decimal('93.4') Decimal('93.4')"
```
*** Named placeholders
```diff
->>> kings = {'king': 'Joffrey Baratheon', 'queen': 'Daenerys Targaryen'}
->>> '{queen} and {king}'.format(**kings)
'Daenerys Targaryen and Joffrey Baratheon'

or direct asigning of variables
->>> '{queen} and {king}'.format(king= 'Joffrey Baratheon', queen = 'Daenerys Targaryen')
'Daenerys Targaryen and Joffrey Baratheon'

another way

->>> '{k[queen]} and {k[king]}'.format(k=kings)
'Daenerys Targaryen and Joffrey Baratheon'

also works

->>> '{k[queen][0]} and {k[king][0]}'.format(k=kings)
'D and J'

class GoT(object):

    hero="Jon Snow"
    sister="Arya Stark"


->>> '{p.hero} and his sister {p.sister}'.format(p=GoT())
'Jon Snow and his sister Arya Stark'
```
*** Date and time formats
```diff
->>> import datetime
->>> print (time.strftime("%Y:%M:%D:%H:%M:%S"))
2017:05:03/16/17:10:05:31
->>> d=datetime.datetime.now()
->>> datetime.datetime.now().year
2017
->>> datetime.datetime.now().month
3
->>> datetime.datetime.now().day
16
->>> datetime.datetime.now().hour
10
>>> datetime.datetime.now().minute
26
>>> datetime.datetime.now().second
32
*** Parameters
```diff
>>> '{0:.{prec}} = {1:.{prec}f}'.format('Gibberish', 2.7182, prec=3)
'Gib = 2.718'
->>> import math
->>> '{:{width}.{prec}f}'.format(math.pi, width=5, prec=2)
' 3.14'
```

*** Custom object formatting
```diff
class cust_object(object):

    def __format__(self, format):
        if (format == 'my-own-format'):
            return "I is a very flexible thing."
        return 'cust_object'



->>> '{:my-own-format}'.format(cust_object())
'I is a very flexible thing.'
```
*** Volunteer
*** Unicode table from 9000 to 11111

|decimal |hexadecimal | character | unicode name |
|------- |------------| ----------| -------------------------------------------------|
|10018|2722|✢ |Four Teardrop-Spoked Asterisk|
|10019|2723|✣ |Four Balloon-Spoked Asterisk|
|10020|2724|✤ |Heavy Four Balloon-Spoked Asterisk|

*** Volunteer
*** Transposition cipher with a key, encryption and decryption (duplicities allowed)
A key "python"
A string "I have a cat her name is Tit and on the mat she loves to sit"



** Excercise - Vigenere cipher
*** Principle
[[https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/IOS%20655%20Python%20a%20Bash/diveintopython3-master/examples/Vigenere_table.jpg]

[Vigenere table]]

[[https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/IOS%20655%20Python%20a%20Bash/diveintopython3-master/examples/Vigenere_table.jpg]]

[[https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/IOS%20655%20Python%20a%20Bash/diveintopython3-master/examples/Vigenere%20brief%20development%20diagram%20-%20Page%201.png]]

*** Coding
```diff
->>> a="Příšerně žluťoučký kůň úpěl ďábelské ódy"
->>> a.encode("utf8"),a.encode("utf16")
(b'P\xc5\x99\xc3\xad\xc5\xa1ern\xc4\x9b \xc5\xbelu\xc5\xa5ou\xc4\x8dk\xc3\xbd k\xc5\xaf\xc5\x88 \xc3\xbap\xc4\x9bl \xc4\x8f\xc3\xa1belsk\xc3\xa9 \xc3\xb3dy', b'\xff\xfeP\x00Y\x01\xed\x00a\x01e\x00r\x00n\x00\x1b\x01 \x00~\x01l\x00u\x00e\x01o\x00u\x00\r\x01k\x00\xfd\x00 \x00k\x00o\x01H\x01 \x00\xfa\x00p\x00\x1b\x01l\x00 \x00\x0f\x01\xe1\x00b\x00e\x00l\x00s\x00k\x00\xe9\x00 \x00\xf3\x00d\x00y\x00')

->>> b'P\xc5\x99\xc3\xad\xc5\xa1ern\xc4\x9b \xc5\xbelu\xc5\xa5ou\xc4\x8dk\xc3\xbd k\xc5\xaf\xc5\x88 \xc3\xbap\xc4\x9bl \xc4\x8f\xc3\xa1belsk\xc3\xa9 \xc3\xb3dy'.decode("utf8")
'Příšerně žluťoučký kůň úpěl ďábelské ódy'

```


** Program Vigenere cipher
```diff
# Module mCipher
# Vigerere cipher function

def vigenere(s,k,en):
        
    s,k=s.replace(" ","").upper(),k.replace(" ","").upper()     # remove all spaces and chenge to all capitals - for string and key
    out_s = ""
    
    if len(s) > len(k):
        k = (k * len(s))[0:len(s)]                              # add key to the length of string 
    else:
        k = k[:len(s)]

    if en:       
        for i in range(len(s)):
            if ord(s[i]) in range(65,91):                       # outside alphabets let it be as it is
                number_ord = ord(s[i]) + ord(k[i]) - 65
                if number_ord > 90:                             # adjust alphabet boundary
                    number_ord -= 26
            else:
                number_ord = ord(s[i])
            
            out_s = out_s + chr(number_ord)
    else:
        for i in range(len(s)):
            if ord(s[i]) in range(65,91):                       # outside alphabets let it be as it is
                number_ord = ord(s[i]) - ord(k[i]) + 65
                if number_ord < 65:                             # adjust alphabet boundary
                    number_ord += 26
            else:
                number_ord = ord(s[i])
                
            out_s = out_s + chr(number_ord)
   
    return  out_s

#print(vigenere("kleinehaarschnittkoch","brinellrockwellvickers",1))
#print(vigenere("LCMVRPSROTCYLYTOBMYGY","brinellrockwellvickers",0))

#print(vigenere("zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz","brinellrockwellvickers",1))
#print(vigenere("AQHMDKKQNBJVDKKUHBJDQRAQHMDKKQNB","brinellrockwellvickers",0))

```


*** Imports
We have a programm **mCipher** with one definition **vigenere** and it is saved in **python library**. 
We can import it as a module and have three ways.

```diff
->>> import mCipher
->>> mCipher.vigenere("I have a cat her name is Tit","Titan",1)
'BPTVRTKTTUXZGAZXQLTVM'

->>> from mCipher import vigenere
->>> vigenere("I have a cat her name is Tit","Titan",1)
''BPTVRTKTTUXZGAZXQLTVM''

->>> from mCipher import vigenere as v
->>> v("BPTVRTKTTUXZGAZXQLTVM","Titan",0)
'IHAVEACATHERNAMEISTIT'
```

** Excercise - convert any number base to any number base

```diff
any number base to 10-base
->>> int("cangaroo",36)
963555890856

10-base to 2 (b) (bin), 8 (o) (oct) , 16 (x) (hex) base
->>> format(12456897,"b")
'101111100001001111000001'

or

->>> oct(12456897)
'0o57411701'

** Example program
# any base to any base function example
# Function definition is here

def base_to_base(s_in,b_in,b_out):
   return str_base(int(str(s_in),b_in),"0123456789abcdefghijklmnopqrstuvwxyz"[:b_out])
   
def str_base(number, base):
   (d,m) = divmod(number, len(base))
   if d > 0:
      return str_base(d,base)+base[m] 
   
   return base[m]

- >>> from base_to_base import *
->>> base_to_base("martavohnoutova",36,19)
'15ie5de50cag2f229bi'
->>> base_to_base("2568",10,16)
'a08'
->>> 
``` 