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

->>> name= (28.6, "python", 23, 'basics')
->>> print(name[:], name[::-1])
(28.6, "python", 23, 'basics') ('basics', 23, "python", 28.6)

->>> name[0] = name[0] + 10
TypeError: 'tuple' object does not support item assignment

->>> name= (28.6, "python", 23, 'basics')
->>> name += ("Thursday",)
->>> print(name)
(28.6, "python", 23, 'basics', 'Thursday')

->>> things = (1, -7.5, ("pea", (5, "Xyz"), "queue"))
->>> things[2][1][1][2]
'z'

->>> print(len(things))
3

->>> for i in things:
->>>     print(i)
1
-7.5
('pea', (5, 'Xyz'), 'queue')

->>> tuple("Python")
('P', 'y', 't', 'h', 'o', 'n')
```

**Tuple Methods:**

|Syntax |Description|
|----------------------|-------------------------------------------------------------------|
|T.index(x) |Returns the index of item **x** in tuple **T**|
|L.count(x) |Returns the number of times item **x** occurs in tuple **T**|

**Examples:**

**1.** Count the number of tuple elements that consist of only alphabets.\
**tuple_example**= ('12', '13.45', 'JCU', 'www.Books12.com', 'PrF', 'Science')

```diff
tuple_example= ('12', '13.45', 'JCU', 'www.Books12.com', 'PrF', 'Science')
count = 0
for i in tuple_example:
    if i.isalpha():
        count = count + 1
print(count)
```

**2.** Add all the float elements present in (('forest', 13.34), (True, False, 12.56), (True, 'random', 'string', 10.00))

```diff
name = (('forest', 13.34), (True, False, 12.56), (True, 'random', 'string', 10.00))
sum_float = 0

for i in name:
    sum_float = sum_float + i[-1]

print(sum_float)
```

***

**Programming Examples:**

**1.** Extract the character **S** from the tuple **(1, 2, (34, 12.36, "wheat", (1, ("WEST",), "box")))**

**2.** Given the below tuple containing the company and it's corresponding yearly profit (in million units). Add the profits of all companies beginning with the same alphabet (case=insensitive), and print the alphabet-wise profits.
 
**(('Google', 10.6), ('quora', 0.6), ('godrej', 6.76), ('Microsoft', 6.8), ('alibaba', 2.54), ('Amazon', 9.6), ('Moneta', 2.32), ('BMW', 22.6))**

**Expected Output:**

G: 17.36\
Q: 0.6\
M: 9.12\
A: 12.14\
B: 22.6
***

## Lists

Lists are collections of one or more heterogeneous object references. Lists are mutable. It means items can be added, replaced, and deleted. Tuples preserve the order of the items.

```diff
->>> things = [1, 2, 'a', 'b']
->>> print(things, type(things))
[1, 2, 'a', 'b'] <class 'list'>

->>> a = [1, 2, 3, "python"]
->>> a[3] = "basics"
->>> print(a)
[1, 2, 3, 'basics']

->>> a = [1, 2, 3, "python"]
->>> a[3][2] = "Z"
TypeError: 'str' object does not support item assignment

->>> b = [1, 2, 3, 'basics', (-6.88, "biology", "genomics", False), "nature"]
->>> print(b[4][1][6])
'y'

->>> b[4][1].strip('goly')
'bi'

->>> course = "Python basics"
->>> print(list(course))
['P', 'y', 't', 'h', 'o', 'n', ' ', 'b', 'a', 's', 'i', 'c', 's']

->>> course = "Python basics"
->>> print(tuple(course))
('P', 'y', 't', 'h', 'o', 'n', ' ', 'b', 'a', 's', 'i', 'c', 's')
```

**List Methods**

|Syntax |Description|
|----------------------|-------------------------------------------------------------------|
|L.append(x) |Adds item **x** as a whole to the end of list **L**|
|L.extend(x) |Adds level-1 elements of item **x** individually to the end of list **L** (equivalent to operation **+**)|
|L.count(x) |Returns the number of times item **x** occurs in list **L** at level-1|
|L.index(x,start,end) |Returns the index position of the leftmost occurrence of item **x** in list **L** (or in the start:end slice of **L** ) at level-1; otherwise, raises a ValueError exception|
|L.insert(i, x) |Inserts item **x** into list **L** at index **i**|
|L.pop() |Returns and removes the rightmost item of list **L** at level-1|
|L.pop(i) |Returns and removes the item at index **i** of list **L**|
|L.remove(x) |Removes the leftmost occurrence of item **x** from list **L** at level-1, or raises a ValueError exception if **x** is not found|
|L.reverse() |Reverses list **L** in-place at level-1|
|L.sort(key = , reverse = ) |Sorts list **L** in-place at level-1; **key** argument specifies the rule for sorting, **reverse** specifies ascending or descending order. Both **key** and **reverse** are optional|

```diff
->>> course = ["Python basics"]
->>> another_course = ["Python advanced"]
->>> course.append(another_course)
->>> print(course)
['Python basics', ['Python advanced']]

->>> course = ["Python basics", ['Python advanced']]
->>> course[1].append('runs every Friday')
->>> print(course)
['Python basics', ['Python advanced', 'runs every Friday']]

