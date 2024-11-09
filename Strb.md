# Definition

The Strb function block implements the I_Strb interface, providing methods for efficient string manipulation. It allows for various operations on strings, such as appending, prepending, injecting, slicing, splitting, and searching substrings within the internal string.

#Methods

## Append
`Append(INPUT sToAdd : Str): I_Strb`

Appends the input string `sToAdd` to the end of the internal string.

### Example

```
// Declarations
strb : Strb;
uInt : UINT := 5;
sLit : Str := 'Number';
sResult : Str;

// Usage
sResult := strb.Append(sLit)
               .Append(' ')
               .Append(TO_STRING(uInt))
               .Read();

// sResult = 'Number 5'
```

## FindFirstAfter
`FindFirstAfter(INPUT sToFind : Str, nPosition : INT := 1, OUTPUT nStart : INT, nEnd : INT): I_Strb`
Finds the first occurrence of sToFind within the internal string after a given position nPosition. Outputs the starting (nStart) and ending (nEnd) positions of the found substring.

### Example

```
// Declarations
strb : Strb;
nStart : INT;
nEnd : INT;

// Set the internal string
strb.Set('Hello World, Hello PLC');

// Find the first occurrence of 'Hello' after position 1
strb.FindFirstAfter('Hello', 1, nStart, nEnd);

// nStart = 1, nEnd = 5
// The first 'Hello' starts at position 1 and ends at position 5
```
## FindLastBefore(IN Str sToFind, IN INT nPosition := 256, OUT INT nStart, OUT INT nEnd): I_Strb

Finds the last occurrence of sToFind within the internal string before a given position nPosition. Outputs the starting (nStart) and ending (nEnd) positions of the found substring.

### Example
```
// Declarations
strb : Strb;
nStart : INT;
nEnd : INT;

// Set the internal string
strb.Set('Hello World, Hello PLC');

// Find the last occurrence of 'Hello' before position 20
strb.FindLastBefore('Hello', 20, nStart, nEnd);

// nStart = 14, nEnd = 18
// The last 'Hello' before position 20 starts at position 14
```
## HasAfter(IN Str sToFind, IN INT nPosition := 0): BOOL

Checks if sToFind occurs at least once after a given position nPosition in the internal string.

### Example
```
// Declarations
strb : Strb;
bExists : BOOL;

// Set the internal string
strb.Set('PLC Programming');

// Check if 'Pro' exists after position 1
bExists := strb.HasAfter('Pro', 1); // bExists = TRUE
```
## HasBefore(IN Str sToFind, IN INT nPosition := 256): BOOL

Checks if sToFind occurs at least once before a given position nPosition in the internal string.

### Example
```
// Declarations
strb : Strb;
bExists : BOOL;

// Set the internal string
strb.Set('PLC Programming');

// Check if 'PLC' exists before position 5
bExists := strb.HasBefore('PLC', 5); // bExists = TRUE
```
## Inject(IN INT nPosition, IN Str sToInject): I_Strb

Inserts sToInject into the internal string at a given position nPosition.

### Example
```
// Declarations
strb : Strb;
sResult : Str;

// Set the internal string
strb.Set('Hello World');

// Inject 'PLC ' at position 7
strb.Inject(7, 'PLC ');

// Read the result
sResult := strb.Read(); // sResult = 'Hello PLC World'
```
## IsEmpty(): BOOL

Checks if the internal string is empty (''). Returns TRUE if it is empty.

### Example
```
// Declarations
strb : Strb;
bIsEmpty : BOOL;

// Initially, strb is empty
bIsEmpty := strb.IsEmpty(); // bIsEmpty = TRUE

// Set the internal string
strb.Set('Not empty');

bIsEmpty := strb.IsEmpty(); // bIsEmpty = FALSE
```
## Length(): INT

Returns the length of the internal string.

### Example
```
// Declarations
strb : Strb;
nLength : INT;

// Set the internal string
strb.Set('12345');

nLength := strb.Length(); // nLength = 5
```
Prepend(IN Str sToAdd): I_Strb

Prepends the input string sToAdd to the beginning of the internal string.

Example

// Declarations
strb : Strb;
sResult : Str;

// Set the internal string
strb.Set('World');

// Prepend 'Hello '
strb.Prepend('Hello ');

// Read the result
sResult := strb.Read(); // sResult = 'Hello World'

Read(): Str

Returns the internal string as a literal value.

Example

// Declarations
strb : Strb;
sResult : Str;

// Set the internal string
strb.Set('PLC Programming');

// Read the internal string
sResult := strb.Read(); // sResult = 'PLC Programming'

Remove(IN INT nLength, IN INT nPosition): I_Strb

Removes nLength number of characters from the internal string starting at nPosition.

Example

// Declarations
strb : Strb;
sResult : Str;

// Set the internal string
strb.Set('Hello PLC World');

// Remove 4 characters starting at position 7
strb.Remove(4, 7);

// Read the result
sResult := strb.Read(); // sResult = 'Hello World'

Set(IN Str sLiteral): I_Strb

Sets the internal string to sLiteral.

Example

// Declarations
strb : Strb;
sResult : Str;

// Set the internal string
strb.Set('New String');

// Read the result
sResult := strb.Read(); // sResult = 'New String'

Slice(IN INT nPosition, IN INT nLength, OUT Strb sSlice): I_Strb

Extracts a substring from the internal string starting at nPosition with length nLength, and outputs it into sSlice.

Example

// Declarations
strb : Strb;
sSlice : Strb;
sResult : Str;

// Set the internal string
strb.Set('Hello PLC World');

// Slice 3 characters starting at position 7 into sSlice
strb.Slice(7, 3, sSlice);

// sSlice now contains 'PLC'
sResult := sSlice.Read(); // sResult = 'PLC'

Split(IN INT nPosition, OUT Strb sLeft, OUT Strb sRight): I_Strb

Splits the internal string at nPosition into two separate Strb instances: sLeft and sRight.

Example

// Declarations
strb : Strb;
sLeft : Strb;
sRight : Strb;
sLeftResult : Str;
sRightResult : Str;

// Set the internal string
strb.Set('Hello World');

// Split at position 6
strb.Split(6, sLeft, sRight);

// sLeft contains 'Hello'
// sRight contains 'World'
sLeftResult := sLeft.Read();   // sLeftResult = 'Hello'
sRightResult := sRight.Read(); // sRightResult = 'World'
