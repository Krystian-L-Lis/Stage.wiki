## Definition
_Extends `Debug.I_Debug`, `Tags.I_Tagged`_

An interface exclusively used for signal pairing. It allows a receiver to be safely injected into a foreign domain.

### `Pair(IN I_Receiver iReceiver): Results.Result`
Appends a Signal-Receiver pair to the broadcast channel. Pairs are stored in chunks, each chunk belonging to only one Signal. The chunk size is dynamic, and if it cannot be further extended, the system tries to find sufficient space for the whole chunk within the broadcast channel. If this fails, it returns an Error result. Any number of signals can be paired with any number of receivers.

> Note: Pairing without re-allocation is O(1), excluding checking for double pairs.

> Note: This framework does not use dynamic memory allocation. Everything happens within a pre-allocated memory slot.

> ToDo: Error codes.

### `Unpair(IN I_Receiver iReceiver): Results.Result`
Unpairs the signal from the receiver in O(1) time.