->>> course = ['Python basics', ['Python advanced', 'runs every Friday']]
->>> course.count("Python advanced")
0

->>> course = ['Python basics', ['Python advanced', 'runs every Friday']]
->>> course[1].count("Python advanced")
1

->>> course = ['Python basics', ['Python advanced', 'runs every Friday']]
->>> course.count("Python basics")
1

->>> course = ['Python basics', ['Python advanced', 'runs every Friday']]
->>> course.insert(1, 'runs every Thursday')
->>> print(course)
['Python basics', 'runs every Thursday', ['Python advanced', 'runs every Friday']]

->>> course = ['Python basics', 'runs every Thursday', ['Python advanced', 'runs every Friday']]
->>> len(course)
3

->>> len(course[0])
13

->>> len(course[2][0])
15

->>> course = ['Python basics', 'runs every Thursday', ['Python advanced', 'runs every Friday']]
->>> course[1].split(" ")
['runs', 'every', 'Thursday']


->>> course[0] = "today"
->>> print(course)
['today', 'runs every Thursday', ['Python advanced', 'runs every Friday']]

->>> course = ['Python basics', 'runs every Thursday', ['Python advanced', 'runs every Friday']]
->>> course.reverse()
->>> print(course)
[['Python advanced', 'runs every Friday'], 'runs every Thursday', 'Python basics']

->>> course = [['Python advanced', 'runs every Friday'], 'runs every Thursday', 'Python basics']
->>> course[0].reverse()
->>> print(course)
[['runs every Friday', 'Python advanced'], 'runs every Thursday', 'Python basics']

->>> a = (1, 2, 3, (4, 5))
->>> b = list (a)
->>> print(a, b)
(1, 2, 3, (4, 5)) [1, 2, 3, (4, 5)]

->>> b = [1, 2, 3, (4, 5)]
->>> c = tuple(b)
->>> print(c, b)
(1, 2, 3, (4, 5)) [1, 2, 3, (4, 5)]
```

**Examples:**

**1.** Generate a list of all even integers from 1 to 100 

```diff
list_int = []
for j in range(1, 101):
    if (j%2 == 0):
        list_int.append(j)
print(list_int)
```

## Programming Examples

**1.** Generate a list of Fibonacci number series with 20 elements starting with the list **[0, 1]**.

**2.** In the list **['python', 'basics', 'Penguin', 'Thursday', 'tramway', 'beadS', 'PhotoN']**, group all items that start and end with the same alphabets irrespective of their case. Specifically, display\
**['python', 'Penguin', 'PhotoN', 'basics', 'breadS', 'Thursday', 'tramway']**.
***


**Function:** 

```diff
number_1 = 21
if (number_1%2 == 0):
    print("{0} is even".format(number_1))
else:
    print("{0} is odd".format(number_1))

number_2 = 102
if (number_2%2 == 0):
    print("{0} is even".format(number_2))
else:
    print("{0} is odd".format(number_2))

number_3 = 201
if (number_3%2 == 0):
    print("{0} is even".format(number_3))
else:
    print("{0} is odd".format(number_3))
```

Functions are reusable pieces of code that can be called from any part of the program.

```diff
def user_func(x):
    if (x%2 == 0):
        print("{0} is even".format(x))
    else:
        print("{0} is odd".format(x))

number_1 = 21
user_func (number_1)

number_2 = 102
user_func (number_2)

number_3 = 201
user_func (number_3)
```

Function for adding digits in an integer

```diff
def user_func(x):
    addition = 0
    y = str(x)
    for i in y:
        addition = addition + int(i)
    return addition

number_1 = 21
sum_of_digits = user_func (number_1)
print("Sum of digits of {0} is {1}".format(number_1, sum_of_digits))

number_2 = 1024
sum_of_digits = user_func (number_2)
print("Sum of digits of {0} is {1}".format(number_2, sum_of_digits))

number_3 = 780
sum_of_digits = user_func (number_3)
print("Sum of digits of {0} is {1}".format(number_3, sum_of_digits))
```

**List sorting**

```diff
->>> a = [23, 31, -1, 0.25, 100, -36.45]
->>> a.sort()
->>> print(a)
[-36.45, -1, 0.25, 23, 31, 100]

->>> a = [23, 31, -1, 0.25, 100, -36.45]
->>> a.sort(reverse = True)
->>> print(a)
[100, 31, 23, 0.25, -1, -36.45]

->>> b = ["python", "basics", "every", "thursday"]
->>> b.sort()
->>> print(b)
['basics', 'every', 'python', 'thursday']
```

**Note:** Observe that all list methods modify the list contents in-place. This is due to mutability property of lists.

**Example** 

**1.** Sort the list **["python", "basics!", "every", "thursday"]** in the ascending order based on the string lengths.

```diff
list_strings = ["python", "basics!", "every", "thursday"]
list_strings.sort(key = len)
print(list_strings)
```

**2.** Sort the list **["its", "and", "mount", "other", "ranges", "elegant"]** in the ascending order based on the last character in the string.

```diff
list_strings = ["its", "and", "mount", "other", "ranges", "elegant"]
def user_func (x):
    return x[-1]
    
