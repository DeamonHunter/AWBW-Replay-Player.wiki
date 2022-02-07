# How to Open A Replay

### 1. Get a replay!

 You can get a replay from most completed games by going to the game, then clicking on `Replay` then clicking on `download`. You should be given a ZIP file. (e.g. 123456.zip). Once you have a replay you want to open


### 2. Extract the ZIP.
You should be given two extension-less files. These files should be named `[GameID]` and `a[GameID]`


### 3. Extract the two extension-less files using GZIP. 
Now you should have 2 UTF8 text files. Which can now be read.

# Reading a file

## Types:

### NULL `N`

Denotes a null value. Mostly used with strings.

Examples:

`N;`

Format:

`1 byte: character` Should be `N`.

`End Character ;`


***

### String `s`

Denotes a string value.

Examples:

`s:16;"This is a string";`
`s:0;"";`

Format:

`1 byte: character` Should be `s`.

`Variable: integer` (Ends with :) Denotes how many bytes the string has.

`1 byte: character` Should be `"` . Denotes start of string.

`Variable: string` (Byte length previously defined) The string's value. 

`1 byte: character` Should be `"` . Denotes start of string.

`End Character ;`

Notes:
- The string length is measured in bytes with UTF-8 encoding. This can lead to mismatches in length when encountering Unicode characters if using a string to count.

Special cases:
- Bool: Values will either be `s:"Y";` or `s:"N";`

***

### Integer `i`

Examples:

`i:0;`
`i:-1000;`
`i:123456;`

`1 byte: character` Should be `i`.

`Variable: integer` The integer value.

`End Character ;`

***

### Floats `d`

Examples:

`d:0;`
`d:-1000;`
`d:123456;`
`d:-1000.5;`
`d:123456.789;`

`1 byte: character` Should be `d`.

`Variable: float` The float value.

`End Character ;`

***

### Object `o`

Denotes a Json Object.
Examples:

`o:8:{ ... }`

Format:

`1 byte: character` Should be `o`.

`Variable: integer` (Ends with :) Denotes how many entries the string has.

`1 byte: character` Should be `{`. Start of the Json Object.

`Variable` A number of entries to be parsed. Entries are `s:"key";Value;` 

`1 byte: character` Should be `}` . End of the Json Object.

Note:
- Does not end with `;`

***

### Array `a`

Denotes a Json Array.
Examples:

`a:8:[ ... ]`

Format:

`1 byte: character` Should be `a`.

`Variable: integer` (Ends with :) Denotes how many entries the array has.

`1 byte: character` Should be `[`. Start of the Json Array.

`Variable` A number of entries to be parsed. Entries are `i:index; Value;` 

`1 byte: character` Should be `}` . End of the Json Object.

Note:
- Does not end with `;`