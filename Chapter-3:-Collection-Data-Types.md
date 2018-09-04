**Collection data type** - A data type that supports storage of heterogeneous data types, and is iterable. 
Python provides four collection data types: 

- tuple
- list 
- set 
- dictionary

## Tuple
Tuples are collection of one or more object references. Tuples are immutable. It means once loaded no item can be replaced or deleted. Tuples preserve the order of the items.

```diff
->>> name= (28.6, "python", 23, 'basics')
->>> print(name, type(name))
(28.6, 'python', 23, 'basics') <class 'tuple'>

->>> name = ()
->>> type(t1)
<class 'tuple'>

->>> name = "python",
->>> print(name, type(name))
('python',) <class 'tuple'>

->>> name= (28.6, "python", 23, 'basics')
->>> for i in name:
	print(i, type(i))

28.6 <class 'float'>
python <class 'str'>
23 <class 'int'>
basics <class 'str'>

->>> name[0] = name[0] + 10
TypeError: 'tuple' object does not support item assignment

->>> name.count("basics")
1

->>> name.index("python")
1

->>> name += ("Thursday",)
->>> print(name)
(28.6, "python", 23, 'basics', 'Thursday')

->>> print(name*2)
(28.6, "python", 23, 'basics', 'Thursday', 28.6, "python", 23, 'basics', 'Thursday')

->>> for (x, y, z) in ((1, 1, "A"), (2, 4,"B")):
->>>	print(x,y,z)
	
1 1 A
2 4 B

->>> things = (1, -7.5, ("pea", (5, "Xyz"), "queue"))
->>> things[2][1][1][2]
'z'

->>> for i in things:
->>>     print(i)
1
-7.5
('pea', (5, 'Xyz'), 'queue')

->>> name1 = ('python', 'basics')
->>> name2 = ('runs', 'every', 'Thursday')
->>> name1 += name2
->>> print(name1)
('python', 'basics', 'runs', 'every', 'Thursday')

->>> course = "Python basics"
->>> print(tuple(course))
('P', 'y', 't', 'h', 'o', 'n', ' ', 'b', 'a', 's', 'i', 'c', 's')

```

***

## Lists
Lists are collection of one or more object references. Lists are mutable. It means items can be added, replaced, modified, and deleted. Tuples preserve the order of the items.

```diff
->>> things = [1, 2, 'a', 'b']
->>> print(things, type(things))
[1, 2, 'a', 'b'] <class 'list'>

->>> course = "Python basics"
->>> print(list(course))
['P', 'y', 't', 'h', 'o', 'n', ' ', 'b', 'a', 's', 'i', 'c', 's']
```
## List Operations

|Syntax |Description|
|----------------------|-------------------------------------------------------------------|
|L.append(x) |Appends item **x** to the end of list **L**|
|L.count(x) |Returns the number of times item **x** occurs in list **L**|
|L.index(x,start,end) |Returns the index position of the leftmost occurrence of item **x** in list **L** (or in the start:end slice of **L** ); otherwise, raises a ValueError exception|
|L.insert(i, x) |Inserts item **x** into list **L** at index position integer **i**|
|L.pop() |Returns and removes the rightmost item of list **L**|
|L.pop(i) |Returns and removes the item at index position integer **i** in **L**|
|L.remove(x) |Removes the leftmost occurrence of item **x** from list **L** , or raises a ValueError exception if **x** is not found|
|L.reverse() |Reverses list **L** in-place at the second level of hierarchy|
|L.sort(...) |Sorts list **L** in-place; this method accepts the same key and reverse optional arguments as the built-in sorted()|

