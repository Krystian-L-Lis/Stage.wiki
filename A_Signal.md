# Definition
_Implements `Debug.I_Debug`_

The function block allows for appending a signal into the signal list within the declaration block.

# Methods

## FB_Init
Initializes the function block by adding a signal to a signal list, allowing for initial configurations to be set directly within the declaration field. This method is useful for setting up signals with a list at the start of the program.

**Definition**
```
FB_Init : BOOL
VAR_INPUT
    bInitRetains : BOOL;
    bInCopyCode : BOOL;
    iSignalList : I_MutSignalList; // Interface for the signal list to add the signal to
    iSignal : I_Signal;           // Signal to be added to the signal list
END_VAR
```

**Example**
```pascal
// Declarations
signalList : I_MutSignalList;
signal   : I_Signal;
A_Signal : A_Signal(signalList, signal);
```

## ToDebug

_Implements `Debug.I_Debug.ToDebug`_

Returns the function block instance as an `I_Debug` pointer, allowing access to debugging functions.

**Definition**
```pascal
ToDebug : Debug.I_Debug
```