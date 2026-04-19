# Examples And Patterns

These patterns are based on the `Example/GatesBeltMeasurement` project.

## Cyclic Device

A cyclic device implements `I_Execute`, owns `Execute(THIS^)`, and optionally owns `Entity(THIS^)` when other components should discover it.

```iecst
FUNCTION_BLOCK LoadCell IMPLEMENTS I_Execute, I_HmiValueString, I_LoadCell
VAR
    _exe: Execute(THIS^) := (Thread := FAST.Thread);
    _ett: Entity(THIS^);
END_VAR
```

## Discoverable Application Interface

Application interfaces should extend `I_Generic` when they are meant to be found through `Plant.NextEtt`.

```iecst
INTERFACE I_LoadCell EXTENDS I_Generic
PROPERTY Weight : LREAL
```

## HMI Table Builder

A table builder can implement `I_PostInit`, scan registered entities once, and keep interface references for cyclic HMI updates.

```iecst
METHOD PostInit
VAR
    iEtt: I_Entity;
    iValue: I_HmiValueString;
END_VAR

WHILE IsOk(Plant.NextEtt(iEtt)) DO
    IF __QUERYINTERFACE(iEtt.Raw, iValue) THEN
        // Store iValue for table updates.
    END_IF
END_WHILE
```

## Startable Procedure

A procedure implements `I_Job` and owns a `Worker`. If it should also be discoverable from HMI or orchestration code, it implements an application interface such as `I_Procedure` and owns `Entity(THIS^)`.

```iecst
FUNCTION_BLOCK FindBelt IMPLEMENTS I_Job, I_SafetyReceiver, I_Procedure
VAR
    _worker: Worker(THIS^);
    _ett: Entity(THIS^);
END_VAR
```

## Main And Fast Task Split

The example project uses `Plant.Run()` in `MAIN` for normal execution and a separate `FAST.Thread.Run()` program for selected fast devices and recorders.

```iecst
PROGRAM MAIN
Plant.Run();
```

```iecst
PROGRAM FAST
VAR
    Thread: Thread;
END_VAR

Thread.Run();
```

