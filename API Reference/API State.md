# Function: `GetState`
### Description
Searches an `I_Entity` for an `I_State` component matching the provided ID pattern.
### Results
- **`Ok`** - Returns `I_State`.
- **`Err.NotFound`** - Returns `null`.
- **`Err.InvRef`** - Returns null.
- **`Err.Itf0`** - Returns `null`, incorrect interface.
### Signature
```
FUNCTION GetState : Result  
VAR_INPUT
	iEntity		: I_Entity;
	sTagId		: Str;
	iOut		: REFERENCE TO I_State;
END_VAR
```

---
# Function: `GetStateManager`
### Description
Searches an `I_Entity` for an `I_StateManager` component matching the provided ID pattern.
### Results
- **`Ok`** - Returns `I_StateManager`.
- **`Err.NotFound`** - Returns `null`.
- **`Err.InvRef`** - Returns null.
- **`Err.Itf0`** - Returns `null`, incorrect interface.
### Signature
```
FUNCTION GetStateManager : Result  
VAR_INPUT
	iEntity		: I_Entity;
	iOut		: REFERENCE TO I_StateManager;
END_VAR
```

---
# Function: `ICompToIStateMgr`
### Description
Casts `I_Component` to `I_StateManager`.
### Results
- **`Ok`** - Successful cast.
- **`Err.Itf0`** - Incorrect interface.
- **`Err.NoMatch`** - No matching interface found.
### Signature
```
FUNCTION ICompToIStateMgr : Result  
VAR_INPUT
	iIn		: I_Component;
	iOut	: REFERENCE TO I_StateManager;
END_VAR
```

---
# Interface: `I_StateManager`
### Description
Manages the lifecycle and transitions of states within an entity. Supports queuing state change requests, triggering state transitions, and broadcasting state change events.

---
### Property: `Current`
**Description:** Retrieves the currently active state managed by the state manager.  
**Signature:**

```
PROPERTY Current : I_State  
```

---
### Property: `Owner`
**Description:** Returns the entity that owns this state.  
**Signature:**

```
PROPERTY Owner : I_Entity  
```

---
### Property: `Proxy`
**Description:** Allows initializing an external interface variable with an interface pointer to this instance within declaration block.

**Signature:**
```
PROPERTY Proxy : REFERENCE TO I_StateManager 
```


**Example:**
```
iSmgr: I_StateManager;
smgr: StateManager := (Proxy := iSmgr);
// Result: iSmgr <> 0
```

---
### Property: `Pretender`
**Description:** Retrieves the state that is queued to become active next but has not yet transitioned.  
**Signature:**
```
PROPERTY Pretender : I_State  
```

---
### Property: `Previous`
**Description:** Retrieves the last active state prior to the current one.  
**Signature:**
```
PROPERTY Previous : I_State  
```

---
### Method: `Request`
**Description:** Queues a request to transition to a specified state.
### Results
- **`Ok`** - State change request successfully queued.
- **`Err.Itf0`** - Invalid state interface.
- **`Err.NoMatch`** - State does not belong to the same entity.
- **`Err.IncArg`** - State is already in the queue.

**Signature:**
```
METHOD Request : Result  
VAR_INPUT  
    iState : I_State;  
END_VAR  
```

---
# Function Block: `StateManager`
### Description
Manages the lifecycle and transitions of states within an entity. Supports queuing state change requests, triggering state transitions, and broadcasting state change events.

---
### Property: `Current`
**Description:** Retrieves the currently active state managed by the state manager.  
**Signature:**
```
PROPERTY Current : I_State  
```

---
### Property: `Owner`
**Description:** Returns the entity that owns this state.  
**Signature:**
```
PROPERTY Owner : I_Entity  
```

---
### Property: `Pretender`
**Description:** Retrieves the state that is queued to become active next but has not yet transitioned.  
**Signature:**

```
PROPERTY Pretender : I_State  
```

---
### Property: `Previous`
**Description:** Retrieves the last active state prior to the current one.  
**Signature:**
```
PROPERTY Previous : I_State  
```

---
### Method: `Request`
**Description:** Queues a request to transition to a specified state.
### Results
- **`Ok`** - State change request successfully queued.
- **`Err.Itf0`** - Invalid state interface.
- **`Err.NoMatch`** - State does not belong to the same entity.
- **`Err.IncArg`** - State is already in the queue.
**Signature:**
```
METHOD Request : Result  
VAR_INPUT  
    iState : I_State;  
END_VAR  
```

---
# Function: `ICompToIState`
### Description
Casts `I_Component` to `I_State`.
### Results
- **`Ok`** - Successful cast.
- **`Err.Itf0`** - Incorrect interface.
- **`Err.NoMatch`** - No matching interface found.
### Signature
```
FUNCTION ICompToIState : Result  
VAR_INPUT
	iIn		: I_Component;
	iOut	: REFERENCE TO I_State;
END_VAR  
```

---
# Interface: `I_State`
### Description
Allows states to be cast to `I_Component`.

---
### Property: `Owner`
**Description:** Returns the entity that owns this state.  
**Signature:**

```
PROPERTY Owner : I_Entity  
```

---
# Function Block: `State`
### Description
An abstract representation of a system state, providing the foundation for implementing state-specific behaviour.

---
### Property: `Owner`
**Description:** Returns the entity that owns this state.

**Signature:**
```
PROPERTY Owner : I_Entity  
```

---
### Property: `Proxy`
**Description:** Allows initializing an external interface variable with an interface pointer to this instance within declaration block.

**Signature:**
```
PROPERTY Proxy : REFERENCE TO I_State 
```


**Example:**
```
iState: I_State;
state: SomeState := (Proxy := iState);
Result: iState <> 0
```

---
### Property: `Tag`
**Description:** Provides access to the `I_Tag` associated with the state.  
**Signature:**

```
PROPERTY Tag : I_Tag  
```

---
### Method: `CanActivate`
**Description:** Determines whether the state can be activated. Returns `TRUE` by default but can be overridden for specific activation conditions.  

**Signature:**
```
METHOD PROTECTED CanActivate : BOOL  
```

---
### Method: `CanDeactivate`
**Description:** Determines whether the state can be deactivated. Returns `TRUE` by default but can be overridden for specific deactivation conditions.  

**Signature:**
```
METHOD PROTECTED CanDeactivate : BOOL  
```

---
### Method: `OnEntry`
**Description:** Executed when the state is entered. Provides a hook for defining state-specific behavior during the transition into this state.  

**Signature:**
```
METHOD PROTECTED OnEntry  
```

---
### Method: `OnExecute`
**Description:** Executed during the state's operation. Used to define state-specific logic that runs while the state is active.  

**Signature:**
```
METHOD PROTECTED OnExecute  
```

---
### Method: `OnExit`
**Description:** Executed when the state transitions to another state. Provides a hook for defining clean-up or transition-specific behaviour.  

**Signature:**
```
METHOD PROTECTED OnExit  
```
