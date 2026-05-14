# Entity Discovery

Entity discovery lets function blocks register themselves once and lets other components find them through application interfaces.

## `INTERFACE I_Generic`

```iecst
// Common discoverable base interface for registered entities.
INTERFACE I_Generic EXTENDS __SYSTEM.IQueryInterface, I_Debug
```

Application interfaces should extend `I_Generic` when they should be found through Stage discovery.

```iecst
INTERFACE I_Laser EXTENDS I_Generic
PROPERTY Distance : LREAL
```

## `INTERFACE I_Entity`

```iecst
// Registered entity handle.
INTERFACE I_Entity EXTENDS _I_Entity

// Raw discoverable interface for __QUERYINTERFACE.
PROPERTY Raw : I_Generic
```

## `FUNCTION_BLOCK Entity`

```iecst
// Registers an I_Generic owner in the global entity list.
FUNCTION_BLOCK FINAL Entity IMPLEMENTS I_Entity
```

Place `Entity(THIS^)` inside a function block that implements `I_Generic` directly or through an application-specific interface.

Properties:

- `Raw : I_Generic` - discoverable owner interface used with `__QUERYINTERFACE`.

```iecst
FUNCTION_BLOCK Cylinder IMPLEMENTS I_Execute, I_Cylinder, I_SafetyReceiver
VAR
    _ett: Entity(THIS^);
    _exe: Execute(THIS^);
END_VAR
```

Discovery:

```iecst
WHILE IsOk(Plant.NextEtt(iEtt)) DO
    IF __QUERYINTERFACE(iEtt.Raw, iReceiver) THEN
        iReceiver.SetSafety(bSafetyOk := TRUE, bDoorClosed := TRUE);
    END_IF
END_WHILE
```

## Online Change Notes

Newly created entities receive the normal lifecycle hooks before `I_OnlineChange.OnOnlineChange(...)` is called. Existing copied entities do not receive lifecycle hooks again just because an online change happened.

If a function block caches discovered interfaces, implement `I_OnlineChange` and rebuild that cache there. The callback receives model-level created/deleted flags so the cache owner can decide whether it needs to refresh.

