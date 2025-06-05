# Function: `GetReceiver`
### Description
Searches an `I_Entity` for an `I_Receiver` component matching the provided ID pattern.
### Results
- **`Ok`** - Returns `I_Receiver`.
- **`Err.NotFound`** - Returns `null`.
- **`Err.InvRef`** - Returns null.
- **`Err.Itf0`** - Returns `null`, incorrect interface.
### Signature

```
FUNCTION GetReceiver : Result  
VAR_INPUT  
    iEntity : I_Entity;  
    sTagId  : Str;  
	iOut	: REFERENCE TO I_Receiver;
END_VAR  
```

---
# Function: `GetSignal`
### Description
Searches an `I_Entity` for an `I_Signal` component matching the provided ID pattern.
### Results
- **`Ok`** - Returns `I_Signal`.
- **`Err.NotFound`** - Returns `null`.
- **`Err.InvRef`** - Returns null.
- **`Err.Itf0`** - Returns `null`, incorrect interface.
### Signature

```
FUNCTION GetSignal : Result  
VAR_INPUT  
    iEntity : I_Entity;  
    sTagId  : Str;  
	iOut	: REFERENCE TO I_Signal;
END_VAR  
```

---
# Function: `ICompToIRec`
### Description
Casts an `I_Component` to an `I_Receiver`.
### Results
- **`Ok`** - Successfully casts and returns `I_Receiver`.
- **`Err.Itf0`** - Returns `null`; `iSource = 0`.
- **`Err.NoMatch`** - Cast fails; returns `null`.
### Signature

```
FUNCTION ICompToIRec : Result  
VAR_INPUT
	iIn		: I_Component;
	iOut	: REFERENCE TO I_Receiver;
END_VAR
```

---
# Function: `ICompToISignal`
### Description
Casts an `I_Component` to an `I_Signal`.
### Results
- **`Ok`** - Successfully casts and returns `I_Signal`.
- **`Err.Itf0`** - Returns `null`; `iSource = 0`.
- **`Err.NoMatch`** - Cast fails; returns `null`.
### Signature

```
FUNCTION ICompToISignal : Result  
VAR_INPUT
	iIn		: I_Component;
	iOut	: REFERENCE TO I_Signal;
END_VAR
```

---
# Interface: `I_Receiver`
### Description
Represents a receiver in the broadcast system. Implements methods for receiving events. Extends `I_Tagged`.

---
# Interface: `I_Signal`
### Description
Enables pairing with receivers and casting to `I_Component`, but does not allow emitting.

---
### Method: `Pair`
**Description:** Pairs the signal with a receiver.  
**Results:**
- **`Ok`** - Pairing successful.
- **`Err.Itf0`** - Invalid receiver interface.
- **`Err.IncArg`** - Invalid `I_Receiver`.
- **`Err.ItfEq`** - `I_Receiver` already paired with this `I_Signal`.
- **`Err.Ovf`** - No space for another pairing.  

**Signature:**
```
METHOD Pair : Result  
VAR_INPUT  
    iReceiver : I_Receiver;  
END_VAR  
```

---
### Method: `Unpair`
**Description:** Unpairs the signal from a specified receiver.  
**Results:**
- **`Ok`** - Unpairing successful.
- **`Err.Itf0`** - Invalid receiver interface.
- **`Err.IncArg`** - Invalid `I_Receiver`.
- **`Err.NoMatch`** - `I_Signal` is not paired with this `I_Receiver`.  

**Signature:**
```
METHOD Unpair : Result  
VAR_INPUT  
    iReceiver : I_Receiver;  
END_VAR  
```

---
# Interface: `I_SignalEmit`
### Description
Enables pairing with receivers and emitting but does not support casting to `I_Component`.

---
### Method: `Emit`
**Description:** Emits an argument through the signal's broadcasting system. If no argument is provided, it defaults to emitting the associated tag.
**Results:**
- **`Ok`** - Emission successful.
- **`Err.InfLoop`** - A recursive call - potential infinite loop.
  
**Signature:**
```
METHOD Emit : Result 
VAR_INPUT  
    iArg : I_Arg := 0;  
END_VAR  
```

---
### Method: `EmitTo`
**Description:** Emits an argument to a specified receiver.  
**Results:**
- **`Ok`** - Emission successful.
- **`Err.Itf0`** - Invalid receiver interface.
- **`Err.InfLoop`** - A recursive call - potential infinite loop.

**Signature:**
```
METHOD EmitTo : Result  
VAR_INPUT  
    iReceiver : I_Receiver;  
    iArg      : I_Arg := 0;  
END_VAR  
```

