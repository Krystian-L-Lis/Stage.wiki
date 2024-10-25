# Dependencies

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

### `SignalListExtender`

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

### `ReceiverListExtender`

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

## Debug

### `Param.nMaxDebugArraySize`

### `DebugMsg`
+ `DebugMsg(IN I_Debug iDebug, IN Strings.Str sInfo)`

### `I_Debug`
+ `ToDebug(): I_Debug`

### `DebugLen`
+ `DebugLen(): UDINT`

### `DebugList`

## Domain
### `I_Domain`
_Extends `Debug.I_Debug`, `Tags.I_Tagged`_
+ `Flags: Flags.I_FlagList`
+ `Recs: Broadcast.I_ReceiverList`
+ `Signals: Broadcast.I_SignalList`
+ `Smgr: States.I_StateManager`

### `Domain`
_Implements `I_DomainNode`_
+ `Flags: Flags.I_FlagList`
+ `Recs: Broadcast.I_ReceiverList`
+ `Signals: Broadcast.I_SignalList`
+ `Smgr: States.I_StateManager`
+ `Tag: Tags.I_Tag`
+ `ToDebug(): Debug.I_Debug`
+ `FB_Init(IN BOOL bInitRetains, IN BOOL bInCopyCode, IN I_Domain iDomain): BOOL`

### `I_DomainIter`
+ `First(OUT I_Domain iDomain): Results.Result`
+ `Get(OUT I_Domain iDomain): Results.Result`
+ `GetPos(UDINT nPos, OUT I_Domain iDomain): Results.Result`
+ `Last(OUT I_Domain iDomain): Results.Result`
+ `Next(OUT I_Domain iDomain): Results.Result`
+ `Peek(OUT I_Domain iDomain): Results.Result`
+ `PeekBack(OUT I_Domain iDomain): Results.Result`
+ `PeekPos(UDINT nPos, OUT I_Domain iDomain): Results.Result`
+ `Prev(OUT I_Domain iDomain): Results.Result`

### `DomainIter`
+ `First(OUT I_Domain iDomain): Results.Result`
+ `Get(OUT I_Domain iDomain): Results.Result`
+ `GetPos(UDINT nPos, OUT I_Domain iDomain): Results.Result`
+ `Last(OUT I_Domain iDomain): Results.Result`
+ `Next(OUT I_Domain iDomain): Results.Result`
+ `Peek(OUT I_Domain iDomain): Results.Result`
+ `PeekBack(OUT I_Domain iDomain): Results.Result`
+ `PeekPos(IN UDINT nPos, OUT I_Domain iDomain): Results.Result`
+ `Prev(OUT I_Domain iDomain): Results.Result`

### `DomainBuffer`
+ `Has(IN I_Domain iDomain): BOOL`
+ `Pop(OUT I_Domain iDomain): Results.Result`
+ `Push(IN I_Domain iDomain): Results.Result`

## Flags
### `CFLAG`
_GVL CONSTANT_
+ `RISED: Strings.Str := 'Rised'`
+ `LOWERED: Strings.Str := 'Lowered'`

### `I_Flag`
_Extends `Debug.I_Debug`, `Tags.I_Tagged`_
+ `IsLowered(): BOOL`
+ `IsRised(): BOOL`
+ `Tag: Tags.I_Tag`
+ `ToDebug(): Debug.I_Debug`

### `Flag`
_Implements `I_Flag`_
+ `FB_Init(BOOL bInitRetains, BOOL bInCopyCode): BOOL`
+ `IsLowered(): BOOL`
+ `IsRised(): BOOL`
+ `Lower(): BOOL`
+ `Rise(): BOOL`
+ `Tag: Tags.I_Tag`
+ `ToDebug(): Debug.I_Debug`

### `A_Flag`
_Implements `Debug.I_Debug`_
+ `FB_Init(IN BOOL bInitRetains, IN BOOL bInCopyCode, IN I_MutFlagList iFlagList, IN I_Flag iFlag): BOOL`
+ `ToDebug(): Debug.I_Debug`

### `I_FlagList`
_Extends `Debug.I_Debug`_
+ `Cap(): UDINT`
+ `GetByPos(OUT I_Flag iFlag): Results.Result`
+ `GetByTag(IN Tags.I_Tag iTag, OUT I_Flag iFlag, OUT UDINT nPos): Results.Result`
+ `GetExtender(): FlagListExtender`
+ `IsReleased(): BOOL`
+ `Length(): UDINT`
+ `Release(): FlagListExtender`

### `I_MutFlagList`
_Extends `Debug.I_Debug`, `I_FlagList`_
+ `Extend(IN FlagListExtender fbFlagListExtend): Results.Result`
+ `Push(IN I_Flag iFlag, OUT UDINT nPos): Results.Result`

### `FlagList`
_Implements `I_FlagList`, `I_MutFlagList`_
+ `Cap(): UDINT`
+ `Extend(IN FlagListExtender fbFlagListExtend): Results.Result`
+ `GetByPos(IN UDINT nPos, OUT I_Flag iFlag): Results.Result`
+ `GetByTag(IN Tags.I_Tag iTag, OUT I_Flag iFlag, OUT UDINT nPos): Results.Result`
+ `GetExtender(): FlagListExtender`
+ `IsReleased(): BOOL`
+ `Length(): UDINT`
+ `Push(IN I_Flag iFlag, OUT UDINT nPos): Results.Result`
+ `Release(): FlagListExtender`
+ `ToDebug(): Debug.I_Debug`

### `FlagListExtender`

### `FindFlag`
+ `FindFlag(IN I_FlagList iFlagList, IN Strings.Str sToFind, OUT I_Flag iFlag): Results.Result`

### `FindManyFlags`
+ `FindManyFlags(IN I_FlagList iFlagList, IN ANY nResultPou, IN_OUT ARRAY[*] OF Strings.Str sToFind): Results.Result`
> Experimental
