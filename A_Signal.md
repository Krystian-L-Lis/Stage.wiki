# Definition
_Implements `Debug.I_Debug`_

Providing initialization and debugging capabilities. The `FB_Init` method allows for the configuration of a signal list during initialization, enabling easy setup within the declaration field.

# Methods

## FB_Init
Initializes the function block by adding a signal to a signal list, allowing for initial configurations to be set directly within the declaration field. This method is useful for setting up signals with a list at the start of the program.

**Definition**
```pascal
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
signalList : I_MutSignalList;   // Instance of a mutable signal list
signal : I_Signal;              // Signal instance
debugFB : FB_Debug;             // Function block instance implementing Debug.I_Debug
bInitialized : BOOL;            // Boolean to store initialization result

// Initialize the function block with a signal and signal list
bInitialized := debugFB.FB_Init(TRUE, FALSE, signalList, signal);
```

## ToDebug
Returns the function block instance as an `I_Debug` pointer, allowing access to debugging functions.

**Definition**
```pascal
ToDebug : Debug.I_Debug
```