```diff
->>> course = ["Python basics"]
->>> another_course = ["Python advanced"]
->>> course.append(another_course)
->>> print(course)
['Python basics', ['Python advanced']]

->>> course[1].append('runs every Friday')
->>> print(course)
['Python basics', ['Python advanced', 'runs every Friday']]

->>> course.count('P')
0

->>> course.count("Python Basics")
ValueError: 'Python Basics' is not in list

->>> course.count("Python basics")
1

->>> course.index("Python advanced")
ValueError: 'Python advanced' is not in list

->>> course.index(["Python advanced"])
1

->>> course.index(["Python advanced"],0,1)
ValueError: ['Python advanced'] is not in list

->>> course.insert(1, 'runs every Thursday')
['Python basics', 'runs every Thursday', ['Python advanced']]

->>> len(course)
3

->>> len(course[0])
13

->>> len(course[2])
1

->>> len(course[2][0])
15

->>> course.reverse()
->>> print(course)
[['Python advanced'], 'runs every Thursday', 'Python basics']

## delete list entries
->>> course = [['Python advanced'], 'runs every Thursday', 'Python basics']
->>> del course[1]
->>> print(course)
[['Python advanced'], 'Python basics']
```

## List Comprehensions
Lists allow us to convert programs with multiple lines into a brief single-line code!

Example: Print all even integers from 1 to 20 
```diff
->>> i = []
->>> for j in range(1, 21):
->>>	 if (j%2 == 0):
->>>		 i.append(j)
->>> print(i)
[2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

## Using list comprehensions
->>> i = [j for j in range (1, 21) if (j%2==0)]
->>> print(i)
[2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
```

Other examples:

```diff
->>> b=[chr(i) for i in range(ord("A"),ord("Z"))]
->>> print(b)
['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P',
'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y']

->>> b=[chr(i) for i in range(ord("A"),ord("Z")+1)]
->>> print(b)
['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P',
'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z']

->>> b.reverse()
->>> print(b)
['Z', 'Y', 'X', 'W', 'V', 'U', 'T', 'S', 'R', 'Q', 'P', 'O', 'N', 'M', 'L', 'K',
'J', 'I', 'H', 'G', 'F', 'E', 'D', 'C', 'B', 'A']
```

***

## Programming practice

**1.** Convert the list **[0, 1]** to the list of Fibnacci series containing 20 elements **[0, 1, 1, 2, 3, 5, 8, 13, 21, 34, ... up to 20 entries]**.

**2.** In the list **['python', 'basics', 'Penguin', 'Thursday', 'tramway', 'beadS', 'PhotoN']**, group all items that start and end with the same alphabets irrespective of their case. Specifically, display **['python', 'Penguin', 'PhotoN', 'basics', 'breadS', 'Thursday', 'tramway']**. Do not use additional collection data type for the said purpose.

***

## Copying Data Types
Assigning a value to a variable is nothing but binding the variable to the reference. There are three different types of copying in Python.
**Assignment** 
- binds the copy to the same reference
- the reference may or may not change depending on the operation
```diff
## Assignment operation without change of reference
->>> parent = [1, 2, 3]
->>> child = parent
->>> print (parent, child)
[1, 2, 3] [1, 2, 3]

->>> child.append(4)
->>> print (child, parent)
[1, 2, 3, 4] [1, 2, 3, 4] 

->>> parent.append(5)
->>> print (child, parent)
[1, 2, 3, 4, 5] [1, 2, 3, 4, 5]

->>> del parent
->>> print (child)
[1, 2, 3, 4, 5] 

## Assignment operation with change of reference
->>> a = 5
->>> b = a
->>> a = a + 3
->>> print(a, b)
8  5
```

**Shallow copy** 
- one level deeper copying than assignment
- copies the reference for child objects
- slicing is nothing but shallow copying
```diff
## Modifying a list of lists
->>> import copy
->>> a = [[1,2,3],[4,5,6],7,8]
->>> b = copy.copy(a)
->>> print(a)
[[1, 2, 3], [4, 5, 6], 7, 8]

->>> print(b)
[[1, 2, 3], [4, 5, 6], 7, 8]

->>> a[0].append(9)
->>> print(a)
[[1, 2, 3, 9], [4, 5, 6], 7, 8]

->>> print(b)
[[1, 2, 3, 9], [4, 5, 6], 7, 8]


## Append an item to a list
->>> a = [[1,2,3],[4,5,6],7,8]
->>> b = copy.copy(a)
->>> print(a)
[[1, 2, 3], [4, 5, 6], 7, 8]

->>> print(b)
[[1, 2, 3], [4, 5, 6], 7, 8]

->>> a.append(9)
->>> print(a)
[[1, 2, 3], [4, 5, 6], 7, 8, 9]

->>> print(b)
[[1, 2, 3], [4, 5, 6], 7, 8]

## Append tuple
->>> a = [(1,2,3),[4,5,6],7,8]
->>> b = copy.copy(a)
->>> print(a)
[(1, 2, 3), [4, 5, 6], 7, 8]

->>> print(b)
[(1, 2, 3), [4, 5, 6], 7, 8]

->>> a[0] = a[0] + (9,10)
->>> print(a)
[(1, 2, 3, 9, 10), [4, 5, 6], 7, 8]

->>> print(b)
[(1, 2, 3), [4, 5, 6], 7, 8]
```

