# Function: `IArgToITag`
### Description
Casts `I_Arg` to `I_Tag`.
### Results
- **`Ok`** - Successful cast.
- **`Err.Itf0`** - Null interface.
- **`Err.NoMatch`** - No matching interface.
### Signature
```
FUNCTION IArgToITag : Result  
VAR_INPUT  
    iSource : I_Arg;  
END_VAR  
VAR_OUTPUT  
    iDest   : I_Tag;  
END_VAR  
```

---
# Function: `ICompToITag`
### Description
Casts `I_Component` to `I_Tag`.
### Results
- **`Ok`** - Successful cast.
- **`Err.Itf0`** - Null interface.
- **`Err.NoMatch`** - No matching interface.
### Signature
```
FUNCTION ICompToITag : Result  
VAR_INPUT  
    iSource : I_Component;  
END_VAR  
VAR_OUTPUT  
    iDest   : I_Tag;  
END_VAR  
```

---
# Function: `ICompToITagged`
### Description
Casts `I_Component` to `I_Tagged`.
### Results

- **`Ok`** - Successful cast.
- **`Err.Itf0`** - Null interface.
- **`Err.NoMatch`** - No matching interface.
### Signature
```
FUNCTION ICompToITagged : Result  
VAR_INPUT  
    iSource : I_Component;  
END_VAR  
VAR_OUTPUT  
    iDest   : I_Tagged;  
END_VAR  
```

---
# Function: `GetTag`
### Description
Searches an `I_Entity` for an `I_Tag` component matching the provided ID pattern.
### Results
- **`Ok`** - Returns `I_Tag`.
- **`None`** - No match found, returns null.
- **`Err.Itf0`** - Null interface.
### Signature
```
FUNCTION GetTag : Result  
VAR_INPUT  
    iEntity    : I_Entity;  
    sIdPattern : Str;  
END_VAR  
VAR_OUTPUT  
    iTag       : I_Tag;  
END_VAR  
```

---
# Function: `GetTagOpt`
### Description
Searches an `I_Entity` for an `I_Tag` component with the specified `Option` value.
### Results
- **`Ok`** - Returns `I_Tag`.
- **`None`** - No match found, returns null.
- **`Err.Itf0`** - Null interface.
### Signature
```
FUNCTION GetTagOpt : Result  
VAR_INPUT  
    iEntity : I_Entity;  
    sOption : Str;  
END_VAR  
VAR_OUTPUT  
    iTag    : I_Tag;  
END_VAR  
```

---
# Interface: `I_Tag`
### Description
An identifier that uses reflection to generate a unique symbol path, simplifying the path by removing project, PLC, and tag segments. Can be cast to `I_Arg` and `I_Component`.
### Property: `Id`
**Description:** Read address path without the `Option` segment.  
**Signature:**
```
PROPERTY Id : Str  
```
### Property: `Option`
**Description:** Modify or read the optional segment.  
**Signature:**
```
PROPERTY Option : Str  
```

---
# Interface: `I_Tagged`
### Description
A component that contains a readable `I_Tag`. Can be cast to `I_Component`.
### Property: `Tag`
**Description:** Returns the `I_Tag` associated with the component.  
**Signature:**
```
PROPERTY Tag : I_Tag  
```

---

# Function Block: `Tag`
### Description
An identifier that uses reflection to generate a unique symbol path. It simplifies the path by removing project, PLC, and tag segments.  
**Example:**
- Reflection: `proj.plc.MAIN.functionBlock[5]._tag`
- Path: `MAIN.functionBlock.5`

---
### Property: `Id`
**Description:** Read address path without the optional segment.  
**Signature:**
```
PROPERTY Id : Str  
```

---
### Property: `Option`
**Description:** Modify or read the optional segment.  
**Signature:**
```
PROPERTY Option : Str  
```

---
### Property: `Self`
**Description:** Return interface pointer to `THIS^`.  
**Signature:**
```
PROPERTY Self : I_Tag  
```

