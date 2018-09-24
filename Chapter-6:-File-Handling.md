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