# Core Runtime

## `PROGRAM Plant`

```iecst
// Stage runtime: startup hooks, entity registry, main-thread execution, and diagnostics.
PROGRAM Plant
```

`Plant` is the central runtime. It dispatches thread assignments, calls startup hooks, records diagnostics, and runs the main thread after initialization.

Important methods:

- `Run` - runs startup once, then runs the main thread each cycle.
- `NextEtt` - returns `Ok` when it advances to an entity, `None` at the end, `Error` for invalid references.
- `PrevEtt` - reverse entity iteration with the same result convention.
- `Panic` - records a panic; startup panics stop cyclic execution.
- `Warn` - records a warning without stopping cyclic execution.

## `FUNCTION_BLOCK Thread`

```iecst
// Runs executors and active workers assigned to this TwinCAT task.
FUNCTION_BLOCK Thread IMPLEMENTS I_Thread
```

Call `Thread.Run()` from a PLC program mapped to the task that should run the assigned executors and workers.

## `FUNCTION_BLOCK SubPlant`

```iecst
// Reserved; prefer Plant or Thread for current code.
FUNCTION_BLOCK SubPlant
```

Present in the current source tree, but not used by the example project.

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

