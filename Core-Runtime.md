# Core Runtime

## `PROGRAM Plant`

```iecst
// Stage runtime: lifecycle hooks, entity discovery, main-thread execution, and diagnostics.
PROGRAM Plant
```

`Plant` is the central runtime. It handles startup, online-change repair and validation, entity iteration, diagnostics, and main-thread execution.

Methods:

- `Run` - runs startup once, handles online-change maintenance when needed, then runs the main thread each cycle.
- `NextEtt` - returns `Ok` when it advances to an entity, `None` at the end, `Error` for invalid references.
- `PrevEtt` - reverse entity iteration with the same result convention.
- `Panic` - records a panic; startup and online-change panics stop cyclic execution.
- `Warn` - records a warning without stopping cyclic execution.

Properties:

- `IsInit : BOOL` - `TRUE` while Plant is running startup initialization.
- `Panicked : BOOL` - `TRUE` after at least one panic has been recorded.
- `PanicArr : ARRAY[1..Param.MAX_PANIC_MSG] OF DebugStruct` - panic message buffer.
- `WarnArr : ARRAY[1..Param.MAX_WARN_MSG] OF DebugStruct` - warning message buffer.
- `TotalPanic : UDINT` - total recorded panic attempts.
- `TotalWarn : UDINT` - total recorded warning attempts.

Validation helpers:

- `ValidateGeneric(iToValidate: I_Generic) : Result` - returns `Ok` when a discoverable interface can be safely queried.
- `ValidateInterface(iToValidate: I_ValidateInterface) : Result` - returns `Ok` when a Stage validation marker can be safely touched.

These helpers are mainly used by the runtime, but they are available when application code needs to check a possibly stale Stage interface.

During online change, `Plant.Run()` validates the runtime model before cyclic work continues. Safe repairs are reported as warnings; unsafe model corruption is reported as a panic.

## `FUNCTION_BLOCK Thread`

```iecst
// Runs executors and active workers assigned to this TwinCAT task.
FUNCTION_BLOCK Thread IMPLEMENTS I_Thread
```

Call `Thread.Run()` from a PLC program mapped to the task that should run the assigned executors and workers.

If a thread is removed during online change, Stage moves still-attached cyclic work and active workers to `MainThread` where it can do so safely.

Methods:

- `Run` - processes active workers first, then cyclic executors; returns immediately during Plant initialization or panic.

## `INTERFACE I_Thread`

```iecst
// Identifies a Stage execution thread.
INTERFACE I_Thread EXTENDS _I_Thread
```

## `INTERFACE I_Debug`

```iecst
// Diagnostic marker interface.
INTERFACE I_Debug
```

## `STRUCT DebugStruct`

```iecst
// One diagnostic entry.
TYPE DebugStruct :
STRUCT
    iSource: I_Debug; // Object that reported the message.
    sComment: Str; // Diagnostic text.
END_STRUCT
END_TYPE
```

