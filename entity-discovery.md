# Entity Discovery

## Copy-Paste Comments

Full snippet set: [Comment Snippets - Entity Discovery](../comment-snippets.md#entity-discovery).

```iecst
// Common discoverable base interface for registered entities.
INTERFACE I_Generic EXTENDS __SYSTEM.IQueryInterface, I_Debug

// Registered entity handle.
INTERFACE I_Entity EXTENDS _I_Entity
// Raw discoverable interface for __QUERYINTERFACE.
PROPERTY Raw : I_Generic

// Registers an I_Generic owner in the global entity list.
FUNCTION_BLOCK FINAL Entity IMPLEMENTS I_Entity

// Registers iGeneric during initialization; panics if iGeneric is 0.
METHOD FB_Init : BOOL
VAR_INPUT
    bInitRetains: BOOL; // TRUE on retain initialization.
    bInCopyCode: BOOL; // TRUE before online-change copy.
    iGeneric: I_Generic; // Owner to register; must not be 0.
END_VAR

// Replaces registered interface; returns Ok replaced, Error if no current interface.
METHOD Replace : Result
VAR_INPUT
    iGeneric: I_Generic; // Replacement interface.
END_VAR
```

Entity discovery lets function blocks register themselves once and lets other components find them through application interfaces.

## `INTERFACE I_Generic`

```iecst
INTERFACE I_Generic EXTENDS __SYSTEM.IQueryInterface, I_Debug
```

```iecst
(*
Provides the common discoverable base interface for function blocks that should be registered as Stage entities and queried at runtime.
*)
```

Extend `I_Generic` from application interfaces that should be discoverable with `Entity` and `__QUERYINTERFACE`.

```iecst
INTERFACE I_Laser EXTENDS I_Generic
PROPERTY Distance : LREAL
```

## `INTERFACE I_Entity`

```iecst
INTERFACE I_Entity EXTENDS _I_Entity
PROPERTY Raw : I_Generic
```

```iecst
(*
Represents one registered discoverable entity and exposes its raw I_Generic interface for runtime interface queries.
*)
```

Use `I_Entity` when iterating through the global Stage entity registry.

## `FUNCTION_BLOCK Entity`

```iecst
FUNCTION_BLOCK FINAL Entity IMPLEMENTS I_Entity
VAR
    _iGeneric: I_Generic;
END_VAR
```

```iecst
(*
Registers an I_Generic function block in the global Stage entity list so other components can discover it at runtime.
*)
```

Place an `Entity(THIS^)` member inside a function block that implements `I_Generic` directly or through an application-specific interface.

```iecst
PROPERTY Raw : I_Generic
```

Returns the registered `I_Generic` interface pointer.

```iecst
METHOD Replace : Result
VAR_INPUT
    iGeneric: I_Generic;
END_VAR
```

Replaces the raw registered interface and returns `Ok` when the entity already contains a valid interface. This is mainly useful for indirection or test substitution.

## Example

```iecst
INTERFACE I_SafetyReceiver EXTENDS I_Generic
METHOD SetSafety
VAR_INPUT
    bSafetyOk: BOOL;
    bDoorClosed: BOOL;
END_VAR
```

```iecst
FUNCTION_BLOCK Cylinder IMPLEMENTS I_Execute, I_Cylinder, I_SafetyReceiver
VAR
    _ett: Entity(THIS^);
    _exe: Execute(THIS^);
END_VAR
```

```iecst
VAR
    iEtt: I_Entity;
    iReceiver: I_SafetyReceiver;
END_VAR

WHILE IsOk(Plant.NextEtt(iEtt)) DO
    IF __QUERYINTERFACE(iEtt.Raw, iReceiver) THEN
        iReceiver.SetSafety(bSafetyOk := TRUE, bDoorClosed := TRUE);
    END_IF
END_WHILE
```

## Panics

`Entity` registers a startup panic when constructed with a null `I_Generic` interface or when it cannot attach itself to the global registry.
