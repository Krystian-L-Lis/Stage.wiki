# Description
_Implements `I_Strb`_

The `Strb` function block implements the `I_Strb` interface, providing methods for efficient string manipulation. It allows for various operations on strings, such as appending, prepending, injecting, slicing, splitting, and searching substrings within the internal string.

# Methods

## Append
_Implements `I_Strb.Append`_

Appends the input string `sToAdd` to the end of the internal string.

**Definition**
```pascal
Append : I_Strb
VAR_INPUT
    sToAdd : Str; // The string to be appended to the end of the internal string.
END_VAR
```

## FindFirstAfter
_Implements `I_Strb.FindFirstAfter`_

Finds the first occurrence of `sToFind` within the internal string after a given position `nPosition`. Outputs the starting (`nStart`) and ending (`nEnd`) positions of the found substring.

**Definition**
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

## FindLastBefore
_Implements `I_Strb.FindLastBefore`_

Finds the last occurrence of `sToFind` within the internal string before a given position `nPosition`. Outputs the starting (`nStart`) and ending (`nEnd`) positions of the found substring.

**Definition**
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

## HasAfter
_Implements `I_Strb.HasAfter`_

Checks if `sToFind` occurs at least once after a given position `nPosition` in the internal string.

**Definition**
```pascal
HasAfter : BOOL
VAR_INPUT
    sToFind : Str;          // The substring to locate in the internal string.
    nPosition : INT := 0;   // The position in the internal string to start searching from (0-based index).
END_VAR
```

## HasBefore
_Implements `I_Strb.HasBefore`_

Checks if `sToFind` occurs at least once before a given position `nPosition` in the internal string.

**Definition**
```pascal
HasBefore : BOOL
VAR_INPUT
    sToFind : Str;          // The substring to locate in the internal string.
    nPosition : INT := 256; // The position in the internal string to search up to, from the start (0-based index).
END_VAR
```

## Inject
_Implements `I_Strb.Inject`_

Inserts `sToInject` into the internal string at a given position `nPosition`.

**Definition**
```pascal
Inject : I_Strb
VAR_INPUT
    nPosition : INT;      // The position in the internal string where `sToInject` will be inserted (1-based index).
    sToInject : Str;      // The string to insert at the specified position.
END_VAR
```

## IsEmpty
_Implements `I_Strb.IsEmpty`_

Checks if the internal string is empty (`''`). Returns `TRUE` if it is empty.

**Definition**
```pascal
IsEmpty : BOOL
```

## Length
_Implements `I_Strb.Length`_

Returns the length of the internal string.

**Definition**
```pascal
Length : INT
```

## Prepend
_Implements `I_Strb.Prepend`_

Prepends the input string `sToAdd` to the beginning of the internal string.

**Definition**
```pascal
Prepend : I_Strb
VAR_INPUT
    sToAdd : Str; // The string to add to the beginning of the internal string.
END_VAR
```

## Read
_Implements `I_Strb.Read`_

Returns the internal string as a literal value.

**Definition**
```pascal
Read : Str
```

## Remove
_Implements `I_Strb.Remove`_

Removes `nLength` number of characters from the internal string starting at `nPosition`.

**Definition**
```pascal
Remove : I_Strb
VAR_INPUT
    nLength : INT;        // The number of characters to remove from the internal string.
    nPosition : INT;      // The position in the internal string to start removing characters from (1-based index).
END_VAR
```

## Set
_Implements `I_Strb.Set`_

Sets the internal string to `sLiteral`.

**Definition**
```pascal
Set : I_Strb
VAR_INPUT
 sLiteral : Str;       // The string to set as the new value of the internal string.
END_VAR
```

## Slice
_Implements `I_Strb.Slice`_

Extracts a substring from the internal string starting at `nPosition` with length `nLength`, and outputs it into `sSlice`.

**Definition**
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

## Split
_Implements `I_Strb.Split`_

Splits the internal string at `nPosition` into two separate `Strb` instances: `sLeft` and `sRight`.

**Definition**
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