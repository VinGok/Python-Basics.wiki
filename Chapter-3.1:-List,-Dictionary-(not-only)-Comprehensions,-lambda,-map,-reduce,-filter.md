### Dictionary Comprehensions
A dictionary comprehension is an expression and a loop with an optional condition enclosed in braces, very similar to a set comprehension. Like list and set comprehensions, two syntaxes are supported:

_{keyexpression: valueexpression for key, value in iterable} {keyexpression: valueexpression for key, value in iterable if condition}_
```diff
->>> names
[(1, 'Marta'), (2, 'Peggy'), (3, 'Peter')]
->>> surnames
[(1, 'Vohnoutova'), (2, 'Muller'), (22, 'Tolar'), (3, 'Sahlas'), (4, 'Behluli')]
->>> full_names={name[1]:surname[1] for name in names for surname in surnames if name[0] == surname[0]}
->>> full_names
{'Peggy': 'Muller', 'Marta': 'Vohnoutova', 'Peter': 'Sahlas'}
->>> 
# more complicated example

->>>file_sizes = {name: os.path.getsize(name) for name in os.listdir(".")}
->>> file_sizes
{'METS_Archivematica.py': 7777, '327_zmena_pixelu3.py': 920, 'GC5JDGNo.txt': 4072, 'GC5TB1W_imaginarni_sendmail_ssl465_pokus2.py': 2301, 'image_change_format_and_resolution_pokus2_and_make_watermark.py': 1519
->>> type(file_sizes)
<class 'dict'>

->>> s = [(k, file_sizes[k]) for k in sorted(file_sizes, key=file_sizes.get, reverse=True)]
->>> s
[('Diary0002_watermark.tif', 43779222), ('Dopis Hindenburg.tif', 27879198), ('01-KfN1400010001_watermark.jpg', 6614857), ('Dopis Hindenburg_watermark.jpg', 2346677), ('6.zip', 1544925), ('tibia.jpg', 1245268),

->>> file_sizes = {name: os.path.getsize(name) for name in os.listdir(".") if name.endswith(".tif") or name.endswith(".jpg")}
->>> file_sizes
{'Dopis Hindenburg_small.jpg': 42387, 'arcsight.jpg': 9294, '01-KfN1400010001_watermark.tif': 528000, '3.jpg': 4722, 'Dopis Hindenburg.tif': 27879198, '01-KfN1400010001_watermark.jpg': 6614857, 'tibia-watermarked.jpg': 339213, 'kdo2_watermark.jpg': 17844, 'Dopis Hindenburg_watermark.jpg': 2346677, 'baby_labut.jpg': 8678, '01-KfN1400010001-watermarked.tif': 8, 'brvnatka.jpg': 88393, 'Dopis Hindenburg.tif_small.jpg': 107001, 'logo_ju2_small.jpg': 79456, 'accept.jpg': 841, '5125a665-780a-4630-9e1a-0e06985ebb16_l.jpg': 123645, '01-KfN1400010001.tif': 535516, 'Diary0002_watermark.tif': 43779222, 'tibia.jpg': 1245268}

->>> inverted_file_sizes = {v: k for k, v in file_sizes.items()}
->>> inverted_file_sizes
{528000: '01-KfN1400010001_watermark.tif', 79456: 'logo_ju2_small.jpg', 8678: 'baby_labut.jpg', 841: 'accept.jpg', 8: '01-KfN1400010001-watermarked.tif', 6614857: '01-KfN1400010001_watermark.jpg', 1245268: 'tibia.jpg', 339213: 'tibia-watermarked.jpg', 9294: 'arcsight.jpg', 4722: '3.jpg', 42387: 'Dopis Hindenburg_small.jpg', 17844: 'kdo2_watermark.jpg', 2346677: 'Dopis Hindenburg_watermark.jpg', 43779222: 'Diary0002_watermark.tif', 88393: 'brvnatka.jpg', 107001: 'Dopis Hindenburg.tif_small.jpg', 535516: '01-KfN1400010001.tif', 123645: '5125a665-780a-4630-9e1a-0e06985ebb16_l.jpg', 27879198: 'Dopis Hindenburg.tif'}
```
### List (not only) Comprehension
List comprehension is an elegant way to define and create list in Python.
List comprehension is a complete substitute for the lambda function as well as the functions map(), filter() and reduce(). For most people the syntax of list comprehension is easier to understand.
**Examples**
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

