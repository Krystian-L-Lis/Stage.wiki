# Time

## Copy-Paste Comments

Full snippet set: [Comment Snippets - Time](../comment-snippets.md#time).

```iecst
// Returns Unix-relative system time in 100 ns ticks.
FUNCTION GetUnixTime : ULINT
VAR_INPUT
    nOffset: LINT := 0; // Offset applied before epoch conversion.
END_VAR

// Returns current task cycle time in seconds.
FUNCTION GetTaskCycleTime : LREAL
VAR_IN_OUT CONSTANT
    taskInfo: ARRAY[*] OF PlcTaskSystemInfo; // Pass application _TaskInfo.
END_VAR
```

## `FUNCTION GetUnixTime`

```iecst
FUNCTION GetUnixTime : ULINT
VAR_INPUT
    nOffset : LINT := 0;
END_VAR
```

```iecst
(*
Returns system time as 100 ns ticks since 1970-01-01, with an optional offset applied before conversion.
*)
```

The function is based on `Tc2_System.F_GetSystemTime()` and subtracts the Windows FILETIME-to-Unix epoch offset.

## `FUNCTION GetTaskCycleTime`

```iecst
FUNCTION GetTaskCycleTime : LREAL
VAR_IN_OUT CONSTANT
    taskInfo: ARRAY[*] OF PlcTaskSystemInfo;
END_VAR
```

```iecst
(*
Returns the current TwinCAT task cycle time in seconds from the supplied task info array.
*)
```

Pass `_TaskInfo` from the application because the library cannot access it directly.

## Example

```iecst
rDt := GetTaskCycleTime(_TaskInfo);
nUnixTime := GetUnixTime();
```
