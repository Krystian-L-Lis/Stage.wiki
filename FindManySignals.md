# Description

The `FindManySignals` function is an **experimental** method designed to search for multiple signals in a given signal list (`iSignalList`) based on an array of specified tags (`sToFind`). It retrieves matches and stores references to the found signals in the provided result structure (`nResultPou`). The function returns an error if any specified tag is unfound or if the input parameters do not meet the expected format and size requirements.

> **Warning**: This function is experimental, and its behavior, interface, or results may vary as it undergoes further testing and refinement.  
> **Warning**: This function mutates its inputs even if it returns an error! Specifically, the `sToFind` array is modified during execution, with matched tags marked as empty strings.

**Definition**
```
FindManySignals : Results.Result
VAR_INPUT
    iSignalList : I_SignalList; // The list of signals to search within
    nResultPou : ANY; // Pointer to storage for results
END_VAR
VAR_IN_OUT
    sToFind : ARRAY[*] OF Strings.Str; // Array of tags to search for
END_VAR
```

**Example**
```pascal
TYPE ST_SignalStruct :
STRUCT 
    iSignal1 : I_Signal;
    iSignal2 : I_Signal;
    iSignal3 : I_Signal;
END_STRUCT
END_TYPE

signalList : SignalList<3>;
signal : ARRAY[1..3] OF Signal;
stResult : ST_SignalStruct; // This can also be an array, depending on requirements.
sTagsToFind : ARRAY[1..3] OF Strings.Str := ['signal[1]', 'signal[2]', 'signal[3]']; 

// Push signals to the list for demonstration
signalList.Push(signal[1]);
signalList.Push(signal[2]);
signalList.Push(signal[3]);

IF IsOk(FindManySignals(signalList, stResult, sTagsToFind)) THEN
    // Found signals are stored in `stResult` fields (e.g., `iSignal1`, `iSignal2`, `iSignal3`)
ELSE
    // Handle errors, noting that `sTagsToFind` may be partially modified
END_IF
```