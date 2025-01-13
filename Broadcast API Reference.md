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
**Signature:**
```
METHOD Emit  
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
**Signature:**
```
METHOD Emit  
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

