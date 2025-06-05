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
# Function: `GetUnixTime`
### Description
Fetches the current system time in Unix timestamp format (100ns since January 1, 1970). 
### Signature

```
FUNCTION GetUnixTime : ULINT
VAR_INPUT
	nOffset: LINT := 0;
END_VAR
```

---
# Program: `Math`

### Description
Aggregate of various mathematical methods.

---
## Method: `Random`
### Description
Returns a random value in range 0.0 - 1.0. Uses different seed for each call.
### Signature:
```
METHOD Random : LREAL
```

---
## Method: `LowPassFilter`
### Description
Low pass filter.
### Signature:
```
METHOD LowPassFilter : LREAL
VAR_INPUT
	rX		: LREAL; // Input value
	rPrvY		: LREAL; // Previous value
	
	rCoefficient	: LREAL; // Weight coefficient
END_VAR
```

---
## Method: `Normalization`
### Description
Normalize value.
### Signature:
```
METHOD Normalization : LREAL
VAR_INPUT
	rX	: LREAL; // Input value.
	rMinX	: LREAL; // Min input value.
	rMaxX	: LREAL; // Max input value.
	rMinY	: LREAL := 0; // Min output value.
	rMaxY	: LREAL := 1; // Max output value.
END_VAR
```

---
## Method: `ExptDecay`
### Description
Time-compensated smoothing coefficient. Alpha = 1 - (1 - B)^dt
### Signature:
```
METHOD ExptDecay : LREAL
VAR_INPUT
    rBlendFactor : LREAL;   // In [0, 1] — how fast to blend toward input
    rDeltaTime   : LREAL := 0.01;   // In seconds
END_VAR
```

---
# Function: `GetCycleTime`
## Description
Get task cycle time in seconds.
## Signature:
```
METHOD GetCycleTime : LREAL
```
---
# Interface: `I_ArgQueue`
### Description
A circular queue implementation for managing `I_Arg`.

---
### Property: `Head`
**Description:** Returns the current head index of the queue, indicating the next position for insertion.  
**Signature:**
```
PROPERTY Head : UDINT  
```

---
### Property: `Tail`
**Description:** Returns the current tail index of the queue, indicating the next position for retrieval.  
**Signature:**
```
PROPERTY Tail : UDINT  
```

---
### Property: `List`
**Description:** Provides access to the underlying list structure that holds the queue's argument objects.  
**Signature:**
```
PROPERTY List : I_ArgList  
```

---

# Interface: `I_MutArgQueue`
### Description
A circular queue implementation for managing `I_Arg` with mutation capabilities.

---
### Method: `Clear`
**Description:** Clears the queue.
	**Signature**
```
METHOD Clear
```

---
### Method: `Pop`
**Description:** Retrieves and removes the next argument from the queue. Advances the tail pointer, ensuring cyclic operation within the queue's capacity.  
**Results:**
- **`Ok`** - Returns `I_Arg`.
- **`Err.NotFound`** - Returns null, queue empty.
-  Check `I_MutArgList.Get` for more results.

**Signature:**
```
METHOD Pop : Result  
VAR_INPUT  
    iOut : REFERENCE TO I_Arg;  
END_VAR  
```

---

### Method: `Push`
**Description:** Adds a new argument to the queue. Advances the head pointer while maintaining a cyclic structure. Returns an overflow error if the queue is full.  
**Results:**
- **`Ok`** - Successful insertion.
- **`Err.Ovf`** - The queue is full. 
-  Check `I_ArgList.Set` for more results.

**Signature:**
```
METHOD Push : Result  
VAR_INPUT  
    iIn : I_Arg;  
END_VAR  
```

---
# Function Block: `ArgQueue`
### Description
A circular queue implementation for managing `I_Arg`.

---
### Property: `Head`
**Description:** Returns the current head index of the queue, indicating the next position for insertion.  

**Signature:**
```
PROPERTY Head : UDINT  
```

---
### Property: `Tail`
**Description:** Returns the current tail index of the queue, indicating the next position for retrieval.  

