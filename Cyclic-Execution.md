# Cyclic Execution

## `INTERFACE I_Execute`

```iecst
// Cyclic callback contract; Execute is called once per assigned thread cycle.
INTERFACE I_Execute EXTENDS I_Debug

// Called cyclically by the assigned Stage thread.
METHOD Execute
```

## `FUNCTION_BLOCK Execute`

```iecst
// Registers an I_Execute owner for cyclic execution.
FUNCTION_BLOCK FINAL Execute IMPLEMENTS _I_Execute, I_Debug
```

Place `Execute(THIS^)` inside a function block that implements `I_Execute`.

```iecst
FUNCTION_BLOCK LoadCell IMPLEMENTS I_Execute, I_LoadCell
VAR
    _exe: Execute(THIS^) := (Thread := FAST.Thread);
    _ett: Entity(THIS^);
END_VAR
```

`Thread` selects where the executor runs. Set it during initialization.

