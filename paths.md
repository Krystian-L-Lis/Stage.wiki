# Paths

## Copy-Paste Comments

Full snippet set: [Comment Snippets - Paths](../comment-snippets.md#paths).

```iecst
// Path identifier interface.
INTERFACE I_Path

// Builds a slash-delimited path from the TwinCAT instance path.
FUNCTION_BLOCK Path IMPLEMENTS I_Path

// TRUE when the path contains sSegment.
METHOD Has : BOOL
VAR_INPUT
    sSegment: Str; // Segment to find.
END_VAR

// Optional query-style path segment.
PROPERTY Option : Str
```

## `INTERFACE I_Path`

```iecst
INTERFACE I_Path
PROPERTY Get : Str
PROPERTY Name : Str
PROPERTY Option : Str
PROPERTY Length : USINT
METHOD Has : BOOL
```

```iecst
(*
Exposes a generated path identifier with full path, name-only path, optional query segments, length, and segment lookup.
*)
```

Use `I_Path` when consumers should read or update a path without depending on the concrete `Path` function block.

## `FUNCTION_BLOCK Path`

```iecst
{attribute 'reflection'}
FUNCTION_BLOCK Path IMPLEMENTS I_Path
```

```iecst
(*
Builds a stable slash-delimited identifier from the instance path and supports optional query-style segments.
*)
```

`Path` uses TwinCAT reflection and the instance path to build a normalized path. It removes the solution and project prefixes, converts dots and array indexes into slash-delimited segments, and can append option text.

## Properties

```iecst
PROPERTY Get : Str
PROPERTY Name : Str
PROPERTY Option : Str
PROPERTY Length : USINT
```

`Get` returns the full path. `Name` returns the generated path without option text. `Option` reads or writes optional segments. `Length` returns the full path length including options.

## Methods

```iecst
METHOD Has : BOOL
VAR_INPUT
    sSegment: Str;
END_VAR
```

Returns `TRUE` when the path contains a segment matching `sSegment`.

## Example

```iecst
VAR
    Id: Path;
    sName: Str;
END_VAR

Id.Option := 'unit=mm&role=feedback';
sName := Id.Get;

IF Id.Has('Axis') THEN
    // The generated path contains an Axis segment.
END_IF
```
