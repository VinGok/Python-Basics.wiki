**Collection data type** - A data type that supports storage of heterogeneous data types, and is iterable. 
Python provides four collection data types: 

- tuple
- list 
- set 
- dictionary


## Tuple
Tuples are immutable data types which means once loaded no item can be replaced or deleted. Tuples preserve the order of the items.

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

+->>> t.count("Marta")
1
->>> t.index("Marta")
2

->>> t += ("Stefan",)
->>> t
(28.6, 3.141592653589793, 'Marta', 'Stefan')

->>> t*3
(28.6, 3.141592653589793, 'Marta', 28.6, 3.141592653589793, 'Marta', 28.6, 3.141592653589793, 'Marta')

->>> a, b = (1, 2)
->>> a
1
->>> a,b, = 1,2
->>> a
1
->>> a = (1,2)
->>> a
(1, 2)
->>> a = 1,2
->>> del a,b

->>> for x, y, z in ((1, 1, "A"), (2, 4,"B"), (3, 9,"C")):
-	print(x,y,z)

	
1 1 A
2 4 B
3 9 C

->>> things = (1, -7.5, ("pea", (5, "Xyz"), "queue"))
->>> things[2][1][1][2]
'z'

```
** Named Tuples
```diff
->>> import collections
->>> GoT = collections.namedtuple("noble_houses","house_name noble_name noble_surname,no_of_children")
->>> houses= []
->>> houses.append(GoT("Lanisters", "Tywin" , "Lanister", 3))
->>> houses.append(GoT("Starks", "Eddard" , "Stark", 5))
->>> houses
[noble_houses(house_name='Lanisters', noble_name='Tywin', noble_surname='Lanister', no_of_children=3), noble_houses(house_name='Starks', noble_name='Eddard', noble_surname='Stark', no_of_children=5)]

->>> for GoT in houses:
-	print("County {0} has ruler {1} {2} and has {3} children".format(GoT.house_name,GoT.noble_name,GoT.noble_surname, GoT.no_of_children))

	
County Lanisters has ruler Tywin Lanister and has 3 children
County Starks has ruler Eddard Stark and has 5 children

->>> "County {0.house_name} has ruler {0.noble_name} {0.noble_surname} and has {0.no_of_children} children".format(GoT)
'County Starks has ruler Eddard Stark and has 5 children'

->>> "County {house_name} has ruler {noble_name} {noble_surname} and has {no_of_children} children".format(**GoT._asdict())
'County Starks has ruler Eddard Stark and has 5 children'
->>> 
```
** Lists
```diff
->>> l=[]
->>> type(l)
<class 'list'>
->>> a="I have a cat her name is Tit and on the mat she loves to sit"
->>> list(a)
['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ',
'h', 'e', 'r', ' ', 'n', 'a', 'm', 'e', ' ', 'i', 's', ' ', 'T',
'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n', ' ', 't', 'h', 'e',
' ', 'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o', 'v', 'e',
's', ' ', 't', 'o', ' ', 's', 'i', 't']

->>> l.append(list(a))
->>> l
[['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ',
'h', 'e', 'r', ' ', 'n', 'a', 'm', 'e', ' ', 'i', 's', ' ', 'T',
'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n', ' ', 't', 'h', 'e',
' ', 'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o', 'v', 'e',
's', ' ', 't', 'o', ' ', 's', 'i', 't']]
->>> l.append(list(a))
->>> l
[['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ',
'h', 'e', 'r', ' ', 'n', 'a', 'm', 'e', ' ', 'i', 's', ' ', 'T',
'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n', ' ', 't', 'h', 'e', ' ',
'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o', 'v', 'e', 's', ' ',
't', 'o', ' ', 's', 'i', 't'], ['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a',
' ', 'c', 'a', 't', ' ', 'h', 'e', 'r', ' ', 'n', 'a', 'm', 'e', ' ',
'i', 's', ' ', 'T', 'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n', ' ',
't', 'h', 'e', ' ', 'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o',
'v', 'e', 's', ' ', 't', 'o', ' ', 's', 'i', 't']]

