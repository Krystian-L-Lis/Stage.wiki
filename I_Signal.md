## Definition
_Extends `Debug.I_Debug`, `Tags.I_Tagged`_

An interface exclusively used for receiver pairing. It allows a signal to be safely injected into a foreign domain without exposing methods that could alter the signal's behavior, such as emitting. By restricting access to only pairing `Pair` and unpairing `Unpair` methods, it ensures the signal's integrity and prevents unauthorized operations.

### `Pair(IN I_Receiver iReceiver): Results.Result`
Method used for pairing Receiver.

### `Unpair(IN I_Receiver iReceiver): Results.Result`
Method used for unpairing Receiver.