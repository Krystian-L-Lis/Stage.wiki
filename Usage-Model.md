# Usage Model

Stage applications usually follow this shape:

1. Add the Stage library reference.
2. Implement Stage interfaces on your function blocks.
3. Add registration members such as `Entity(THIS^)`, `Execute(THIS^)`, or `Worker(THIS^)`.
4. Call `Plant.Run()` once per cycle from `MAIN`.
5. Optionally create extra `Thread` instances in other task programs.

## Main Program

```iecst
PROGRAM MAIN
VAR
    SystemTime: SystemTime;
END_VAR

Plant.Run();
```

## Fast Task Program

```iecst
{attribute 'global_init_slot' := '49000'}
PROGRAM FAST
VAR
    Thread: Thread;
END_VAR

Thread.Run();
```

## Cyclic Function Block

```iecst
FUNCTION_BLOCK SystemTime IMPLEMENTS I_Execute, I_SystemTime
VAR
    _exe: Execute(THIS^);
    _ett: Entity(THIS^);
END_VAR
```

