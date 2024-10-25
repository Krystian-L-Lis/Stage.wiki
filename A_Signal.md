## Definition
_Implements Debug.I_Debug_

### FB_Init(IN BOOL bInitRetains, IN BOOL bInCopyCode, IN I_MutSignalList iSignalList, IN I_Signal iSignal): BOOL
Adds signal to signal list during initialization, so that all initial configuration can be written within declaration field.

### ToDebug(): Debug.I_Debug
Returns signal instance as I_Debug pointer.