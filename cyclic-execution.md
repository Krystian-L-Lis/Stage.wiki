# Cyclic Execution

## Copy-Paste Comments

Full snippet set: [Comment Snippets - Cyclic Execution](../comment-snippets.md#cyclic-execution).

```iecst
// Cyclic callback contract; Execute is called once per assigned thread cycle.
INTERFACE I_Execute EXTENDS I_Debug

// Called cyclically by the assigned Stage thread.
METHOD Execute

// Registers an I_Execute owner for cyclic execution.
FUNCTION_BLOCK FINAL Execute IMPLEMENTS _I_Execute, I_Debug

// Registers iExecute during initialization; panics if iExecute is 0.
METHOD FB_Init : BOOL
VAR_INPUT
    bInitRetains: BOOL; // TRUE on retain initialization.
    bInCopyCode: BOOL; // TRUE before online-change copy.
    iExecute: I_Execute; // Owner to execute cyclically; must not be 0.
END_VAR

// Thread that runs this executor; set during initialization.
PROPERTY Thread : I_Thread
```

## `INTERFACE I_Execute`

```iecst
INTERFACE I_Execute EXTENDS I_Debug
METHOD Execute
```

```iecst
(*
Marks a function block as cyclic executable. When registered with Execute, its Execute method is called once per cycle by the assigned Stage thread.
*)
```

Implement `I_Execute` on function blocks that should run automatically each cycle.

## `FUNCTION_BLOCK Execute`

```iecst
FUNCTION_BLOCK FINAL Execute IMPLEMENTS _I_Execute, I_Debug
VAR
    _iThread: I_Thread := _Plant.MainThread;
    _iExecute: I_Execute;
END_VAR
```

```iecst
(*
Registers an I_Execute function block for automatic cyclic execution on the main Stage thread or on a selected Thread.
*)
```

Place an `Execute(THIS^)` member inside a function block that implements `I_Execute`. During Stage initialization, the member registers its owner with the main thread by default.

```iecst
PROPERTY Thread : I_Thread
```

Sets or reads the thread that will run the executor. Set this during initialization, usually in the declaration initializer.

## Examples

Register on the main thread:

```iecst
FUNCTION_BLOCK ControlPanel IMPLEMENTS I_Execute
VAR
    _exe: Execute(THIS^);
END_VAR
```

Register on a fast task thread:

```iecst
FUNCTION_BLOCK Laser IMPLEMENTS I_Execute, I_Laser
VAR
    _exe: Execute(THIS^) := (Thread := FAST.Thread);
    _ett: Entity(THIS^);
END_VAR
```

Implement the cyclic method:

```iecst
METHOD Execute
nUnixTime := GetUnixTime();
```

## Panics

`Execute` registers a startup panic when constructed with a null `I_Execute` interface.
