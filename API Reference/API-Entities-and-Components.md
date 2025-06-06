# Function Block: `Component`
### Description
Allows registration of FB implementing `I_RawComponent`. The framework will automatically add this function block to the entity's scope. Implements `I_Component`.

---
### Method: `FB_Init`
**Signature:**
```
METHOD FB_Init: BOOL  
VAR_INPUT  
    bInitRetains : BOOL;  
    bInCopyCode  : BOOL;  
    iComponent   : I_RawComponent; // Raw component to register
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
# Interface: `I_Component`
### Description
Stores raw `I_RawComponent` value and additional metadata.

---
### Property: `Entity`
**Description:** Returns parent `I_Entity`.

**Signature:**
```
PROPERTY Entity: I_Entity   
```

---
### Property: `Raw`
**Description:** Returns raw `I_RawComponent` pointer.

**Signature:**
```
PROPERTY Raw: I_RawComponent  
```

---
# Function: `GetNextEntity`
### Description
Retrieves the `I_Entity` instance. It is either next entity in relation to the inputted one or first entity if passed interface pointer contains null.
### Results
- `Ok` - Success. Replaces value of `iEntity` with the first or following entity.
- `Err.InvRef` - Invalid reference.
- `Err.Itf0` - No entity. Nulls passed interface pointer.
- `Err.End` - End of collection. Nulls passed interface pointer.

**Signature:**
```
FUNCTION GetNextEntity : Result  
VAR_INPUT  
	iEntity   : REFERENCE TO I_Entity;
END_VAR
```

---
# Function: `GetPrevEntity`
### Description
Retrieves the `I_Entity` instance. It is either previous entity in relation to the inputted one or last entity if passed interface pointer contains null.
### Results
- `Ok` - Success. Replaces value of `iEntity` with the last or previous entity.
- `Err.InvRef` - Invalid reference.
- `Err.Itf0` - No entity. Nulls passed interface pointer.
- `Err.End` - End of collection. Nulls passed interface pointer.

**Signature:**
```
FUNCTION GetPrevEntity : Result  
VAR_INPUT  
	iEntity   : REFERENCE TO I_Entity;
END_VAR
```

---
# Function: `GetOwnerFromRaw`
### Description
Finds the owning entity of a given component in the Entity-Component system. This may involve a costly search operation, iterating through all components.
### Results
- **`Ok`** - Successfully retrieves the `I_Entity` that owns the component.
- `Err.Itf0` - `iIn = 0`.
- `Err.InvRef` - Invalid output reference.
- `Err.NotFound` - No owning entity is found, returning null. 

**Signature:**
```
FUNCTION GetOwnerFromRaw : Result  
VAR_INPUT  
	iIn: I_RawComponent;
	iOut: REFERENCE TO I_Entity;
END_VAR
```


# Interface: `I_Entity`
### Description
Represents a registered entity in the Entity-Component system.

---
### Method: `GetNextComp`
**Description:** Retrieves a next component after the inputted one or first component if referenced value is `0`. 
**Returns:
- `Ok` - Returns upon success, updates referenced value with new component. 
- `Err.InvRef` - Invalid output reference.
- `Err.ItfEq` - Provided interface pointer doesn't belong to the queried entity. Nulls reference.
- `Err.NotFound` - The entity doesn't contain any components. Nulls reference.
- `Err.End` - No more components. Nulls reference.

**Signature:**
```
METHOD GetNextComp : Result  
VAR_INPUT  
    iOut	: REFERENCE TO I_Component; 
END_VAR  
```

---
### Method: `GetPrevComp`
**Description:** Retrieves a previous component before the inputted one or last component if referenced value is `0`. 
**Returns:
- `Ok` - Returns upon success, updates referenced value with new component. 
- `Err.InvRef` - Invalid output reference.
- `Err.ItfEq` - Provided interface pointer doesn't belong to the queried entity. Nulls reference.
- `Err.NotFound` - The entity doesn't contain any components. Nulls reference.
- `Err.End` - No more components. Nulls reference.

**Signature:**
```
METHOD GetPrevComp : Result  
VAR_INPUT  
    iOut	: REFERENCE TO I_Component; 
END_VAR  
```

---
### 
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
### Method: `GetNextComp`
**Description:** Retrieves a next component after the inputted one or first component if referenced value is `0`. 
**Returns:
- `Ok` - Returns upon success, updates referenced value with new component. 
- `Err.InvRef` - Invalid output reference.
- `Err.ItfEq` - Provided interface pointer doesn't belong to the queried entity. Nulls reference.
- `Err.NotFound` - The entity doesn't contain any components. Nulls reference.
- `Err.End` - No more components. Nulls reference.

**Signature:**
```
METHOD GetNextComp : Result  
VAR_INPUT  
    iOut	: REFERENCE TO I_Component; 
END_VAR  
```

---
### Method: `GetPrevComp`
**Description:** Retrieves a previous component before the inputted one or last component if referenced value is `0`. 
**Returns:
- `Ok` - Returns upon success, updates referenced value with new component. 
- `Err.InvRef` - Invalid output reference.
- `Err.ItfEq` - Provided interface pointer doesn't belong to the queried entity. Nulls reference.
- `Err.NotFound` - The entity doesn't contain any components. Nulls reference.
- `Err.End` - No more components. Nulls reference.

**Signature:**
```
METHOD GetPrevComp : Result  
VAR_INPUT  
    iOut	: REFERENCE TO I_Component; 
END_VAR  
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