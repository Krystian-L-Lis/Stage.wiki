# Description

The `FindSignal` function attempts to locate a signal with a specific tag (`sToFind`) within the given signal list (`iSignalList`). If a match is found, it returns the matching signal through the output variable (`iSignal`). If no match is found or if the input list is invalid, appropriate error codes are returned.

**Definition**
```
FindSignal : Results.Result
VAR_INPUT
    iSignalList : I_SignalList; // The list of signals to search within
    sToFind : Strings.Str; // The tag of the signal to find
END_VAR
VAR_OUTPUT
    iSignal : I_Signal; // The found signal instance, if available
END_VAR
```

**Example**
```
iReceiver : I_Receiver;
iSignal : I_Receiver;
signalList : SignalList<1>;
someSignal : Signal;

signalList.Push(someSignal);

IF IsOk(FindSignal(signalList, 'someSignal', iSignal => iSignal) THEN
    iSignal.Pair(iReceiver);
END_IF
```

