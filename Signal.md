# Description

The `Signal` function block implements the `I_Signal` interface, providing methods for emitting signals to paired receivers or specific receivers. It allows managing the internal tag `Option` property and controls receiver pairings through the `Pair` and `Unpair` methods.

## Methods

### Emit
Emits a signal across all paired receivers on the broadcast channel.

**Definition**
```pascal
Emit : VOID
VAR_INPUT
    iTag : Tags.I_Tag := THIS^.Tag; // The tag to emit with the signal (default: 0 or internal Tag instance)
END_VAR
```

**Example**
```pascal
// Declarations
signal : Signal;         // Signal instance
receiver : Receiver;     // Receiver instance

// Pair the receiver with the signal
signal.Pair(receiver);

// Emit the signal to all paired receivers
signal.Emit();
```

### EmitTo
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

### Option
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

### Pair
Pairs the signal with a receiver, allowing it to receive emitted signals.

**Definition**
```pascal
Pair : Results.Result
VAR_INPUT
    iReceiver : I_Receiver; // Receiver to pair with the signal
END_VAR
```

**Example**
```pascal
// Declarations
signal : Signal;        // Signal instance
receiver : Receiver;    // Receiver instance

// Pair the signal with receiver
signal.Pair(receiver);
```

> **Note:** Pairing receivers is an efficient O(1) operation unless checking for double pairs.

### Unpair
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

### Tag
Retrieves a pointer to the internal tag instance.

### ToDebug
Provides a debug interface pointer for the signal instance.

**Definition**
```pascal
ToDebug : Debug.I_Debug
```