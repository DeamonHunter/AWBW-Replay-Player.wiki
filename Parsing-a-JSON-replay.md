# How to Open A Replay

There are three known types of replay:
- A ZIP file containing 2 extensionless files. (Current)
- A single extensionless file. (Old)
- A single file that ends in `.awbw` (Really Old)

To open any of these replays into a readable format follow these steps:

1. (Zip file only) Extract the ZIP file.
2. Extract the file/s using GZIP. (Recommend using [7zip](https://www.7-zip.org/) or similar software to do this.)

The files should now be human readable when opened up in a text editor.

***Note**: This page does not contain information for how to parse `.awbw` files, as those are XML instead of JSON.*

## Format

If you have just extracted a ZIP file, you should see 2 individual files. One titled `1234560` and another titled `a1234560`. The one that starts with an `a` will be referred to as the *Action* file, and the one without will be referred to as the *Turn* file.

If you just started with a single extensionless file, then that is likely to just be a Turn File, and you will not have data for what happened on each individual turn.

The files are structured in a specific way:

- Every New Line represents a new turn.
- Every line in a Turn File, will have `O:8:"awbwGame":` at the start.
- Every line in a Action File, will start with the following `p:[PlayerID];d:[dayNum];a:a:3:{`

The rest of the file can be parsed using the types below.

For more information on the individual values of the Turn Data file, look at [this page]().
For more information on the individual actions of the Action file, look at [this page]().

## Types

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