list_strings.sort(key = user_func)
print(list_strings)
```

**3.** Sort the list **[21, 1024, 332, 2052, 431, 19]** in the ascending order based on the two parameters in the following order:\
(i) number of digits, (ii) last digit. 

```diff
def user_func(x):
    y = str(x)
    return len(y), y[-1]

list_int = [21, 1024, 332, 2052, 431, 19]
list_int.sort(key = user_func)
print(list_int)
```

**4.** Sort the list elements in the ascending order of the second items of the tuple. 

```diff
def user_func(x):
    return x[1]

list_tuple = [(2, 2), (3, 4), (4, 1), (1, 3)]
list_tuple.sort(key = user_func)
print(list_tuple)
```

***

**Use of tuples over lists**: If the items in a sequence are static, use tuples as they exhibit much lesser execution time than lists.

## Programming practice

**1.** Sort the elements of the tuple based on the following parameters: (i) vowel count, (ii) string length, (iii) first character.\
**tuple_string = ("theory", "finding", "year end", "practice", "make", "elegant")** 

**Output:** ('make', 'theory', 'finding', 'elegant', 'practice', 'year end')

***

## Sets

- **unordered** collection data type
- can contain only immutable data types
- unique items
- useful while checking for the existence of items in a sequence

```diff
->>> names = {'python', 100, 29.906, 100}
->>> print(type(names))
<class 'set'>

->>> print(names)
{100, 29.906, 'python'}

->>> print(names[1])
TypeError: 'set' object does not support indexing

->>> names = {1, 2, [3, 4]}
->>> print(names)
TypeError: unhashable type: 'list'

## unhashable broadly refers to mutable

->>> names = {21, 2, (-1, 1)}
->>> print(names)
{(-1, 1), 2, 21}
```

## Set Methods and Operators

|Syntax | Description |
|-------------------------|------------------------------------------------------------------|
|s.add(x) |Adds item **x** to set **s** if it is not already in **s**|
|s.difference(t) or **s - t** |Returns a new set that has every item that is in set **s** but not in set **t**| 
|s.intersection(t) or **s & t**|Returns a new set that has each item that is in both set **s** and set **t**|
|s.union(t) or **s \| t** |Returns a new set that has all items common in sets **s** and **t**|


```diff
->>> a = {0, ('x', 11), 'sun', 'lion', 'veil'}
->>> b = {'tiger', 'wild cat', 'cheeta', 'lion'}

->>> a|b  # union
{0, 'sun', 'lion', 'cheeta', 'tiger', ('x', 11), 'veil', 'wild cat'}

->>> a&b # intersection
{'lion'}

->>> a-b # difference
{0, ('x', 11), 'veil', 'sun'}

->>> int_tuple = (2,4,3,1,3)
->>> int_set = set(int_tuple)
->>> print(int_set)
{1, 2, 3, 4}

->>> int_set = {1, 2, 3, 4}
->>> int_list = list(int_set)
->>> print(int_list)
[1, 2, 3, 4]
```

**Note**: Since tuples do not support ordering of elements, the concept of indexing is invalid here.

```diff
->>> string_set = {"the", "winter", "is", "coming"}
->>> print(string_set[2])
TypeError: 'set' object does not support indexing
```

**Other Set Methods**

|Syntax | Description |
|-----------------|------------------------------------------------------------------|
|s.clear() |Removes all the items from set s|
|s.isdisjoint(t)|Returns True if set s s and t have no items in common|
|s.issubset(t) or s <= t|Returns True if set s is equal to or a subset of set t ; use s < t to test whether s is a proper subset of t|
|s.issuperset(t) or s >= t|Returns True if set s is equal to or a superset of set t ; use s > t to test whether s is a proper superset of t|
|s.remove(x) |Removes item x from set s , or raises a KeyError exception if x is not in s|

***

**Programming Practice**

**3.** Below are two lists: first one with usernames of students who are accessing Github repository, and the second one with usernames of students who are accessing elearning portal.

**students_github = ["wienek00", "ramadj00", "martil13", "tolarn00", "fuadta00", "brabej08", "henned00", "matsya00"]**\
**students_elearning = ["fuadta00", "tolarn00", "attarb00", "ahmedr00", "evieok00", "frankf00", "matsya00", "franzb00"]**

Write a Python program to determine\
**(i)** students who are accessing both Github and elearning\
**(ii)** students who are accessing elearning but not Github\
**(iii)** students who are accessing at least one of the two.

***

**List Example:** Remove list items with length more than 10. **["himalayas", "mountain ranges", "mighty nature", "Cauveri"]**

```diff
list_strings = ["mountain ranges", "mighty nature", "himalayas", "Cauveri"]

for i in list_strings:
    if (len(i) > 10):
        list_strings.remove(i)

print(list_strings)
```

## Copying Data Types

Assigning a value to a variable is nothing but binding the variable to the reference. There are three different types of copying in Python.

**Assignment** 
- binds the copy to the same reference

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
```

**Shallow copy** 

