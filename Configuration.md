# Configuration

## `GVL Param`

```iecst
// Stage diagnostic buffer limits.
{attribute 'qualified_only'}
VAR_GLOBAL CONSTANT
    MAX_PANIC_MSG: UDINT(1..16#7FFFFFFF) := 10; // Panic buffer entries; do not set to 0.
    MAX_WARN_MSG: UDINT(1..16#7FFFFFFF) := 10; // Warning buffer entries; do not set to 0.
    VALIDATION_GUARD: UDINT(1..16#7FFFFFFF) := 100_000; // Traversal guard for validation passes.
END_VAR
```