**Signature:**
```
PROPERTY Tail : UDINT  
```

---
### Property: `List`
**Description:** Provides access to the underlying list structure that holds the queue's argument objects.  

**Signature:**
```
PROPERTY List : I_ArgList  
```

---
### Method: `Clear`
**Description:** Clears the queue.

**Signature**
```
METHOD Clear
```

---
### Method: `Pop`
**Description:** Retrieves and removes the next argument from the queue. Advances the tail pointer, ensuring cyclic operation within the queue's capacity.  
**Results:**
- **`Ok`** - Successfully retrieves and removes `I_Arg`.
- **`Err.NotFound`** - Returns null, queue empty.
-  Check `I_MutArgList.Get` for more results.

**Signature:**
```
METHOD Pop : Result  
VAR_INPUT  
    iOut : REFERENCE TO I_Arg;  
END_VAR  
```

---
### Method: `Push`
**Description:** Adds a new argument to the queue. Advances the head pointer while maintaining a cyclic structure. Returns an overflow error if the queue is full.  
**Results:**
- **`Ok`** - Successfully adds `I_Arg` to the queue.
- **`Err.Ovf`** - The queue is full, insertion failed. 
-  Check `I_ArgList.Set` for more results.

**Signature:**
```
METHOD Push : Result  
VAR_INPUT  
    iIn : I_Arg;  
END_VAR   
```

---
# Function Block: `ArgList`
### Description
A list implementation for managing `I_Arg`.

---
### Method: `Set`
**Description:** Adds, updates, or removes an argument in the list at the specified index.  
**Results:**
- **`Ok`** - Successfully adds, modifies, or removes an entry.
- **`Err.Idx`** - Index is out of bounds.  

**Signature:**
```
METHOD Append : Result  
VAR_INPUT
    nIndex : UDINT;  
    iIn   : I_Arg;  
END_VAR  
```

---

### Method: `Get`
**Description:** Retrieves the `I_Arg` at the specified index.  
**Results:**
- **`Ok`** - Successfully retrieves the `I_Arg`.
- `Err.Idx` - The specified index is out of bounds.
- `Err.InvRef` - Invalid output reference.
- `Err.Idx` - `iOut` = 0.

**Signature:**
```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;  
	iOut   : REFERENCE TO I_Arg;
END_VAR  
```

---
### Property: `Cap`
**Description:** Provides the maximum capacity of the list.  
**Signature:**
```
PROPERTY Cap : UDINT  
```

---
# Interface: `I_ArgList`
### Description
A list implementation for managing `I_Arg`.

---
### Method: `Get`
**Description:** Retrieves the `I_Arg` at the specified index.  
**Results:**
- **`Ok`** - Successfully retrieves the `I_Arg`.
- `Err.Idx` - The specified index is out of bounds.
- `Err.InvRef` - Invalid output reference.
- `Err.Idx` - `iOut` = 0.
- 
**Signature:**
```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;  
	iOut   : REFERENCE TO I_Arg;
END_VAR  
```

---
### Property: `Cap`
**Description:** Provides the maximum capacity of the list.  
**Signature:**
```
PROPERTY Cap : UDINT  
```

---
# Interface: `I_MutArgList`
### Description
A list implementation for managing `I_Arg`.

---
### Method: `Set`
**Description:** Adds, updates, or removes an argument in the list at the specified index.  
**Results:**
- **`Ok`** - Successfully adds, modifies, or removes an entry.
- **`Err.Idx`** - Index is out of bounds.  
    **Signature:**
```
METHOD Append : Result  
VAR_INPUT
    nIndex : UDINT;  
    iIn   : I_Arg;  
END_VAR  
```

---
# Interface: `I_CompList`
### Description
A list implementation for managing `I_Component`.

---
### Method: `Set`
**Description:** Adds, updates, or removes an argument in the list at the specified index.  
**Results:**
- **`Ok`** - Successfully adds, modifies, or removes an entry.
- **`Err.Idx`** - Index is out of bounds.  

