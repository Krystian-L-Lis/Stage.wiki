# Description

The `Strb` function block implements the `I_Strb` interface, providing methods for efficient string manipulation. It allows for various operations on strings, such as appending, prepending, injecting, slicing, splitting, and searching substrings within the internal string.

# Methods

## Append
Appends the input string `sToAdd` to the end of the internal string.

#### Definition
```pascal
Append : I_Strb
VAR_INPUT
    sToAdd : Str; // The string to be appended to the end of the internal string.
END_VAR
```

#### Example
```pascal
// Declarations
strb : Strb;          // Main Strb instance
sLit : Str := 'Hello'; // Literal to append
sResult : Str;        // Resultant string

// Append 'Hello' to internal string
sResult := strb.Append(sLit)
               .Append(' World')
               .Read();

// sResult = 'Hello World'
```

## FindFirstAfter
Finds the first occurrence of `sToFind` within the internal string after a given position `nPosition`. Outputs the starting (`nStart`) and ending (`nEnd`) positions of the found substring.

#### Definition
```pascal
FindFirstAfter : I_Strb
VAR_INPUT
    sToFind : Str;        // The substring to locate in the internal string.
    nPosition : INT := 1; // The position in the internal string to start searching from (1-based index).
END_VAR
VAR_OUTPUT
    nStart : INT;         // The starting position of the found substring (1-based index).
    nEnd : INT;           // The ending position of the found substring (1-based index).
END_VAR
```

#### Example
```pascal
// Declarations
strb : Strb;         // Main Strb instance
nStart : INT;        // Starting position of the found substring
nEnd : INT;          // Ending position of the found substring

// Set the internal string
strb.Set('Hello World, Hello PLC');

// Find the first occurrence of 'Hello' after position 1
strb.FindFirstAfter('Hello', 1, nStart => nStart, nEnd => nEnd);

// nStart = 1, nEnd = 5
// The first 'Hello' starts at position 1 and ends at position 5
```

## FindLastBefore
Finds the last occurrence of `sToFind` within the internal string before a given position `nPosition`. Outputs the starting (`nStart`) and ending (`nEnd`) positions of the found substring.

#### Definition
```pascal
FindLastBefore : I_Strb
VAR_INPUT
    sToFind : Str;          // The substring to locate in the internal string.
    nPosition : INT := 256; // The position in the internal string to search up to, from the start (1-based index).
END_VAR
VAR_OUTPUT
    nStart : INT;           // The starting position of the found substring (1-based index).
    nEnd : INT;             // The ending position of the found substring (1-based index).
END_VAR
```

#### Example
```pascal
// Declarations
strb : Strb;         // Main Strb instance
nStart : INT;        // Starting position of the found substring
nEnd : INT;          // Ending position of the found substring

// Set the internal string
strb.Set('Hello World, Hello PLC');

// Find the last occurrence of 'Hello' before position 20
strb.FindLastBefore('Hello', 20, nStart => nStart, nEnd => nEnd);

// nStart = 14, nEnd = 18
// The last 'Hello' before position 20 starts at position 14
```

## HasAfter
Checks if `sToFind` occurs at least once after a given position `nPosition` in the internal string.

#### Definition
```pascal
HasAfter : BOOL
VAR_INPUT
    sToFind : Str;          // The substring to locate in the internal string.
    nPosition : INT := 0;   // The position in the internal string to start searching from (0-based index).
END_VAR
```

#### Example
```pascal
// Declarations
strb : Strb;          // Main Strb instance
bExists : BOOL;       // Boolean variable to store the result

// Set the internal string
strb.Set('PLC Programming');

// Check if 'Pro' exists after position 1
bExists := strb.HasAfter('Pro', 1); // bExists = TRUE
```

## HasBefore
Checks if `sToFind` occurs at least once before a given position `nPosition` in the internal string.

#### Definition
```pascal
HasBefore : BOOL
VAR_INPUT
    sToFind : Str;          // The substring to locate in the internal string.
    nPosition : INT := 256; // The position in the internal string to search up to, from the start (0-based index).
END_VAR
```

#### Example
```pascal
// Declarations
strb : Strb;         // Main Strb instance
bExists : BOOL;      // Boolean variable to store the result

// Set the internal string
strb.Set('PLC Programming');

// Check if 'PLC' exists before position 5
bExists := strb.HasBefore('PLC', 5); // bExists = TRUE
```

## Inject
Inserts `sToInject` into the internal string at a given position `nPosition`.

#### Definition
```pascal
Inject : I_Strb
VAR_INPUT
    nPosition : INT;      // The position in the internal string where `sToInject` will be inserted (1-based index).
    sToInject : Str;      // The string to insert at the specified position.
END_VAR
```

#### Example
```pascal
// Declarations
strb : Strb;          // Main Strb instance
sResult : Str;        // String variable to hold the result

// Set the internal string
strb.Set('Hello World');

// Inject 'PLC ' at position 7
strb.Inject(7, 'PLC ');

// Read the result
sResult := strb.Read(); // sResult = 'Hello PLC World'
```

