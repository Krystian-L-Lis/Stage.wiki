# Data Type: `Ch`
### Description
Alias for `STRING(1)` values.
**Signature:**
```
TYPE Ch : STRING(1); END_TYPE  
```

---
# Data Type: `Str`
### Description
Alias for `STRING(255)` values.
**Signature:**

```
TYPE Str : STRING(255); END_TYPE  
```

---
# Function Block: `Strb`
### Description
A string builder utility that allows for manipulation of a string up to 255 characters. Implements the `I_Strb` interface for method chaining.

---

### Method: `Append`
**Description:** Appends the specified string to the current string. Truncates if the total length exceeds 255 characters.
**Signature:**
```
METHOD Append : I_Strb  
VAR_INPUT  
    sToAdd : Str;  
END_VAR  
```

---
### Method: `FindFirstAfter`
**Description:** Finds the first occurrence of a substring after the specified position.
**Signature:**
```
METHOD FindFirstAfter : I_Strb  
VAR_INPUT  
    sToFind  : Str;  
    nPosition : INT := 1;  
END_VAR  
VAR_OUTPUT  
    nStart   : INT;  
    nEnd     : INT;  
END_VAR  
```

---
### Method: `FindLastBefore`
**Description:** Finds the last occurrence of a substring before the specified position.
**Signature:**
```
METHOD FindLastBefore : I_Strb  
VAR_INPUT  
    sToFind  : Str;  
    nPosition : INT := 256;  
END_VAR  
VAR_OUTPUT  
    nStart   : INT;  
    nEnd     : INT;  
END_VAR  
```

---
### Method: `HasAfter`
**Description:** Checks if the specified substring exists after the given position.
**Signature:**
```
METHOD HasAfter : BOOL  
VAR_INPUT  
    sToFind  : Str;  
    nPosition : INT := 0;  
END_VAR  
VAR_OUTPUT  
    nStart   : INT;  
    nEnd     : INT;  
END_VAR  
```

---
### Method: `HasBefore`
**Description:** Checks if the specified substring exists before the given position.
**Signature:**
```
METHOD HasBefore : BOOL  
VAR_INPUT  
    sToFind  : Str;  
    nPosition : INT := 256;  
END_VAR  
VAR_OUTPUT  
    nStart   : INT;  
    nEnd     : INT;  
END_VAR  
```

---
### Method: `Inject`
**Description:** Inserts a specified substring at a given position. Truncates if the total length exceeds 255 characters.
**Signature:**
```
METHOD Inject : I_Strb  
VAR_INPUT  
    nPosition : INT;  
    sToInject : Str;  
END_VAR  
```

---
### Method: `IsEmpty`
**Description:** Checks if the current string is empty.
**Signature:**
```
METHOD IsEmpty : BOOL  
VAR_INPUT  
END_VAR  
```

---
### Method: `Length`
**Description:** Returns the current length of the string.
**Signature:**
```
METHOD Length : INT  
VAR_INPUT  
END_VAR  
```

---
### Method: `Prepend`
**Description:** Prepends the specified string to the current string. Truncates if the total length exceeds 255 characters.
**Signature:**
```
METHOD Prepend : I_Strb  
VAR_INPUT  
    sToAdd : Str;  
END_VAR  
```

---
### Method: `Read`
**Description:** Returns the current string value.
**Signature:**
```
METHOD Read : Str  
VAR_INPUT  
END_VAR  
```

---
### Method: `Remove`
**Description:** Removes a substring of specified length starting at a given position.
**Signature:**
```
METHOD Remove : I_Strb  
VAR_INPUT  
    nLength  : INT;  
    nPosition : INT;  
END_VAR  
```

---
### Method: `Set`
**Description:** Sets the current string to a new value.
**Signature:**
```
METHOD Set : I_Strb  
VAR_INPUT  
    sLiteral : Str;  
END_VAR  
```

---
### Method: `Slice`
**Description:** Extracts a substring starting from a given position with a specified length.
**Signature:**
```
METHOD Slice : I_Strb  
VAR_INPUT  
    nPosition : INT;  
    nLength   : INT;  
END_VAR  
VAR_OUTPUT  
    sSlice    : Strb;  
END_VAR  
```

---
### Method: `Split`
**Description:** Splits the string into two parts at the specified position.
**Signature:**
```
METHOD Split : I_Strb  
VAR_INPUT  
    nPosition : INT;  
END_VAR  
VAR_OUTPUT  
    sLeft  : Strb;  
    sRight : Strb;  
END_VAR  
```

