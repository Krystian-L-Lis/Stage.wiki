# Lifecycle Hooks

## Copy-Paste Comments

Full snippet set: [Comment Snippets - Lifecycle Hooks](../comment-snippets.md#lifecycle-hooks).

```iecst
// Startup hook called before Init and PostInit.
INTERFACE I_PreInit EXTENDS I_Generic
// Called once during Plant startup before Init.
METHOD PreInit

// Startup hook called after PreInit and before PostInit.
INTERFACE I_Init EXTENDS I_Generic
// Called once during Plant startup.
METHOD Init

// Startup hook called after PreInit and Init.
INTERFACE I_PostInit EXTENDS I_Generic
// Called once during Plant startup after Init.
METHOD PostInit
```

Lifecycle interfaces run once during the first `Plant.Run()` call. They only run for function blocks that are registered as entities with `Entity(THIS^)`.

Execution order:

1. `I_PreInit.PreInit`
2. `I_Init.Init`
3. `I_PostInit.PostInit`

## `INTERFACE I_PreInit`

```iecst
INTERFACE I_PreInit EXTENDS I_Generic
METHOD PreInit
```

```iecst
(*
Marks a registered entity as having pre-initialization work that runs once before Init and PostInit during Plant startup.
*)
```

Use `I_PreInit` for early startup work that must happen before normal initialization.

## `INTERFACE I_Init`

```iecst
INTERFACE I_Init EXTENDS I_Generic
METHOD Init
```

```iecst
(*
Marks a registered entity as having initialization work that runs once during Plant startup after PreInit and before PostInit.
*)
```

Use `I_Init` for normal one-time startup work.

## `INTERFACE I_PostInit`

```iecst
INTERFACE I_PostInit EXTENDS I_Generic
METHOD PostInit
```

```iecst
(*
Marks a registered entity as having post-initialization work that runs once after PreInit and Init during Plant startup.
*)
```

Use `I_PostInit` when a function block needs to discover other registered entities or build lookup tables after all normal initialization has run.

## Example

```iecst
FUNCTION_BLOCK HmiUpdateAxesTable IMPLEMENTS I_Execute, I_PostInit
VAR
    _ett: Entity(THIS^);
    _exe: Execute(THIS^);
END_VAR
```

```iecst
METHOD PostInit
VAR
    iEtt: I_Entity;
    iAxis: I_Axis;
END_VAR

WHILE IsOk(Plant.NextEtt(iEtt)) DO
    IF __QUERYINTERFACE(iEtt.Raw, iAxis) THEN
        // Add iAxis to the HMI axis table.
    END_IF
END_WHILE
```