->>> len(l)
2
->>> l[0].append("Tyrion Lanister")
->>> l
[['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ', 'h',
'e', 'r', ' ', 'n', 'a', 'm', 'e', ' ', 'i', 's', ' ', 'T', 'i', 't', ' ',
'a', 'n', 'd', ' ', 'o', 'n', ' ', 't', 'h', 'e', ' ', 'm', 'a', 't', ' ',
's', 'h', 'e', ' ', 'l', 'o', 'v', 'e', 's', ' ', 't', 'o', ' ', 's', 'i',
't', 'Tyrion Lanister'], ['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c',
'a', 't', ' ', 'h', 'e', 'r', ' ', 'n', 'a', 'm', 'e', ' ', 'i', 's', ' ',
'T', 'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n', ' ', 't', 'h', 'e', ' ',
'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o', 'v', 'e', 's', ' ', 't',
'o', ' ', 's', 'i', 't']]

->>> len(l)
2
->>> len(l[0])
61
->>> len(l[1])
60
->>> l[0][60]
'Tyrion Lanister'

->>> l.append("County {0.house_name} has ruler {0.noble_name} {0.noble_surname} and has {0.no_of_children} children".format(GoT))
->>> l
[['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ', 'h', 'e', 'r',
' ', 'n', 'a', 'm', 'e', ' ', 'i', 's', ' ', 'T', 'i', 't', ' ', 'a', 'n', 'd', ' ',
'o', 'n', ' ', 't', 'h', 'e', ' ', 'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o',
'v', 'e', 's', ' ', 't', 'o', ' ', 's', 'i', 't', 'Tyrion Lanister'], ['I', ' ', 'h',
'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ', 'h', 'e', 'r', ' ', 'n', 'a', 'm',
'e', ' ', 'i', 's', ' ', 'T', 'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n', ' ', 't',
'h', 'e', ' ', 'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o', 'v', 'e', 's', ' ',
't', 'o', ' ', 's', 'i', 't'], 'County Starks has ruler Eddard Stark and has 5 children']
->>> 
->>> a,*b=l[0]
->>> a
'I'
->>> b
[' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ', 'h', 'e', 'r', ' ', 'n',
'a', 'm', 'e', ' ', 'i', 's', ' ', 'T', 'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n',
' ', 't', 'h', 'e', ' ', 'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o', 'v', 'e',
's', ' ', 't', 'o', ' ', 's', 'i', 't', 'Tyrion Lanister']

->>> a, *b, c = "Charles Philip Arthur George Windsor".split(" ")
->>> a
'Charles'
->>> b
['Philip', 'Arthur', 'George']
->>> c
'Windsor'

->>> l=[]
->>> l.append(a),l.append(b),l.append(c)
(None, None, None)
->>> l
['Charles', ['Philip', 'Arthur', 'George'], 'Windsor']
->>> len(l)
3
```
*** List methods

|Syntax |Description|
|----------------------|-------------------------------------------------------------------|
|L.append(x) |Appends item x to the end of list L|
|L.count(x) |Returns the number of times item x occurs in list L|
|L.extend(m) |L += m Appends all of iterable m ’s items to the end of list L ; the operator += does the same thing|
|L.index(x,start,end) |Returns the index position of the leftmost occurrence of item x in list L (or in the start:end slice of L ); otherwise, raises a ValueError exception|
|L.insert(i, x) |Inserts item x into list L at index position int i|
|L.pop() |Returns and removes the rightmost item of list L|
|L.pop(i) |Returns and removes the item at index position int i in L|
|L.remove(x) |Removes the leftmost occurrence of item x from list L , or raises a ValueError exception if x is not found|
|L.reverse() |Reverses list L in-place|
|L.sort(...) |Sorts list L in-place; this method accepts the same key and reverse optional arguments as the built-in sorted()|

```diff
->>> a.insert(1,"I have a cat")
->>> a
['logo-jcu (1).png', 'I have a cat', 'pycharm-professional-2016.3.2 (1).tar.gz' ...etc]
->>> a.pop()
'skypeforlinux-64-alpha.deb'
->>> a.pop(1)
'I have a cat'

