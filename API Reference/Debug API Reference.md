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