**Deep copy** 
- one level deeper copying than shallow copy
- creates new copy of the data; changes in a variable have no influence on the other
```diff
## Deep copy operation
->>> import copy
->>> a = [[1,2,3],[4,5,6],7,8]
->>> b = copy.deepcopy(a)
->>> print(a)
[[1, 2, 3], [4, 5, 6], 7, 8]

->>> print(b)
[[1, 2, 3], [4, 5, 6], 7, 8]

->>> a[0].append(9)
->>> print(a)
[[1, 2, 3, 9], [4, 5, 6], 7, 8]

->>> print(b)
[[1, 2, 3], [4, 5, 6], 7, 8] 
```

**Note**:
- Shallow and deep copies give different outcomes only in case of compound objects like list of lists. For simple lists they generate the same outcome.
- For simple objects (like lists), use assignment when you need the change in one to reflect on the other; otherwise use shallow copy. For compound objects, use shallow copy when you need change in one to reflect on the other; otherwise use deep copy.
***

## Sets

- **unordered** collection data type
- contain only immutable data types
- unique items
- most useful while checking for the existence of items in a sequence

```diff
->>> names = {'python', 100, 29.906, 100}
->>> print(type(names))
<class 'set'>

->>> print(names)
{100, 'python', 29.906}

->>> print(names[1])
TypeError: 'set' object does not support indexing

->>> names = {1, 2, [3, 4]}
->>> print(names)
TypeError: unhashable type: 'list'

## unhashable broadly refers to mutable

->>> names = {1, 2, (3, 4)}
->>> print(names)
{1, 2, (3, 4)}

```

## Set Methods and Operators

|Syntax | Description |
|-----------------|------------------------------------------------------------------|
|s.add(x) |Adds item x to set s if it is not already in s|
|s.clear() |Removes all the items from set s|
|s.copy() |Returns a shallow copy of set s|
|s.difference(t) or s - t |Returns a new set that has every item that is in set s| 
|s.intersection(t) or s & t|Returns a new set that has each item that is in both set s and set t|
|s.union(t) or s \| t |Returns a new set that has all the items in set s and all the items in set t that are not in set s|
|s.isdisjoint(t)|Returns True if set s s and t have no items in common|
|s.issubset(t) or s <= t|Returns True if set s is equal to or a subset of set t ; use s < t to test whether s is a proper subset of t|
|s.issuperset(t) or s >= t|Returns True if set s is equal to or a superset of set t ; use s > t to test whether s is a proper superset of t|
|s.remove(x) |Removes item x from set s , or raises a KeyError exception if x is not in s ; see also *set.discard()*|

```diff
->>> S = {0, -29, 7, ('x', 11), 913, 'sun', 'lion', 'veil'}
->>> s = {'house cat', 'e', 'tiger', 'wild cat', 'cheeta', 'kuguar', 'c', 'lion'}

->>> S|s  # union
{0, 'house cat', -29, 7, ('x', 11), 'e', 'tiger', 913, 'sun', 'wild cat', 'cheeta', 'kuguar', 'lion', 'c', 'veil'}

->>> S&s # intersection
{'lion'}

->>> S-s # difference
{0, -29, 7, ('x', 11), 913, 'sun', 'veil'}

```

*** Set Comprehensions
```diff

->>> import os
->>> files = os.listdir("/home/marta/")
->>> type(files)
<class 'list'>
->>> html = {x for x in files if x.lower().endswith((".htm", ".html"))}
->>> html
```

**Programming Practice**