->>> b=[chr(i) for i in range(ord("A"),ord("Z"))]
->>> b
['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P',
'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y']
->>> b=[chr(i) for i in range(ord("A"),ord("Z")+1)]
->>> b
['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P',
'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z']
->>> b.reverse()
->>> b
['Z', 'Y', 'X', 'W', 'V', 'U', 'T', 'S', 'R', 'Q', 'P', 'O', 'N', 'M', 'L', 'K',
'J', 'I', 'H', 'G', 'F', 'E', 'D', 'C', 'B', 'A']
```
*** List deletion
Be aware. For mutable collections such as lists, del can be applied to individual items or slices—in both cases using the slice operator, [] . Deletion always removes only the object reference.

```diff

->>> l=["tiger","lion","cheeta","kuguar"]
->>> l[2]="house cat"
->>> l
['tiger', 'lion', 'house cat', 'kuguar']
->>> l[2:2]="wild cat"
->>> l
['tiger', 'lion', 'w', 'i', 'l', 'd', ' ', 'c', 'a', 't', 'house cat', 'kuguar']
->>> l[2:2]=["wild cat"]
->>> l
['tiger', 'lion', 'wild cat', 'w', 'i', 'l', 'd', ' ', 'c', 'a', 't', 'house cat',
'kuguar']
->>> l.insert(2,"cheeta")
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'w', 'i', 'l', 'd', ' ', 'c', 'a', 't',
'house cat', 'kuguar']

Wrong approach
->>> l=[(l.remove(l[i])) for i in range(len(l)) if len(l[i])==1]
Traceback (most recent call last):
  File "<pyshell#74>", line 1, in <module>
    l=[(l.remove(l[i])) for i in range(len(l)) if len(l[i])==1]
  File "<pyshell#74>", line 1, in <listcomp>
    l=[(l.remove(l[i])) for i in range(len(l)) if len(l[i])==1]
IndexError: list index out of range
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'l', ' ', 'a', 'house cat', 'kuguar']

Look at this

->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'e']
->>> l += "cheeta"
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'e', 'c', 'h', 'e', 'e', 't', 'a']
->>> for i in l:
-	try:
-		if len(i) == 1:
-			l.remove(i)
-	except IndexError:
-		pass

	
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'c', 'e', 't']

->>> del l[6:9]
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar']
->>> 

Again

->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'c', 'e', 't']
->>> for i in l:
	if len(i) == 1:
		l.remove(i)

odds remains
		
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'e']

another approach

->>> l=['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'c', 'e', 't']
->>> toremove = []
->>> for i in l:
-	if len(i) == 1:
-		toremove.append(i)

		
->>> for i in toremove:
-	l.remove(i)

	
->>> del toremove
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar']
->>> 

->>>test = list(range(15))

->>>for entry in test:
->>>  test.remove(entry)

->>>print(test)

Guess the output.

```
*** List Comprehensions
Look at mighty Python
```diff
->>> codes = [g + s + c for g in "MF" for s in "SMLX" for c in "BGW" if not (g == "F" and s == "X")]
->>> codes
['MSB', 'MSG', 'MSW', 'MMB', 'MMG', 'MMW', 'MLB', 'MLG', 'MLW', 'MXB', 'MXG', 'MXW',
'FSB', 'FSG', 'FSW', 'FMB', 'FMG', 'FMW', 'FLB', 'FLG', 'FLW']
->>> 
```

**Set Types**

A set type is a collection data type that supports the membership operator /( in )/, the size function /( len() )/, and is iterable. In addition, set types at least provide a /set.isdisjoint()/ method, and support for comparisons, as well as support for the bitwise operators (which in the context of sets are used for union, intersection, etc.). Python provides two built-in set types: the mutable /*set*/ type
and the immutable /*frozenset*/ .

```diff
->>> s=set(l)
->>> s
{'house cat', 't', 'e', 'tiger', 'wild cat', 'cheeta', 'kuguar', 'c', 'lion'}
->>> type(s)
<class 'set'>
->>> type(l)
<class 'list'>
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'c', 'e', 't']
->>> del s[1]
Traceback (most recent call last):
  File "<pyshell#161>", line 1, in <module>
    del s[1]
TypeError: 'set' object doesn't support item deletion
->>> s.remove("t")
->>> s.remove(s[2])
Traceback (most recent call last):
  File "<pyshell#163>", line 1, in <module>
    s.remove(s[2])
