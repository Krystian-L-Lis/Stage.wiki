# Description

The `FindManyRecs` function is an **experimental** method designed to search for multiple receivers in a given receiver list (`iReceiverList`) based on an array of specified tags (`sToFind`). It retrieves matches and stores references to the found receivers in the provided result structure (`nResultPou`). The function returns an error if any specified tag is unfound or if the input parameters do not meet the expected format and size requirements.

> **Warning**: This function is experimental, and its behavior, interface, or results may vary as it undergoes further testing and refinement.  

> **Warning**: This function mutates its inputs even if it returns an error! Specifically, the `sToFind` array is modified during execution, with matched tags marked as empty strings.

**Definition**
```
FindManyRecs : Results.Result
VAR_INPUT
    iReceiverList : I_ReceiverList; // The list of receivers to search within
    nResultPou : ANY; // Pointer to storage for results
END_VAR
VAR_IN_OUT
    sToFind : ARRAY[*] OF Strings.Str; // Array of tags to search for
END_VAR
```

**Example**
```pascal
TYPE ST_ReceiverStruct :
STRUCT 
    iReceiver1 : I_Receiver;
    iReceiver2 : I_Receiver;
    iReceiver3 : I_Receiver;
END_STRUCT
END_TYPE

receiverList : ReceiverList<3>;
receiver : ARRAY[1..3] OF Receiver;
stResult : ST_ReceiverStruct; // This can also be an array, depending on requirements.
sTagsToFind : ARRAY[1..3] OF Strings.Str := ['receiver[1]', 'receiver[2]', 'receiver[3]']; 

// Push receivers to the list for demonstration
receiverList.Push(receiver[1]);
receiverList.Push(receiver[2]);
receiverList.Push(receiver[3]);

IF IsOk(FindManyRecs(receiverList, stResult, sTagsToFind)) THEN
    // Found receivers are stored in `stResult` fields (e.g., `iReceiver1`, `iReceiver2`, `iReceiver3`)
ELSE
    // Handle errors, noting that `sTagsToFind` may be partially modified
END_IF
```