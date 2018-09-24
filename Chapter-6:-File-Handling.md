It is pretty common in any programming to transact with data files. Python provides a rich set of features to interact (read and write) with files stored in computer memory.

**File handling operations**: Three important operations.
- _read( )_ is used to extract the contents of an existing file
- _write( )_ is used to write or append data into an existing file depending on the mode
- _open( )_ is used to open a new or existing file and set its mode

```diff
## writing into 'sample.txt' file
->>> file_write = open('sample.txt','w')
->>> text_write = "We are currently studying file handling.\nThis is an example to demonstrate file read/write."

->>> file_write.write(text_write)
->>> file_write.close()

## reading all contents from 'sample.txt' file
->>> file_read = open('sample.txt')
->>> text_read = file_read.read()
->>> print(text_read)
->>> file_read.close()

We are currently studying file handling.
This is an example to demonstrate file read/write.

## append an existing file and subsequently reading
->>> file_append = open('sample.txt','a')
->>> text_append = "\nAppending a new line to the existing file."
->>> file_append.write(text_append)
->>> file_append.close()

->>> file_read = open('sample.txt')
->>> text_read = file_read.read()
->>> print(text_read)
->>> file_read.close()

We are currently studying file handling.
This is an example to demonstrate file read/write.
Appending a new line to the existing file.

## reading a file line-by-line
->>> file_read = open('sample.txt')
->>> while True:
->>>     text_read = file_read.readline()
->>>     if (text_read):
->>>         print("new line: {0}".format(text_read))
->>>     else:
->>>         break

new line: We are currently studying file handling.

new line: This is an example to demonstrate file read/write.

new line: Appending a new line to the existing file.
```
**Note**: _read ()_ points to the start of the file, whereas _write ()_ points to end of the file.

How to write and read a file?
```diff
->>> file_write = open('sample.txt','w')
->>> text_write = "We are currently studying file handling.\nThis is an example to demonstrate file read/write."
->>> file_write.close()
->>> file_read = open('sample.txt')
->>> text_read = file_read.read()
->>> print(text_read)
->>> file_read.close()
We are currently studying file handling.
This is an example to demonstrate file read/write.
```

What if we have to keep alternating between read and write operations? We need to repeatedly change pointer locations.
- file_name._tell_() - gives the current position of the pointer
- file_name._seek_(_offset_, _reference_) - move the pointer by _offset_ positions based on optional _reference_. If reference = 0, pointer set to start of file; if reference = 1, pointer set to current position; if reference = 2, pointer set to end of file.  

```diff
## open a file in read-write mode
->>> file_write = open('sample.txt','r+')
->>> text_write = "We are currently studying file handling.\nThis is an example to demonstrate file read/write."
->>> file_write.write(text_write)

## where exactly is the pointer?
->>> print (file_write.tell())
92

## reading from the start
->>> file_write.seek(0,0)
->>> print(file_write.read())
We are currently studying file handling.
This is an example to demonstrate file read/write. 

## reading from 60th position
->>> file_write.seek(60,0)
->>> print(file_write.read())
 to demonstrate file read/write. 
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

Subsequently, read each table into a dictionary as follows, where the keys are integer multipliers separated by comma (,) and the values are the corresponding results. 
**dict_table** = {'1,1':1, '1,2':2, '1,3':3, ..., '2,1':2, '2,2':4, ... '5,1':5, '5,2':10, ...., '5,10':50,}
