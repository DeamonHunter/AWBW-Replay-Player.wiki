# How to Open A Replay

### 1. Get a replay!

 You can get a replay from most completed games by going to the game, then clicking on `Replay` then clicking on `download`. You should be given a ZIP file. (e.g. 123456.zip). Once you have a replay you want to open


### 2. Extracting the ZIP.
You should be given two extension-less files. These files should be named `[GameID]` and `a[GameID]`


### 3. Extract the two extension-less files using GZIP. 
Now you should have 2 UTF8 text files. Which can now be read.

# Reading a file

Types:
The replay file 

***

### NULL `N`

Denotes a null value. Mostly used with strings.

Examples:

`N;`

Format:

`1 byte: character` Should be `N`.

`End Character ;`


***

### String `s`, `N`

Denotes a string value.

Examples:

`s:16;"This is a string"`

Format:

`1 byte: character` Should be `s`. Can be `N` when the string is NULL.

`Variable: integer` (Ends with :) Denotes how many bytes the string has.

`1 byte: character` Should be `"` . Denotes start of string.

`Variable: string` (Byte length previously defined) The string's value. 

`1 byte: character` Should be `"` . Denotes start of string.

`End Character ;`

Notes:
- The string length is measured in bytes with UTF-8 encoding. This can lead to mismatches in length when encountering Unicode data.
