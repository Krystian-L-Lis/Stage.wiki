# Definition
_Extends `Debug.I_Debug`, `Tags.I_Tagged`_

The `I_SignalPairing` interface extends `Debug.I_Debug` and `Tags.I_Tagged`, providing methods exclusively for safe signal pairing. This interface allows a receiver to be securely integrated into a separate domain for signal management.

# Methods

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