**3.** Create files with extensions like **jpg**, **JPG**, **pdf**, **PDF**, etc. List the common file extensions between two different locations in your computer.  Also, list the file extensions present in first location but not in second, and vice-versa.

***

## Dictionaries

- unordered collection of key–value pairs
- keys must be immutable objects and unique to the dictionary
- values may be objects of any type i.e. mutable or immutable; can be non-unique
- mutable data type - can add, modify, replace items


```diff
->>> dictionary = {'size': 3, 'id': 1948, 'name': "Washer"}
->>> print(dictionary)
{'size': 3, 'id': 1948, 'name': 'Washer'}

->>> dictionary = {1: 3, 3: 1948, 'name': "Washer", 'name' : 'Washing'}
->>> print(dictionary)
{1: 3, 3: 1948, 'name': 'Washing'}
```
**Built-in Dictionary Functions and Methods**

|Syntax| Description|
|---------------------|--------------------------------------------------------------------------|
|d.clear()| Removes all items from dict **d** |
|d.copy() |Returns a shallow copy of dict **d** |
|d.values() |Returns an iterable of all the values in dict **d** |
|d.keys() |Returns an iterable of all the keys in dict **d**|
|d.items() |Returns an iterable all the *(key, value)* pairs in dict **d**|
|d.get(k) |Returns key **k**'s associated value, or None if **k** is not in dict **d**|
|d.get(k, v) |Returns key **k**'s associated value, or v if **k** is not in dict **d** |
|d.fromkeys(s, v) |Returns a dict whose keys are the items in sequence s and whose values are None or v if v is given|
|d.pop(k) |Returns key **k**'s associated value and removes the item whose key is **k**, or raises a KeyError exception if **k** isn’t in **d** |
|d.setdefault(k, v) |The same as the /*dict.get()*/ method, except that if the key is not in dict **d**, a new item is inserted with the key **k**, and with a value of None or of **v** if **v** is given

```diff
->>> dictionary = {'id': 1948, 'size': 3, 'name': "Washer"}
->>> for i in dictionary.items():
->>>	print(i[0],i[1])
	
id 1948
size 3
name Washer

->>> dictionary = {'x': 1, 'y': 2, 'z': 3}
->>> for key in dictionary.keys():
->>>	print( key, 'corresponds to', dictionary [key])
	
x corresponds to 1
z corresponds to 3
y corresponds to 2


```

**Programming Practice**
**4.** Below are two dictionaries: **companies_2010** containing the list of companies that existed in 2010 along with their corresponding worth in million Euros, and **companies_2012** containing the list of companies that existed in 2012 along with their corresponding worth in million Euros. Assume that all companies that existed in 2012 but not in 2010 were all established in 2011, and all companies present in **companies_2010** but not in **companies_2012** were shut down due to loss. Write a Python program for the following tasks.
1. Create a dictionary **companies_profit** that consists of companies (keys) that have generated profits along with their total profits (value).
2. Create a dictionary **companies_loss** that consists of companies (keys) that have faced losses and their total loss (value), assuming that a company shuts down as soon as the profit reached zero.
3. Create a dictionary **companies_loss** that consists of companies that were shut down (keys) along with their total loss (value), assuming that a company shuts down as soon as its worth reaches zero.
4. Create a dictionary **companies_open** that consists of companies that were opened after 2010 (keys) along with their total worth (value).

**companies_2010** = {"Amazon": 2.39, "Google": 3.56, "JawBone":0.22, "Apple": 3.4, "Nokia": 1.67, "Invento": 0.3, "Virtualado": "0.21", "Quixey": 1.11}

**companies_2012** = {"DuckDuckGo": 0.45, "Amazon": 4.89, "Google": 6.99, "Apple": 6.4, "Nokia": 1.99, "Invento": 2.13, "Quora": 0.25}

**5.** Below are two dictionaries: **name** containing the mapping between registration numbers and names of authors, and **books** containing the mapping between registration numbers and number of published articles. Write a python program to list the registration number, name, and number of published books of all students whose first and/or second names begin with 'S'.

