# Description

_Implements `I_ReceiverList`, `I_MutReceiverList`_

The `ReceiverList` function block manages a collection of receivers, allowing for extension, retrieval, and management of tagged and untagged receivers. It provides methods for pushing, extending, and accessing receivers by position or tag and supports capacity control and release management.

# Members

## Cap

_Implements `I_ReceiverList.Cap`_

Returns the maximum capacity (`nMax`) of the receiver list.

**Definition**
```
Cap : UDINT
```

**Example**
```
receiverList : ReceiverList<5>;

// Retrieve the maximum capacity of the receiver list
maxCapacity := receiverList.Cap(); // Returns 5
```

## Extend

_Implements `I_MutReceiverList.Extend`_

Attempts to extend the receiver list with an external `ReceiverListExtender` object. The behavior changes based on whether the list is marked as released.

**Definition**
```
Extend : Results.Result
VAR_INPUT
    fbReceiverListExtend : ReceiverListExtender; // The receiver list extender to merge with
END_VAR
```

**Example**
```
receiverList1 : ReceiverList<4>;
receiverList2 : ReceiverList<10>;

// Extend the receiverList2 by receiverList1
receiverList2.Extend(receiverList1.Release());
```

## GetByPos

_Implements `I_ReceiverList.GetByPos`_

Retrieves a receiver by its position in the list.

**Definition**
```
GetByPos : Results.Result
VAR_INPUT
    nPos : UDINT; // Position in the list to retrieve the receiver from
END_VAR
VAR_OUTPUT
    iReceiver : I_Receiver; // The retrieved receiver instance
END_VAR
```

**Example**
```
i : GenIter(0); // From Utils
receiverList : ReceiverList<5>;
iReceiver : I_Receiver;
iSignal : I_Signal;

WHILE IsOk(receiverList.GetByPos(i.Next(), iReceiver => iReceiver)) DO
    iReceiver.Pair(iSignal);
END_WHILE
```

## GetByTag

_Implements `I_ReceiverList.GetByTag`_

Finds and retrieves a receiver based on its associated tag.

**Definition**
```
GetByTag : Results.Result
VAR_INPUT
    iTag : Tags.I_Tag; // Tag to search the receiver by
END_VAR
VAR_OUTPUT
    iReceiver : I_Receiver; // The retrieved receiver instance
    nPos : UDINT; // Position of the receiver in the list
END_VAR
```

**Example**
```
receiverList : ReceiverList<5>;
iReceiver : I_Receiver;
iSignal : I_Signal;
iTag : I_Tag;

IF IsOk(receiverList.GetByTag(iTag, iReceiver => iReceiver)) THEN
    iReceiver.Pair(iSignal);
END_IF
```

## GetExtender

_Implements `I_ReceiverList.GetExtender`_

Provides a `ReceiverListExtender` associated with the current list instance.

**Definition**
```
GetExtender : ReceiverListExtender
VAR_INPUT
END_VAR
```

**Example**
```
receiverList1 : ReceiverList<4>;
receiverList2 : ReceiverList<10>;

receiverList1.Release();

// Extend the receiverList2 by receiverList1
receiverList2.Extend(receiverList1.GetExtender());
```

## IsReleased

_Implements `I_ReceiverList.IsReleased`_

Indicates whether the receiver list is marked as released.

**Definition**
```
IsReleased : BOOL
VAR_INPUT
END_VAR
```

**Example**
```
receiverList : ReceiverList<4>;
bResult : BOOL;

bResult := receiverList.IsReleased(); // bResult is FALSE

receiverList.Release();

receiverList.IsReleased(); // bResult is TRUE
```

## Length

_Implements `I_ReceiverList.Length`_

Returns the current length of the receiver list.

**Definition**
```
Length : UDINT
VAR_INPUT
END_VAR
```

**Example**
```
receiverList : ReceiverList<4>;
receiver1 : Receiver;
receiver2 : Receiver;
receiver3 : Receiver;

currentLength := receiverList.Length(); // currentLength is 0

receiverList.Push(receiver1);
receiverList.Push(receiver2);
receiverList.Push(receiver3);

currentLength := receiverList.Length(); // currentLength is 3
```

## Push

_Implements `I_MutReceiverList.Push`_

Adds a new receiver to the list and returns its position. Behavior changes if the list is released.

**Definition**
```
Push : Results.Result
VAR_INPUT
    iReceiver : I_Receiver; // Receiver to add to the list
END_VAR
VAR_OUTPUT
    nPos : UDINT; // Position of the added receiver
END_VAR
```

**Example**
```
receiverList : ReceiverList<4>;
receiver : Receiver;

currentLength := receiverList.Length(); // currentLength is 0

receiverList.Push(receiver1);

currentLength := receiverList.Length(); // currentLength is 1
```

## Release

_Implements `I_ReceiverList.Release`_

Marks the receiver list as released, adjusting internal tag management for each receiver.

**Definition**
```
Release : ReceiverListExtender
VAR
    i : UDINT; // Iterator for internal processing
END_VAR
```

**Example**
```
receiverList1 : ReceiverList<4>;
receiverList2 : ReceiverList<10>;

// Extend the receiverList2 by receiverList1
receiverList2.Extend(receiverList1.Release());
```

## ToDebug

_Implements `Debug.I_Debug.ToDebug`_

Provides a debug interface pointer for the receiver list instance.

**Definition**
```
ToDebug : Debug.I_Debug
```