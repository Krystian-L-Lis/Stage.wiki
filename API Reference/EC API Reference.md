# Function Block: `Comp`
### Description
Registers a component directly in the declaration block. Alternative function: `RegComp`.

---
### Method: `FB_Init`
**Signature:**
```
METHOD FB_Init: BOOL  
VAR_INPUT  
    bInitRetains : BOOL;  
    bInCopyCode  : BOOL;  
    iComponent   : I_Component; // Component to register  
    iEntity      : I_Entity;    // Component owner  
END_VAR   
```

---
# Function Block: `CompList`
### Description
A list implementation for managing `I_Component`.

---
### Method: `Append`
**Description:** Adds, updates, or removes a component in the list at the specified index.  
**Results:**
- **`Ok`** - Successfully adds, modifies, or removes an entry.
- **`None`** - Replacing a null entry with another null entry.
- **`Err.Ovf`** - Attempting to modify an entry at an out-of-bounds index.  
    **Signature:**
```
METHOD Append : Result  
VAR_INPUT  
    iComponent : I_Component;  
    nIndex     : UDINT;  
END_VAR  
```

---
### Method: `Get`
**Description:** Retrieves the `I_Component` at the specified index.  
**Results:**
- **`Ok`** - Successfully retrieves the `I_Component`.
- **`Err.Idx`** - The list is empty.
- **`Err.Ovf`** - The specified index is out of bounds.  
    **Signature:**
```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;  
END_VAR  
VAR_OUTPUT  
    iComp : I_Component;  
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
### Property: `Length`
**Description:** Returns the current number of elements in the list.  
**Signature:**
```
PROPERTY Length : UDINT  
```

---
# Function Block: `Entity`
### Description
Represents a registered entity in the Entity-Component system.

---
### Method: `Get`
**Description:** Retrieves a specific component from the entity based on the provided index. Returns `None` if the index is out of range or the entity size is zero. Otherwise, returns `Ok`.  
**Signature:**
```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;  
END_VAR  
VAR_OUTPUT  
    iComp : I_Component;  
END_VAR  
```

---
### Property: `Id`
**Description:** Returns the unique identifier of the entity, used for tracking and referencing within the EC system.  
**Signature:**
```
PROPERTY Id : UDINT  
```
---
### Property: `Size`
**Description:** Provides the size of the entity, indicating the number of components it manages.  
**Signature:**
```
PROPERTY Size : UDINT  
```
---
# Function: `GetEntity`
### Description
Retrieves the `I_Entity` instance at the given `nIndex` from the global entity list.
### Results
- **`Ok`** - Returns `I_Entity`.
- **`None`** - Returns `null`.  
    **Signature:**
```
FUNCTION GetEntity : Result  
VAR_INPUT  
    nIndex : UDINT;  
END_VAR  
VAR_OUTPUT  
    iEntity : I_Entity;  
END_VAR  
```

---
# Function: `GetOwner`
### Description
Finds the owning entity of a given component in the Entity-Component system. This may involve a costly search operation, iterating through all components.
### Results
- **`Ok`** - Successfully retrieves the `I_Entity` that owns the component.
- **`None`** - No owning entity is found, returning `null`.  
    **Signature:**
```
FUNCTION GetOwner : Result  
VAR_INPUT  
    iComponent : I_Component;  
END_VAR  
VAR_OUTPUT  
    iEntity : I_Entity;  
END_VAR  
```

# Interface: `I_CompList`
### Description
A list implementation for managing `I_Component`.

---
### Method: `Get`
**Description:** Retrieves the `I_Component` at the specified index.  
**Results:**
- **`Ok`** - Successfully retrieves the `I_Component`.
- **`Err.Idx`** - The list is empty.
- **`Err.Ovf`** - The specified index is out of bounds.  
    **Signature:**
```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;  
END_VAR  
VAR_OUTPUT  
    iComp : I_Component;  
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
### Property: `Length`
**Description:** Returns the current number of elements in the list.  
**Signature:**
```
PROPERTY Length : UDINT  
```

---
# Interface: `I_Entity`
### Description
Represents a registered entity in the Entity-Component system.

---
### Method: `Get`
**Description:** Retrieves a specific component from the entity based on the provided index. Returns `None` if the index is out of range or the entity size is zero. Otherwise, returns `Ok`.  
**Signature:**
```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;  
END_VAR  
VAR_OUTPUT  
    iComp  : I_Component;  
END_VAR  
```

---
### Property: `Id`
**Description:** Returns the unique identifier of the entity, used for tracking and referencing within the EC system.  
**Signature:**
```
PROPERTY Id : UDINT  
```

---
### Property: `Size`
**Description:** Provides the size of the entity, indicating the number of components it manages.  
**Signature:**
```
PROPERTY Size : UDINT  
```

---
# Function: `RegComp`
### Description
Registers a component. Alternative function block: `Comp`.

---
### Signature
```
FUNCTION RegComp : Result  
VAR_INPUT  
    iComponent : I_Component;  
    iEntity    : I_Entity;  
END_VAR  
VAR  
    _nResult : Result;  
END_VAR  
```