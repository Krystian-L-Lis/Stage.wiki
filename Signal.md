# Description

_Implements `I_Signal`, which extends `Debug.I_Debug`, `Tags.I_Tagged`_

The `Signal` function block implements the `I_Signal` interface, providing methods for emitting signals to paired receivers or specific receivers. It allows managing the internal tag `Option` property and controls receiver pairings through the `Pair` and `Unpair` methods.

# Methods

## Emit

Emits a signal across all paired receivers on the broadcast channel.

**Definition**
```
Emit : VOID
VAR_INPUT
    iTag : Tags.I_Tag := THIS^.Tag; // The tag to emit with the signal (default: 0 or internal Tag instance)
END_VAR
```

**Example**
```
// Declarations
signal : Signal;         // Signal instance
receiver : Receiver;     // Receiver instance

// Pair the receiver with the signal
signal.Pair(receiver);

// Emit the signal to all paired receivers
signal.Emit();
```

## EmitTo

Emits a signal only to a specified receiver, bypassing the broadcast channel.

**Definition**
```pascal
EmitTo : Results.Result
VAR_INPUT
    iReceiver : I_Receiver;       // Receiver to emit the signal to
    iTag : Tags.I_Tag := THIS^.Tag; // The tag to emit (default: internal Tag instance)
END_VAR
```

**Example**
```pascal
// Declarations
signal : Signal;         // Signal instance
specificReceiver : Receiver; // Specific receiver instance

// Emit the signal only to specificReceiver
signal.EmitTo(specificReceiver);
```

## Option

Updates the `Option` property of the internal tag.

**Definition**
```pascal
Option : REFERENCE TO Signal
VAR_INPUT
    sOption : Strings.Str; // Option string to update internal Tag's option property
END_VAR
```

**Example**
```pascal
// Declarations
signal : Signal;     // Signal instance

// Set the Option property of the internal Tag
signal.Option('OptionValue');
```

## Pair

_Implements `I_Signal.Pair`_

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
signalPairing : I_Signal;  // Signal pairing interface instance
receiver : I_Receiver;            // Receiver instance

// Pair the receiver with the signal via the pairing interface
signal.Pair(receiver);
```

> **Note:** Pairing operates with a time complexity of O(1) unless checking for duplicate pairs.

> **Implementation Note:** Dynamic memory allocation is not used within this framework, so all operations are handled in a pre-allocated memory space.

## Unpair

_Implements `I_Signal.Unpair`_

Removes the pairing between the signal and a receiver.

**Definition**
```pascal
Unpair : Results.Result
VAR_INPUT
    iReceiver : I_Receiver; // Receiver to unpair from the signal
END_VAR
```

**Example**
```pascal
// Declarations
signal : Signal;        // Signal instance
receiver : Receiver;    // Receiver to unpair

// Unpair the signal from a receiver
signal.Unpair(receiver);
```

> **Warning:** Unpairing changes the call order of paired receivers.

## ToDebug
_Implements `Debug.I_Debug.ToDebug`_

Provides a debug interface pointer for the signal instance.

**Definition**
```
ToDebug : Debug.I_Debug
```

## Tag
_Implements `Tags.I_Tagged.Tag`_

Allows access to `I_Tag` interface of the internal instance of `Tag`.

**Definition**
```
Tag : Tags.I_Tag
```