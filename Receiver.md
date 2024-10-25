## Definition
_Implements `I_Receiver`_

Allows a receiver to pair with signals to receive broadcasts and execute actions upon reception via the `I_Call` interface.

### `FB_Init(IN BOOL bInitRetains, BOOL bInCopyCode, I_Call iReceiver): BOOL`
Upon initialization it takes and saves the `I_Call` interface. Whenever the receiver receives signal it will call its `Call` method.

### `Pair(IN I_Signal iSignal): Results.Result`
Appends a Signal-Receiver pair to the broadcast channel. Pairs are stored in chunks, each chunk belonging to only one Signal. The chunk size is dynamic, and if it cannot be further extended, the system tries to find sufficient space for the whole chunk within the broadcast channel. If this fails, it returns an Error result. Any number of signals can be paired with any number of receivers.

> Note: Pairing without re-allocation is O(1), excluding checking for double pairs.

> Note: This framework does not use dynamic memory allocation. Everything happens within a pre-allocated memory slot.

> ToDo: Error codes.

### `Unpair(IN I_Signal iSignal): Results.Result`
Unpairs the signal from the receiver in O(1) time.

### Tag: Tags.I_Tag
Returns an interface pointer to internal `Tag` instance.

### ToDebug(): Debug.I_Debug
Returns function block instance as `I_Debug` pointer.

