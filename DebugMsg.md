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
smgr : StateManager(0,0,0);

DebugMsg(stateMachine, 'Incorrect initialization!');
```