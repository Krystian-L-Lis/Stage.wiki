# Strings

## Copy-Paste Comments

Full snippet set: [Comment Snippets - Strings](../comment-snippets.md#strings).

```iecst
// Common 255-character string alias.
TYPE Str : STRING(255); END_TYPE

// Single-character string alias.
TYPE Ch : STRING(1); END_TYPE

// Chainable 255-character string builder.
FUNCTION_BLOCK FINAL Strb IMPLEMENTS I_Strb

// Appends text; truncates at 255 chars.
METHOD Append : I_Strb
VAR_INPUT
    sToAdd: Str; // Text to append.
END_VAR

// Finds first match after position; outputs zero positions when not found.
METHOD FindFirstAfter : I_Strb
VAR_INPUT
    sToFind: Str; // Text to find.
    nPosition: INT := 1; // One-based start position.
END_VAR
VAR_OUTPUT
    nStart: INT; // Match start, or 0.
    nEnd: INT; // Match end, or 0.
END_VAR

// String formatting helper namespace.
PROGRAM Strf
```

## `TYPE Str`

```iecst
TYPE Str : STRING(255); END_TYPE
```

```iecst
(*
Aliases STRING(255) for common Stage text values.
*)
```

## `TYPE Ch`

```iecst
TYPE Ch : STRING(1); END_TYPE
```

```iecst
(*
Aliases STRING(1) for single-character string operations.
*)
```

## `INTERFACE I_Strb`

```iecst
INTERFACE INTERNAL I_Strb EXTENDS I_Debug
```

```iecst
(*
Exposes the chainable string builder API used by Strb mutating methods.
*)
```

## `FUNCTION_BLOCK Strb`

```iecst
FUNCTION_BLOCK FINAL Strb IMPLEMENTS I_Strb
```

```iecst
(*
Builds and edits a 255-character string with chainable append, prepend, search, slice, split, and remove operations.
*)
```

`Strb` returns `I_Strb` from mutating methods so calls can be chained.

### Methods

```iecst
METHOD Set : I_Strb
VAR_INPUT sValue : Str; END_VAR
```

Replaces the current string and updates the stored length.

```iecst
METHOD Append : I_Strb
VAR_INPUT sToAdd : Str; END_VAR
```

Appends text to the current string and truncates at 255 characters.

```iecst
METHOD Prepend : I_Strb
VAR_INPUT sToAdd : Str; END_VAR
```

Prepends text to the current string and truncates at 255 characters.

```iecst
METHOD Inject : I_Strb
VAR_INPUT
    nPosition : INT;
    sToInject : Str;
END_VAR
```

Inserts text at a one-based position when the position is inside the current string.

```iecst
METHOD Remove : I_Strb
VAR_INPUT
    nLength : INT;
    nPosition : INT;
END_VAR
```

Removes up to `nLength` characters starting at a one-based position.

```iecst
METHOD Slice : I_Strb
VAR_INPUT
    nLength : INT;
    nPosition : INT;
END_VAR
VAR_OUTPUT
    sSlice : Strb;
END_VAR
```

Copies a substring into `sSlice` without modifying the original builder.

```iecst
METHOD Split : I_Strb
VAR_INPUT nPosition : INT; END_VAR
VAR_OUTPUT
    sLeft : Strb;
    sRight : Strb;
END_VAR
```

Splits the current string into left and right builders at a one-based position.

```iecst
METHOD FindFirstAfter : I_Strb
METHOD FindLastBefore : I_Strb
METHOD HasAfter : BOOL
METHOD HasBefore : BOOL
METHOD Get : Str
METHOD GetLength : INT
METHOD IsEmpty : BOOL
METHOD Length : I_Strb
METHOD Write : I_Strb
```

Searches or reads the builder state while preserving the chainable API where applicable.

### Example

```iecst
VAR
    sb: Strb;
    sOut: Str;
END_VAR

sb.Set('Axis')
  .Append('/')
  .Append('Length')
  .Write(sString => sOut);
```

## `PROGRAM Strf`

```iecst
PROGRAM Strf
```

```iecst
(*
Provides common string formatting helpers for Stage strings.
*)
```

```iecst
METHOD Fmt : Str
VAR_INPUT
    sFormat : Str;
    tcArg   : Tc2_Utilities.T_Arg;
END_VAR
```

Formats a string using `Tc2_Utilities.FB_FormatString` with one argument.

```iecst
METHOD Padding : Str
VAR_INPUT
    sValue        : Str;
    nLeftPadding  : USINT := 0;
    nRightPadding : USINT := 0;
    sFillChar     : Ch := ' ';
END_VAR
```

Pads a string on the left and/or right until it reaches the requested width.

```iecst
METHOD SimpleTime : Str
VAR_INPUT
    tValue   : TIME;
    sMinUnit : Str := 'MS';
    sMaxUnit : Str := 'S';
END_VAR
```

Formats a `TIME` value as day, hour, minute, second, and millisecond segments between the requested minimum and maximum units.

### Example

```iecst
sElapsed := Strf.SimpleTime(tValue := T#1H2M3S4MS, sMinUnit := 'MS', sMaxUnit := 'H');
sPadded := Strf.Padding(sValue := '7', nLeftPadding := 3, sFillChar := '0');
```
