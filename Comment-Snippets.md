# Comment Snippets

Concise signatures and comments for copying into TwinCAT declarations.

## Core Runtime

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

// Runs executors and active workers assigned to this TwinCAT task.
FUNCTION_BLOCK Thread IMPLEMENTS I_Thread

// Reserved; prefer Plant or Thread for current code.
FUNCTION_BLOCK SubPlant
```

## Execution And Discovery

```iecst
// Cyclic callback contract; Execute is called once per assigned thread cycle.
INTERFACE I_Execute EXTENDS I_Debug

// Registers an I_Execute owner for cyclic execution.
FUNCTION_BLOCK FINAL Execute IMPLEMENTS _I_Execute, I_Debug

// Common discoverable base interface for registered entities.
INTERFACE I_Generic EXTENDS __SYSTEM.IQueryInterface, I_Debug

// Registers an I_Generic owner in the global entity list.
FUNCTION_BLOCK FINAL Entity IMPLEMENTS I_Entity
```

## Jobs

```iecst
// Startable job contract processed by Worker.
INTERFACE I_Job EXTENDS I_Debug

// Registers an I_Job owner as a startable worker.
FUNCTION_BLOCK FINAL Worker IMPLEMENTS I_Worker

// Starts idle job; returns Ok attached, None command busy, Error invalid state or job.
METHOD Start : Result
```

## Results

```iecst
// Result code: >0 Ok, 0 None, <0 Error.
TYPE Result : INT; END_TYPE

// TRUE when nIn > 0; copies nIn to nOut.
FUNCTION IsOk : BOOL

// TRUE when nIn <= 0; copies nIn to nOut.
FUNCTION IsFail : BOOL
```

## Utilities

```iecst
// Chainable 255-character string builder.
FUNCTION_BLOCK FINAL Strb IMPLEMENTS I_Strb

// String formatting helper namespace.
PROGRAM Strf

// Builds a slash-delimited path from the TwinCAT instance path.
FUNCTION_BLOCK Path IMPLEMENTS I_Path

// Returns current task cycle time in seconds.
FUNCTION GetTaskCycleTime : LREAL

// Numeric helper namespace.
PROGRAM Math

// Packs color components into ARGB.
FUNCTION GenArgb : Argb
```