- one level deeper copying than assignment
- copies the references for level-1 objects  
- slicing is nothing but shallow copying

```diff
## Modifying a list of lists
->>> import copy
->>> a = [[1,2],7,8]
->>> b = copy.copy(a)
->>> print(a)
[[1,2],7,8]

->>> print(b)
[[1,2],7,8]

->>> a[0].append(9)
->>> print(a)
[[1, 2, 9], 7, 8]

->>> print(b)
[[1, 2, 9], 7, 8]


## Append an item to a list
->>> a = [[1,2],7,8]
->>> b = copy.copy(a)
->>> print(a)
[[1,2],7,8]

->>> print(b)
[[1,2],7,8]

->>> a.append(9)
->>> print(a)
[[1, 2], 7, 8, 9]

->>> print(b)
[[1, 2], 7, 8]

## Append tuple
->>> a = [(1,2),7,8]
->>> b = copy.copy(a)
->>> print(a)
[(1, 2), 7, 8]

->>> print(b)
[(1, 2), 7, 8]

->>> a[0] = a[0] + (9,10)
->>> print(a)
[(1, 2, 9, 10), 7, 8]

->>> print(b)
[(1, 2), 7, 8]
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

## Dictionaries

- unordered collection of _key–value_ pairs
- keys must be immutable objects (int, float, string, tuple) and unique to the dictionary
- values may be objects of any type i.e. mutable or immutable; can be non-unique
- mutable data type - can add, modify, replace items

**List v/s dictionary example**:

In the below sequence consisting of companies and their corresponding profits, find the profit of the company **Godrej**.

 **[('Google', 10.6), ('Quora', 0.6), ('Godrej', 6.76), ('Microsoft', 6.8)]**

```diff
## Using lists
list_company = [['Google', 10.6], ['quora', 0.6], ['Godrej', 6.76], ['Microsoft', 6.8]]
for i in list_company:
    if (i[0] == "Godrej"):
        print ("Godrej's profit = ", i[1])
        break


## Using dictionaries
list_company = [['Google', 10.6], ['quora', 0.6], ['Godrej', 6.76], ['Microsoft', 6.8]]
dictionary = dict(list_company)
print("Godrej's profit = ", dictionary['Godrej'])
```



```diff
->>> dictionary = {'size': 3, 'id': 1948, 'name': "Washer"}
->>> print(dict_1, type(dict_1))
{'size': 3, 'id': 1948, 'name': 'Washer'} <class 'dict'>

->>> dictionary = {1: ["random", 3.45, ("hello", 2)], ("tuple", "as", "key"): ["list", "as", "value"]}
->>> print(dictionary[1][1])
3.45

->>> dictionary = {1: ["random", 3.45, ("hello", 2)], ("tuple", "as", "key"): ["list", "as", "value"]}
->>> print(dictionary[("tuple", "as", "key")])
["list", "as", "value"]

->>> dictionary = {1: ["random", 3.45, ("hello", 2)], ("tuple", "as", "key"): ["list", "as", "value"]}
->>> dictionary[1].append(-239)
->>> print(dictionary[1])
['random', 3.45, ('hello', 2), -239]

->>> dictionary = {1: ["random", 3.45, ("hello", 2)], ("tuple", "as", "key"): ["list", "as", "value"]}
->>> print(dictionary[1][0].split('n'))
['ra', 'dom']

->>> dictionary = {1: {1: "A", 2: "B", 3: "C"}, (3, 4, 5): [6, 7, 8]}
->>> dictionary[1][2] = "D"
->>> print(dictionary)
{1: 'A', 2: 'D', 3: 'C'}

->>> list_int = [(1, "this"), (2, "is"), (5, "an"), (6, "example")]
->>> dictionary = dict(list_int)
{1: 'this', 2: 'is', 5: 'an', 6: 'example'}

->>> tuple_int = ((1, "this"), (2, "is"), (5, "an"), (6, "example"))
->>> dictionary = dict(tuple_int)
{1: 'this', 2: 'is', 5: 'an', 6: 'example'}

->>> set_int = {(1, "this"), (2, "is"), (5, "an"), (6, "example")}
->>> dictionary = dict(set_int)
->>> print(dictionary)
{2: 'is', 1: 'this', 6: 'example', 5: 'an'}

->>> list_int = [1, 2, 3]
->>> print(dict(list_int))
TypeError: cannot convert dictionary update sequence element #0 to a sequence

->>> list_int = [(1, 2), (3, 4, 5)]
->>> print(dict(list_int))
ValueError: dictionary update sequence element #1 has length 3; 2 is required

->>> dictionary = {1: 'this', 2: 'is', 5: 'an', 6: 'example'}
->>> dictionary[3] = "just"
->>> print(dictionary)
{1: 'this', 2: 'is', 5: 'an', 6: 'example', 3: 'just'}

