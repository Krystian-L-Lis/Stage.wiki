# Configuration

## Copy-Paste Comments

Full snippet set: [Comment Snippets - Configuration](../comment-snippets.md#configuration).

```iecst
// Stage diagnostic buffer limits.
{attribute 'qualified_only'}
VAR_GLOBAL CONSTANT
    MAX_PANIC_MSG: UDINT(1..16#7FFFFFFF) := 10; // Panic buffer entries; do not set to 0.
    MAX_WARN_MSG: UDINT(1..16#7FFFFFFF) := 10; // Warning buffer entries; do not set to 0.
END_VAR
```

## `GVL Param`

```iecst
{attribute 'qualified_only'}
VAR_GLOBAL CONSTANT
    MAX_PANIC_MSG: UDINT(1..16#7FFFFFFF) := 10;
    MAX_WARN_MSG : UDINT(1..16#7FFFFFFF) := 10;
END_VAR
```

```iecst
(*
Defines Stage diagnostic buffer limits for panic and warning messages.
*)
```

Do not set these limits to zero. The backing arrays are one-based and expect at least one slot.