---
### Property: `Option`
**Description:** Allow access to `Tag.Option` property of an internal tag.  
**Signature:**
```
METHOD Option : Str  
VAR_INPUT  
    sOption : Str;  
END_VAR  
```

---
### Method: `Pair`
**Description:** Pairs the signal with a receiver.  
**Results:**
- **`Ok`** - Pairing successful.
- **`Err.Itf0`** - Invalid receiver interface.
- **`Err.IncArg`** - Invalid `I_Receiver`.
- **`Err.ItfEq`** - `I_Receiver` already paired with this `I_Signal`.
- **`Err.Ovf`** - No space for another pairing.  

**Signature:**
```
METHOD Pair : Result  
VAR_INPUT  
    iReceiver : I_Receiver;  
END_VAR  
```

---
### Method: `Unpair`
**Description:** Unpairs the signal from a specified receiver.  
**Results:**
- **`Ok`** - Unpairing successful.
- **`Err.Itf0`** - Invalid receiver interface.
- **`Err.IncArg`** - Invalid `I_Receiver`.
- **`Err.NoMatch`** - `I_Signal` is not paired with this `I_Receiver`.  

**Signature:**
```
METHOD Unpair : Result  
VAR_INPUT  
    iReceiver : I_Receiver;  
END_VAR  
```

---
### Property: `Tag`
**Description:** Provides access to the tag associated with the signal.  
**Signature:**
```
PROPERTY Tag : I_Tag  
```

---
# Function Block: `Receiver`
### Description
Represents a receiver in the broadcast system. Implements the necessary methods for receiving events.

---
### Method: `FB_Init`
**Description:** Initializes the receiver.  
**Signature:**
```
METHOD FB_Init: BOOL
VAR_INPUT
    bInitRetains: BOOL;
    bInCopyCode: BOOL;

    iCallable: I_Callable;
END_VAR
```
---
### Property: `Tag`
**Description:** Provides access to the tag associated with the signal.  
**Signature:**
```
PROPERTY Tag : I_Tag  
```
---
# Function Block: `AbstractReceiver` 
### Description
Merges functionality of a `Receiver` and function block implementing `I_Callable` interface.

---
### Method: `Call`
**Description:** Method that can be overridden to implement custom functionality.  
**Signature:**
```
METHOD Call
VAR_INPUT
	iArg	: I_Arg;
END_VAR
```
---
### Property: `Tag`
**Description:** Provides access to the tag associated with the signal.  
**Signature:**
```
PROPERTY Tag : I_Tag  
```
---
# Function Block: `Signal`
### Description
Represents a signal node within the broadcast system. Enables the emission of events and supports pairing with receivers.

---
### Method: `Emit`
**Description:** Emits an argument through the signal's broadcasting system. Defaults to emitting the associated tag if no argument is provided.
**Results:**
- **`Ok`** - Emission successful.
- **`Err.InfLoop`** - A recursive call - potential infinite loop. 
**Signature:**
```
METHOD Emit : Result
VAR_INPUT  
    iArg : I_Arg := 0;  
END_VAR  
```

---
### Method: `EmitTo`
**Description:** Emits an argument to a specified receiver.  
**Results:**
- **`Ok`** - Emission successful.
- **`Err.Itf0`** - Invalid receiver interface. 
- **`Err.InfLoop`** - A recursive call - potential infinite loop.
    **Signature:**
```
METHOD EmitTo : Result  
VAR_INPUT  
    iReceiver : I_Receiver;  
    iArg      : I_Arg := 0;  
END_VAR  
```

---
### Property: `Option`
**Description:** Allow access to `Tag.Option` property of an internal tag.  
**Signature:**
```
METHOD Option : Str  
VAR_INPUT  
    sOption : Str;  
END_VAR  
```

---
### Method: `Pair`
**Description:** Pairs the signal with a receiver.  
**Results:**
- **`Ok`** - Pairing successful.
- **`Err.Itf0`** - Invalid receiver interface.
- **`Err.IncArg`** - Invalid `I_Receiver`.
- **`Err.ItfEq`** - `I_Receiver` already paired with this `I_Signal`.
- **`Err.Ovf`** - No space for another pairing.  
    **Signature:**
```
METHOD Pair : Result  
VAR_INPUT  
    iReceiver : I_Receiver;  
END_VAR  
```

---
### Property: `Proxy`
**Description:** Allows initializing an external interface variable with an interface pointer to this instance within declaration block.

**Signature:**
```
PROPERTY Proxy : REFERENCE TO I_SignalEmit 
```


**Example:**
```
iSignal: I_SignalEmit;
signal: Signal := (Proxy := iSignal);
// Result: iSignal <> 0
```

