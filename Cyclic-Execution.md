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

Properties:

- `Thread : I_Thread` - thread that runs this executor. Set during Plant initialization; later writes are ignored.

## Online Change Notes

`Execute(THIS^)` is the recommended and online-change-safe pattern. Passing another object as the owner is advanced usage; Stage can repair its managed execution model, but it cannot prove arbitrary external object lifetimes.

If the assigned thread disappears or is invalid after an online change, Stage assigns the execute registration to `MainThread` and records a warning.

