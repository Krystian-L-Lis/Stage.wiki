# Results

## Copy-Paste Comments

Full snippet set: [Comment Snippets - Results](../comment-snippets.md#results).

```iecst
// Result code: >0 Ok, 0 None, <0 Error.
TYPE Result : INT; END_TYPE

// TRUE when nIn > 0; copies nIn to nOut.
FUNCTION IsOk : BOOL
VAR_INPUT
    nIn: Result; // Result to test.
END_VAR
VAR_OUTPUT
    nOut: Result; // Copy of nIn.
END_VAR

// TRUE when nIn <= 0; copies nIn to nOut.
FUNCTION IsFail : BOOL
VAR_INPUT
    nIn: Result; // Result to test.
END_VAR
VAR_OUTPUT
    nOut: Result; // Copy of nIn.
END_VAR
```

## `TYPE Result`

```iecst
TYPE Result : INT; END_TYPE
```

```iecst
(*
Represents a compact result code where positive values are success, zero is none or not found, and negative values are errors.
*)
```

Stage uses `Result` for simple status returns:

- `Ok = 1`
- `None = 0`
- `Error = -1`

## Result Constants

```iecst
VAR_GLOBAL CONSTANT
    None  : Result := 0;
    Ok    : Result := 1;
    Error : Result := -1;
END_VAR
```

```iecst
(*
Provides generic Result values for success, absence, and failure.
*)
```

## Result Helper Functions

```iecst
FUNCTION IsOk : BOOL
VAR_INPUT nIn : Result; END_VAR
VAR_OUTPUT nOut : Result; END_VAR
```

Returns `TRUE` when `nIn > 0` and optionally carries the value into `nOut`.

```iecst
FUNCTION IsErr : BOOL
VAR_INPUT nIn : Result; END_VAR
VAR_OUTPUT nOut : Result; END_VAR
```

Returns `TRUE` when `nIn < 0` and optionally carries the value into `nOut`.

```iecst
FUNCTION IsNone : BOOL
VAR_INPUT nIn : Result; END_VAR
VAR_OUTPUT nOut : Result; END_VAR
```

Returns `TRUE` when `nIn = 0` and optionally carries the value into `nOut`.

```iecst
FUNCTION IsSome : BOOL
VAR_INPUT nIn : Result; END_VAR
VAR_OUTPUT nOut : Result; END_VAR
```

Returns `TRUE` when `nIn <> 0` and optionally carries the value into `nOut`.

```iecst
FUNCTION IsFail : BOOL
VAR_INPUT nIn : Result; END_VAR
VAR_OUTPUT nOut : Result; END_VAR
```

Returns `TRUE` when `nIn <= 0` and optionally carries the value into `nOut`.

## Example

```iecst
_result := _worker.Start();

IF IsOk(_result) THEN
    // The job was accepted by its thread.
ELSIF IsNone(_result) THEN
    // The command path was busy.
ELSE
    // The job could not start from its current state.
END_IF
```
