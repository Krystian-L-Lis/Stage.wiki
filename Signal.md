## Definition
_Implements `I_Signal`_

This function block can emit signals to paired receivers using the `Emit` method or to a specific receiver using `EmitTo`. It allows changing its internal tag `Option` property through the `Option` method and manages receiver pairings with `Pair` and `Unpair`.

### `Emit(IN Tags.I_Tag iTag := THIS^.Tag)`
Used for emitting a signal. It traverses the broadcast channel and calls internal methods of each paired receiver.
By default, it emits an internal `Tag` instance, but this behavior may be overridden with any other `I_Tag` interface.

### `EmitTo(IN I_Receiver iReceiver, IN Tags.I_Tag := THIS^.Tag): Results.Result`
Used for emitting a signal only to a specific receiver. It does not traverse the broadcast channel and calls only the specified receiver.
By default, it emits an internal `Tag` instance, but this behavior may be overridden with any other `I_Tag` interface.

### `Option(IN Strings.Str sOption): REFERENCE TO Signal`
Modifies the `Option` property of an internal `Tag` instance.

### `Pair(IN I_Receiver iReceiver): Results.Result`
Appends a Signal-Receiver pair to the broadcast channel. Pairs are stored in chunks, each chunk belonging to only one Signal. The chunk size is dynamic, and if it cannot be further extended, the system tries to find sufficient space for the whole chunk within the broadcast channel. If this fails, it returns an Error result. Any number of signals can be paired with any number of receivers.

> Note: Pairing without re-allocation is O(1), excluding checking for double pairs.

> Note: This framework does not use dynamic memory allocation. Everything happens within a pre-allocated memory slot.

> ToDo: Error codes.

### `Unpair(IN I_Receiver iReceiver): Results.Result`
Unpairs the signal from the receiver in O(1) time.

> Warning: It changes the order of calls! Normally, receivers are called in the order of pairing, but this shifts this order.

### `Tag: Tags.I_Tag`
Returns an interface pointer to internal `Tag` instance.

### `ToDebug(): Debug.I_Debug`
Returns function block instance as `I_Debug` pointer.