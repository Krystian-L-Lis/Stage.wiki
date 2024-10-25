## Definition
_Implements `I_Receiver`_

Allows a receiver to pair with signals to receive broadcasts and execute actions upon reception via the `I_Call` interface.

### `FB_Init(IN BOOL bInitRetains, BOOL bInCopyCode, I_Call iReceiver): BOOL`



### `Pair(IN I_Signal iSignal): Results.Result`

### `Unpair(IN I_Signal iSignal): Results.Result`

### `Tag: Tags.I_Tag`

### `ToDebug(): Debug.I_Debug`

