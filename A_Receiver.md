## Definition
_Implements `Debug.I_Debug`_

### `FB_Init(IN BOOL bInitRetains, IN BOOL bInCopyCode, IN I_MutReceiverList iReceiverList, IN I_Receiver iReceiver): BOOL`
Adds receiver to receiver list during initialization, so that all initial configuration can be written within declaration field.

### `ToDebug(): Debug.I_Debug`
Returns function blocks instance as I_Debug pointer.