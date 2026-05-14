# Paths

## `INTERFACE I_Path`

```iecst
// Path identifier interface.
INTERFACE I_Path
```

## `FUNCTION_BLOCK Path`

```iecst
// Builds a slash-delimited path from the TwinCAT instance path.
FUNCTION_BLOCK Path IMPLEMENTS I_Path
```

`Path` uses reflection and the instance path to build a normalized path.

Properties:

- `Get` - full generated path including options.
- `Name` - generated path without options.
- `Option` - optional query-style path segment.
- `Length` - full path length including options.

Methods:

- `Has(sSegment) : BOOL` - returns `TRUE` when the path contains the segment.

```iecst
Id.Option := 'unit=mm&role=feedback';

IF Id.Has('Axis') THEN
    // The generated path contains an Axis segment.
END_IF
```