---
### Method: `Unpair`
**Description:** Unpairs the signal from a specified receiver.  
**Results:**
- **`Ok`** - Unpairing successful.
- **`Err.Itf0`** - Invalid receiver interface.
- **`Err.IncArg`** - Invalid `I_Receiver`.
- **`Err.NoMatch`** - `I_Signal` is not paired with this `I_Receiver`.  
    **Signature:**
```
METHOD Unpair : Result  
VAR_INPUT  
    iReceiver : I_Receiver;  
END_VAR  
```

---
### Property: `Tag`
**Description:** Provides access to the tag associated with the signal.  
	**Signature:**
```
PROPERTY Tag : I_Tag  
```

---
# Interface: `I_Callable`
### Description
An interface that represents an object callable through various systems.

---
### Method: `Call`
**Description:** Provides a standardized way for other objects to interact with the object that owns it.  
**Signature:**
```
METHOD Call  
VAR_INPUT  
    iArg : I_Arg;  
END_VAR  
```

---
# Interface: `I_Arg`
### Description
A interface designed for transmitting data via a `Broadcast` system. Allows debugging and querying.

---
### Signature
```
INTERFACE I_Arg EXTENDS __SYSTEM.IQueryInterface, I_Debug  
```

---
# Function: `IArgAsIComp`
### Description
Casts `I_Arg` to `I_Component`.
### Results
- **`Ok`** - Successfully casts and returns `I_Component`.
- **`Err.Itf0`** - `iSource` is null.
- **`Err.NoMatch`** - Cast fails; returns null.
### Signature
```
FUNCTION IArgAsIComp : Result  
VAR_INPUT
	iIn		: I_Arg;
	iOut	: REFERENCE TO I_Component;
END_VAR 
```

---
# Function: `ICompToIArg`
### Description
Casts `I_Component` to `I_Arg`.
### Results
- **`Ok`** - Successfully casts and returns `I_Arg`.
- **`Err.Itf0`** - `iSource` is null.
- **`Err.NoMatch`** - Cast fails; returns null.
### Signature
```
FUNCTION ICompToIArg : Result  
VAR_INPUT
	iIn		: I_Component;
	iOut	: REFERENCE TO I_Arg;
END_VAR  
```

---
# Function: `IArgToIRealtArg`
### Description
Casts `I_Arg` as `I_RealArg`.
### Results
- **`Ok`** - Successful cast.
- **`None`** - Returns `null`, cast failed.
### Signature
```
FUNCTION IArgToIRealtArg : Result  
VAR_INPUT
	iIn		: I_Arg;
	iOut	: REFERENCE TO I_RealArg;
END_VAR 
```

---
# Interface: `I_RealArg`
### Description
A broadcastable wrapper for a `REAL` value.

---
### Property: `Get`
**Description:** Reads the internal value.  
**Signature:**
```
PROPERTY Get : REAL  
```

---
### Property: `IsMut`
**Description:** Returns `TRUE` if the value is mutable.  
**Signature:**
```
PROPERTY IsMut : BOOL  
```

---
### Method: `Set`
**Description:** Modifies the internal value.
### Results:
- **`Ok`** - Successful modification.
- **`Error`** - Mutability is disabled.
**Signature:**
```
METHOD Set : Result  
VAR_INPUT  
    newVal : REAL;  
END_VAR  
```

---
# Function Block: `RealArg`
### Description
A broadcastable wrapper for a `REAL` value.

---
### Property: `Get`
**Description:** Reads the internal value.  
**Signature:**
```
PROPERTY Get : REAL  
```

---
### Property: `IsMut`
**Description:** Returns `TRUE` if the value is mutable.  
**Signature:**
```
PROPERTY IsMut : BOOL  
```

---
### Method: `AllowMut`
**Description:** Enables external modification of the internal value.  
**Signature:**
```
METHOD AllowMut  
```

---
### Method: `BlockMut`
**Description:** Disables external modification of the internal value.  
**Signature:**
```
METHOD BlockMut  
```

---
### Method: `Set`
**Description:** Modifies the internal value.
### Results:
- **`Ok`** - Successful modification.
- **`Error`** - Mutability is disabled.
**Signature:**
```
METHOD Set : Result  
VAR_INPUT  
    newVal : REAL;  
END_VAR  
```

---
### Method: `OpSet`
**Description:** Directly modifies the internal value, bypassing any mutability restrictions.  
**Signature:**
```
METHOD OpSet : I_Arg  
VAR_INPUT  
    newVal : REAL;  
END_VAR  
```

