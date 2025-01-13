## Description

The DebugList function block is designed for development purposes only. It provides read-only access to a list of debug messages within the TwinCAT XAE, allowing developers to view and analyze them.

## Definition
```
VAR
    _refDebug : REFERENCE TO ARRAY[0..Param.nMaxDebugArraySize] OF ST_DebugInfo;
END_VAR
```

## Example

![Debug Result](https://github.com/Krystian-L-Lis/Stage/blob/main/Examples/Images/DbgResult.png)