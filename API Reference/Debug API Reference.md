# Overview

The `Debug` system streamlines the software development process by providing an easy-to-use mechanism for notifying developers of initialization failures or programming errors. This enables quicker debugging and error resolution without requiring extensive manual intervention. It provides the `DebugMsg` function, which allows associating any function block implementing `I_Debug` with a string value that can be viewed in the IDE. This makes it easy to identify exactly where an error occurred and what caused it, without requiring additional information.

Use `Param.DEBUGMSG_CAP` and `Param.DEBUGSTR_CAP` to set how many messages can be stored in the corresponding ring buffers.

> **Warning**: The examples and use cases provided are for illustrative purposes and may require adaptation to your specific application.

# Function Block: `DebugInfo`
### Description
Provides access to registered debug information, enabling monitoring and troubleshooting of system components.
### Signature

```
FUNCTION_BLOCK DebugInfo  
VAR  
    _lastMsgIdx : REFERENCE TO UDINT REF= _Debug.nLastMsg;  
    _msg        : REFERENCE TO ARRAY[1..Param.DEBUGMSG_CAP] OF _DebugInfo REF= _Debug.debugMsg;  
    _lastStrIdx : REFERENCE TO UDINT REF= _Debug.nLastStr;  
    _str        : REFERENCE TO ARRAY[1..Param.DEBUGSTR_CAP] OF Str REF= _Debug.debugStr;  
END_VAR  
```

---
# Function: `DebugMsg`
### Description
Logs a debug message as a string tied to an `I_Debug` interface for inspection and troubleshooting within the IDE.
### Signature

```
FUNCTION DebugMsg  
VAR_INPUT  
    iDebug : I_Debug;  
    sInfo  : Str;  
END_VAR  
```

---
# Function: `DebugStr`
### Description
Logs a debug message as a string without associating it with a specific component.
### Signature

```
FUNCTION DebugStr  
VAR_INPUT  
    sInfo : Str;  
END_VAR  
```

---
# Interface: `I_Debug`
### Description
Enables a function block to be registered in the Debug table for visibility within the IDE. Provides no additional functionality beyond this.
### Signature
```
INTERFACE I_Debug  
```