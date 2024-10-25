Welcome to the Stage wiki!

***
## Broadcast
### `I_Signal`
_Extends `Debug.I_Debug`, `Tags.I_Tagged`_
+ `Pair(I_Receiver iReceiver): Results.Result`
+ `Unpair(I_Receiver iReceiver): Results.Result`

### `Signal`
_Implements `I_Signal`_
+ `Emit(Tags.I_Tag iTag := THIS^.Tag)`
+ `EmitTo(I_Receiver iReceiver, Tags.I_Tag := THIS^.Tag): Results.Result`
+ `Option(Strings.Str sOption): REFERENCE TO Signal`
+ `Pair(I_Receiver): Results.Result`
+ `Unpair(I_Receiver iReceiver): Results.Result`
+ `Tag: Tags.I_Tag`
+ `ToDebug(): Debug.I_Debug`

### `A_Signal`
_Implements `Debug.I_Debug`_
+ `FB_Init(BOOL bInitRetains, BOOL bInCopyCode, I_MutSignalList iSignalList, I_Signal iSignal): BOOL`
+ `ToDebug(): Debug.I_Debug`

### `I_Call`
_Extends `Debug.I_Debug`_
+ `Call(Tags.I_Tag iTag)`

### INTERNAL `I_ReceiverNode`
_Extends `Debug.I_Debug`, `Tags.I_Tagged`_

### `I_Receiver`
_Extends `I_ReceiverNode`_
+ `Pair(I_Signal iSignal): Results.Result`
+ `Unpair(I_Signal iSignal): Results.Result`

### `Receiver`
_Implements `I_ReceiverNode`, `I_Receiver`_
+ `FB_Init(BOOL bInitRetains, BOOL bInCopyCode, I_Call iReceiver): BOOL`
+ `Pair(I_Signal iSignal): Results.Result`
+ `Tag: Tags.I_Tag`
+ `ToDebug(): Debug.I_Debug`
+ `Unpair(I_Signal iSignal): Results.Result`

### `A_Receiver`
_Implements `Debug.I_Debug`_
+ `FB_Init(BOOL bInitRetains, BOOL bInCopyCode, I_MutReceiverList iReceiverList, I_Receiver iReceiver): BOOL`
+ `ToDebug(): Debug.I_Debug`

