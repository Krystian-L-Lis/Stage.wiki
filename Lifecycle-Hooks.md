# Lifecycle Hooks

Lifecycle hooks run for entities that Stage considers new. The owning function block must be registered with `Entity(THIS^)`.

On startup, every attached entity is new, so the hooks run for the whole registered model during the first `Plant.Run()` call. During online change, the hooks run only for entities created by that online change, before `I_OnlineChange.OnOnlineChange(...)` is called.

Execution order:

1. `I_PreInit.PreInit`
2. `I_Init.Init`
3. `I_PostInit.PostInit`

## `INTERFACE I_PreInit`

```iecst
// Lifecycle hook called before Init and PostInit.
INTERFACE I_PreInit EXTENDS I_Generic

// Called before Init during startup or new-entity initialization.
METHOD PreInit
```

## `INTERFACE I_Init`

```iecst
// Lifecycle hook called after PreInit and before PostInit.
INTERFACE I_Init EXTENDS I_Generic

// Called during startup or new-entity initialization.
METHOD Init
```

## `INTERFACE I_PostInit`

```iecst
// Lifecycle hook called after PreInit and Init.
INTERFACE I_PostInit EXTENDS I_Generic

// Called after Init during startup or new-entity initialization.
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

## Online Change Notes

Existing copied entities do not receive `PreInit`, `Init`, or `PostInit` again just because an online change happened. Use `I_OnlineChange` for cache refresh logic that existing instances must run after the model has been repaired and validated.

Newly created entities receive the normal lifecycle sequence first, then the online-change callback can run on all entities that implement `I_OnlineChange`.

