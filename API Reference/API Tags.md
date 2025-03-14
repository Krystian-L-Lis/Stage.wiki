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
	iIn		: I_Arg;
	iOut	: REFERENCE TO I_Tag;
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
	iIn		: I_Component;
	iOut	: REFERENCE TO I_Tag;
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
	iIn		: I_Component;
	iOut	: REFERENCE TO I_Tagged;
END_VAR  
```

---
# Function: `GetTag`
### Description
Searches an `I_Entity` for an `I_Tag` component matching the provided ID pattern.
### Results
- **`Ok`** - Returns `I_Tag`.
- **`Err.NotFound`** - Returns `null`.
- **`Err.InvRef`** - Returns null.
- **`Err.Itf0`** - Returns `null`, incorrect interface.
### Signature
```
FUNCTION GetTag : Result  
VAR_INPUT  
    iEntity    : I_Entity;  
    sIdPattern : Str;  
	iOut	   : REFERENCE TO I_Tag;
END_VAR  
```

---
# Function: `GetTagOption`
### Description
Searches an `I_Entity` for an `I_Tag` component with the specified `Option` value.
### Results
- **`Ok`** - Returns `I_Tag`.
- **`Err.NotFound`** - Returns `null`.
- **`Err.InvRef`** - Returns null.
- **`Err.Itf0`** - Returns `null`, incorrect interface.
### Signature
```
FUNCTION GetTagOpt : Result  
VAR_INPUT  
    iEntity : I_Entity;  
    sOption : Str;  
	iOut	: REFERENCE TO I_Tag;
END_VAR  
```

---
# Function: `HasTag`
### Description
Searches an `I_Entity` for an `I_Tag` component matching the provided ID pattern.
### Results
- **`Ok`** - `I_Tag` found.
- **`Err.NotFound`** - Returns `null`.
- **`Err.Itf0`** - Returns `null`, incorrect interface.
### Signature
```
FUNCTION GetTag : Result  
VAR_INPUT  
    iEntity    : I_Entity;  
    sIdPattern : Str;  
	iOut	   : REFERENCE TO I_Tag;
END_VAR  
```

---
# Function: `HasTagOption`
### Description
Searches an `I_Entity` for an `I_Tag` component with the specified `Option` value.
### Results
- **`Ok`** -  `I_Tag` found.
- **`Err.NotFound`** - Returns `null`.
- **`Err.Itf0`** - Returns `null`, incorrect interface.
### Signature
```
FUNCTION GetTagOpt : Result  
VAR_INPUT  
    iEntity : I_Entity;  
    sOption : Str;  
	iOut	: REFERENCE TO I_Tag;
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
An identifier that uses reflection to generate a unique symbol path. It simplifies the path by removing project, PLC, and tag segments.  `BaseTag` is not a component, whereas `Tag` is a component. This allows `BaseTag` to be used to describe other components and `Tag` to be used to describe entities.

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
### Property: `Proxy`
**Description:** Allows initializing an external interface variable with an interface pointer to this instance within declaration block.

**Signature:**
```
PROPERTY Proxy : REFERENCE TO I_Tag 
```


**Example:**
```
iTag: I_Tag;
tag: Tag := (Proxy := iTag);
// Result: iTag <> 0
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
# Function Block: `TagPath`
### Description
Manages symbolic paths, supporting segment-based navigation, validation, and modification.  
**Example path:** `MAIN.functionBlock.5.bBool`

---
### Method: `AddNext`
**Description:** Adds a new segment to the path after the current segment.
**Results:**

- **`Ok`** - Segment added successfully.
- **`None`** - Invalid segment or operation.
**Signature:**
```
METHOD AddNext : Result  
VAR_INPUT  
    sToAdd : Str;  // Segment to add  
