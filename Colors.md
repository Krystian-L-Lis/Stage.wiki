# Colors

## `TYPE Argb`

```iecst
// Packed ARGB color value.
TYPE Argb : DWORD; END_TYPE
```

## `FUNCTION GenArgb`

```iecst
// Packs color components into ARGB.
FUNCTION GenArgb : Argb
VAR_INPUT
    nRed: USINT; // Red channel.
    nGreen: USINT; // Green channel.
    nBlue: USINT; // Blue channel.
    nAlpha: USINT; // Alpha channel.
END_VAR
```

## `FUNCTION_BLOCK Argbb`

```iecst
// ARGB component builder.
FUNCTION_BLOCK Argbb
```

Properties:

- `Raw : Argb` - packed ARGB value.
- `Red : BYTE` - red channel.
- `Green : BYTE` - green channel.
- `Blue : BYTE` - blue channel.
- `Alpha : BYTE` - alpha channel.

Methods:

- `Set(nRed, nGreen, nBlue, nAlpha)` - sets all color channels.

Example:

```iecst
Color.Set(nRed := 255, nGreen := 32, nBlue := 16, nAlpha := 255);
nRaw := Color.Raw;
```

