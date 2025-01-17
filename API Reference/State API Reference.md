# Function: `GetState`
### Description
Searches an `I_Entity` for an `I_State` component matching the provided ID pattern.
### Results
- **`Ok`** - Returns `I_State`.
- **`None`** - Returns `null`.
- **`Err.Itf0`** - Returns `null`, incorrect interface.
### Signature
```
FUNCTION GetState : Result  
VAR_INPUT  
    iEntity : I_Entity;  
    sTagId  : Str;  
END_VAR  
VAR_OUTPUT  
    iState  : I_State;  
END_VAR  
```

---
# Function: `GetStateManager`
### Description
Searches an `I_Entity` for an `I_StateManager` component matching the provided ID pattern.
### Results
- **`Ok`** - Returns `I_StateManager`.
- **`None`** - Returns `null`.
- **`Err.Itf0`** - Returns `null`, incorrect interface.
### Signature
```
FUNCTION GetStateManager : Result  
VAR_INPUT  
    iEntity : I_Entity;  
END_VAR  
VAR_OUTPUT  
    iSmgr   : I_StateManager;  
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
    iSource : I_Component;  
END_VAR  
VAR_OUTPUT  
    iDest   : I_StateManager;  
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
# Function Block: `StateManagerProxy`
### Description
Assigns an interface pointer to the interface variable upon `FB_Init`.

---
### Method: `FB_Init`
**Description:** Initializes the function block and assigns the interface pointer.  
**Signature:**

```
METHOD FB_Init : BOOL  
VAR_INPUT  
    bInitRetains    : BOOL;  
    bInCopyCode     : BOOL;  
    iStateManager   : I_StateManager;  
    refStateManager : REFERENCE TO I_StateManager;  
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
    iSource : I_Component;  
END_VAR  
VAR_OUTPUT  
    iDest   : I_State;  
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
PROPERTY FINAL Owner : I_Entity  
```

---
### Property: `Tag`
**Description:** Provides access to the `I_Tag` associated with the state.  
**Signature:**

```
PROPERTY FINAL Tag : I_Tag  
```

---
### Method: `CanActivate`
**Description:** Determines whether the state can be activated. Returns `TRUE` by default but can be overridden for specific activation conditions.  
**Signature:**
```
METHOD CanActivate : BOOL  
```

---
### Method: `CanDeactivate`
**Description:** Determines whether the state can be deactivated. Returns `TRUE` by default but can be overridden for specific deactivation conditions.  
**Signature:**
```
METHOD CanDeactivate : BOOL  
```

---
### Method: `OnEntry`
**Description:** Executed when the state is entered. Provides a hook for defining state-specific behavior during the transition into this state.  
**Signature:**
```
METHOD OnEntry  
```

---
### Method: `OnExecute`
**Description:** Executed during the state's operation. Used to define state-specific logic that runs while the state is active.  
**Signature:**
```
METHOD OnExecute  
```

---
### Method: `OnExit`
**Description:** Executed when the state transitions to another state. Provides a hook for defining clean-up or transition-specific behaviour.  
**Signature:**
```
METHOD OnExit  
```

---
# Function Block: `StateProxy`
### Description
Assigns an interface pointer to the interface variable upon `FB_Init`.

---
### Method: `FB_Init`
**Description:** Initializes the function block and assigns the interface pointer.  
**Signature:**
```
METHOD FB_Init : BOOL  
VAR_INPUT  
    bInitRetains : BOOL;  
    bInCopyCode  : BOOL;  
    iState       : I_State;  
    refState     : REFERENCE TO I_State;  
END_VAR  
```

---