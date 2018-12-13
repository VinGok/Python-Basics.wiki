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

Reading from a .txt file

```diff
file_read = open('sample.txt')
text_read = file_read.read()
print(text_read)
file_read.close()
```

Writing always replaces the entire contents of the file.

Append an existing .txt file

```diff
file_append = open('sample.txt','a')
text_append = "\nAppending a new line to the existing file."
file_append.write(text_append)
file_append.close()
```


```diff
file_read = open('sample.txt')
text_read = file_read.read()
print(text_read)
file_read.close()
```

Reading a file line-by-line

```diff
file_read = open('sample.txt')
while True:
    text_read = file_read.readline()
    if (text_read):
        print("new line: {0}".format(text_read))
    else:
        break
```

**Note**: **read** () points to the start of the file, whereas **write** () points to end of the file.

Importance of closing a file after writing.

```diff
file_write = open('sample.txt','w')
text_write = "We are currently studying file handling.\nThis is an example to demonstrate file write."
file_write.write(text_write)

file_read = open('sample.txt')
text_read = file_read.read()
print(text_read)
file_read.close()
```


|Mode |Description|
|------------------------|----------------------------------------------------------------------------------|
|r |Read mode; pointer at the start|
|w |Write mode; pointer at the start|
|a |Append mode; pointer at the end|
|r+|Read and write mode; pointer at the start|
|w+|Read and write mode; pointer at the start|
|a+|Append and read mode; pointer at the end|

## Programming Practice
**1.** Write multiplication tables from 1 to 5 into a file such that consecutive tables are placed side-by-side as follows.
```diff
1x1=1     2x1=2              5x1=5
1x2=2     2x2=4              5x2=10
1x3=3     2x3=6     . . . .  5x3=15
  .         .                  .
  .         .                  .
1x10=10   2x10=20            5x10=50 
```

Subsequently, read each table into a dictionary as follows, where the keys are integer multipliers separated by comma (,) and the values are the corresponding results.\
**dict_table** = {'1,1':1, '1,2':2, '1,3':3, ..., '2,1':2, '2,2':4, ... '5,1':5, '5,2':10, ...., '5,10':50,}