->>> dictionary = {1: 'this', 2: 'is', 5: 'an', 6: 'example'}
->>> dictionary[2] = "just"
->>> print(dictionary)
{1: 'this', 2: 'just', 5: 'an', 6: 'example'}
```

**Built-in Dictionary Methods**

|Syntax| Description|
|---------------------|--------------------------------------------------------------------------|
|d.keys() |Returns an iterable of all the keys in dict **d**|
|d.values() |Returns an iterable of all the values in dict **d** |
|d.items() |Returns an iterable all the *(key, value)* pairs in dict **d**|
|d.get(k) |Returns key **k**'s associated value, or None if **k** is not in dict **d**|
|d.get(k, v) |Returns key **k**'s associated value, or v if **k** is not in dict **d** |
|d.pop(k) |Returns key **k**'s associated value and removes the item whose key is **k**, or raises a KeyError exception if **k** isn’t in **d** |
|d.setdefault(k, v) |The same as the **dict.get()** method, except that if the key is not in dict **d**, a new item is inserted with the key **k**, and with a value of None or of **v** if **v** is given


**Dictionary Examples**:

**1.** Print the dictionary keys along with the corresponding values.

```diff
## Approach 1
dictionary = {"apple": 9, "orange": 5, "grape": 10}

for i in dictionary.keys():
    print(i, dictionary[i])

## Approach 2
dictionary = {"apple": 9, "orange": 5, "grape": 10}

for i in dictionary.values():
    print(i)


## Approach 3
dictionary = {"apple": 9, "orange": 5, "grape": 10}

for i, j in dictionary.items():
    print(i, j)

```

**2.** Calculate the total price of each group present from the below dictionaries.

quantity = {"apple": 9, "orange": 5, "grape": 10}\
price = {"grape": 35, "apple": 50, "orange": 60}

```diff
quantity = {"apple": 9, "orange": 5, "grape": 10}    
price = {"grape": 35, "apple": 50, "orange": 60}

for i in quantity.keys():
   total =  quantity[i]*price[i]
   print("Total price of {0}s is {1}".format(i, total))
```


**3.** From the below dictionary, add all profits of Google from year 2008 and 2010.

**{2008: {"Google": 10.98, "Nokia": 3.45}, 2009: {"Nokia": 4.67}, 2010: {"Google": 9.89}}**

```diff
## Wrong approach

profits_year = {2008: {"Google": 10.98, "Nokia": 3.45}, 2009: {"Nokia": 4.67}, 2010: {"Google": 9.89}}

profit = 0

for i in profits_year.values():
    profit = profit + i["Google"]

print("Google's profit: ", profit)


## Wrong approach

profits_year = {2008: {"Google": 10.98, "Nokia": 3.45}, 2009: {"Nokia": 4.67}, 2010: {"Google": 9.89}}

profit = 0

for i in profits_year.values():
    profit = profit + i.get("Google")

print("Google's profit: ", profit)


## Correct approach

profits_year = {2008: {"Google": 10.98, "Nokia": 3.45}, 2009: {"Nokia": 4.67}, 2010: {"Google": 9.89}}

profit = 0

for i in profits_year.values():
    profit = profit + i.get("Google", 0)

print("Google's profit: ", profit)
```

**4.** Below are two dictionaries **dict1** and **dict2**. Add the keys of **dict2** along with their values that are not present in **dict1**. For keys of **dict2** that are already present in **dict1**, do not add update.

```diff
dict1 = {1: "a", 2: "b", 3: "c", 9: "e"}
dict2 = {2: "f", 4: "b", 6: "c", 1: "e"}

for i in dict2.keys():
    dict1.setdefault(i, dict2[i])

print(dict1)
```


***

## Programming Practice

**1.** Calculate the total price of entire stock from the below dictionaries.

quantity = {"apple": 9, "orange": 5, "grape": 10}\
price = {"grape": 35, "apple": 50, "orange": 60}

**2.** Below are two dictionaries: **names** containing author registration numbers (keys) and author names (values), and **books** containing author registration numbers (keys) and number of published articles (values). Write a python program to list the registration number, name, and number of published books of all author whose first and/or second names begin with 'S'.

**names** = {1140 : "Sally Floyd", 1156 : "Steven Low", 1157: "Hari Balakrishnan", 1136: "Subhasis Chaudhuri", 1142: "Keith Ross", 1190 : "Mark Handley", 1185: "Ben Shneiderman", 1179: "Alex Smola", 1165: "Henning Schulzrinne", 1197: "Jim Kurose"}

**books** = {1185: 5, 1140 : 14, 1157: 17, 1136: 10, 1156 : 23, 1142: 8, 1190 : 11, 1179: 8, 1165: 6, 1197: 7}



***

**Iterables and Iterators**

An **iterable** data type is one that can be iterated over and returns one item at a time. For example, string, list, tuples, set, and dictionary are all iterables.
An **iterator** is an object that provides access to each successive item in an iterable.


**Common Iterable Operators and Functions**

|Syntax |Description|
|--------------------|---------------------------------------------------------------------------|
|s + t |Returns a sequence that is the concatenation of sequences **s** and **t**| 
|s * n| Returns a sequence that is int **n** concatenations of sequence **s**|
|x in i|Returns True if item **x** is present in iterable **i** ; use **not in** to reverse the test|
|all(i)| Returns True if every item in iterable **i** evaluates to **True**|
|any(i) |Returns True if any item in iterable **i** evaluates to **True**|
|enumerate(i,start)|Normally used in **for** ... **in** loops to provide a sequence of (index, item) tuples with indexes starting at 0 or **start** ; see text|
|len(x) |Returns the length of **x** . If **x** is a collection it is the number of items; if **x** is a string it is the number of characters.|
|max(i, key) |Returns the biggest item in iterable **i** or the item with the biggest **key** value if a key function is given|
|min(i, key) |Returns the smallest item in iterable **i** or the item with the smallest key(item) value if a **key** function is given|
|range(start,stop,step)| Returns an integer iterator. With one argument (**stop**), the iterator goes from 0 to **stop**-1; with two arguments (**start**, **stop**) the iterator goes from **start** to **stop**-1; with three arguments it goes from start to **stop**-1 in steps of **step** |
|reversed(i)|Returns an iterator that returns the items from iteratable **i** in reverse order|
|sorted(i,key,reverse)|Returns a list of the items from iterator **i** in sorted order; **key** is used to provide sorting mechanism.If **reverse** is True the sorting is done in reverse order.|
|sum(i,start)|Returns the sum of the items in iterable **i** plus **start** (which defaults to 0); **i** may not contain strings|
|zip(i1,..., iN)|Returns an iterator of tuples using the iterators **i1** to **iN**|


```diff
->>> numbers_1 = [1, 2, 3, 4, 5, 20, 21, 22, 23, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 46, 47, 48, 49, 55, 56, 57, 58, 59, 60]
->>> numbers_2 = [2, 4, 20, 22, 24, 26, 28, 30, 32, 34, 36, 38, 40, 42, 44, 46, 48, 50, 52, 54, 56, 58, 76, 78, 80, 82]
->>> print((31 in numbers_1) and (35 in numbers_2))
False

