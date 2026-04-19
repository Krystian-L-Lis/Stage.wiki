# Results

## `TYPE Result`

```iecst
// Result code: >0 Ok, 0 None, <0 Error.
TYPE Result : INT; END_TYPE
```

Stage uses:

- `Ok = 1`
- `None = 0`
- `Error = -1`

## Result Helper Functions

```iecst
// TRUE when nIn > 0; copies nIn to nOut.
FUNCTION IsOk : BOOL

// TRUE when nIn < 0; copies nIn to nOut.
FUNCTION IsErr : BOOL

// TRUE when nIn = 0; copies nIn to nOut.
FUNCTION IsNone : BOOL

// TRUE when nIn <> 0; copies nIn to nOut.
FUNCTION IsSome : BOOL

// TRUE when nIn <= 0; copies nIn to nOut.
FUNCTION IsFail : BOOL
```

Example:

```iecst
_result := _worker.Start();

IF IsOk(_result) THEN
    // Started.
ELSIF IsNone(_result) THEN
    // Command path was busy.
END_IF
```

