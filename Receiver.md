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
Pairs the receiver with a signal, enabling it to receive broadcasts.

**Definition**
```pascal
Pair : Results.Result
VAR_INPUT
    iSignal : I_Signal; // Signal to pair with the receiver
END_VAR
```

**Example**
```pascal
// Declarations
receiver : Receiver;    // Receiver instance
signal : Signal;        // Signal instance

// Pair the receiver with the signal
receiver.Pair(signal);
```

> **Note:** Pairing receivers is an efficient O(1) operation unless checking for duplicate pairs.

## Unpair
Removes the pairing between the receiver and a signal in constant time.

**Definition**
```pascal
Unpair : Results.Result
VAR_INPUT
    iSignal : I_Signal; // Signal to unpair from the receiver
END_VAR
```

**Example**
```pascal
// Declarations
receiver : Receiver;    // Receiver instance
signal : Signal;        // Signal instance

// Unpair the receiver from the signal
receiver.Unpair(signal);
```

## ToDebug
Provides a debug interface pointer for the receiver instance.

**Definition**
```pascal
ToDebug : Debug.I_Debug
```