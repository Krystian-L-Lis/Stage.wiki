# Function: `Runtime`
### Description
Manages the initialization and cyclic execution of registered function blocks.
### Signature
```
FUNCTION Runtime  
```
---
# Interface: `I_Init`
### Description
A `Init` method of FB implementing this interface will be called once upon program startup.

---
### Method: `Init`
**Description:** If registered, this method will be executed upon startup.  
**Signature:**
```
METHOD Init  
VAR_INPUT  
END_VAR  
```

---
# Function Block: `Init`
### Description
Allows registration of FB implementing `I_Init`.

---
### Method: `FB_Init`
**Description:** Handles the initialization of the function block.  
**Signature:**
```
METHOD FB_Init : BOOL  
VAR_INPUT  
    bInitRetains : BOOL;  
    bInCopyCode  : BOOL;  
    iInit        : I_Init;  
END_VAR  
```

---
# Interface: `I_Execute`
### Description
A `Execute` method of FB implementing this interface will be called every control loop cycle.

---
### Method: `Execute`
**Description:** If registered, this method will be executed cyclically.  
**Signature:**
```
METHOD Execute  
VAR_INPUT  
END_VAR  
```

---
# Function Block: `Execute`
### Description
Allows registration of FB implementing `I_Execute`.

---
### Method: `FB_Init`
**Description:** Handles the initialization of the function block.  
**Signature:**
```
METHOD FB_Init : BOOL  
VAR_INPUT  
    bInitRetains : BOOL;  
    bInCopyCode  : BOOL;  
    iExecute     : I_Execute;  
END_VAR  
```

---

