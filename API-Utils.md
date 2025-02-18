# Data Type: `Color`

### Description

Represents a color as a 32-bit value.  
**Signature:**

```
TYPE Color : DWORD; END_TYPE
```

---
# Interface: `I_RgbColor`
### Description
Provides methods and properties for working with RGBA color values.

---
### Property: `Alpha`
**Description:** Represents the alpha (transparency) value.  
**Signature:**
```
PROPERTY Alpha : BYTE
```

---
### Property: `Blue`
**Description:** Represents the blue channel value.  
**Signature:**
```
PROPERTY Blue : BYTE
```

---
### Property: `Green`
**Description:** Represents the green channel value.  
**Signature:**
```
PROPERTY Green : BYTE
```

---
### Property: `Red`
**Description:** Represents the red channel value.  
**Signature:**
```
PROPERTY Red : BYTE
```

---
### Property: `Raw`
**Description:** Represents the color as a 32-bit packed value (ABGR format).  
**Signature:**
```
PROPERTY Raw : Color
```

---
### Method: `Clone`
**Description:** Copies RGBA values from another `I_RgbColor` instance.  
**Signature:**
```
METHOD Clone
VAR_INPUT
    iColor : I_RgbColor;
END_VAR
```

---
### Method: `Set`
**Description:** Sets the RGBA values.  
**Signature:**
```
METHOD Set
VAR_INPUT
    nRed   : BYTE;
    nGreen : BYTE;
    nBlue  : BYTE;
    nAlpha : BYTE;
END_VAR
```

---
# Function Block: `RgbColor`

### Description
Implements the `I_RgbColor` interface for manipulating RGBA color values.

---
### Property: `Alpha`
**Description:** Corresponds to the alpha (transparency) channel.  
**Signature:**
```
PROPERTY Alpha : BYTE
```

---
### Property: `Blue`
**Description:** Corresponds to the blue channel.  
**Signature:**
```
PROPERTY Blue : BYTE
```

---
### Property: `Green`
**Description:** Corresponds to the green channel.  
**Signature:**
```
PROPERTY Green : BYTE
```

---
### Property: `Red`
**Description:** Corresponds to the red channel.  
**Signature:**
```
PROPERTY Red : BYTE
```

---
### Property: `Raw`
**Description:** Represents the color as a packed 32-bit ABGR value.  
**Signature:**
```
PROPERTY Raw : Color
```

---
### Method: `Clone`
**Description:** Copies the RGBA values from another `I_RgbColor` instance.  
**Signature:**
```
METHOD Clone
VAR_INPUT
    iColor : I_RgbColor;
END_VAR
```

---
### Method: `Set`
**Description:** Sets the RGBA values.  
**Signature:**
```
METHOD Set
VAR_INPUT
    nRed   : BYTE;
    nGreen : BYTE;
    nBlue  : BYTE;
    nAlpha : BYTE;
END_VAR
```

---
### Method: `FB_init`
**Description:** Initializes the function block with RGBA values.  
**Signature:**
```
METHOD FB_init : BOOL
VAR_INPUT
    nRed         : BYTE;
    nGreen       : BYTE;
    nBlue        : BYTE;
    nAlpha       : BYTE;
END_VAR
```

---
# Function: `Random`

## Description
Returns a random value in range 0.0 - 1.0. Uses different seed for each call.
## Signature:

```
FUNCTION GetUnixTime : LREAL
```

---
# Function: `GetUnixTime`
### Description
Fetches the current system time in Unix timestamp format (microseconds since January 1, 1970).
### Signature

```
FUNCTION GetUnixTime : ULINT
```

---
