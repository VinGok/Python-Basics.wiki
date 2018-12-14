It is pretty common in any programming language to transact with data files . Python provides a rich set of features to interact (read and write) with files stored in computer memory.

**File handling Methods**

- **write**() is used to extract the contents of an existing file
- **read**() is used to write or append data into an existing file depending on the mode
- **open**() is used to open a new or existing file and set its mode

Writing to a .txt file

```diff
## writing into 'sample.txt' file
file_write = open('sample.txt','w')
text_write = "We are currently studying file handling.\nThis is an example to demonstrate file write."
file_write.write(text_write)
file_write.close()
```

If a file is present, write replaces the contents with new ones. Otherwise, a new file is created.
***

Reading from a .txt file

```diff
file_read = open('sample.txt')
text_read = file_read.read()
print(text_read)
file_read.close()
```

Reading a file line-by-line

```diff
file = open('sample.txt')
while True:
    text = file.readline()
    if (text):
        print("new line: {0}".format(text))
    else:
        break
```

Reading a file line-by-line into a list

```diff
file = open('sample.txt', 'w')
file.write("""This is a random statement
which is simply trying to fill multiple lines in a
file for demonstrating reading file contents""")
file.close()

file = open('sample.txt')
text = file.readlines()
print(text)
file.close()
```

If a file is present, its contents are read into the variable as a string. Otherwise, 'file not found' error is received.
***

Append an existing .txt file - pointer at the end of the file.

```diff
file_append = open('sample.txt','a')
text_append = "\nAppending a new line to the existing file."
file_append.write(text_append)
file_append.close()

file_read = open('sample.txt')
text_read = file_read.read()
print(text_read)
file_read.close()
```

If the file is present, new contents are appended to the old ones. Otherwise, a new file is created.

***


Importance of closing a file.

```diff
file = open('sample.txt','w')
text = "We are currently studying file handling.\nThis is an example to demonstrate file write."
file.write(text)

file = open('sample.txt')
text = file.read()
print(text)
file.close()
```

If a file is kept open even after it's usage, then it unnecessarily consumes space in RAM.
***


|Mode |Description|
|------------------------|----------------------------------------------------------------------------------|
|r |Read mode; pointer at the start|
|w |Write mode; pointer at the start|
|a |Append mode; pointer at the end|
|r+|Read and write mode; pointer at the start|
|a+|Append and read mode; pointer at the end|

***

Write and read a file simultaneously.

```diff
file = open('sample.txt','w+')
text = "We are currently studying file handling.\tThis is an example to demonstrate file write."
file.write(text)

file.seek(0)

text = file.read()
print(text)
file.close()
```


***


## Programming Practice

**1.** The file movies.txt consists of movie names, year of release, genres, and their countries of origin in a matrix format. Write a Python program to count the number of movies \
(i) released from 1975 to 1985\
(ii) with the genre comedy\
(iii) having a vowel as it's starting alphabet  

**1.** Write multiplication tables from 1 to 5 into a file such that consecutive tables are placed side-by-side as follows.
```diff
1x1=1     2x1=2              5x1=5
1x2=2     2x2=4              5x2=10
1x3=3     2x3=6     . . . .  5x3=15
  .         .                  .
  .         .                  .
1x10=10   2x10=20            5x10=50 
```

Subsequently, read each table into a dictionary as follows, where the keys are integer multiplicands separated by comma (,) and the values are the corresponding products.\
**dict_table** = {'1,1':1, '1,2':2, '1,3':3, ..., '2,1':2, '2,2':4, ... '5,1':5, '5,2':10, ...., '5,10':50,}