TypeError: 'set' object does not support indexing
->>> l.remove(l[2])
->>> 

```
** Sets

```diff

->>> S
{0, -29, 7, ('x', 11), 913, 'sun', frozenset({8, 4, 7}), 'lion', 'veil'}
->>> s
{'house cat', 'e', 'tiger', 'wild cat', 'cheeta', 'kuguar', 'c', 'lion'}
->>> S|s  # union
{0, 'house cat', -29, 7, ('x', 11), 'e', 'tiger', 913, 'sun', 'wild cat', frozenset({8, 4, 7}),
'cheeta', 'kuguar', 'lion', 'c', 'veil'}
->>> S&s # intersection
{'lion'}
->>> S-s # difference
{0, -29, 7, ('x', 11), 913, 'sun', frozenset({8, 4, 7}), 'veil'}
->>> S^s # symmetric difference
{0, 'house cat', -29, 7, ('x', 11), 'e', 'tiger', 913, 'sun', 'wild cat', frozenset({8, 4, 7}),
'cheeta', 'kuguar', 'c', 'veil'}
>>> 

```
[[https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/sets-operationws.png][Set operations]]
[[https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/sets-operationws.png]]

```diff
->>> if len(sys.argv) == 1 or sys.argv[1] in {"-h", "--help"}:
-	do something


```
**Set Methods and Operators**

|Syntax | Description |
|-----------------|------------------------------------------------------------------|
|s.add(x) |Adds item x to set s if it is not already in s|
|s.clear() |Removes all the items from set s|
|s.copy() |Returns a shallow copy of set s|
|s.difference(t) or s - t |Returns a new set that has every item that is in set s| 
|s.difference_update(t) or s-=t |Removes every item that is in set t from set s|
|s.discard(x)|Removes item x from set s if it is in s ; see also *set.remove()*|
|s.intersection(t) or s & t|Returns a new set that has each item that is in both set s and set t|
|s.intersection_update(t) or s &= t|Makes set s contain the intersection of itself and set t|
|s.isdisjoint(t)|Returns True if set s s and t have no items in common|
|s.issubset(t) or s <= t|Returns True if set s is equal to or a subset of set t ; use s < t to test whether s is a proper subset of t|
|s.issuperset(t) or s >= t|Returns True if set s is equal to or a superset of set t ; use s > t to test whether s is a proper superset of t|
|s.pop() |Returns and removes a random item from set s ,or raises a KeyError exception if s is empty|
|s.remove(x) |Removes item x from set s , or raises a KeyError exception if x is not in s ; see also *set.discard()*|
|s.symmetric_difference(t) or s ^ t |Returns a new set that has every item that is in set s and every item that is in set t , but excluding items that are in both sets|
|s.symmetric_difference_update(t) or s ^= t|Makes set s contain the symmetric difference of itself and set t|
|s.union(t) or s \| t |Returns a new set that has all the items in set s and all the items in set t that are not in set s|
|s.update(t) or s \|= t| Adds every item in set t that is not in set s , to set s|

Valid also for list...

*** Set Comprehensions
```diff
->>> plants = {"sunflowers","roses","maze"}
->>> type(plants)
<class 'set'>
->>> live={"sunflowers","roses","cat","dog","eagle"}
->>> animals = live - plants
->>> animals
{'cat', 'dog', 'eagle'}

