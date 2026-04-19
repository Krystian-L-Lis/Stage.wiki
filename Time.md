# Time

## `FUNCTION GetUnixTime`

```iecst
// Returns Unix-relative system time in 100 ns ticks.
FUNCTION GetUnixTime : ULINT
VAR_INPUT
    nOffset: LINT := 0; // Offset applied before epoch conversion.
END_VAR
```

## `FUNCTION GetTaskCycleTime`

```iecst
// Returns current task cycle time in seconds.
FUNCTION GetTaskCycleTime : LREAL
VAR_IN_OUT CONSTANT
    taskInfo: ARRAY[*] OF PlcTaskSystemInfo; // Pass application _TaskInfo.
END_VAR
```

Example:

```iecst
rDt := GetTaskCycleTime(_TaskInfo);
nUnixTime := GetUnixTime();
```

