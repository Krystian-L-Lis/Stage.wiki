---
tags:
  - API
---
# `I_Debug`
**Type:** Interface  
**Description:**  
Enables a function block to be registered in the Debug table for visibility within the IDE. Provides no additional functionality beyond this.
**Signature:** `INTERFACE I_Debug`

---
# `NewDebug`
**Type:** Function  
**Description:**  
Logs a debug message as a string tied to an `I_Debug` interface for inspection and troubleshooting within the IDE.
**Signature:**
```
FUNCTION DebugMsg  
VAR_INPUT  
    iDebugMain: I_Debug;  
     mode: DebugMode;

    sInfo: Str;  
    iDebugSub: I_Debug := 0;  
END_VAR  
```
---
# `DebugInfo`

**Type:** Function Block  
**Description:**  
Provides access to registered debug information, enabling monitoring and troubleshooting of system components.
### Members
#### `_lastMsgIdx`
**Type:** Reference  
**Description:**  
Reference to the index of the last debug message.  
### Fields
#### `_msg`
**Type:** Reference  
**Description:**  
Reference to the debug message array.  
**Signature:**  
`_msg : REFERENCE TO ARRAY[1..Param.DEBUGMSG_CAP] OF _DebugInfo REF = _Debug.debugMsg`

---