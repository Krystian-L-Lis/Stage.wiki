## [`Broadcast`](https://github.com/Krystian-L-Lis/Stage/wiki/Broadcast)

### `Param.nChannelSize`
Defines the size of the maximum number of Signal-Receiver pairings.

Default value: 100.

### [`I_Signal`](https://github.com/Krystian-L-Lis/Stage/wiki/Signal)
_Extends `Debug.I_Debug`, `Tags.I_Tagged`_
+ [`Pair(IN I_Receiver iReceiver): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/Signal#pair)
+ [`Unpair(IN I_Receiver iReceiver): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/Signal#unpair)

### [`Signal`](https://github.com/Krystian-L-Lis/Stage/wiki/Signal)
_Implements `I_Signal`_
+ [`Emit(IN Tags.I_Tag iTag := THIS^.Tag)`](https://github.com/Krystian-L-Lis/Stage/wiki/Signal#emit)
+ [`EmitTo(IN I_Receiver iReceiver, IN Tags.I_Tag := THIS^.Tag): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/Signal#emitto)
+ [`Option(IN Strings.Str sOption): REFERENCE TO Signal`](https://github.com/Krystian-L-Lis/Stage/wiki/Signal#option)
+ [`Pair(IN I_Receiver iReceiver): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/Signal#pair)
+ [`Unpair(IN I_Receiver iReceiver): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/Signal#unpair)
+ [`Tag: Tags.I_Tag`](https://github.com/Krystian-L-Lis/Stage/wiki/Signal#tag)
+ [`ToDebug(): Debug.I_Debug`](https://github.com/Krystian-L-Lis/Stage/wiki/Signal#todebug)

### [`A_Signal`](https://github.com/Krystian-L-Lis/Stage/wiki/A_Signal)
_Implements `Debug.I_Debug`_
+ [`FB_Init(IN BOOL bInitRetains, IN BOOL bInCopyCode, IN I_MutSignalList iSignalList, IN I_Signal iSignal): BOOL`](https://github.com/Krystian-L-Lis/Stage/wiki/A_Signal#fb_init)
+ [`ToDebug(): Debug.I_Debug`](https://github.com/Krystian-L-Lis/Stage/wiki/A_Signal#todebug)

### [`I_Call`](https://github.com/Krystian-L-Lis/Stage/wiki/I_Call)
_Extends `Debug.I_Debug`_
+ [`Call(IN Tags.I_Tag iTag)`](https://github.com/Krystian-L-Lis/Stage/wiki/I_Call#call)

### [`I_Receiver`](https://github.com/Krystian-L-Lis/Stage/wiki/Receiver)
_Extends `I_ReceiverNode`, `Debug.I_Debug`, `Tags.I_Tagged`_
+ [`Pair(IN I_Signal iSignal): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/Receiver#pair)
+ [`Unpair(IN I_Signal iSignal): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/Receiver#unpair)

### [`Receiver`](https://github.com/Krystian-L-Lis/Stage/wiki/Receiver)
_Implements `I_ReceiverNode`, `I_Receiver`_
+ [`FB_Init(IN BOOL bInitRetains, BOOL bInCopyCode, I_Call iReceiver): BOOL`](https://github.com/Krystian-L-Lis/Stage/wiki/Receiver#fb_init)
+ [`Pair(IN I_Signal iSignal): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/Receiver#pair)
+ [`Tag: Tags.I_Tag`](https://github.com/Krystian-L-Lis/Stage/wiki/Receiver#tag)
+ [`ToDebug(): Debug.I_Debug`](https://github.com/Krystian-L-Lis/Stage/wiki/Receiver#todebug)
+ [`Unpair(IN I_Signal iSignal): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/Receiver#unpair)

### [`A_Receiver`](https://github.com/Krystian-L-Lis/Stage/wiki/A_Receiver)
_Implements `Debug.I_Debug`_
+ [`FB_Init(IN BOOL bInitRetains, BOOL bInCopyCode, I_MutReceiverList iReceiverList, I_Receiver iReceiver): BOOL`](https://github.com/Krystian-L-Lis/Stage/wiki/A_Receiver#fb_init)
+ [`ToDebug(): Debug.I_Debug`](https://github.com/Krystian-L-Lis/Stage/wiki/A_Receiver#todebug)

### [`I_SignalList`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList)
_Extends `Debug.I_Debug`_
+ [`Cap(): UDINT`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#cap)
+ [`GetByPos(IN UDINT nPos, OUT I_Signal iSignal): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#getbypos)
+ [`GetByTag(IN Tags.I_Tag iTag, OUT I_Signal iSignal, OUT UDINT nPos): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#getbytag)
+ [`GetExtender(): SignalListExtender`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#getextender)
+ [`IsReleased(): BOOL`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#isreleased)
+ [`Length(): UDINT`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#length)
+ [`Release(): SignalListExtender`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#release)

### [`I_MutSignalList`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList)
_Extends `Debug.I_Debug`, `I_SignalList`_
+ [`Extend(IN SignalListExtender fbSignalListExtend): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#extend)
+ [`Push(IN I_Signal iSignal, OUT UDINT nPos): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#push)

### [`SignalList`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList)
_Implements `I_SignalList`, `I_MutSignalList`_
+ [`Cap(): UDINT`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#cap)
+ [`Extend(IN SignalListExtender fbSignalListExtend): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#extend)
+ [`GetByPos(IN UDINT nPos, OUT I_Signal iSignal): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#getbypos)
+ [`GetByTag(IN Tags.I_Tag iTag, OUT I_Signal iSignal, OUT UDINT nPos): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#getbytag)
+ [`GetExtender(): SignalListExtender`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#getextender)
+ [`IsReleased(): BOOL`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#isreleased)
+ [`Length(): UDINT`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#length)
+ [`Push(IN I_Signal iSignal, OUT UDINT nPos): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#push)
+ [`Release(): SignalListExtender`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#release)
+ [`ToDebug(): Debug.I_Debug`](https://github.com/Krystian-L-Lis/Stage/wiki/SignalList#todebug)

### [`I_ReceiverList`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList)
_Extends `Debug.I_Debug`_
+ [`Cap(): UDINT`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#cap)
+ [`GetByPos(IN UDINT nPos, OUT I_Receiver iRec): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#getbypos)
+ [`GetByTag(IN Tags.I_Tag iTag, OUT I_Receiver iRec, OUT UDINT nPos): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#getbytag)
+ [`GetExtender(): ReceiverListExtender`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#getextender)
+ [`IsReleased(): BOOL`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#isreleased)
+ [`Length(): UDINT`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#length)
+ [`Release(): ReceiverListExtender`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#release)

### [`I_MutReceiverList`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList)
_Extends `Debug.I_Debug`, `I_ReceiverList`_
+ [`Extend(IN ReceiverListExtender fbReceiverListExtend): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#extend)
+ [`Push(IN I_Receiver iRec, OUT UDINT nPos): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#push)

### [`ReceiverList`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList)
_Implements `I_ReceiverList`, `I_MutReceiverList`_
+ [`Cap(): UDINT`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#cap)
+ [`Extend(IN ReceiverListExtender fbReceiverListExtend): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#extend)
+ [`GetByPos(IN UDINT nPos, OUT I_Receiver iRec): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#getbypos)
+ [`GetByTag(IN Tags.I_Tag iTag, OUT I_Receiver iRec, OUT UDINT nPos): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#getbytag)
+ [`GetExtender(): ReceiverListExtender`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#getextender)
+ [`IsReleased(): BOOL`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#isreleased)
+ [`Length(): UDINT`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#length)
+ [`Push(IN I_Receiver iRec, OUT UDINT nPos): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#push)
+ [`Release(): ReceiverListExtender`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#release)
+ [`ToDebug(): Debug.I_Debug`](https://github.com/Krystian-L-Lis/Stage/wiki/ReceiverList#todebug)

### [`FindSignal`](https://github.com/Krystian-L-Lis/Stage/wiki/FindSignal)
+ [`FindSignal(IN I_SignalList iSignalList, IN Strings.Str sToFind, OUT I_Signal iSignal): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/FindSignal#findsignal)

### [`FindRec`](https://github.com/Krystian-L-Lis/Stage/wiki/FindRec)
+ [`FindRec(IN I_ReceiverList iReceiverList, IN Strings.Str sToFind, OUT I_Receiver iReceiver): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/FindRec#findrec)

### [`FindManySignals`](https://github.com/Krystian-L-Lis/Stage/wiki/FindManySignals)
+ [`FindManySignals(IN I_SignalList iSignalList, IN ANY nResultPou, IN_OUT ARRAY[*] OF Strings.Str sToFind): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/FindManySignals#findmanysignals)

> **Warning**: This function is experimental and may modify `sToFind` even if an error is returned.

### [`FindManyRecs`](https://github.com/Krystian-L-Lis/Stage/wiki/FindManyRecs)
+ [`FindManyRecs(IN I_ReceiverList iReceiverList, IN ANY nResultPou, IN_OUT ARRAY[*] OF Strings.Str sToFind): Results.Result`](https://github.com/Krystian-L-Lis/Stage/wiki/FindManyRecs#findmanyrecs)

> **Warning**: This function is experimental and may modify `sToFind` even if an error is returned.

## [`Debug`](https://github.com/Krystian-L-Lis/Stage/wiki/Debug)

### `Param.nMaxDebugArraySize`

Defines the size of the maximum number of debug messages pairings.

Default value: 10.

### [`DebugMsg`](https://github.com/Krystian-L-Lis/Stage/wiki/DebugMsg)
+ `DebugMsg(IN I_Debug iDebug, IN Strings.Str sInfo)`

### [`I_Debug`](https://github.com/Krystian-L-Lis/Stage/wiki/I_Debug)
+ `ToDebug(): I_Debug`

### [`DebugLen`](https://github.com/Krystian-L-Lis/Stage/wiki/DebugLen)
+ `DebugLen(): UDINT`

### [`DebugList`](https://github.com/Krystian-L-Lis/Stage/wiki/DebugList)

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

### `FindFlag`
+ `FindFlag(IN I_FlagList iFlagList, IN Strings.Str sToFind, OUT I_Flag iFlag): Results.Result`

### `FindManyFlags`
+ `FindManyFlags(IN I_FlagList iFlagList, IN ANY nResultPou, IN_OUT ARRAY[*] OF Strings.Str sToFind): Results.Result`
> Experimental

## Parameters
### `BOOL_Param`
+ `val: BOOL` _(Persistent input)_

### `DINT_Param`
+ `val: DINT` _(Persistent input)_

### `LREAL_Param`
+ `val: LREAL` _(Persistent input)_

### `REAL_Param`
+ `val: REAL` _(Persistent input)_

### `STR_Param`
+ `val: Strings.Str` _(Persistent input)_

### `TIME_Param`
+ `val: TIME` _(Persistent input)_

### `UDINT_Param`
+ `val: UDINT` _(Persistent input)_

## Results
### `GenericResult`
_GVL CONSTANT_
+ `None: Result := 0`
+ `Ok: Result := 1`
+ `Error: Result := -1`

### `Err`
_GVL CONSTANT_
+ `Itf0: Result := -2`
+ `Str0: Result := -3`
+ `ItfEq: Result := -4`
+ `NoMatch: Result := -5`
+ `Ptr0: Result := -6`
+ `InvRef: Result := -7`
+ `Ovf: Result := -8`
+ `Udf: Result := -9`
+ `Idx: Result := -10`
+ `TcLib: Result := -11`
+ `InfLoop: Result := -12`

### `Result`
_Alias INT_

### `IsErr`
+ `IsErr(IN Result eResult): BOOL`
+ `eCarry: Result`

### `IsNone`
+ `IsNone(IN Result eResult): BOOL`
+ `eCarry: Result`

### `IsNotNull`
+ `IsNotNull(IN ANY anyPtrType): BOOL`

### `IsOk`
+ `IsOk(IN Result eResult): BOOL`
+ `eCarry: Result`

### `IsSome`
+ `IsSome(IN Result eResult): BOOL`
+ `eCarry: Result`

### `IsNull`
+ `IsNull(IN ANY anyPtrType): BOOL`

## Rt
### `I_Execute`
_Extends `Debug.I_Debug`_
+ `Execute()`

### `Execute`
_Implements `Debug.I_Debug`_
+ `ToDebug(): Debug.I_Debug`

## States
### `CState`
+ `SUCCESS: Strings.Str`
+ `FAIL: Strings.Str`
+ `SAME: Strings.Str`

### `I_State`
_Extends `Debug.I_Debug`, `Tags.I_Tagged`_
+ `CanActivate(): BOOL`
+ `CanDeactivate(): BOOL`
+ `OnExecute()`
+ `OnExit()`
+ `OnInit()`
+ `Tag: Tags.I_Tag`

### `State`
_Implements `I_State`_
+ `CanActivate(): BOOL`
+ `CanDeactivate(): BOOL`
+ `OnExecute()`
+ `OnExit()`
+ `OnInit()`
+ `Tag: Tags.I_Tag`

### `I_StateRepo`
_Extends `Debug.I_Debug`_
+ `Cap(): UDINT`
+ `GetByPos(IN UDINT nPos, OUT I_State iState): Results.Result`
+ `GetByTag(IN Tags.I_Tag iTag, OUT I_State iState): Results.Result`
+ `Length(): UDINT`
+ `Push(IN I_State iState, OUT UDINT nPos): Results.Result`

### `StateRepo`
_Implements `I_StateRepo`_
+ `Cap(): UDINT`
+ `GetByPos(IN UDINT nPos, OUT I_State iState): Results.Result`
+ `GetByTag(IN Tags.I_Tag iTag, OUT I_State iState): Results.Result`
+ `Length(): UDINT`
+ `Push(IN I_State iState, OUT UDINT nPos): Results.Result`
+ `ToDebug(): Debug.I_Debug`

### `I_StateMachine`
_Extends `Debug.I_Debug`, `Tags.I_Tagged`_
+ `ChangeState(IN I_State iNewState, OUT I_State iOldState): Results.Result`
+ `GetState(): I_State`

### `StateMachine`
_Implements `I_StateMachine`, `Rt.I_Execute`_
+ `ChangeState(IN I_State iNewState, OUT I_State iOldState): Results.Result`
+ `Execute()`
+ `GetState(): I_State`
+ `Tag: Tags.I_Tag`
+ `ToDebug(): Debug.I_Debug`

### `I_StateRepo`
_Extends `Debug.I_Debug`_
+ `Cap(): UDINT`
+ `GetByPos(IN UDINT nPos, OUT I_State iState): Results.Result`
+ `GetByTag(IN Tags.I_Tag iTag, OUT I_State iState): Results.Result`
+ `Length(): UDINT`
+ `Push(IN I_State iState, OUT UDINT nPos): Results.Result`

### `StateRepo`
_Implements `I_StateRepo`_
+ `Cap(): UDINT`
+ `GetByPos(IN UDINT nPos, OUT I_State iState): Results.Result`
+ `GetByTag(IN Tags.I_Tag iTag, OUT I_State iState): Results.Result`
+ `Length(): UDINT`
+ `Push(IN I_State iState, OUT UDINT nPos): Results.Result`
+ `ToDebug(): Debug.I_Debug`

### `I_StateBuffer`
_Extends `Debug.I_Debug`_
+ `Cap(): UDINT`
+ `Length(): UDINT`
+ `Pop(OUT I_State iState): Results.Result`
+ `Push(IN I_State iState): Results.Result`

### `StateBuffer`
_Implements `I_StateBuffer`_
+ `Cap(): UDINT`
+ `Length(): UDINT`
+ `Pop(OUT I_State iState): Results.Result`
+ `Push(IN I_State iState): Results.Result`
+ `ToDebug(): Debug.I_Debug`

### `I_StateManager`
_Extends `Debug.I_Debug`_
+ `Current: Tags.I_Tag`
+ `Get(IN UDINT nPos, OUT Tags.I_Tag iTag): Results.Result`
+ `GetOnChange(): Broadcast.I_Signal`
+ `Pretender: Tags.I_Tag`
+ `Previous: Tags.I_Tag`
+ `Request(IN Tags.I_Tag iTag): Results.Result`

### `StateManager`
_Implements `Rt.I_Execute`, `I_StateManager`, `Debug.I_Debug`_
+ `Current: Tags.I_Tag`
+ `Get(IN UDINT nPos, OUT Tags.I_Tag iTag): Results.Result`
+ `GetOnChange(): Broadcast.I_Signal`
+ `Pretender: Tags.I_Tag`
+ `Previous: Tags.I_Tag`
+ `Request(IN Tags.I_Tag iTag): Results.Result`
+ `ToDebug(): Debug.I_Debug`

### `A_StateManager`
_Implements `Debug.I_Debug`_
+ `ToDebug(): Debug.I_Debug`

### `FindState`
+ `FindState(IN I_StateManager iSmgr, IN Strings.Str sToFind, OUT Tags.I_Tag iTag): Results.Result`

### `FindManyState`
+ `FindManyState(IN I_StateManager iSmgr, IN ANY nResultPou, IN_OUT ARRAY[*] OF Strings.Str sToFind): Results.Result`
> Experimental

### `StateRequest`
+ `Request(IN Strings.Str sPartialIdToRequest)`

### `StateTrace`
_Implements `I_Call`_
+ `Call(IN Broadcast.Tags.I_Tag iTag)`
+ `Pop(OUT StateTraceItem stItem): Results.Result`
+ `ToDebug(): Debug.I_Debug`

### `StateTraceItem`
+ `iPretender: Tags.I_Tag`
+ `iCurrent: Tags.I_Tag`
+ `iPrevious: Tags.I_Tag`
+ `bSuccess: BOOL`
+ `nTimestamp: ULINT`

## Strings
### `Ch`
_Alias STRING(1)_

### `Str`
_Alias STRING(255)_

### `Strb`
_Implements `I_Strb`_
+ `Append(IN Str sToAdd): I_Strb`
+ `FindFirstAfter(IN Str sToFind, IN INT nPosition := 1, OUT INT nStart, OUT INT nEnd): I_Strb`
+ `FindLastBefore(IN Str sToFind, IN INT nPosition := 256, OUT INT nStart, OUT INT nEnd): I_Strb`
+ `HasAfter(IN Str sToFind, IN INT nPosition := 0): BOOL`
+ `HasBefore(IN Str sToFind, IN INT nPosition := 256): BOOL`
+ `Inject(IN INT nPosition, IN Str sToInject): I_Strb`
+ `IsEmpty(): BOOL`
+ `Length(): INT`
+ `Prepend(IN Str sToAdd): I_Strb`
+ `Read(): Str`
+ `Remove(IN INT nLength, IN INT nPosition): I_Strb`
+ `Set(IN Str sLiteral): I_Strb`
+ `Slice(IN INT nPosition, IN INT nLength, OUT Strb sSlice): I_Strb`
+ `Split(IN INT nPosition, OUT Strb sLeft, OUT Strb sRight): I_Strb`

### `Strf`
+ `Float(IN ANY_REAL rValue, IN USINT nTrailingZeroes := 0, IN USINT nLeadingZeroes := 0): Str`
+ `Integer(IN ANY_INT nValue, IN USINT nLeadingZeroes := 0): Str`
+ `Padding(IN Str sValue, IN USINT nLeftPadding := 0, IN USINT nRightPadding := 0, IN Ch sFillChar := ' '): Str`
+ `SimpleTime(IN TIME tValue, IN Str sMinUnit := 'MS', IN Str sMaxUnit := 'S'): Str`

## Tags
### `I_Tag`
_Extends `Debug.I_Debug`_
+ `Cache: UDINT`
+ `Option: Strings.Str`
+ `Owner: I_TagOwner`
+ `Self: I_Tag`
+ `GetId(): Strings.Str`
+ `Join(IN I_TagOwner iOwner, IN UDINT nCache): Results.Result`
+ `Leave(IN I_TagOwner iOwner): Results.Result`

### `Tag`
_Implements `I_Tag`_
+ `Cache: UDINT`
+ `Option: Strings.Str`
+ `Owner: I_TagOwner`
+ `Self: I_Tag`
+ `GetId(): Strings.Str`
+ `Join(IN I_TagOwner iOwner, IN UDINT nCache): Results.Result`
+ `Leave(IN I_TagOwner iOwner): Results.Result`
+ `FB_init(IN BOOL bInitRetains, IN BOOL bInCopyCode): BOOL`

### `I_Tagged`
+ `Tag: I_Tag`

### `A_Tag`
_Implements `Debug.I_Debug`_
+ `FB_Init(IN BOOL bInitRetains, IN BOOL bInCopyCode, IN I_Tag iTag, INOUT REF_TO I_Tag refTag): BOOL`
+ `ToDebug(): Debug.I_Debug`

### `TagBuffer`
+ `Clear()`
+ `Has(IN I_Tag iTag): BOOL`
+ `Pop(): Results.Result` (Output `iTag: I_Tag`)
+ `Push(IN I_Tag iTag): Results.Result`

### INTERNAL `I_TagCmp`
+ `AndIf(IN BOOL bCondition): I_TagCmp`
+ `Default(): BOOL`
+ `IsErr(): BOOL`
+ `IsOk(): BOOL`
+ `Match(IN I_Tag iOther): I_TagCmp`
+ `MatchId(IN Strings.Str sOtherId): I_TagCmp`
+ `MatchPrtId(IN Strings.Str sPartialId): I_TagCmp`
+ `OrIf(IN BOOL bCondition): I_TagCmp`
+ `Set(IN I_Tag iBaseTag): I_TagCmp`
+ `XorIf(IN BOOL bCondition): I_TagCmp`

### `TagCmp`
_Implements `I_TagCmp`_
+ `AndIf(IN BOOL bCondition): I_TagCmp`
+ `Default(): BOOL`
+ `IsErr(): BOOL`
+ `IsOk(): BOOL`
+ `Match(IN I_Tag iOther): I_TagCmp`
+ `MatchId(IN Strings.Str sOtherId): I_TagCmp`
+ `MatchPrtId(IN Strings.Str sPartialId): I_TagCmp`
+ `OrIf(IN BOOL bCondition): I_TagCmp`
+ `Set(IN I_Tag iBaseTag): I_TagCmp`
+ `XorIf(IN BOOL bCondition): I_TagCmp`

### `TagOption`
+ `FB_Init(IN BOOL bInitRetains, IN BOOL bInCopyCode, IN REFERENCE TO Tag refTag, IN Strings.Str sOption): BOOL`

### `TagOwner`
_Implements `I_TagOwner`_
+ `Self: I_TagOwner`

## Utils
### `GenIter`
+ `FB_Init(IN BOOL bInitRetains, IN BOOL bInCopyCode, IN UDINT nInit): BOOL`
+ `Get(): UDINT`
+ `Next(): UDINT`
+ `Peek(): UDINT`
+ `PeekBack(): UDINT`
+ `Prev(): UDINT`
+ `Set(IN UDINT nNewValue): UDINT`

### `UDINT_Array`
+ `Get(IN UDINT nPos, OUT nVal UDINT): Results.Result`
+ `Has(IN UDINT nVal): BOOL`
+ `Peek(OUT nVal UDINT): Results.Result`
+ `Pop(OUT nVal UDINT): Results.Result`
+ `Push(IN UDINT nVal): Results.Result`
+ `Reset()`
+ `Set(IN UDINT nPos, IN UDINT nVal): Results.Result`

### `Color`
_Implements `I_Color`_
+ `Alpha: BYTE`
+ `Blue: BYTE`
+ `Green: BYTE`
+ `Raw: DWORD`
+ `Red: BYTE`
+ `Clone(IN I_Color iColor)`
+ `FB_Init(IN BOOL bInitRetains, IN BOOL bInCopyCode, IN USINT nRed, IN USINT nGreen, IN USINT nBlue, IN USINT nAlpha): BOOL`
+ `Set(IN USINT nRed, IN USINT nGreen, IN USINT nBlue, IN USINT nAlpha)`

### INTERNAL `I_Color`
+ `Alpha: BYTE`
+ `Blue: BYTE`
+ `Green: BYTE`
+ `Raw: DWORD`
+ `Red: BYTE`
+ `Clone(IN I_Color iColor)`
+ `Set(IN USINT nRed, IN USINT nGreen, IN USINT nBlue, IN USINT nAlpha)`

### `GetSysTime`
+ `GetSysTime(): ULINT`

### `Timer`
+ IN `bIn: BOOL`
+ IN `bKeep: BOOL`
+ IN `bPause: BOOL`
+ IN `tOnDelay: TIME`
+ IN `tOffDelay: TIME`
+ OUT `bOut: BOOL`
+ OUT `tElapsed: TIME`
+ OUT `tRemained: TIME`
+ OUT `tTarget: TIME`
