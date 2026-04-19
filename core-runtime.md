# Core Runtime

## Copy-Paste Comments

Full snippet set: [Comment Snippets - Core Runtime](../comment-snippets.md#core-runtime).

```iecst
// Stage runtime: startup hooks, entity registry, main-thread execution, and diagnostics.
PROGRAM Plant

// Runs startup once, then main thread each cycle; cyclic work stops after startup panic.
METHOD Run

// Advances iEntity to next registered entity; returns Ok found, None end, Error invalid ref.
METHOD NextEtt : Result
VAR_INPUT
    iEntity: REFERENCE TO I_Entity; // Iterator variable; set to 0 before first call.
END_VAR

// Records a panic; startup panics stop cyclic execution after init.
METHOD Panic
VAR_INPUT
    iSource: I_Debug; // Source object for diagnostics; may be 0.
    sComment: Str; // Short diagnostic message.
END_VAR

// Runs executors and active workers assigned to this TwinCAT task.
FUNCTION_BLOCK Thread IMPLEMENTS I_Thread

// Processes active workers, then cyclic executors; returns during init or panic.
METHOD Run
```

## `PROGRAM Plant`

```iecst
PROGRAM Plant
```

```iecst
(*
Manages startup initialization, global entity discovery, cyclic execution, and runtime diagnostics for registered Stage function blocks.
*)
```

`Plant` is the central runtime. During the first call to `Run`, it dispatches executors to their selected threads, calls startup lifecycle methods, and disables cyclic execution if startup panics were registered. After initialization, it runs the main thread each cycle.

### Public Methods

```iecst
METHOD Run
```

Initializes registered function blocks and then runs the main cyclic execution thread. Call it once per PLC cycle from the main PLC program.

```iecst
METHOD NextEtt : Result
VAR_INPUT
    iEntity: REFERENCE TO I_Entity;
END_VAR
```

Moves the supplied entity interface reference to the next registered entity. Returns `Ok` while an entity is available, `None` at the end, or `Error` if the reference is invalid.

```iecst
METHOD PrevEtt : Result
VAR_INPUT
    iEntity: REFERENCE TO I_Entity;
END_VAR
```

Moves the supplied entity interface reference to the previous registered entity. Returns `Ok` while an entity is available, `None` at the end, or `Error` if the reference is invalid.

```iecst
METHOD Panic
VAR_INPUT
    iSource: I_Debug;
    sComment: Str;
END_VAR
```

Records a panic message. If a panic exists during initialization, Stage disables runtime execution after initialization.

```iecst
METHOD Warn
VAR_INPUT
    iSource: I_Debug;
    sComment: Str;
END_VAR
```

Records a warning message without disabling runtime execution.

### Public Properties

```iecst
PROPERTY IsInit : BOOL
PROPERTY Panicked : BOOL
PROPERTY TotalPanic : UDINT
PROPERTY TotalWarn : UDINT
PROPERTY PanicArr : ARRAY[1..PARAM.MAX_PANIC_MSG] OF DebugStruct
PROPERTY WarnArr : ARRAY[1..PARAM.MAX_WARN_MSG] OF DebugStruct
```

`IsInit` is `TRUE` only while Stage is in the initialization phase. `Panicked`, `TotalPanic`, `TotalWarn`, `PanicArr`, and `WarnArr` expose runtime diagnostic state.

### Example

```iecst
PROGRAM MAIN
VAR
    Device: DeviceTree;
    Io: IoTree;
    SystemTime: SystemTime;
END_VAR

Plant.Run();
```

## `FUNCTION_BLOCK Thread`

```iecst
FUNCTION_BLOCK Thread IMPLEMENTS I_Thread
```

```iecst
(*
Runs the executors and workers assigned to one Stage thread, usually from a PLC program mapped to a specific TwinCAT task.
*)
```

Create a `Thread` when some registered work must execute from a PLC task other than `MAIN`. Assigned executors and workers are run by calling `Thread.Run()` from that task program.

```iecst
METHOD Run
```

Processes active workers first, then cyclic executors. It returns immediately during Plant initialization or after a startup panic.

### Example

```iecst
{attribute 'global_init_slot' := '49000'}
PROGRAM FAST
VAR
    Thread: Thread;
END_VAR

Thread.Run();
```

## `INTERFACE I_Thread`

```iecst
INTERFACE I_Thread EXTENDS _I_Thread
```

```iecst
(*
Identifies a Stage execution thread that can own cyclic executors and active workers.
*)
```

Use `I_Thread` in `Execute.Thread` and `Worker.Thread` initializers.

## `INTERFACE I_Debug`

```iecst
INTERFACE I_Debug
```

```iecst
(*
Marks a function block as visible to Stage diagnostic tables and panic or warning source references.
*)
```

`I_Debug` has no methods. It is a common marker used by Stage diagnostics.

## `FUNCTION_BLOCK SubPlant`

```iecst
// Reserved; prefer Plant or Thread for current code.
FUNCTION_BLOCK SubPlant
METHOD Run
```

`SubPlant` is present in this source tree but is not used by the example project. Treat it as reserved; use `Plant` for application startup and `Thread` for task-local execution.

## `STRUCT DebugStruct`

```iecst
TYPE DebugStruct :
STRUCT
    iSource: I_Debug;
    sComment: Str;
END_STRUCT
END_TYPE
```

```iecst
(*
Stores one Stage diagnostic message together with the optional source interface that reported it.
*)
```
