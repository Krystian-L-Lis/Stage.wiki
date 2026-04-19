# Colors

## Copy-Paste Comments

Full snippet set: [Comment Snippets - Colors](../comment-snippets.md#colors).

```iecst
// Packed ARGB color value.
TYPE Argb : DWORD; END_TYPE

// Packs color components into ARGB.
FUNCTION GenArgb : Argb
VAR_INPUT
    nRed: USINT; // Red channel.
    nGreen: USINT; // Green channel.
    nBlue: USINT; // Blue channel.
    nAlpha: USINT; // Alpha channel.
END_VAR

// ARGB component builder.
FUNCTION_BLOCK Argbb
```

## `TYPE Argb`

```iecst
TYPE Argb : DWORD; END_TYPE
```

```iecst
(*
Aliases DWORD for ARGB color values encoded as alpha, red, green, and blue components.
*)
```

## `FUNCTION GenArgb`

```iecst
FUNCTION GenArgb : Argb
VAR_INPUT
    nRed   : USINT;
    nGreen : USINT;
    nBlue  : USINT;
    nAlpha : USINT;
END_VAR
```

```iecst
(*
Combines separate red, green, blue, and alpha components into one ARGB DWORD value.
*)
```

## `FUNCTION_BLOCK Argbb`

```iecst
FUNCTION_BLOCK Argbb
```

```iecst
(*
Stores ARGB color components and converts between individual bytes and the packed ARGB DWORD representation.
*)
```

### Properties

```iecst
PROPERTY Red : BYTE
PROPERTY Green : BYTE
PROPERTY Blue : BYTE
PROPERTY Alpha : BYTE
PROPERTY Raw : Argb
```

`Raw` packs or unpacks the current ARGB value. The component properties read or write individual channels.

### Methods

```iecst
METHOD Set
VAR_INPUT
    nRed   : USINT;
    nGreen : USINT;
    nBlue  : USINT;
    nAlpha : USINT;
END_VAR
```

Sets all four ARGB components at once.

## Example

```iecst
VAR
    Color: Argbb;
    nRaw: Argb;
END_VAR

Color.Set(nRed := 255, nGreen := 32, nBlue := 16, nAlpha := 255);
nRaw := Color.Raw;
```

```iecst
nColor := GenArgb(nRed := 255, nGreen := 64, nBlue := 0, nAlpha := 255);
```