## IsEmpty
Checks if the internal string is empty (`''`). Returns `TRUE` if it is empty.

#### Definition
```pascal
IsEmpty : BOOL
```

#### Example
```pascal
// Declarations
strb : Strb;          // Main Strb instance
bIsEmpty : BOOL;      // Boolean variable to store the result

// Initially, strb is empty
bIsEmpty := strb.IsEmpty(); // bIsEmpty = TRUE

// Set the internal string
strb.Set('Not empty');

// Check if the internal string is empty
bIsEmpty := strb.IsEmpty(); // bIsEmpty = FALSE
```

## Length
Returns the length of the internal string.

#### Definition
```pascal
Length : INT
```

#### Example
```pascal
// Declarations
strb : Strb;           // Main Strb instance
nLength : INT;         // Integer variable to store the length of the string

// Set the internal string
strb.Set('12345');

// Get the length of the internal string
nLength := strb.Length(); // nLength = 5
```

## Prepend
Prepends the input string `sToAdd` to the beginning of the internal string.

#### Definition
```pascal
Prepend : I_Strb
VAR_INPUT
    sToAdd : Str; // The string to add to the beginning of the internal string.
END_VAR
```

#### Example
```pascal
// Declarations
strb : Strb;         // Main Strb instance
sResult : Str;       // String variable to hold the result

// Set the internal string
strb.Set('World');

// Prepend 'Hello ' to the beginning
strb.Prepend('Hello ');

// Read the result
sResult := strb.Read(); // sResult = 'Hello World'
```

## Read
Returns the internal string as a literal value.

#### Definition
```pascal
Read : Str
```

#### Example
```pascal
// Declarations
strb : Strb;         // Main Strb instance
sResult : Str;       // String variable to hold the result

// Set the internal string
strb.Set('PLC Programming');

// Read the internal string
sResult := strb.Read(); // sResult = 'PLC Programming'
```

## Remove
Removes `nLength` number of characters from the internal string starting at `nPosition`.

#### Definition
```pascal
Remove : I_Strb
VAR_INPUT
    nLength : INT;        // The number of characters to remove from the internal string.
    nPosition : INT;      // The position in the internal string to start removing characters from (1-based index).
END_VAR
```

#### Example
```pascal
// Declarations
strb : Strb;          // Main Strb instance
sResult : Str;        // String variable to hold the result

// Set the internal string
strb.Set('Hello PLC World');

// Remove 4 characters starting at position 7
strb.Remove(4, 7);

// Read the result
sResult := strb.Read(); // sResult = 'Hello World'
```

## Set
Sets the internal string to `sLiteral`.

#### Definition
```pascal
Set : I_Strb
VAR_INPUT
 sLiteral : Str;       // The string to set as the new value of the internal string.
END_VAR
```

#### Example
```pascal
// Declarations
strb : Strb;          // Main Strb instance
sResult : Str;        // String variable to hold the result

// Set the internal string
strb.Set('New String');

// Read the result
sResult := strb.Read(); // sResult = 'New String'
```

## Slice
Extracts a substring from the internal string starting at `nPosition` with length `nLength`, and outputs it into `sSlice`.

#### Definition
```pascal
Slice : I_Strb
VAR_INPUT
    nPosition : INT;      // The starting position in the internal string for slicing (1-based index).
    nLength : INT;        // The length of the substring to extract from the internal string.
END_VAR
VAR_OUTPUT
    sSlice : Strb;        // The extracted substring.
END_VAR
```

#### Example
```pascal
// Declarations
strb : Strb;        // Main Strb instance
sSlice : Strb;      // Strb instance to hold the sliced part
sResult : Str;      // String variable to store the result of the slice

// Set the internal string
strb.Set('Hello PLC World');

// Slice 3 characters starting at position 7 into sSlice
strb.Slice(7, 3, sSlice => sSlice);

// Read the result
sResult := sSlice.Read(); // sResult = 'PLC'
```

## Split
Splits the internal string at `nPosition` into two separate `Strb` instances: `sLeft` and `sRight`.

#### Definition
```pascal
Split : I_Strb
VAR_INPUT
    nPosition : INT;      // The position in the internal string to split at (1-based index).
END_VAR
VAR_OUTPUT
    sLeft : Strb;         // The left part of the string, up to `nPosition`.
    sRight : Strb;        // The right part of the string, starting from `nPosition + 1`.
END_VAR
```

#### Example
```pascal
// Declarations
strb : Strb;           // Main Strb instance
sLeft : Strb;          // Left part after split
sRight : Strb;         // Right part after split
sLeftResult : Str;     // String to hold the left result
sRightResult : Str;    // String to hold the right result

// Set the internal string
strb.Set('Hello World');

// Split at position 6 (1-based index)
strb.Split(6, sLeft => sLeftResult, sRight => sRightResult );

// Reading the results of the split
sLeftResult := sLeft.Read();   // sLeftResult = 'Hello'
sRightResult := sRight.Read(); // sRightResult = 'World'
```