---
### Method: `FB_init`
**Description:** Initializes the function block and processes the identifier to simplify the path.  
**Signature:**
```
METHOD FB_init : BOOL  
VAR_INPUT  
    bInitRetains : BOOL;  
    bInCopyCode  : BOOL;  
    sOptionInit  : Str;  
END_VAR  
```

---
# Function Block: `TagCmp`
### Description
A tool for performing `CASE OF`-like evaluations on `I_Tag`. It enables sequential evaluation of conditions and stops when `IsTrue`, `IsFalse`, or `IsErr` methods are invoked. Supports method chaining.

---
### Method: `AndHasOption`
**Description:** Updates its internal state based on the base tag's status and specified option.  
**Signature:**
```
METHOD AndHasOption : I_TagCmp  
VAR_INPUT  
    sOption : Str;  
END_VAR  
```

---
### Method: `AndIf`
**Description:** Updates its internal state based on the base tag's status and an external condition.  
**Signature:**
```
METHOD AndIf : I_TagCmp  
VAR_INPUT  
    bCondition : BOOL;  
END_VAR  
```

---
### Method: `HasOption`
**Description:** Updates its internal state if the base tag has the specified option.  
**Signature:**
```
METHOD HasOption : I_TagCmp  
VAR_INPUT  
    sOption : Str;  
END_VAR  
```

---
### Method: `IsErr`
**Description:** Returns `TRUE` if any evaluated conditions resulted in an error. Halts further evaluations by locking the current state.  
**Signature:**
```
METHOD IsErr : BOOL  
```

---
### Method: `IsFalse`
**Description:** Returns `TRUE` if all evaluated conditions resulted in `FALSE`. Halts further evaluations by locking the current state.  
**Signature:**

```
METHOD IsFalse : BOOL  
```

---
### Method: `IsTrue`
**Description:** Returns `TRUE` if any evaluated condition resulted in `TRUE`. Halts further evaluations by locking the current state.  
**Signature:**

```
METHOD IsTrue : BOOL  
```

---
### Method: `Match`
**Description:** Updates its internal state if the base tag matches the external tag.  
**Signature:**
```
METHOD Match : I_TagCmp  
VAR_INPUT  
    iOther : I_Tag;  
END_VAR  
```

---
### Method: `MatchId`
**Description:** Updates its internal state if the base tag ID matches the provided string from right to left.  
**Signature:**
```
METHOD MatchId : I_TagCmp  
VAR_INPUT  
    sIdToMatch : Str;  
END_VAR  
```

---
### Method: `MatchWcdId`
**Description:** Updates its internal state if the base tag ID matches the provided string pattern. Supports wildcards.  
**Signature:**
```
METHOD MatchWcdId : I_TagCmp  
VAR_INPUT  
    sPattern : Str;  
END_VAR  
```

---
### Method: `OrIf`
**Description:** Updates its internal state based on the base tag's status or an external condition.  
**Signature:**
```
METHOD OrIf : I_TagCmp  
VAR_INPUT  
    bCondition : BOOL;  
END_VAR  
```

---
### Method: `Set`
**Description:** Sets a new base tag for comparison and resets the result and lock states. Fails if `iBaseTag` is `0`.  
**Signature:**
```
METHOD Set : I_TagCmp  
VAR_INPUT  
    iBaseTag : I_Tag;  
END_VAR  
```

---
### Method: `XorIf`
**Description:** Updates its internal state based on the base tag's status and an external condition.  
**Signature:**
```
METHOD XorIf : I_TagCmp  
VAR_INPUT  
    bCondition : BOOL;  
END_VAR  
```

---
# Function Block: `TagProxy`
### Description

Assigns an interface pointer to an interface variable upon `FB_Init`.

---
### Method: `FB_Init`
**Description:** Initializes the function block and assigns the provided interface pointer to the reference variable.  
**Signature:**
```
METHOD FB_Init : BOOL  
VAR_INPUT  
    bInitRetains : BOOL;  // TRUE: retain variables are initialized (reset warm/cold)  
    bInCopyCode  : BOOL;  // TRUE: instance will be copied to the copy code afterward (online change)  
    iTag         : I_Tag;  
    refTag       : REFERENCE TO I_Tag;  
END_VAR  
```

---