->>> print(pow(8, 2) not in numbers_2)
True

->>> languages = ['Python', 'C++', 'Java', 'Perl']
->>> list1 = list(enumerate(languages))
->>> for num, lang in list1:
->>>     print ("{0} is at index {1}".format(lang, num))
Python is at index 0
C++ is at index 1
Java is at index 2
Perl is at index 3

## Find the maximum number
->>> numbers = [16, 29, 35, 90, 65, 167, 98]
->>> print(max(numbers))
167

## Find the number with highest last digit
->>> numbers = [16, 29, 35, 90, 65, 167, 98]
->>> def last(num):
->>>     return num%10
->>> print (max(numbers, key=last))

## Find the longest item
->>> languages = ['Python', 'C++', 'Java', 'Perl']
->>> def length(lang):
->>>     return len(lang)
->>> print (max(languages, key=length))
Python

## Find longest item; in case of conflict find the one with highest first character
->>> languages = ['Python', 'C++', 'Java', 'Perl', 'George']
->>> def largest(lang):
->>>     return len(lang), lang[0]
->>> print (max(languages, key=largest))
Python

## Reversing a list
->>> languages = ['Python', 'C++', 'Java', 'Perl', 'George']
->>> print(list(reversed(languages)))
['George', 'Perl', 'Java', 'C++', 'Python']


->>> names = ['d', 'b', 'a', 'c']
->>> marks = [10, 30, 20, 19]
->>> print(list(zip(names, marks)))
[('d', 10), ('b', 30), ('a', 20), ('c', 19)]

->>> prices = {
->>>    'ACME': 45.23,
->>>    'AAPL': 612.78,
->>>    'IBM': 205.55,
->>>    'HPQ': 37.20,
->>>    'FB': 10.75
->>> }

## Find min and max price
->>> min_price = min(zip(prices.values(), prices.keys()))
->>> print('min price:', min_price)
min price: (10.75, 'FB')

->>> max_price = max(zip(prices.values(), prices.keys()))
->>> print('max price:', max_price)
max price: (612.78, 'AAPL')

->>> print('sorted prices:')
->>> prices_sorted = sorted(zip(prices.values(), prices.keys()))
->>> for price, name in prices_sorted:
->>>     print('    ', name, price)
sorted prices:
     FB 10.75
     HPQ 37.2
     ACME 45.23
     IBM 205.55
     AAPL 612.78

->>> price = dict(zip(prices.values(), prices.keys()))
->>> price
{10.75: 'FB', 205.55: 'IBM', 612.78: 'AAPL', 45.23: 'ACME', 37.2: 'HPQ'}
```

***
## Programming Practice:

**7.** The below dictionary **ip_access** consists of a list of IP addresses along with their number of access to a particular website.
**ip_access** = {"48.21.210.112": 9, "110.48.210.54": 5, "180.237.190.30": 5}

Sort the items on the basis of (i) IP addresses, (ii) number of attempts (if there is conflict use IP addresses as the tie breaker)

**8.** In the below dictionary, sort the _values_ in descending order, and display _keys_ and _values_ in the sorted order.
**items** = {'a': 34, 'cd': 68, 'gf': 25, 'me': 2.4, 'abc': -2.25, 'fg': -0.23}

Expected output: [('cd', 68), ('a', 34), ('gf', 25), ('me', 2.4), ('fg', -0.23), ('abc', -2.25)]
***
## Lambda, filter, reduce and map
The lambda operator or lambda function is **a way to create small anonymous functions**, i.e. functions without a name. These functions are throw-away functions, i.e. they are just needed where they have been created. Lambda functions are mainly used in combination with the functions _filter()_, _map()_ and _reduce()_. The lambda feature was added to Python due to the demand.

### Basic syntax

_lambda arguments : expression_
lambda operator can have any number of arguments, but it can have only one expression. It cannot contain any statements and it returns a function object which can be assigned to any variable.

**Example:**
```diff
# Call the function
->>> add(2, 3)  # Output: 5
```
**Function in python:**
```diff
def add(x, y): 
    return x + y
