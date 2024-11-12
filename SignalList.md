Here’s the reformatted extraction according to your example:

# Description

_Implements `I_SignalList`, `I_MutSignalList`_

The `SignalList` function block manages a collection of signals, allowing for extension, retrieval, and management of tagged and untagged signals. It provides methods for pushing, extending, and accessing signals by position or tag and supports capacity control and release management.

# Members

## Cap

_Implements `I_SignalList.Cap`_

Returns the maximum capacity (`nMax`) of the signal list.

**Definition**
```
Cap : UDINT
```

**Example**
```
signalList : SignalList<5>;

// Retrieve the maximum capacity of the signal list
maxCapacity := signalList.Cap(); // Returns 5
```

## Extend

_Implements `I_MutSignalList.Extend`_

Attempts to extend the signal list with an external `SignalListExtender` object. The behavior changes based on whether the list is marked as released.

**Definition**
```
Extend : Results.Result
VAR_INPUT
    fbSignalListExtend : SignalListExtender; // The signal list extender to merge with
END_VAR
```

**Example**
```
signalList1 : SignalList<4>;
signalList2 : SignalList<10>;

// Extend the signalList2 by signalList1
signalList2.Extend(signalList1.Release());
```

## GetByPos

_Implements `I_SignalList.GetByPos`_

Retrieves a signal by its position in the list.

**Definition**
```
GetByPos : Results.Result
VAR_INPUT
    nPos : UDINT; // Position in the list to retrieve the signal from
END_VAR
VAR_OUTPUT
    iSignal : I_Signal; // The retrieved signal instance
END_VAR
```

**Example**
```
i : GenIter(0); // From Utils
signalList : SignalList<5>;
iSignal : I_Signal;
iReceiver : I_Receiver;

WHILE IsOk(signalList.GetByPos(i.Next(), iSignal => iSignal)) DO
    iSignal.Pair(iReceiver);
END_WHILE
```

## GetByTag

_Implements `I_SignalList.GetByTag`_

Finds and retrieves a signal based on its associated tag.

**Definition**
```
GetByTag : Results.Result
VAR_INPUT
    iTag : Tags.I_Tag; // Tag to search the signal by
END_VAR
VAR_OUTPUT
    iSignal : I_Signal; // The retrieved signal instance
    nPos : UDINT; // Position of the signal in the list
END_VAR
```

**Example**
```
signalList : SignalList<5>;
iSignal : I_Signal;
iReceiver : I_Receiver;
iTag : I_Tag;

IF IsOk(signalList.GetByTag(iTag, iSignal => iSignal)) THEN
    iSignal.Pair(iReceiver);
END_IF
```
## GetExtender

_Implements `I_SignalList.GetExtender`_

Provides a `SignalListExtender` associated with the current list instance.

**Definition**
```
GetExtender : SignalListExtender
VAR_INPUT
END_VAR
```

**Example**
```
signalList1 : SignalList<4>;
signalList2 : SignalList<10>;

signalList1.Release();

// Extend the signalList2 by signalList1
signalList2.Extend(signalList1.GetExtender());
```

## IsReleased

_Implements `I_SignalList.IsReleased`_

Indicates whether the signal list is marked as released.

**Definition**
```
IsReleased : BOOL
VAR_INPUT
END_VAR
```

**Example**
```
signalList : SignalList<4>;
bResult : BOOL;

bResult := signalList.IsReleased(); // bResult is FALSE

signalList.Release();

signalList.IsReleased(); // bResult is TRUE
```

## Length

_Implements `I_SignalList.Length`_

Returns the current length of the signal list.

**Definition**
```
Length : UDINT
VAR_INPUT
END_VAR
```

**Example**
```
signalList : SignalList<4>;
signal1 : Signal;
signal2 : Signal;
signal3 : Signal;

currentLength := signalList.Length(); // currentLength is 0

signalList.Push(signal1);
signalList.Push(signal2);
signalList.Push(signal3);

currentLength := signalList.Length(); // currentLength is 3
```

## Push

_Implements `I_MutSignalList.Push`_

Adds a new signal to the list and returns its position. Behavior changes if the list is released.

**Definition**
```
Push : Results.Result
VAR_INPUT
    iSignal : I_Signal; // Signal to add to the list
END_VAR
VAR_OUTPUT
    nPos : UDINT; // Position of the added signal
END_VAR
```

**Example**
```
signalList : SignalList<4>;
signal : Signal;

currentLength := signalList.Length(); // currentLength is 0

signalList.Push(signal1);

currentLength := signalList.Length(); // currentLength is 1
```

## Release

_Implements `I_SignalList.Release`_

Marks the signal list as released, adjusting internal tag management for each signal.

**Definition**
```
Release : SignalListExtender
VAR
    i : UDINT; // Iterator for internal processing
END_VAR
```

**Example**
```
signalList1 : SignalList<4>;
signalList2 : SignalList<10>;

// Extend the signalList2 by signalList1
signalList2.Extend(signalList1.Release());
```

## ToDebug

_Implements `Debug.I_Debug.ToDebug`_

Provides a debug interface pointer for the signal list instance.

**Definition**
```
ToDebug : Debug.I_Debug
```