**Signature:**
```
METHOD Append : Result  
VAR_INPUT
    nIndex : UDINT;  
    iIn   : I_Component;  
END_VAR  
```

---
### Method: `Get`
**Description:** Retrieves the `I_Component` at the specified index.  
**Results:**
- **`Ok`** - Successfully retrieves the `I_Component`.
- `Err.Idx` - The specified index is out of bounds.
- `Err.InvRef` - Invalid output reference.
- `Err.Idx` - `iOut` = 0.

**Signature:**
```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;  
	iOut   : REFERENCE TO I_Component;
END_VAR  
```

---
### Property: `Cap`
**Description:** Provides the maximum capacity of the list.  
**Signature:**
```
PROPERTY Cap : UDINT  
```

---
# Function Block: `CompList`
### Description
A list implementation for managing `I_Component`.

---
### Method: `Set`
**Description:** Adds, updates, or removes an argument in the list at the specified index.  
**Results:**
- **`Ok`** - Successfully adds, modifies, or removes an entry.
- **`Err.Idx`** - Index is out of bounds.  

**Signature:**
```
METHOD Set : Result
VAR_INPUT
	iIn	: I_Component;
	nIndex  : UDINT;
END_VAR 
```

---

### Method: `Get`
**Description:** Retrieves the `I_Component` at the specified index.  
**Results:**
- **`Ok`** - Successfully retrieves the `I_Component`.
- `Err.Idx` - The specified index is out of bounds.
- `Err.InvRef` - Invalid output reference.
- `Err.Idx` - `iOut` = 0.

**Signature:**
```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;  
	iOut   : REFERENCE TO I_Component;
END_VAR  
```

---
# Interface: `I_CompSet`
### Description
A list simple set implementation for managing `I_Component`.

---
### Method: `Appends`
**Description:** Adds a component to the end of the set.  
**Results:**
- **`Ok`** - Successfully added to the set.
- **`Err.Ovf`** - Set overflow.  
- **`Err.Itf0`** - Interface argument is 0.

**Signature:**
```
METHOD Append : Result
VAR_INPUT
	iComp: I_Component;
END_VAR 
```

---
### Method: `Get`
**Description:** Retrieves the `I_Component` at the specified index.  
**Results:**
- **`Ok`** - Successfully retrieves the `I_Component`.
- `Err.Idx` - The specified index is out of bounds.
- `Err.InvRef` - Invalid output reference.

**Signature:**
```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;  
	iOut   : REFERENCE TO I_Component;
END_VAR  
```

---
### Property: `Cap`
**Description:** Provides the maximum capacity of the list.  
**Signature:**
```
PROPERTY Cap : UDINT  
```

---
### Property: `Cap`
**Description:** Provides the maximum capacity of the list.  
**Signature:**
```
PROPERTY Cap : UDINT  
```

---
# Interface: `CompSet`
### Description
A list simple set implementation for managing `I_Component`.

---
### Method: `Appends`
**Description:** Adds a component to the end of the set.  
**Results:**
- **`Ok`** - Successfully added to the set.
- **`Err.Ovf`** - Set overflow.  
- **`Err.Itf0`** - Interface argument is 0.

**Signature:**
```
METHOD Append : Result
VAR_INPUT
	iComp: I_Component;
END_VAR 
```

---
### Method: `Get`
**Description:** Retrieves the `I_Component` at the specified index.  
**Results:**
- **`Ok`** - Successfully retrieves the `I_Component`.
- `Err.Idx` - The specified index is out of bounds.
- `Err.InvRef` - Invalid output reference.

**Signature:**
```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;  
	iOut   : REFERENCE TO I_Component;
END_VAR  
```

---
### Property: `Cap`
**Description:** Provides the maximum capacity of the list.  
**Signature:**
```
PROPERTY Cap : UDINT  
```

---
### Property: `Cap`
**Description:** Provides the maximum capacity of the list.  
**Signature:**
```
PROPERTY Cap : UDINT  
```

---