```
Above function name is add, it expects two arguments x and y and returns their sum.

Let’s see how we can convert the above function into a lambda function:
```diff
->>> add = lambda x, y : x + y 
  
->>> print add(2, 3) # Output: 5
```
In lambda x, y: x + y; x and y are arguments to the function and x + y is the expression which gets executed and its values is returned as output.

lambda x, y: x + y returns a function object which can be assigned to any variable, in this case function object is assigned to the add variable.
```diff
->>> type(add) # Output: function
```
**Lambda and if,elif,else, multiple if**
```diff
->>> lambda x: x*10 if x<2 else (x**2 if x<4 else x+10)
```
If we check type of add, it is a function.

Mostly lambda functions are passed as parameters to a function which expects a function objects as parameter like map, reduce, filter functions

### map
**Basic syntax**

_map(function_object, iterable1, iterable2,...)_
map functions expects a function object and any number of iterables like list, dictionary, etc. It executes the function_object for each element in the sequence and returns a list of the elements modified by the function object.

Example:
```diff
def multiply2(x):
  return x * 2
->>> map(multiply2, [1, 2, 3, 4]) # Output [2, 4, 6, 8]
```
In the above example, map executes multiply2 function for each element in the list i.e. 1, 2, 3, 4 and returns [2, 4, 6, 8]

Let’s see how we can write the above code using map and lambda.
```diff
->>> map(lambda x : x*2, [1, 2, 3, 4]) #Output [2, 4, 6, 8]
```
Just one line of code and that’s it.

**Iterating over a dictionary using map and lambda**
```diff
->>> dict_a = [{'name': 'python', 'points': 10}, {'name': 'java', 'points': 8}]
  
->>> map(lambda x : x['name'], dict_a) # Output: ['python', 'java']
  
->>> map(lambda x : x['points']*10,  dict_a) # Output: [100, 80]

->>> map(lambda x : x['name'] == "python", dict_a) # Output: [True, False]
```
In the above example, each dict of dict_a will be passed as parameter to the lambda function. Result of lambda function expression for each dict will be given as output.

Multiple iterables to the map function

We can pass multiple sequences to the map functions as shown below:
```diff
->>> list_a = [1, 2, 3]
->>> list_b = [10, 20, 30]
  
->>> map(lambda x, y: x + y, list_a, list_b) # Output: [11, 22, 33]
```
Here, each i^th element of list_a and list_b will be passed as argument to the lambda function.

In Python3, map function returns an iterator or map object which gets lazily evaluated. Just like zip function is lazily evaluated. Lazily evaluation is explained in more detail in the zip function article

Neither we can access the elements of the map object with index nor we can use len() to find the length of the map object

We can force convert the map output i.e. the map object to list as shown below:
```diff
->>> map_output = map(lambda x: x*2, [1, 2, 3, 4])
->>> print(map_output) # Output: map object: <map object at 0x04D6BAB0>

->>> list_map_output = list(map_output)

->>> print(list_map_output) # Output: [2, 4, 6, 8]

### filter
**Basic syntax**

_filter(function_object, iterable)_
filter function expects two arguments, function_object and an iterable. function_object returns a boolean value. function_object is called for each element of the iterable and filter returns only those element for which the function_object returns true.

Like _map _function, _filter _function also returns a list of element. Unlike _map _function _filter _function can only have one iterable as input.