# and different approach - two formulas with if-else
->>> a=[1,2,5,8,9,7,4,5]
->>> [x*x if x>5 else x*x*x for x in a]
[1, 8, 125, 64, 81, 49, 64, 125]
```
**Generator comprehension**
```diff
# Is prime?
->>> all(number%x != 0 for x in range(2,number))
# one way to change key and value in dictionary 
->>> a={1:2,3:4,5:6,7:8}
->>> b={v:k for k,v in a.items() if v > 4}
->>> b
{8: 7, 6: 5}
->>> 
```
## Lambda, filter, reduce and map
The lambda operator or lambda function is a way to create small anonymous functions, i.e. functions without a name. These functions are throw-away functions, i.e. they are just needed where they have been created. Lambda functions are mainly used in combination with the functions filter(), map() and reduce(). The lambda feature was added to Python due to the demand.
**Basic syntax**
lambda arguments : expression lambda operator can have any number of arguments, but it can have only one expression. It cannot contain any statements and it returns a function object which can be assigned to any variable.
**Example:**
```diff
# Call the function
->>> add(2, 3)  # Output: 5
Function in python:
def add(x, y): 
    return x + y
Above function name is add, it expects two arguments x and y and returns their sum.
Let’s see how we can convert the above function into a lambda function:
->>> add = lambda x, y : x + y 
  
->>> print add(2, 3) # Output: 5
```
In lambda x, y: x + y; x and y are arguments to the function and x + y is the expression which gets executed and its values is returned as output.
lambda x, y: x + y returns a function object which can be assigned to any variable, in this case function object is assigned to the add variable.
```diff
->>> type(add) # Output: function
```
### Lambda and if,elif,else, multiple if
```diff
->>> lambda x: x*10 if x<2 else (x**2 if x<4 else x+10)
```
If we check type of add, it is a function.
Mostly lambda functions are passed as parameters to a function which expects a function objects as parameter like map, reduce, filter functions

**Sometimes lambda could surprise :-)**
```diff
->>> list(lambda i:i**3 for i in range(1, 11))
[<function <genexpr>.<lambda> at 0x7fd34bfe9268>, <function <genexpr>.<lambda> at 0x7fd34bfe9378>, <function <genexpr>.<lambda> at 0x7fd34bfe9400>, <function <genexpr>.<lambda> at 0x7fd34bfe9488>, <function <genexpr>.<lambda> at 0x7fd34bfe9510>, <function <genexpr>.<lambda> at 0x7fd34bfe9598>, <function <genexpr>.<lambda> at 0x7fd34bfe9620>, <function <genexpr>.<lambda> at 0x7fd34bfe96a8>, <function <genexpr>.<lambda> at 0x7fd34bfe9730>, <function <genexpr>.<lambda> at 0x7fd34bfe97b8>]
->>> [(lambda i:i**3)(i) for i in range(1, 11)]
[1, 8, 27, 64, 125, 216, 343, 512, 729, 1000]
or better
->>> [i**3 for i in range(1, 11)]
[1, 8, 27, 64, 125, 216, 343, 512, 729, 1000]
or
->>> qqq=lambda i:i**3
->>> [qqq(i) for i in range(1, 11)]
[1, 8, 27, 64, 125, 216, 343, 512, 729, 1000]

->>> 
another example - you saw zip, here is map usage
->>> students=["Julian","Tamara","Angelina"]
->>> scores=[15,16,18]
->>> xxx=lambda x,y: [x[0],y]
->>> list(map(xxx,students,scores))
[['J', 15], ['T', 16], ['A', 18]]
->>> 
```
### map
**Basic syntax**
_map(function_object, iterable1, iterable2,...) _

map functions expects a function object and any number of iterables like list, dictionary, etc. It executes the function_object for each element in the sequence and returns a list of the elements modified by the function object.

**Example:**
```diff
def multiply2(x):
  return x * 2