END_VAR  
```

---
### Method: `AddPrev`
**Description:** Adds a new segment to the path before the current segment.
**Results:**
- **`Ok`** - Segment added successfully.
- **`None`** - Invalid segment or operation.
**Signature:**

```
METHOD AddPrev : Result  
VAR_INPUT  
    sToAdd : Str;  // Segment to add  
END_VAR  
```

---
### Method: `Get`
**Description:** Retrieves the current segment from the path.
**Results:**
- **`Ok`** - Segment retrieved successfully.
- **`None`** - No segment found.
**Signature:**
```
METHOD Get : Result  
VAR_OUTPUT  
    sSeg : Str;  // Current segment  
END_VAR  
```

---
### Method: `Next`
**Description:** Moves to the next segment in the path and retrieves it.
**Results:**
- **`Ok`** - Next segment retrieved successfully.
- **`None`** - No next segment exists.
**Signature:**
```
METHOD Next : Result  
VAR_OUTPUT  
    sSeg : Str;  // Next segment  
END_VAR  
```

---
### Method: `Peek`
**Description:** Retrieves the next segment without moving the segment pointer.
**Results:**
- **`Ok`** - Next segment retrieved successfully.
- **`None`** - No next segment exists.
**Signature:**
```
METHOD Peek : Result  
VAR_OUTPUT  
    sSeg : Str;  // Next segment  
END_VAR  
```
---
### Method: `PeekBack`
**Description:** Retrieves the previous segment without moving the segment pointer.
**Results:**

- **`Ok`** - Previous segment retrieved successfully.
- **`None`** - No previous segment exists.
**Signature:**
```
METHOD PeekBack : Result  
VAR_OUTPUT  
    sSeg : Str;  // Previous segment  
END_VAR  
```

---
### Method: `Prev`
**Description:** Moves to the previous segment in the path and retrieves it.
**Results:**

- **`Ok`** - Previous segment retrieved successfully.
- **`None`** - No previous segment exists.
**Signature:**
```
METHOD Prev : Result  
VAR_OUTPUT  
    sSeg : Str;  // Previous segment  
END_VAR  
```

---
### Method: `Read`
**Description:** Reads and returns the entire symbolic path as a string.
**Signature:**

```
METHOD Read : Str  
```

---
### Method: `RemoveAndNext`
**Description:** Removes the current segment and moves to the next segment.
**Results:**

- **`Ok`** - Segment removed successfully.
- **`None`** - No segment to remove.
**Signature:**
```
METHOD RemoveAndNext : Result  
```

---
### Method: `RemoveAndPrev`
**Description:** Removes the current segment and moves to the previous segment.
**Results:**

- **`Ok`** - Segment removed successfully.
- **`None`** - No segment to remove.
**Signature:**
```
METHOD RemoveAndPrev : Result  
```

---
### Method: `Set`
**Description:** Sets the symbolic path to a new value and validates its correctness.
**Results:**
- **`Ok`** - Path set successfully.
- **`None`** - Invalid path.
**Signature:**
```
METHOD Set : Result  
VAR_INPUT  
    sNewPath : Str;  // New path to set  
END_VAR  
```

---
### Method: `Swap`
**Description:** Replaces the current segment with a new segment.
**Results:**
- **`Ok`** - Segment replaced successfully.
- **`None`** - Invalid segment or operation.
- 
**Signature:**
```
METHOD Swap : Result  
VAR_INPUT  
    sToSwap : Str;  // New segment to replace the current segment  
END_VAR  
```

---
# Function: `MatchTagPathPattern`
### Description
Returns whether the symbol's path matches the provided pattern. Supports wildcards (`*`) that can cover multiple segments.  
**Example pattern:** `*.functionBlock.*.bBool`
### Results
- **`Ok`** - Path matches the pattern.
- **`None`** - Path does not match the pattern.
### Signature
```
FUNCTION MatchSymPathPattern : Result  
VAR_INPUT  
    sAddress : Str;  // The symbol's path to evaluate  
    sPattern : Str;  // The pattern to match against  
END_VAR  
```

---