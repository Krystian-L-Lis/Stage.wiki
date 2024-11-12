# Definition
_Implements `Debug.I_Debug`_

The function block allows for appending a receiver into the receiver list within the declaration block.

# Methods

## FB_Init
Initializes the function block by adding a receiver to a receiver list, allowing for initial configurations to be set directly within the declaration field. This method is useful for setting up receivers with a list at the start of the program.

**Definition**
```
FB_Init : BOOL
VAR_INPUT
    bInitRetains : BOOL;
    bInCopyCode : BOOL;
    iReceiverList : I_MutReceiverList; // Interface for the receiver list to add the receiver to
    iReceiver : I_Receiver;           // Receiver to be added to the receiver list
END_VAR
```

**Example**
```pascal
// Declarations
receiverList : I_MutReceiverList;
receiver   : I_Receiver;
A_Receiver : A_Receiver(receiverList, receiver);
```

## ToDebug

_Implements `Debug.I_Debug.ToDebug`_

Returns the function block instance as an `I_Debug` pointer, allowing access to debugging functions.

**Definition**
```pascal
ToDebug : Debug.I_Debug
```