**name** = {1140 : "Sally Floyd", 1156 : "Steven Low", 1157: "Hari Balakrishnan", 1136: "Subhasis Chaudhuri", 1142: "Keith Ross", 1190 : "Mark Handley", 1185: "Ben Shneiderman", 1179: "Alex Smola", 1165: "Henning Schulzrinne", 1197: "Jim Kurose"}

**books** = {1140 : 14, 1156 : 23, 1157: 17, 1136: 10, 1142: 8, 1190 : 11, 1185: 5, 1179: 8, 1165: 6, 1197: 7}



***


**Dictionary functions**

|S.No.	|Function  |Description|
|--------|--------------------|-------------------------------------------------------------------------|
|1	|len(dict)|Gives the total length of the dictionary. This would be equal to the number of items in the dictionary.|
|2	|type(variable)|Returns the type of the passed variable. If passed variable is dictionary, then it would return a dictionary type.|

** Dictionary, lists etc. example
```diff
# dirwalk - example dirwalk2.py in /home/marta/IOS 655 Python a Bash/pokusy

import os
import fnmatch
import string as s
import codecs

words = {}
without = s.whitespace + s.punctuation +s.digits +  "'" + '"' + " " + "-"

for root, dir, files in os.walk("/home/marta/IOS 655 Python a Bash/pokusy"):
    for file in files:
        if file.endswith(".py"):
            for line in open(file,'r', encoding="ascii", errors="surrogateescape"):               
                for word in line.lower().split():
                    word = word.strip(without)
                    if len(word) > 2:
                        words[word] = words.get(word,0) + 1

for word in sorted(words):
    if words[word] > 1:
        print("'{0}' occurs {1}times".format(word, words[word]))

....
orig': 2, 'mkpasswd': 3, 'ocitnete': 3, 'w.close': 2, 'x00b': 60, 'str(hex(k': 1, 'minemenubar(self': 1, 'bearing=azimut).longitude': 12, 'm\udcc3\udcadst\udcc4\udc9b': 9}
->>> type(words)
<class 'dict'>
->>> words['mkpasswd']
3
->>> 
# prices values
# example.py
# /home/marta/IOS 655 Python a Bash/cookbook/python-cookbook-master/src/1/calculating_with_dictionaries
# Example of calculating with dictionaries

prices = {
   'ACME': 45.23,
   'AAPL': 612.78,
   'IBM': 205.55,
   'HPQ': 37.20,
   'FB': 10.75
}

# Find min and max price

min_price = min(zip(prices.values(), prices.keys()))
max_price = max(zip(prices.values(), prices.keys()))

print('min price:', min_price)
print('max price:', max_price)

print('sorted prices:')
prices_sorted = sorted(zip(prices.values(), prices.keys()))
for price, name in prices_sorted:
    print('    ', name, price)

Output is

min price: (10.75, 'FB')
max price: (612.78, 'AAPL')
sorted prices:
     FB 10.75
     HPQ 37.2
     ACME 45.23
     IBM 205.55
     AAPL 612.78

->>> price = dict(zip(prices.values(), prices.keys()))
->>> price
{10.75: 'FB', 205.55: 'IBM', 612.78: 'AAPL', 45.23: 'ACME', 37.2: 'HPQ'}
->>> prices.values()
dict_values([612.78, 45.23, 37.2, 10.75, 205.55])
->>> prices.items()
dict_items([('AAPL', 612.78), ('ACME', 45.23), ('HPQ', 37.2), ('FB', 10.75), ('IBM', 205.55)])
->>> prices.keys()
dict_keys(['AAPL', 'ACME', 'HPQ', 'FB', 'IBM'])
->>> 

# csv2html
# I made my own simple program csv2html_marta.py

# Marta csv2html simple

import sys
import csv

try:
    
    f_out = open("/home/marta/martacsv.html","w")

    f_out.write('<table border="1" style="table-layout: fixed">')
    f_out.write('<tr bgcolor="#00FF00">')
    f_out.write('<th width="15%">Name</th><th width="15%">Occupation</th>')
    f_out.write('<th width="15%">Phone</th><th width="15%">Opinion</th></tr>')
    
    for line in open("/home/marta/martacsv.csv",'r', encoding="ascii", errors="surrogateescape"): 
        f_out.write('<tr>')
        s = line.split(",")
        
        for i in s:
            f_out.write('<td>{} </td>'.format(i))
        f_out.write('</tr>')
    f_out.write('</table>')
    
    f_out.close()                    
    
except OSError as err:
    print("OS error: {0}".format(err))

*** Files
Files are opened using the built-in open() function, which returns a “file object” (of type io.TextIOWrapper for text files). The open() function takes one mandatory argument—the filename, which may include a path—and up to six optional arguments, two of which we briefly cover here. The second argument is the mode—this is used to specify whether the file is to be treated as a text file or as a binary file, and whether the file is to be opened for reading, writing, appending, or a combination of these.

For text files, Python uses an encoding that is platform-dependent. Where possible it is best to specify the encoding using open() ’s encoding argument, so the syntaxes we normally use for opening files are these:

```diff
->>>fin = open(filename, encoding="utf8")        # for reading text
->>>fout = open(filename, "w", encoding="utf8")  # for writing text
```
Once a file is opened for reading in text mode, we can read the whole file into a single string using the file object’s read() method, or into a list of strings using the file object’s readlines() method. A very common idiom for reading line by line is to treat the file object as an iterator:

```diff
->>>for line in open(filename, encoding="utf8"):
-      process(line)
```
After opening the file must be also closed. The opening and close is good to use with Try - except handling.

See and explain the function 

```diff
import sys

