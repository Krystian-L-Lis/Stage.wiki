<p align="center">
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Home">Home</a>
</p>

---

# Function: `GetReceiver`
### Description
Searches an `I_Entity` for an `I_Receiver` component matching the provided ID pattern.
### Results
- **`Ok`** - Returns `I_Receiver`.
- **`None`** - Returns `null`.
- **`Err.Itf0`** - Returns `null`; `I_Entity = 0`.
### Signature

```
FUNCTION GetReceiver : Result  
VAR_INPUT  
    iEntity : I_Entity;  
    sTagId  : Str;  
END_VAR  
VAR_OUTPUT  
    iRec    : I_Receiver;  
END_VAR  
```

---
# Function: `GetSignal`
### Description
Searches an `I_Entity` for an `I_Signal` component matching the provided ID pattern.
### Results
- **`Ok`** - Returns `I_Signal`.
- **`None`** - Returns `null`.
- **`Err.Itf0`** - Returns `null`; `I_Entity = 0`.
### Signature

```
FUNCTION GetSignal : Result  
VAR_INPUT  
    iEntity : I_Entity;  
    sTagId  : Str;  
END_VAR  
VAR_OUTPUT  
    iSignal : I_Signal;  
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
    iSource : I_Component;  
END_VAR  
VAR_OUTPUT  
    iDest   : I_Receiver;  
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
    iSource : I_Component;  
END_VAR  
VAR_OUTPUT  
    iDest   : I_Signal;  
END_VAR  
```

---
# Interface: `I_Receiver`
### Description
Represents a receiver in the broadcast system. Implements methods for receiving events and pairing signals. Can be cast to `I_Component`.

---
### Method: `Pair`
**Description:** Pairs the receiver with a signal.  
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
    iSignal : I_Signal;  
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
    iSignal : I_Signal;  
END_VAR  
```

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
### Method: `Option`
**Description:** Sets a `Tag.Option` property of an internal tag. Chainable.  
**Signature:**
```
METHOD Option : REFERENCE TO Signal  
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
Represents a receiver in the broadcast system. Implements the necessary methods for receiving events and pairing signals.

---
### Method: `Pair`
**Description:** Pairs the receiver with a signal.  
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
    iSignal : I_Signal;  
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
    iSignal : I_Signal;  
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
### Method: `Option`
**Description:** Sets a `Tag.Option` property of an internal tag. Chainable.  
**Signature:**
```
METHOD Option : REFERENCE TO Signal  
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
# Function Block: `SignalProxy`

### Description
Assigns an interface pointer to an interface variable upon initialization.

---
### Method: `FB_Init`
**Signature:**
```
METHOD FB_Init: BOOL  
VAR_INPUT  
    bInitRetains : BOOL;  
    bInCopyCode  : BOOL;  
    iEmit        : I_SignalEmit;  
    refEmitProxy : REFERENCE TO I_SignalEmit;  
END_VAR  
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
    iSource : I_Arg;  
END_VAR  
VAR_OUTPUT  
    iDest   : I_Component;  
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
    iSource : I_Component;  
END_VAR  
VAR_OUTPUT  
    iDest   : I_Arg;  
END_VAR  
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
- **`None`** - Returns null, queue empty.
    **Signature:**
```
METHOD Pop : Result  
VAR_OUTPUT  
    iArg : I_Arg;  
END_VAR  
```

---

### Method: `Push`
**Description:** Adds a new argument to the queue. Advances the head pointer while maintaining a cyclic structure. Returns an overflow error if the queue is full.  
**Results:**
- **`Ok`** - Successful insertion.
- **`Err.Ovf`** - The queue is full.  
    **Signature:**
```
METHOD Push : Result  
VAR_INPUT  
    iArg : I_Arg;  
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
- **`None`** - Returns null, queue empty.
    **Signature:**
```
METHOD Pop : Result  
VAR_OUTPUT  
    iArg : I_Arg;  
END_VAR  
```

---
### Method: `Push`
**Description:** Adds a new argument to the queue. Advances the head pointer while maintaining a cyclic structure. Returns an overflow error if the queue is full.  
**Results:**
- **`Ok`** - Successfully adds `I_Arg` to the queue.
- **`Err.Ovf`** - The queue is full, insertion failed.  
    **Signature:**
```
METHOD Push : Result  
VAR_INPUT  
    iArg : I_Arg;  
END_VAR  
```

---
# Function Block: `ArgQueueProxy`
### Description
Assigns an interface pointer to an interface variable upon `FB_Init`.

---
### Method: `FB_Init`
```
METHOD FB_Init : BOOL  
VAR_INPUT  
    bInitRetains : BOOL;  
    bInCopyCode  : BOOL;  
    iQueue       : I_MutArgQueue;  
    refQueue     : REFERENCE TO I_MutArgQueue;  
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
    iArg   : I_Arg;  
    nIndex : UDINT;  
END_VAR  
```

---

### Method: `Get`
**Description:** Retrieves the `I_Arg` at the specified index.  
**Results:**
- **`Ok`** - Successfully retrieves the `I_Arg`.
- **`Err.Idx`** - Index is out of bounds.  
    **Signature:**
```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;  
END_VAR  
VAR_OUTPUT  
    iArg   : I_Arg;  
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
# Interface: `I_ArgList`
### Description
A list implementation for managing `I_Arg`.

---
### Method: `Get`
**Description:** Retrieves the `I_Arg` at the specified index.  
**Results:**
- **`Ok`** - Successfully retrieves the `I_Arg`.
- **`Err.Idx`** - Index is out of bounds.  
    **Signature:**

```
METHOD Get : Result  
VAR_INPUT  
    nIndex : UDINT;  
END_VAR  
VAR_OUTPUT  
    iArg   : I_Arg;  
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
    iArg   : I_Arg;  
    nIndex : UDINT;  
END_VAR  
```

---
# Function: `ArgToIRealtArg`
### Description
Casts `I_Arg` as `I_RealArg`.
### Results
- **`Ok`** - Successful cast.
- **`None`** - Returns `null`, cast failed.
### Signature
```
FUNCTION ArgToIRealtArg : Result  
VAR_INPUT  
    iArg : I_Arg;  
END_VAR  
VAR_OUTPUT  
    iVal : I_RealArg;  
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
# Function: `ArgToIDwordArg`
### Description
Casts `I_Arg` as `I_DwordArg`.
### Results
- **`Ok`** - Successful cast.
- **`None`** - Returns `null`, cast failed.
### Signature
```
FUNCTION ArgToIDwordArg : Result  
VAR_INPUT  
    iArg : I_Arg;  
END_VAR  
VAR_OUTPUT  
    iVal : I_DwordArg;  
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
# Function: `ArgToIBoolArg`
### Description
Casts `I_Arg` as `I_BoolArg`.
### Results
- **`Ok`** - Successful cast.
- **`None`** - Returns `null`, cast failed.
### Signature
```
FUNCTION ArgToIBoolArg : Result  
VAR_INPUT  
    iArg : I_Arg;  
END_VAR  
VAR_OUTPUT  
    iVal : I_BoolArg;  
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

<p align="center">
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Home">Home</a>
</p>