---
# Function: `MatchSymPathPattern`
### Description
Returns whether the symbol's path matches the provided pattern. Supports wildcards (`*`) that can cover multiple segments.  
**Example pattern:** `*.functionBlock.*.bBool`
### Results
- **`Ok`** - Path matches the pattern.
- **`None`** - Path does not match the pattern.
### Signature
```
FUNCTION MatchSymPathPattern : Result  
VAR_INPUT  
    sAddress : Str;  // The symbol's path to evaluate  
    sPattern : Str;  // The pattern to match against  
END_VAR  
```

---

# Function Block: `SymPath`
### Description
Manages symbolic paths, supporting segment-based navigation, validation, and modification.  
**Example path:** `MAIN.functionBlock.5.bBool`

---
### Method: `AddNext`
**Description:** Adds a new segment to the path after the current segment.
**Results:**

- **`Ok`** - Segment added successfully.
- **`None`** - Invalid segment or operation.
**Signature:**
```
METHOD AddNext : Result  
VAR_INPUT  
    sToAdd : Str;  // Segment to add  
END_VAR  
```

---
### Method: `AddPrev`
**Description:** Adds a new segment to the path before the current segment.
**Results:**
- **`Ok`** - Segment added successfully.
- **`None`** - Invalid segment or operation.
**Signature:**

```
METHOD AddPrev : Result  
VAR_INPUT  
    sToAdd : Str;  // Segment to add  
END_VAR  
```

---
### Method: `Get`
**Description:** Retrieves the current segment from the path.
**Results:**
- **`Ok`** - Segment retrieved successfully.
- **`None`** - No segment found.
**Signature:**
```
METHOD Get : Result  
VAR_OUTPUT  
    sSeg : Str;  // Current segment  
END_VAR  
```

---
### Method: `Next`
**Description:** Moves to the next segment in the path and retrieves it.
**Results:**
- **`Ok`** - Next segment retrieved successfully.
- **`None`** - No next segment exists.
**Signature:**
```
METHOD Next : Result  
VAR_OUTPUT  
    sSeg : Str;  // Next segment  
END_VAR  
```

---
### Method: `Peek`
**Description:** Retrieves the next segment without moving the segment pointer.
**Results:**
- **`Ok`** - Next segment retrieved successfully.
- **`None`** - No next segment exists.
**Signature:**
```
METHOD Peek : Result  
VAR_OUTPUT  
    sSeg : Str;  // Next segment  
END_VAR  
```
---
### Method: `PeekBack`
**Description:** Retrieves the previous segment without moving the segment pointer.
**Results:**

- **`Ok`** - Previous segment retrieved successfully.
- **`None`** - No previous segment exists.
**Signature:**
```
METHOD PeekBack : Result  
VAR_OUTPUT  
    sSeg : Str;  // Previous segment  
END_VAR  
```

---
### Method: `Prev`
**Description:** Moves to the previous segment in the path and retrieves it.
**Results:**

- **`Ok`** - Previous segment retrieved successfully.
- **`None`** - No previous segment exists.
**Signature:**
```
METHOD Prev : Result  
VAR_OUTPUT  
    sSeg : Str;  // Previous segment  
END_VAR  
```

---
### Method: `Read`
**Description:** Reads and returns the entire symbolic path as a string.
**Signature:**

```
METHOD Read : Str  
```

---
### Method: `RemoveAndNext`
**Description:** Removes the current segment and moves to the next segment.
**Results:**

- **`Ok`** - Segment removed successfully.
- **`None`** - No segment to remove.
**Signature:**
```
METHOD RemoveAndNext : Result  
```

---
### Method: `RemoveAndPrev`
**Description:** Removes the current segment and moves to the previous segment.
**Results:**

- **`Ok`** - Segment removed successfully.
- **`None`** - No segment to remove.
**Signature:**
```
METHOD RemoveAndPrev : Result  
```

---
### Method: `Set`
**Description:** Sets the symbolic path to a new value and validates its correctness.
**Results:**
- **`Ok`** - Path set successfully.
- **`None`** - Invalid path.
**Signature:**
```
METHOD Set : Result  
VAR_INPUT  
    sNewPath : Str;  // New path to set  
END_VAR  
```

---
### Method: `Swap`
**Description:** Replaces the current segment with a new segment.
**Results:**
- **`Ok`** - Segment replaced successfully.
- **`None`** - Invalid segment or operation.
**Signature:**

```
METHOD Swap : Result  
VAR_INPUT  
    sToSwap : Str;  // New segment to replace the current segment  
END_VAR  
```

---