sites = {}
for filename in sys.argv[1:]:
    for line in open(filename):
        i = 0
        while True:
            site = None
            i = line.find("http://", i)
            if i > -1:
                i += len("http://")
                for j in range(i, len(line)):
                    if not (line[j].isalnum() or line[j] in ".-"):
                        site = line[i:j].lower()
                        break
                if site and "." in site:
                    sites.setdefault(site, set()).add(filename)
                i = j
            else:
                break

```


We begin by creating an empty dictionary. Then we iterate over each file listed
on the command line and each line within each file. We must account for the
fact that each line may refer to any number of Web sites, which is why we keep
calling str.find() until it fails. If we find the string “http://”, we increment i
(our starting index position) by the length of “http://”, and then we look at each
succeeding character until we reach one that isn’t valid for a Web site’s name.
If we find a site (and as a simply sanity check, only if it contains a period), we
add it to the dictionary.


*** Dictionary Comprehensions
A dictionary comprehension is an expression and a loop with an optional condition enclosed in braces, very 
 similar to a set comprehension. Like list and set comprehensions, two syntaxes are supported:

{keyexpression: valueexpression for key, value in iterable}
{keyexpression: valueexpression for key, value in iterable if condition}

```diff
->>>file_sizes = {name: os.path.getsize(name) for name in os.listdir(".")}
->>> file_sizes
{'METS_Archivematica.py': 7777, '327_zmena_pixelu3.py': 920, 'GC5JDGNo.txt': 4072, 'GC5TB1W_imaginarni_sendmail_ssl465_pokus2.py': 2301, 'image_change_format_and_resolution_pokus2_and_make_watermark.py': 1519
->>> type(file_sizes)
<class 'dict'>

->>> s = [(k, file_sizes[k]) for k in sorted(file_sizes, key=file_sizes.get, reverse=True)]
->>> s
[('Diary0002_watermark.tif', 43779222), ('Dopis Hindenburg.tif', 27879198), ('01-KfN1400010001_watermark.jpg', 6614857), ('Dopis Hindenburg_watermark.jpg', 2346677), ('6.zip', 1544925), ('tibia.jpg', 1245268),

->>> file_sizes = {name: os.path.getsize(name) for name in os.listdir(".")
if name.endswith(".tif") or name.endswith(".jpg")}
->>> file_sizes
{'Dopis Hindenburg_small.jpg': 42387, 'arcsight.jpg': 9294, '01-KfN1400010001_watermark.tif': 528000, '3.jpg': 4722, 'Dopis Hindenburg.tif': 27879198, '01-KfN1400010001_watermark.jpg': 6614857, 'tibia-watermarked.jpg': 339213, 'kdo2_watermark.jpg': 17844, 'Dopis Hindenburg_watermark.jpg': 2346677, 'baby_labut.jpg': 8678, '01-KfN1400010001-watermarked.tif': 8, 'brvnatka.jpg': 88393, 'Dopis Hindenburg.tif_small.jpg': 107001, 'logo_ju2_small.jpg': 79456, 'accept.jpg': 841, '5125a665-780a-4630-9e1a-0e06985ebb16_l.jpg': 123645, '01-KfN1400010001.tif': 535516, 'Diary0002_watermark.tif': 43779222, 'tibia.jpg': 1245268}

->>> inverted_file_sizes = {v: k for k, v in file_sizes.items()}
->>> inverted_file_sizes
{528000: '01-KfN1400010001_watermark.tif', 79456: 'logo_ju2_small.jpg', 8678: 'baby_labut.jpg', 841: 'accept.jpg', 8: '01-KfN1400010001-watermarked.tif', 6614857: '01-KfN1400010001_watermark.jpg', 1245268: 'tibia.jpg', 339213: 'tibia-watermarked.jpg', 9294: 'arcsight.jpg', 4722: '3.jpg', 42387: 'Dopis Hindenburg_small.jpg', 17844: 'kdo2_watermark.jpg', 2346677: 'Dopis Hindenburg_watermark.jpg', 43779222: 'Diary0002_watermark.tif', 88393: 'brvnatka.jpg', 107001: 'Dopis Hindenburg.tif_small.jpg', 535516: '01-KfN1400010001.tif', 123645: '5125a665-780a-4630-9e1a-0e06985ebb16_l.jpg', 27879198: 'Dopis Hindenburg.tif'}

```

**Default Dictionaries**
Default dictionaries are dictionaries—they have all the operators and methods that dictionaries provide. What makes default dictionaries different from plain dictionaries is the way they handle missing keys; in all other respects they behave identically to dictionaries. (In object-oriented terms, defaultdict is a subclass of dict).

```diff
->>> import collections
->>> words = collections.defaultdict(int)

->>> type(words)
<class 'collections.defaultdict'>
->>> 

# program uniquewords2.py
import string
import sys

words = {}
strip = string.whitespace + string.punctuation + string.digits + "\"'"
for filename in sys.argv[1:]:
    with open(filename) as file:
        for line in file:
            for word in line.lower().split():
                word = word.strip(strip)
                if len(word) > 2:
                    words[word] = words.get(word, 0) + 1
for word in sorted(words):
    print("'{0}' occurs {1} times".format(word, words[word]))


result
-marta@marta-ubuntu:~$ python3 /home/marta/IOS\ 655\ Python\ a\ -Bash/python3_summerfield/home/mark/books/programming-in-python/py30eg/uniquewords1.py -/home/marta/martacsv.csv
'accounts,(555)791-3471,"not' occurs 1 times
'again' occurs 1 times
'call' occurs 1 times
'director,(555)218-3981,said' occurs 1 times
'gave' occurs 1 times
'grayson,senior' occurs 1 times
'he's' occurs 1 times
'interested' occurs 2 times
'jim' occurs 1 times
'manager,(555)761-2385,"spoke' occurs 1 times
'melissa' occurs 1 times
'next' occurs 1 times
'potter,head' occurs 1 times
'prescilla' occurs 1 times
'referral' occurs 1 times
'tuesday' occurs 1 times
'week' occurs 1 times
'winston,development' occurs 1 times

```
The words default dictionary will never raise a KeyError . If we were to write x = words["xyz"] and there was no item with key "xyz" , when the access is attempted and the key isn’t found, the default dictionary will immediately create a new item with key "xyz" and value 0 (by calling int() ), and this value is what will be assigned to x.

**Ordered Dictionaries**

The ordered dictionaries type— collections.OrderedDict —was introduced with Python 3.1 in fulfillment of PEP 372. Ordered dictionaries can be used as drop-in replacements for unordered dict s because they provide the same API. The difference between the two is that ordered dictionaries store their items in
the order in which they were inserted—a feature that can be very convenient.

```dict
->>> import collections
->>> d = collections.OrderedDict([('z', -4), ('e', 19), ('k', 7)])

->>> d
OrderedDict([('z', -4), ('e', 19), ('k', 7)])
->>> type(d)
<class 'collections.OrderedDict'>
->>> 

```
tasks = collections.OrderedDict()
tasks[8031] = "Backup"
tasks[4027] = "Scan Email"
tasks[5733] = "Build System"

It reminds e.g. registries...

Another type is Sorted Ordered Dictionary

Given a dictionary, d , we can convert it into a sorted
dictionary like this: d = collections.OrderedDict(sorted(d.items())) .

```diff
->>> d
OrderedDict([('z', -4), ('e', 19), ('k', 7)])

->>> d = collections.OrderedDict(sorted(d.items()))
->>> d
OrderedDict([('e', 19), ('k', 7), ('z', -4)])
->>> 

```

* Iterators and Iterable Operations and Functions
An iterable data type is one that can return each of its items one at a time. Any object that has an /__iter__() method/, or any sequence (i.e., an object that has a /__getitem__() method/ taking integer arguments starting from 0) is an iterable and can provide an iterator. An iterator is an object that provides a __next__() method which returns each successive item in turn, and raises a StopIteration
exception when there are no more items.
Exception in iteration is /StopIteration exception/.

*all() , any() , len() , min() , max() , and sum()*

```diff
->>> x.append("Marta")
->>> all(x)
True
->>> x
[-2, 9, 7, -4, 3, 'Marta']

->>> x.append(0)
->>> all(x)
False
->>> 

```
enumetarate() - very useful. I used it here

```diff
def trans_cipher(string,keyword,en):

    k = list(enumerate(keyword.upper()))    
    k = sorted(k, key=itemgetter(1))
    keys = [(i,k[i][0]) for i in range(len(k))]
    string_en=""

    if en:           
        for i in range(0,len(string),len(keys)):
            for j in keys:
                try:
                    string_en += string[i+j[1]]
                except IndexError:
                    pass
    else:
      
        keys = sorted(keys,key=getKey)        
        for i in range(0,len(string),len(keys)):
            for j in keys:
                try:
                    string_en += string[i+j[0]]
                except IndexError:
                    pass       
    
    return string_en                           

see

->>> keyword = "Python"
->>> k = list(enumerate(keyword.upper()))
->>> k
[(0, 'P'), (1, 'Y'), (2, 'T'), (3, 'H'), (4, 'O'), (5, 'N')]
->>> 

```
** Common Iterable Operators and Functions

|Syntax |Description|
|--------------------|---------------------------------------------------------------------------|
|s + t |Returns a sequence that is the concatenation of sequences **s** and **t**| 
|s * n| Returns a sequence that is int n concatenations of sequence **s**|
|x in i|Returns True if item **x** is in iterable **i** ; use not in to reverse the test|
|all(i)| Returns True if every item in iterable **i** evaluates to **True**|
|any(i) |Returns True if any item in iterable **i** evaluates to **True**|
|enumerate(i,start)|Normally used in **for** ... **in** loops to provide a sequence of (index, item) tuples with indexes starting at 0 or **start** ; see text|
|len(x) |Returns the length of **x** . If **x** is a collection it is the number of items; if **x** is a string it is the number of characters.|
|max(i, key) |Returns the biggest item in iterable **i** or the item with the biggest **key** value if a key function is given|
|min(i, key) |Returns the smallest item in iterable **i** or the item with the smallest key(item) value if a **key** function is given|
|range(start,stop,step)| Returns an integer iterator. With one argument (**stop**), the iterator goes from 0 to **stop**-1; with two arguments (**start**, **stop**) the iterator goes from **start** to **stop**-1; with three arguments it goes from start to **stop**-1 in steps of **step** |
|reversed(i)|Returns an iterator that returns the items from iterator **i** in reverse order|
|sorted(i,key,reverse)|Returns a list of the items from iterator **i** in sorted order; **key** is used to provide sorting mechanism.If **reverse** is True the sorting is done in reverse order.|
|sum(i,start)|Returns the sum of the items in iterable **i** plus **start** (which defaults to 0); i may not contain strings|
|zip(i1,..., iN)|Returns an iterator of tuples using the iterators **i1** to **iN**|

** Copying Collections



 