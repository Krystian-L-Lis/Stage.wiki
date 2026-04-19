# Lifecycle Hooks

Lifecycle hooks run once during the first `Plant.Run()` call. The owning function block must be registered with `Entity(THIS^)`.

Execution order:

1. `I_PreInit.PreInit`
2. `I_Init.Init`
3. `I_PostInit.PostInit`

## `INTERFACE I_PreInit`

```iecst
// Startup hook called before Init and PostInit.
INTERFACE I_PreInit EXTENDS I_Generic

// Called once during Plant startup before Init.
METHOD PreInit
```

## `INTERFACE I_Init`

```iecst
// Startup hook called after PreInit and before PostInit.
INTERFACE I_Init EXTENDS I_Generic

// Called once during Plant startup.
METHOD Init
```

## `INTERFACE I_PostInit`

```iecst
// Startup hook called after PreInit and Init.
INTERFACE I_PostInit EXTENDS I_Generic

// Called once during Plant startup after Init.
METHOD PostInit
```

## Example

```iecst
METHOD PostInit
VAR
    iEtt: I_Entity;
    iAxis: I_Axis;
END_VAR

WHILE IsOk(Plant.NextEtt(iEtt)) DO
    IF __QUERYINTERFACE(iEtt.Raw, iAxis) THEN
        // Store iAxis for later cyclic use.
    END_IF
END_WHILE
```