---
# Function: `IArgToIDwordArg`
### Description
Casts `I_Arg` as `I_DwordArg`.
### Results
- **`Ok`** - Successful cast.
- **`Error`** - Returns `null`, cast failed.
### Signature
```
FUNCTION IArgToIDwordArg : Result  
VAR_INPUT
	iIn		: I_Arg;
	iOut	: REFERENCE TO I_DwordArg;
END_VAR   
```

---
# Interface: `I_DwordArg`
### Description
A broadcastable wrapper for a `DWORD` value.

---
### Property: `Get`
**Description:** Reads the internal value.  
**Signature:**
```
PROPERTY Get : DWORD  
```

---
### Property: `IsMut`
**Description:** Returns `TRUE` if the value is mutable.  
**Signature:**
```
PROPERTY IsMut : BOOL  
```

---
### Method: `Set`
**Description:** Modifies the internal value.
### Results:
- **`Ok`** - Successful modification.
- **`Error`** - Mutability is disabled.
**Signature:**
```
METHOD Set : Result  
VAR_INPUT  
    newVal : DWORD;  
END_VAR  
```

---
# Function Block: `DwordArg`
### Description
A broadcastable wrapper for a `DWORD` value.

---
### Property: `Get`
**Description:** Reads the internal value.  
**Signature:**
```
PROPERTY Get : DWORD  
```

---
### Property: `IsMut`
**Description:** Returns `TRUE` if the value is mutable.  
**Signature:**
```
PROPERTY IsMut : BOOL  
```

---
### Method: `AllowMut`
**Description:** Enables external modification of the internal value.  
**Signature:**
```
METHOD AllowMut  
```

---
### Method: `BlockMut`
**Description:** Disables external modification of the internal value.  
**Signature:**
```
METHOD BlockMut  
```

---
### Method: `Set`
**Description:** Modifies the internal value.
### Results:
- **`Ok`** - Successful modification.
- **`Error`** - Mutability is disabled.
**Signature:**
```
METHOD Set : Result  
VAR_INPUT  
    newVal : DWORD;  
END_VAR  
```

---
### Method: `OpSet`
**Description:** Directly modifies the internal value, bypassing any mutability restrictions.  
**Signature:**
```
METHOD OpSet : I_Arg  
VAR_INPUT  
    newVal : DWORD;  
END_VAR  
```

---
# Function: `IArgToIBoolArg`
### Description
Casts `I_Arg` as `I_BoolArg`.
### Results
- **`Ok`** - Successful cast.
- **`None`** - Returns `null`, cast failed.
### Signature
```
FUNCTION IArgToIBoolArg : Result  
VAR_INPUT
	iIn		: I_Arg;
	iOut	: REFERENCE TO I_BoolArg;
END_VAR  
```

---
# Interface: `I_BoolArg`

### Description
A broadcastable wrapper for a `BOOL` value.

---
### Property: `Get`
**Description:** Reads the internal value.  
**Signature:**
```
PROPERTY Get : BOOL  
```

---
### Property: `IsMut`
**Description:** Returns `TRUE` if the value is mutable.  
**Signature:**
```
PROPERTY IsMut : BOOL  
```

---
### Method: `Set`
**Description:** Modifies the internal value.
### Results:
- **`Ok`** - Successful modification.
- **`Error`** - Mutability is disabled.
**Signature:**
```
METHOD Set : Result  
VAR_INPUT  
    newVal : BOOL;  
END_VAR  
```

---
# Function Block: `BoolArg`
### Description
A broadcastable wrapper for a `BOOL` value.

---
### Property: `Get`
**Description:** Reads the internal value.  
**Signature:**
```
PROPERTY Get : BOOL  
```

---
### Property: `IsMut`
**Description:** Returns `TRUE` if the value is mutable.  
**Signature:**
```
PROPERTY IsMut : BOOL  
```

---
### Method: `AllowMut`
**Description:** Enables external modification of the internal value.  
**Signature:**
```
METHOD AllowMut  
```

---
### Method: `BlockMut`
**Description:** Disables external modification of the internal value.  
**Signature:**

```
METHOD BlockMut  
```

---
### Method: `Set`
**Description:** Modifies the internal value.
### Results:
- **`Ok`** - Successful modification.
- **`Error`** - Mutability is disabled.
**Signature:**
```
METHOD Set : Result  
VAR_INPUT  
    newVal : BOOL;  
END_VAR  
```

---
### Method: `OpSet`
**Description:** Directly modifies the internal value, bypassing any mutability restrictions.  
**Signature:**
```
METHOD OpSet : I_Arg  
VAR_INPUT  
    newVal : BOOL;  
END_VAR  
```

---