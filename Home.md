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

### `I_SignalList`
_Extends `Debug.I_Debug`_
+ `Cap(): UDINT`
+ `GetByPos(UDINT nPos): Results.Result`
+ `GetByTag(Tags.I_Tag iTag): Results.Result`
+ `GetExtender(): SignalListExtender`
+ `IsReleased(): BOOL`
+ `Length(): UDINT`
+ `Release(): SignalListExtender`

### `I_MutSignalList`
_Extends `Debug.I_Debug`, `I_SignalList`_
+ `Extend(SignalListExtender fbSignalListExtend): Results.Result`
+ `Push(I_Signal iSignal): Results.Result`

### `SignalList`
_Implements `I_SignalList`, `I_MutSignalList`_
+ `Cap(): UDINT`
+ `Extend(SignalListExtender fbSignalListExtend): Results.Result`
+ `GetByPos(UDINT nPos): Results.Result`
+ `GetByTag(Tags.I_Tag iTag): Results.Result`
+ `GetExtender(): SignalListExtender`
+ `IsReleased(): BOOL`
+ `Length(): UDINT`
+ `Push(I_Signal iSignal): Results.Result`
+ `Release(): SignalListExtender`
+ `ToDebug(): Debug.I_Debug`

### `SignalListExtender`

### `I_ReceiverList`
_Extends `Debug.I_Debug`_
+ `Cap(): UDINT`
+ `GetByPos(UDINT nPos): Results.Result`
+ `GetByTag(Tags.I_Tag iTag): Results.Result`
+ `GetExtender(): ReceiverListExtender`
+ `IsReleased(): BOOL`
+ `Length(): UDINT`
+ `Release(): ReceiverListExtender`

### `I_MutReceiverList`
_Extends `Debug.I_Debug`, `I_ReceiverList`_
+ `Extend(ReceiverListExtender fbReceiverListExtend): Results.Result`
+ `Push(I_Receiver iRec): Results.Result`

### `ReceiverList`
_Implements `I_ReceiverList`, `I_MutReceiverList`_
+ `Cap(): UDINT`
+ `Extend(ReceiverListExtender fbReceiverListExtend): Results.Result`
+ `GetByPos(UDINT nPos): Results.Result`
+ `GetByTag(Tags.I_Tag iTag): Results.Result`
+ `GetExtender(): ReceiverListExtender`
+ `IsReleased(): BOOL`
+ `Length(): UDINT`
+ `Push(I_Receiver iRec): Results.Result`
+ `Release(): ReceiverListExtender`
+ `ToDebug(): Debug.I_Debug`

### `ReceiverListExtender`

### `FindSignal`
+ `FindSignal(I_SignalList iSignalList, Strings.Str sToFind): Results.Result`

### `FindRec`
+ `FindRec(I_ReceiverList iReceiverList, Strings.Str sToFind): Results.Result`

### `FindManySignals`
+ `FindManySignals(I_SignalList iSignalList, ANY nResultPou, ARRAY[*] OF Strings.Str sToFind): Results.Result`

### `FindManyRecs`
+ `FindManyRecs(I_ReceiverList iReceiverList, ANY nResultPou, ARRAY[*] OF Strings.Str sToFind): Results.Result`


