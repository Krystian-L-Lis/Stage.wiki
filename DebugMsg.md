## Description

The `DebugMsg` function logs a descriptive message about an error or event within a specific object or component. It uses the `I_Debug` interface to identify the source of the issue and a string (`sInfo`) to provide additional context. This function is intended for use during the first run of a program or in the development stage, not as a continuous error-logging mechanism.

## Definition
```
DebugMsg
VAR_INPUT
    iDebug : I_Debug; // Object where the issue occurred
    sInfo : Strings.Str; // Description of the error or event
END_VAR
```

## Example

```
FUNCTION_BLOCK Example IMPLEMENTS I_Debug
END_FUNCTION_BLOCK

PROGRAM MAIN
  VAR
    example : Example;
    debugList: DebugList;
    bInit : BOOL := TRUE;
  END_VAR
  
  IF bInit THEN
    DebugMsg(example, ': Example message!');
    bInit := FALSE;
  END_IF
END_PROGRAM
```

***Result from TwinCAT XAE:***

![Debug Result](https://github.com/Krystian-L-Lis/Stage/blob/main/Examples/Images/DbgResult.png)



