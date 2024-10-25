## Broadcast

### `Param.nChannelSize`

### `I_Signal`
_Extends `Debug.I_Debug`, `Tags.I_Tagged`_
+ `Pair(IN I_Receiver iReceiver): Results.Result`
+ `Unpair(IN I_Receiver iReceiver): Results.Result`

### `Signal`
_Implements `I_Signal`_
+ `Emit(IN Tags.I_Tag iTag := THIS^.Tag)`
+ `EmitTo(IN I_Receiver iReceiver, IN Tags.I_Tag := THIS^.Tag): Results.Result`
+ `Option(IN Strings.Str sOption): REFERENCE TO Signal`
+ `Pair(IN I_Receiver iReceiver): Results.Result`
+ `Unpair(IN I_Receiver iReceiver): Results.Result`
+ `Tag: Tags.I_Tag`
+ `ToDebug(): Debug.I_Debug`

### `A_Signal`
_Implements `Debug.I_Debug`_
+ `FB_Init(IN BOOL bInitRetains, IN BOOL bInCopyCode, IN I_MutSignalList iSignalList, IN I_Signal iSignal): BOOL`
+ `ToDebug(): Debug.I_Debug`

### `I_Call`
_Extends `Debug.I_Debug`_
+ `Call(IN Tags.I_Tag iTag)`

### INTERNAL `I_ReceiverNode`
_Extends `Debug.I_Debug`, `Tags.I_Tagged`_

### `I_Receiver`
_Extends `I_ReceiverNode`_
+ `Pair(IN I_Signal iSignal): Results.Result`
+ `Unpair(IN I_Signal iSignal): Results.Result`

### `Receiver`
_Implements `I_ReceiverNode`, `I_Receiver`_
+ `FB_Init(IN BOOL bInitRetains, BOOL bInCopyCode, I_Call iReceiver): BOOL`
+ `Pair(IN I_Signal iSignal): Results.Result`
+ `Tag: Tags.I_Tag`
+ `ToDebug(): Debug.I_Debug`
+ `Unpair(IN I_Signal iSignal): Results.Result`

### `A_Receiver`
_Implements `Debug.I_Debug`_
+ `FB_Init(IN BOOL bInitRetains, BOOL bInCopyCode, I_MutReceiverList iReceiverList, I_Receiver iReceiver): BOOL`
+ `ToDebug(): Debug.I_Debug`

### `I_SignalList`
_Extends `Debug.I_Debug`_
+ `Cap(): UDINT`
+ `GetByPos(IN UDINT nPos, OUT I_Signal iSignal): Results.Result`
+ `GetByTag(IN Tags.I_Tag iTag, OUT I_Signal iSignal, OUT UDINT nPos): Results.Result`
+ `GetExtender(): SignalListExtender`
+ `IsReleased(): BOOL`
+ `Length(): UDINT`
+ `Release(): SignalListExtender`

### `I_MutSignalList`
_Extends `Debug.I_Debug`, `I_SignalList`_
+ `Extend(IN SignalListExtender fbSignalListExtend): Results.Result`
+ `Push(IN I_Signal iSignal, OUT UDINT nPos): Results.Result`

### `SignalList`
_Implements `I_SignalList`, `I_MutSignalList`_
+ `Cap(): UDINT`
+ `Extend(IN SignalListExtender fbSignalListExtend): Results.Result`
+ `GetByPos(IN UDINT nPos, OUT I_Signal iSignal): Results.Result`
+ `GetByTag(IN Tags.I_Tag iTag, OUT I_Signal iSignal, OUT UDINT nPos): Results.Result`
+ `GetExtender(): SignalListExtender`
+ `IsReleased(): BOOL`
+ `Length(): UDINT`
+ `Push(IN I_Signal iSignal, OUT UDINT nPos): Results.Result`
+ `Release(): SignalListExtender`
+ `ToDebug(): Debug.I_Debug`

### INTERNAL `SignalListExtender`

### `I_ReceiverList`
_Extends `Debug.I_Debug`_
+ `Cap(): UDINT`
+ `GetByPos(IN UDINT nPos, OUT I_Receiver iRec): Results.Result`
+ `GetByTag(IN Tags.I_Tag iTag, OUT I_Receiver iRec, OUT UDINT nPos): Results.Result`
+ `GetExtender(): ReceiverListExtender`
+ `IsReleased(): BOOL`
+ `Length(): UDINT`
+ `Release(): ReceiverListExtender`

### `I_MutReceiverList`
_Extends `Debug.I_Debug`, `I_ReceiverList`_
+ `Extend(IN ReceiverListExtender fbReceiverListExtend): Results.Result`
+ `Push(IN I_Receiver iRec, OUT UDINT nPos): Results.Result`

### `ReceiverList`
_Implements `I_ReceiverList`, `I_MutReceiverList`_
+ `Cap(): UDINT`
+ `Extend(IN ReceiverListExtender fbReceiverListExtend): Results.Result`
+ `GetByPos(IN UDINT nPos, OUT I_Receiver iRec): Results.Result`
+ `GetByTag(IN Tags.I_Tag iTag, OUT I_Receiver iRec, OUT UDINT nPos): Results.Result`
+ `GetExtender(): ReceiverListExtender`
+ `IsReleased(): BOOL`
+ `Length(): UDINT`
+ `Push(IN I_Receiver iRec, OUT UDINT nPos): Results.Result`
+ `Release(): ReceiverListExtender`
+ `ToDebug(): Debug.I_Debug`

### INTERNAL `ReceiverListExtender`

### `FindSignal`
+ `FindSignal(IN I_SignalList iSignalList, IN Strings.Str sToFind, OUT I_Signal iSignal): Results.Result`

### `FindRec`
+ `FindRec(IN I_ReceiverList iReceiverList, IN Strings.Str sToFind, OUT I_Receiver iRec): Results.Result`

### `FindManyRecs`
+ `FindManyRecs(IN I_ReceiverList iReceiverList, IN ANY nResultPou, IN ARRAY[*] OF Strings.Str sToFind): Results.Result`
> Experimental

### `FindManyRecs`
+ `FindManyRecs(IN I_ReceiverList iReceiverList, IN ANY nResultPou, IN ARRAY[*] OF Strings.Str sToFind): Results.Result`
> Experimental