->>> import os, sys
->>> files = os.listdir("/home/marta/")
->>> type(files)
<class 'list'>
->>> html = {x for x in files if x.lower().endswith((".htm", ".html"))}
->>> html
{'Editing Chapter 2_ Data types · MartaVohnoutovaBukovec_IOS-655-Python-a-Bash Wiki.html'}
>>> type(html)
<class 'set'>
```

*** Frozen Sets
A frozen set is a set that, once created, cannot be changed.
frozen sets support 
|frozenset.copy() |
|frozenset.difference() ( - )|
|frozenset.intersection() ( & )|
|frozenset.isdisjoint()|
|frozenset.issubset() ( <= ; also < for proper subsets)|
|frozenset.issuperset() ( >= ; also > for proper supersets)|
|frozenset.union() ( | )|
|frozenset.symmetric_difference() ( ^ )|

If a binary operator is used with a set and a frozen set, the data type of the result is the same as the left-hand operand’s data type. So if f is a frozen set and s is a set, f & s will produce a frozen set and s & f will produce a set.

* Mapping Types
A mapping type is one that supports the membership operator ( in ) and the size function ( len() ), and is iterable. Mappings are collections of key–value items and provide methods for accessing items and their keys and values.
When iterated, unordered mapping types provide their items in an arbitrary order. Python 3.0 provides two unordered mapping types, the built-in dict type and the standard library’s collections.defaultdict type.

Only hashable objects may be used as dictionary keys, so immutable data types such as float , frozenset , int , str , and tuple can be used as dictionary keys, but mutable types such as dict , list , and set cannot. On the other hand, each key’s associated value can be an object reference referring to an object of any type, including numbers, strings, lists, sets, dictionaries, functions, and so on.

**Dictionaries**
A dict is an unordered collection of zero or more key–value pairs whose keys are object references that refer to hashable objects, and whose values are object references referring to objects of any type. Dictionaries are mutable, so we can easily add or remove items, but since they are unordered they have no notion of index position and so cannot be sliced or strided.
[[https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/dictionary.png]]
```diff
->>> d1=dict({"id": 1948, "name": "Washer", "size": 3})
->>> d2=dict(id=1948, name="Washer", size=3)
->>> d3=dict([("id", 1948), ("name", "Washer"), ("size", 3)])
->>> d4=dict(zip(("id", "name", "size"), (1948, "Washer", 3)))
->>> d5={"id": 1948, "name": "Washer", "size": 3}
->>> d6=dict([(1, 1948), (2, 1969), (3, 2017)])
->>> d7=dict([(1, 1948), (2, [1988,"Washer",0xff]), (3, 3)])
->>> d8=dict([(1, 1948), (2, [1988,"Washer",0xff]), (3, 3)],d5)

->>> for i in d3.items():
-	print(i[0],i[1])

	
name Washer
size 3
id 1948

->>> d = {'x': 1, 'y': 2, 'z': 3}
->>> for key in d:
-	print( key, 'corresponds to', d[key])

	
x corresponds to 1
z corresponds to 3
y corresponds to 2
```
**Built-in Dictionary Functions and Methods**

|Syntax| Description|
|---------------------|--------------------------------------------------------------------------|
|d.clear()| Removes all items from dict d |
|d.copy() |Returns a shallow copy of dict d 
|d.fromkeys(s, v) |Returns a dict whose keys are the items in sequence s and whose values are None or v if v is given|
|d.get(k) |Returns key k ’s associated value, or None if k isn’t in dict d ➤ 146|
|d.get(k, v) |Returns key k ’s associated value, or v if k isn’t in dict d |
|d.items() |Returns a view of all the (key, value) pairs in dict d |
|d.keys() |Returns a view of all the keys in dict d |
|d.pop(k) |Returns key k ’s associated value and removes the item whose key is k , or raises a KeyError exception if k isn’t in d |
|d.pop(k, v)| Returns key k ’s associated value and removes the item whose key is k , or returns v if k isn’t in dict d |
|d.popitem() |Returns and removes an arbitrary (key, value) pair from dict d , or raises a KeyError exception if d is empty |
|d.setdefault(k, v) |The same as the /*dict.get()*/ method, except that if the key is not in dict d , a new item is inserted with the key k , and with a value of None or of v if v is given 
|d.update(a) |Adds every (key, value) pair from a that isn’t in dict d to d , and for every key that is in both d and a , replaces the corresponding value in d with the one in a — a can be a dictionary, an iterable of (key, value) pairs, or keyword arguments| 
|d.values() |Returns a view of all the values in dict d|

**Dictionary functions** −

|S.No.	|Function  |Description|
|--------|--------------------|-------------------------------------------------------------------------|
|1	|cmp(dict1, dict2)|No longer available in Python 3.|
|2	|len(dict)|Gives the total length of the dictionary. This would be equal to the number of items in the dictionary.|
|3	|str(dict)|Produces a printable string representation of a dictionary|
|4	|type(variable)|Returns the type of the passed variable. If passed variable is dictionary, then it would return a dictionary type.|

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



 