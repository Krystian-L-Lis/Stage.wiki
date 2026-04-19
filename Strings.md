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

Common methods:

- `Set` - replaces current text.
- `Append` - appends text and truncates at 255 chars.
- `Prepend` - prepends text and truncates at 255 chars.
- `FindFirstAfter` - outputs match positions or zero positions when not found.
- `Write` - outputs current text and returns the builder.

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

