# Function Block: `Iter`
### Description
Provides iteration functionality over `UDINT` values. Requires an initialization value.

---
### Method: `FB_Init`
**Description:** Initializes the function block with a specified iteration value.
**Signature:**
```
METHOD FB_Init : BOOL  
VAR_INPUT  
    bInitRetains : BOOL;  
    bInCopyCode  : BOOL;  
    nInit        : UDINT;  
END_VAR  
```

---
### Method: `Get`
**Description:** Returns the current iteration value.
**Signature:**
```
METHOD Get : UDINT  
VAR_INPUT  
END_VAR  
```

---
### Method: `Next`
**Description:** Increments the iteration value unless it's the first loop. On the first loop, returns the initial value without incrementing.
**Signature:**
```
METHOD Next : UDINT  
VAR_INPUT  
END_VAR  
```

---
### Method: `Peek`
**Description:** Returns the next iteration value without modifying the current state.
**Signature:**
```
METHOD Peek : UDINT  
VAR_INPUT  
END_VAR  
```

---
### Method: `PeekBack`
**Description:** Returns the previous iteration value without modifying the current state.
**Signature:**

```
METHOD PeekBack : UDINT  
VAR_INPUT  
END_VAR  
```

---
### Method: `Prev`
**Description:** Decrements the iteration value unless it's the first loop. On the first loop, returns the initial value without decrementing.
**Signature:**
```
METHOD Prev : UDINT  
VAR_INPUT  
END_VAR  
```

---
### Method: `Set`
**Description:** Sets the iteration to a new value and resets the first loop flag.
**Signature:**
```
METHOD Set : UDINT  
VAR_INPUT  
    nNewValue : UDINT;  
END_VAR  
```

---
# Data Type: `Result`
### Description
Alias for `INT` values.
- **`Result >= 1`** - Ok/Success
- **`Result = 0`** - None
- **`Result <= -1`** - Error
**Signature:**
```
TYPE Result : INT; END_TYPE  
```

---
# `Err` Constants

### **`Itf0`**
**Value:** `-2`  
Null Interface.
### **`Str0`**
**Value:** `-3`  
Empty String.
### **`ItfEq`**
**Value:** `-4`  
Interfaces are equal.
### **`NoMatch`**
**Value:** `-5`  
No match.
### **`Ptr0`**
**Value:** `-6`  
Null Pointer.
### **`InvRef`**
**Value:** `-7`  
Invalid reference.
### **`Ovf`**
**Value:** `-8`  
Overflow/Out of bounds.
### **`Udf`**
**Value:** `-9`  
Undefined.
### **`Idx`**
**Value:** `-10`  
Index error.
### **`TcLib`**
**Value:** `-11`  
Error caused by TwinCAT libraries.
### **`InfLoop`**
**Value:** `-12`  
Potential infinity loop.
### **`IncArg`**
**Value:** `-13`  
Incorrect input argument.
### **`Init`**
**Value:** `-14`  
Initialization error.
### **`NotFound`**
**Value:** `-15`  
Item not found.
### **`InvItf`** 
**Value:** `-16`  
Invalid interface. 

---
# Generic Result Constants
### **`None`**
**Value:** `0`  
No result.
### **`Ok`**
**Value:** `1`  
Generic Ok.
### **`Error`**
**Value:** `-1`  
Generic Error.

---
# Function: `ResultToStr`
### Description
Converts a `Result` value to its corresponding string representation.
### Signature
```
FUNCTION ResultToStr : Str  
VAR_INPUT  
    nResult : Result;  // Result variable to convert to a string  
END_VAR  
```

---
# Function: `IsErr`
### Description
Returns `TRUE` for any error (`Result < 0`). Optionally carries the value over to `nOut` for further processing.
### Signature

```
FUNCTION IsErr : BOOL  
VAR_INPUT  
    nIn : Result;  // Result variable to check for an error  
END_VAR  
VAR_OUTPUT  
    nOut : Result;  // Carries the input value for further use  
END_VAR  
```

---
# Function: `IsEnd`
### Description
Returns `TRUE` for `Err.End` error (`Result = Err.End`). Optionally carries the value over to `nOut` for further processing.
### Signature

```
FUNCTION IsErr : BOOL  
VAR_INPUT  
    nIn : Result;  // Result variable to check for an error  
END_VAR  
VAR_OUTPUT  
    nOut : Result;  // Carries the input value for further use  
END_VAR  
```

---
# Function: `IsFail`
### Description
Returns `TRUE` for NOT Ok values (`Result =< 0`). Optionally carries the value over to `nOut` for further processing.
### Signature

```
FUNCTION IsFail : BOOL  
VAR_INPUT  
    nIn : Result;  // Result variable to check for an error  
END_VAR  
VAR_OUTPUT  
    nOut : Result;  // Carries the input value for further use  
END_VAR  
```

---
# Function: `IsNone`
### Description
Returns `TRUE` if the `Result` value is `None (0)`. Optionally carries the value over to `nOut` for further processing.
### Signature

```
FUNCTION IsNone : BOOL  
VAR_INPUT  
    nIn : Result;  // Result variable to check for None  
END_VAR  
VAR_OUTPUT  
    nOut : Result;  // Carries the input value for further use  
END_VAR  
```

---
# Function: `IsOk`
### Description
Returns `TRUE` for a successful (`Ok`) result (`Result > 0`). Optionally carries the value over to `nOut` for further processing.
### Signature

```
FUNCTION IsOk : BOOL  
VAR_INPUT  
    nIn : Result;  // Result variable to check for success  
END_VAR  
VAR_OUTPUT  
    nOut : Result;  // Carries the input value for further use  
END_VAR  
```

---
# Function: `IsSome`
### Description

Returns `TRUE` for any value other than `None (0)`. Optionally carries the value over to `nOut` for further processing.
### Signature

```
FUNCTION IsSome : BOOL  
VAR_INPUT  
    nIn : Result;  // Result variable to check for any non-None value  
END_VAR  
VAR_OUTPUT  
    nOut : Result;  // Carries the input value for further use  
END_VAR  
```

---

