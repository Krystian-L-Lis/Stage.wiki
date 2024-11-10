# Description

The `Receiver` function block implements the `I_Receiver` interface, enabling receivers to pair with signals for broadcast reception. The receiver executes actions upon receiving signals via the `I_Call` interface.

# Methods

## FB_Init
Initializes the receiver, accepting an `I_Call` interface to be saved for future use. When the receiver receives a signal, it triggers the `Call` method of the provided `I_Call` interface.

**Definition**
```pascal
FB_Init : BOOL
VAR_INPUT
    bInitRetains : BOOL;    // Indicates if retains should be initialized
    bInCopyCode : BOOL;     // Indicates if copy code is in use
    iReceiver : I_Call;     // The I_Call interface to be saved
END_VAR
```

**Example**
```pascal
// Declarations
receiver : Receiver;     // Receiver instance
caller : I_Call;         // Caller instance implementing I_Call interface
bInitialized : BOOL;     // Boolean to store initialization result

// Initialize the receiver with caller instance
bInitialized := receiver.FB_Init(TRUE, FALSE, caller);
```

## Pair
Pairs a signal with a receiver, enabling it to participate in the broadcast channel. Each Signal-Receiver pair is stored in chunks, with each chunk containing only one Signal. If additional space is required for a chunk, the system attempts to find adequate space within the broadcast channel. If allocation fails, it returns an Error result.

**Definition**
```pascal
Pair : Results.Result
VAR_INPUT
    iReceiver : I_Receiver; // The receiver to pair with the signal
END_VAR
```

**Example**
```pascal
// Declarations
signalPairing : I_SignalPairing;  // Signal pairing interface instance
receiver : I_Receiver;            // Receiver instance

// Pair the receiver with the signal via the pairing interface
signalPairing.Pair(receiver);
```

> **Note:** Pairing operates with a time complexity of O(1) unless checking for duplicate pairs.

> **Implementation Note:** Dynamic memory allocation is not used within this framework, so all operations are handled in a pre-allocated memory space.

## Unpair
Removes a pairing between a signal and a receiver in constant time, detaching the receiver from the broadcast channel.

**Definition**
```pascal
Unpair : Results.Result
VAR_INPUT
    iReceiver : I_Receiver; // The receiver to unpair from the signal
END_VAR
```

**Example**
```pascal
// Declarations
signalPairing : I_SignalPairing;  // Signal pairing interface instance
receiver : I_Receiver;            // Receiver instance

// Unpair the receiver from the signal
signalPairing.Unpair(receiver);
```

## ToDebug
Provides a debug interface pointer for the receiver instance.

**Definition**
```pascal
ToDebug : Debug.I_Debug
```