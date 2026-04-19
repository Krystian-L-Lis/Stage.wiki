# Examples And Patterns

These patterns are based on `Example/GatesBeltMeasurement`.

## Cyclic Device

```iecst
FUNCTION_BLOCK LoadCell IMPLEMENTS I_Execute, I_HmiValueString, I_LoadCell
VAR
    _exe: Execute(THIS^) := (Thread := FAST.Thread);
    _ett: Entity(THIS^);
END_VAR
```

## HMI Table Builder

```iecst
METHOD PostInit
VAR
    iEtt: I_Entity;
    iValue: I_HmiValueString;
END_VAR

WHILE IsOk(Plant.NextEtt(iEtt)) DO
    IF __QUERYINTERFACE(iEtt.Raw, iValue) THEN
        // Store iValue for HMI updates.
    END_IF
END_WHILE
```

## Startable Procedure

```iecst
FUNCTION_BLOCK FindBelt IMPLEMENTS I_Job, I_SafetyReceiver, I_Procedure
VAR
    _worker: Worker(THIS^);
    _ett: Entity(THIS^);
END_VAR
```