->>> map(multiply2, [1, 2, 3, 4]) # Output [2, 4, 6, 8]
<map object at 0x7fd34bfd3748>
->>> set(map(multiply2, [1, 2, 3, 4]) # Output [2, 4, 6, 8])
{8, 2, 4, 6}
->>> set(map(chr,[88,119,55,98]))
{'X', '7', 'w', 'b'}
```

In the above example, map executes multiply2 function for each element in the list i.e. 1, 2, 3, 4 and returns [2, 4, 6, 8]
Let’s see how we can write the above code using map and lambda.

```diff
->>> map(lambda x : x*2, [1, 2, 3, 4]) #Output [2, 4, 6, 8]
what to do
->>> surname = [(1, 'Vohnoutova'), (2, 'Muller'), (22, 'Tolar'), (3, 'Sahlas'), (4, 'Behluli')]
```
Just one line of code and that’s it.

### Iterating over a dictionary using map and lambda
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
``` 
### filter
**Basic syntax**
 
_filter(function_object, iterable)_

filter function expects two arguments, function_object and an iterable. function_object returns a boolean value. function_object is called for each element of the iterable and filter returns only those element for which the function_object returns true.
 
Like _map _function, _filter _function also returns a list of element. Unlike _map _function _filter _function can only have one iterable as input.
 
**Example: Even number using _filter _function**
```diff
->>> a = [1, 2, 3, 4, 5, 6]
->>> filter(lambda x : x % 2 == 0, a) # Output: [2, 4, 6]
Filter list of dicts
->>> dict_a = [{'name': 'python', 'points': 10}, {'name': 'java', 'points': 8}]
 
->>> filter(lambda x : x['name'] == 'python', dict_a) # Output: [{'name': 'python', 'points': 10}]
Similar to map, _filter _function in Python3 returns a _filter _object or the iterator which gets lazily evaluated. Neither we can access the elements of the filter object with index nor we can use len() to find the length of the filter object.
->>> list_a = [1, 2, 3, 4, 5]
 
->>> filter_obj = filter(lambda x: x % 2 == 0, list_a) # filter object <filter at 0x4e45890>
 
->>> even_num = list(filter_obj) # Converts the filer obj to a list
 
->>> print(even_num) # Output: [2, 4]
```

### reduce
 Reduce is a really useful function for performing some computation on a list and returning the result. It applies a rolling computation to sequential pairs of values in a list. For example, if you wanted to compute the product of a list of integers. You need to iterate over the dictionary while reducing it with an initial value of zero. Note, iterating over a dictionary, actually iterates over the keys so you need to index the dictionary to get the value
```diff
->>> from functools import reduce # in Python 3 the import must be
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
or with if
->>> reduce((lambda x,y:x-y if x>y else y-x),[14,8,55,1,12,7,88,9,77,100,88,7,1,44,56,77])
58
```
**Explain the example - dictionary within dictionary**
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
Input: Dictionary with the sailors and their ages. The method two_teams is up to you. e.g.
two_teams({
    'Smith': 34,
    'Wesson': 22,
    'Coleman': 45,
    'Abrahams': 19})

Output: List of the lists with 2 teams.
[['Abrahams', 'Coleman'], ['Smith', 'Wesson']]

### Filter functions
```diff
->>> is_even = lambda item: item[1] % 2 == 0
```
### Map functions
```diff
->>> add_two = lambda item: (item[0], item[1] + 2)
->>> add_sss = lambda item: ("%s SSS" % item[0], item[1])
```
### Reduce function
```diff
->>> add_all = lambda x, y: ("%s %s" % (x[0], y[0]), x[1] + y[1])
 
# Make sure you have the [] around the reduce call.
->>> list2dict([reduce(add_all, map(add_two, map(add_sss, filter(is_even, dict2list( dict1 )))))])
```
Exaples of usage map,filter, reduce and others In Python3, the functionality of _map _and _filter _was intentionally changed to return iterators, and _reduce _was removed from being a built-in and placed in functools.reduce.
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
**Solution of homework 21 with List Comprehensions (could be even shorter)**
```diff
press = list([j,k,i] for i in companies.keys() for j,k in companies[i].items())
press = sorted(press, key = lambda key: key[1]) 
for i in press:    
    for j in i:
        print('{: <20}'.format(j),end='')
    print()
```