Example: Even number using _filter _function
```diff
->>> a = [1, 2, 3, 4, 5, 6]
->>> filter(lambda x : x % 2 == 0, a) # Output: [2, 4, 6]
```
**Filter list of dicts**
```diff
->>> dict_a = [{'name': 'python', 'points': 10}, {'name': 'java', 'points': 8}]

->>> filter(lambda x : x['name'] == 'python', dict_a) # Output: [{'name': 'python', 'points': 10}]
```
Similar to map, _filter _function in Python3 returns a _filter _object or the iterator which gets lazily evaluated. Neither we can access the elements of the filter object with index nor we can use len() to find the length of the filter object.
```diff
->>> list_a = [1, 2, 3, 4, 5]

->>> filter_obj = filter(lambda x: x % 2 == 0, list_a) # filter object <filter at 0x4e45890>

->>> even_num = list(filter_obj) # Converts the filer obj to a list

->>> print(even_num) # Output: [2, 4]
```
### reduce
![](https://camo.githubusercontent.com/642b6b863e9ec8a7af3fb34a9a87249fe1612d13/68747470733a2f2f7777772e707974686f6e2d636f757273652e65752f696d616765732f7265647563655f6469616772616d2e706e67)
Reduce is a really useful function for performing some computation on a list and returning the result. It applies a rolling computation to sequential pairs of values in a list. For example, if you wanted to compute the product of a list of integers. You need to iterate over the dictionary while reducing it with an initial value of zero. Note, iterating over a dictionary, actually iterates over the keys so you need to index the dictionary to get the value
```diff
->>> reduce(lambda x, key:x + h[key] * (h[key] - 1), h, 0)
```
Alternatively, as you are only interested in the values of the dictionary, caring least about the key, just iterate on the values of the dictionary
```diff
->>> reduce(lambda x, value:x + value * (value - 1), h.values(), 0)
```
**Example**
```diff
->>> product = 1

->>> list = [1, 2, 3, 4]
->>> for num in list:
...      product = product * num

->>> from functools import reduce
->>> product = reduce((lambda x, y: x * y), [1, 2, 3, 4])
```
### Explain the example - dictionary within dictionary
```diff
dic={'golden coin': 
              {'price': 100, 'weight': 50, 'amount': 200}, 
    'silver coin': 
              {'price': 10, 'weight': 20, 'amount': 1000}, 
    'ruby': 
              {'price': 1000, 'weight': 200, 'amount': 2}}
```
### Practice
You have to divide all your crew members into 2 teams with the next rules: those who are elder than 40 y.o. or younger than 20, should be on the first ship and all the others - on the second. It will helps the young sailors gain the experience of the elder collegues. The input data will be the dictionary where keys will be the surnames of the sailors and the values will be their ages. After the crew formating, you should sort all of the sailors in the alphabetical order in the each list of surnames.

Input: Dictionary with the sailors and their ages. The method two_teams is up to you.
e.g.
```diff
two_teams({
    'Smith': 34,
    'Wesson': 22,
    'Coleman': 45,
    'Abrahams': 19})
```
Output: List of the lists with 2 teams.
```diff
[['Abrahams', 'Coleman'], ['Smith', 'Wesson']]
```

### Filter function
```diff
->>> is_even = lambda item: item[1] % 2 == 0
```
## Map functions
```diff
->>> add_two = lambda item: (item[0], item[1] + 2)
->>> add_sss = lambda item: ("%s SSS" % item[0], item[1])
```
## Reduce function
```diff
->>> add_all = lambda x, y: ("%s %s" % (x[0], y[0]), x[1] + y[1])

# Make sure you have the [] around the reduce call.
->>> list2dict([reduce(add_all, map(add_two, map(add_sss, filter(is_even, dict2list( dict1 )))))])
```
Exaples of usage map,filter, reduce and others
In Python3, the functionality of _map _and _filter _was intentionally changed to return iterators, and _reduce _was removed from being a built-in and placed in functools.reduce.

So, for _filter _and map, you can wrap them with list() to see the results like you did before.
```diff
->>> def f(x): return x % 2 != 0 and x % 3 != 0

->>> list(filter(f, range(2, 25)))
[5, 7, 11, 13, 17, 19, 23]
->>> def cube(x): return x*x*x

->>> list(map(cube, range(1, 11)))
[1, 8, 27, 64, 125, 216, 343, 512, 729, 1000]
->>> import functools
->>> def add(x,y): return x+y

->>> functools.reduce(add, range(1, 11))
55
->>>

->>> def f(x): return x % 2 != 0 and x % 3 != 0

->>> [i for i in range(2, 25) if f(i)]
[5, 7, 11, 13, 17, 19, 23]
->>> def cube(x): return x*x*x

->>> [cube(i) for i in range(1, 11)]
[1, 8, 27, 64, 125, 216, 343, 512, 729, 1000]
->>>
```
## List (not only) Comprehension
List comprehension is an elegant way to define and create list in Python. 

List comprehension is a complete substitute for the lambda function as well as the functions map(), filter() and reduce(). For most people the syntax of list comprehension is easier to understand. 

### Examples
```diff
->>> Celsius = [39.2, 36.5, 37.3, 37.8]
->>> Fahrenheit = [ ((float(9)/5)*x + 32) for x in Celsius ]
->>> print(Fahrenheit)
[102.56, 97.700000000000003, 99.140000000000001, 100.03999999999999]
->>> 
```
**Look at mighty Python**
```diff
->>> codes = [g + s + c for g in "MF" for s in "SMLX" for c in "BGW" if not (g == "F" and s == "X")]
->>> codes
['MSB', 'MSG', 'MSW', 'MMB', 'MMG', 'MMW', 'MLB', 'MLG', 'MLW', 'MXB', 'MXG', 'MXW',
'FSB', 'FSG', 'FSW', 'FMB', 'FMG', 'FMW', 'FLB', 'FLG', 'FLW']

# Generator comprehension
# Is prime?
->>> all(number%x != 0 for x in range(2,number))
# one way to change key and value in dictionary 
->>> a={1:2,3:4,5:6,7:8}
->>> b={v:k for k,v in a.items() if v > 4}
->>> b
{8: 7, 6: 5}
->>> 
```