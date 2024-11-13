# Description

The `FindRec` function attempts to locate a receiver with a specific tag (`sToFind`) within the provided receiver list (`iReceiverList`). If a match is found, it returns the matching receiver through the output variable (`iReceiver`). If no match is found or if the input list is invalid, appropriate error codes are returned.

**Definition**
```
FindRec : Results.Result
VAR_INPUT
    iReceiverList : I_ReceiverList; // The list of receivers to search within
    sToFind : Strings.Str; // The tag of the receiver to find
END_VAR
VAR_OUTPUT
    iReceiver : I_Receiver; // The found receiver instance, if available
END_VAR
```

**Example**
```pascal
iSignal : I_Signal;
iReceiver : I_Receiver;
receiverList : ReceiverList<3>;
someReceiver : Receiver;

receiverList.Push(someReceiver);

IF IsOk(FindRec(receiverList, 'someReceiver', iReceiver => iReceiver)) THEN
    iSignal.Pair(iReceiver);
END_IF
```