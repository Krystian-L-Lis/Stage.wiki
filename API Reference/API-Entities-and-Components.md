# Function Block: `Component`
### Description
Allows registration of FB implementing `I_Component`. The framework will automatically add this function block to the entity's scope. Implements `I_FatComponent`.

---
### Method: `FB_Init`
**Signature:**
```
METHOD FB_Init: BOOL  
VAR_INPUT  
    bInitRetains : BOOL;  
    bInCopyCode  : BOOL;  
    iComponent   : I_Component; // Raw component to register
END_VAR   
```

---
### Property: `Entity`
**Description:** Returns parent `I_Entity`.

**Signature:**
```
PROPERTY Entity: I_Entity   
```

---
### Property: `Raw`
**Description:** Returns raw `I_Component` pointer.

**Signature:**
```
PROPERTY Raw: I_Component  
```

---
# Interface: `I_FatComponent`
### Description
Stores raw `I_Component` value and additional metadata.

---
### Property: `Entity`
**Description:** Returns parent `I_Entity`.

**Signature:**
```
PROPERTY Entity: I_Entity   
```

---
### Property: `Raw`
**Description:** Returns raw `I_Component` pointer.

**Signature:**
```
PROPERTY Raw: I_Component  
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
# Function: `GetEntity`
### Description
Retrieves the `I_Entity` instance at the given `nIndex` from the global entity list.
### Results
- **`Ok`** - Returns `I_Entity`.
- `Err.NotFound` - Returns Null
- `Err.InvRef` - Returns Null, invalid reference 

**Signature:**
```
FUNCTION GetEntity : Result  
VAR_INPUT  
    nIndex : UDINT;  
	iOut   : REFERENCE TO I_Entity;
END_VAR
```

---
# Function: `GetOwnerFromRaw`
### Description
Finds the owning entity of a given component in the Entity-Component system. This may involve a costly search operation, iterating through all components.
### Results
- **`Ok`** - Successfully retrieves the `I_Entity` that owns the component.
- `Err.Itf0` - `iIn` = 0.
- `Err.InvRef` - Invalid output reference.
- `Err.NotFound` - No owning entity is found, returning null. 

**Signature:**
```
FUNCTION GetOwnerFromRaw : Result  
VAR_INPUT  
    iIn: I_Component;  
	iOut: REFERENCE TO I_Entity;
END_VAR
```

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
# Interface: `I_Entity`
### Description
Represents a registered entity in the Entity-Component system.

---
### Method: `Get`
**Description:** Retrieves a specific component from the entity based on the provided index. Returns `None` if the index is out of range or the entity size is zero. Returns `Err.InvRef` if the reference to interface variable is invalid. Otherwise returns `Ok`.

**Signature:**
```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;   
    iOut	: REFERENCE TO I_FatComponent; 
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
# Function Block: `EntityStart`
### Description
Represents a registered entity in the Entity-Component system and start of its scope.
Nested scopes are possible, components are always registered within most inner scope. Implements `I_Entity`.

---
### Method: `Get`
**Description:** Retrieves a specific component from the entity based on the provided index. Returns `None` if the index is out of range or the entity size is zero. Returns `Err.InvRef` if the reference to interface variable is invalid. Otherwise, returns `Ok`. 

**Signature:**
```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;  
    iOut : REFERENCE TO I_FatComponent;  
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
# Function Block: `EntityEnd`
### Description
Defines end of an entity scope outside which no new component can be registered.

---
# Function Block: `EntityExtend`
### Description
Reopens an entity scope for modifications.
### Signature
```
METHOD FB_Init: BOOL  
VAR_INPUT  
    bInitRetains : BOOL;  
    bInCopyCode  : BOOL;  
    iEntity	: I_Entity; // EntityStart
END_VAR   
```