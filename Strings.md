# Strings

## Aliases

```iecst
// Common 255-character string alias.
TYPE Str : STRING(255); END_TYPE

// Single-character string alias.
TYPE Ch : STRING(1); END_TYPE
```

## `FUNCTION_BLOCK Strb`

```iecst
// Chainable 255-character string builder.
FUNCTION_BLOCK FINAL Strb IMPLEMENTS I_Strb
```

Methods:

- `Set(sValue) : I_Strb` - replaces current text.
- `Get() : Str` - returns current text.
- `Append(sToAdd) : I_Strb` - appends text and truncates at 255 chars.
- `Prepend(sToAdd) : I_Strb` - prepends text and truncates at 255 chars.
- `Inject(nPosition, sToInject) : I_Strb` - inserts text; no change when position is invalid.
- `Remove(nLength, nPosition) : I_Strb` - removes text; no change when position or length is invalid.
- `Slice(nLength, nPosition, sSlice => ...) : I_Strb` - copies a substring into another builder.
- `Split(nPosition, sLeft => ..., sRight => ...) : I_Strb` - splits text into left and right builders.
- `FindFirstAfter(sToFind, nPosition, nStart => ..., nEnd => ...) : I_Strb` - finds first match after position.
- `FindLastBefore(sToFind, nPosition, nStart => ..., nEnd => ...) : I_Strb` - finds last match before position.
- `HasAfter(sToFind, nPosition, nStart => ..., nEnd => ...) : BOOL` - returns `TRUE` when text is found after position.
- `HasBefore(sToFind, nPosition, nStart => ..., nEnd => ...) : BOOL` - returns `TRUE` when text is found before position.
- `IsEmpty() : BOOL` - returns `TRUE` when current length is `0`.
- `GetLength() : INT` - returns current length.
- `Length(nLen => ...) : I_Strb` - outputs current length and returns the builder.
- `Write(sOut => ...) : I_Strb` - outputs current text and returns the builder.

```iecst
sb.Set('Axis').Append('/').Append('Length').Write(sString => sOut);
```

## `PROGRAM Strf`

```iecst
// String formatting helper namespace.
PROGRAM Strf
```

Methods:

- `Fmt` - formats with one `Tc2_Utilities.T_Arg`.
- `Padding` - pads text and returns the padded value.
- `SimpleTime` - formats `TIME`; returns empty string on invalid unit range.

