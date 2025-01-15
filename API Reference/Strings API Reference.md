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
# Program: `Strf
### Description
Keeps various formatting functions under one program to namespace pollution.

---
### Method: `Fmt`
**Description:** Formats a string using Tc2_Utilities.FB_FormatString with a single argument. This covers all kinds of number formatting.

**Signature:**
```
METHOD Fmt : Str
VAR_INPUT
	sFormat			: Str; // Format. Check Format Specification on Beckhoff infosys.
	tcArg			: Tc2_Utilities.T_Arg;
END_VAR
```

---
### Method: `Padding`
**Description:** Adds padding to an input string. The user can provide the amount of padding on both sides and the character that will be used for this operation.

**Signature:**
```
METHOD Padding : Str
VAR_INPUT
    sValue       : Str;  // The original string
    nLeftPadding : USINT := 0; // Number of padding characters to add to the left
    nRightPadding: USINT := 0; // Number of padding characters to add to the right
    sFillChar    : Ch := ' ';  // Character used for padding
END_VAR
```

---
### Method: `SimpleTime`
**Description:** Formats a time variable for better readability using the format `000d 00h 00m 00s 000ms`. The user can specify a minimum and maximum unit to display. The maximum unit is “soft,” meaning if the input value exceeds that unit, the formatter will automatically include the next unit.

**Signature:**
```
METHOD SimpleTime : Str
VAR_INPUT
    tValue   : TIME;  // Time value to convert
    sMinUnit : Str := 'MS'; // Minimum unit (e.g., MS, S, M, H, D)
    sMaxUnit : Str := 'S';  // Maximum unit (e.g., MS, S, M, H, D)
END_VAR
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