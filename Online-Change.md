# Online Change

Stage treats an online change as a copied runtime model that must be repaired and validated before normal cyclic execution continues.

The framework does not try to replace developer intent. It preserves copied references when possible, repairs safe defaults, validates the runtime model, and reports anything suspicious through `Plant.Warn` or `Plant.Panic`.

## Cycle

When `Plant.Run()` detects an online change, it performs this sequence:

1. Thread ownership is repaired and work is redispatched if needed.
2. The Plant model is validated.
3. If at least one entity was created, lifecycle hooks run for the newly created entities.
4. If those init hooks panic, cyclic execution is disabled before the online-change callback or main thread can run.
5. `I_OnlineChange.OnOnlineChange(...)` is called on registered entities that implement it.
6. Online-change bookkeeping is cleared.
7. The main thread runs normally.

Startup also performs thread assignment and validation, but normal first-start assignment does not create warning noise.

## New Entity Initialization

Stage does not call init hooks on every copied entity after online change. During startup, the normal init sequence runs for the whole model. During online change, the init sequence runs only for entities created by that online change.

This keeps the public init interfaces simple and avoids passing online-change mode flags into application code. Existing instances should use `I_OnlineChange` to refresh copied runtime state; newly created instances get the normal init lifecycle first.

## Created And Deleted Entity Flags

`OnOnlineChange` receives two model-level flags:

- `bEntityCreated`: at least one entity was attached during the online change.
- `bEntityDeleted`: at least one entity was detached during the online change.

These are not per-entity flags. Stage latches them until `Plant.Run()` consumes the online change, so TwinCAT copy-code handling cannot accidentally erase the event.

## `I_OnlineChange`

```iecst
INTERFACE I_OnlineChange EXTENDS I_Generic

METHOD OnOnlineChange
VAR_INPUT
    bEntityDeleted: BOOL;
    bEntityCreated: BOOL;
END_VAR
```

Use `OnOnlineChange` to rebuild derived state that depends on the copied model, for example cached interface lists or discovered services.

Typical pattern:

```iecst
METHOD OnOnlineChange
VAR_INPUT
    bEntityDeleted: BOOL;
    bEntityCreated: BOOL;
END_VAR

_cached.Clear();
FindAndCacheInterfaces();
```

## Repaired Cases

These cases are considered safe to repair:

- An execute registration has no valid thread, or points to a thread that no longer exists: it is assigned to `MainThread`.
- A worker has no valid thread, or points to a thread that no longer exists: it is assigned to `MainThread`.
- An execute registration or active worker is still attached to a thread whose instance is leaving scope: it is moved to `MainThread`.
- An object is already linked during an attach attempt: the attach is skipped, `None` is returned, and a warning is recorded.

Repair actions during online change use `Plant.Warn`. They do not stop the runtime by themselves.

## Panic Cases

These cases are treated as model corruption and use `Plant.Panic`:

- Broken runtime links.
- Broken list boundaries.
- Cycles in entity, thread, execute, or worker lists.
- Garbage wrapper interfaces.
- Invalid discoverable entity interfaces.
- A runtime thread model that does not contain `MainThread`.

After a panic during online-change validation, cyclic execution is stopped before the main thread runs.

## Developer Responsibility

Prefer owner-bound registrations:

```iecst
_ett: Entity(THIS^);
_exe: Execute(THIS^);
_worker: Worker(THIS^);
```

Passing external owners or interfaces into `Execute` and `Worker` is advanced usage. Stage validates and repairs its managed runtime model, but it cannot prove arbitrary external lifetime rules for application objects.

If an existing instance needs to protect one-time application initialization, keep that flag inside the function block:

```iecst
IF NOT _bIsInit THEN
    _bIsInit := TRUE;
    // one-time setup
END_IF
```

Online change should usually refresh caches, not blindly repeat destructive initialization.

Adding methods, properties, or interface requirements to an existing function block contract is not considered a safe online-change operation. Treat those changes as full download/restart work unless you have explicitly proven the TwinCAT behavior for that specific case.

## Diagnostics

`Plant.Warn` is used when Stage safely changes behavior to keep the model valid. Examples:

- Defaulting a bad thread reference to `MainThread`.
- Moving work away from a deleted thread.
- Skipping an already-linked attach.

`Plant.Panic` is used when Stage cannot safely prove the model.

## Test Workflow

The `Test_OnlineChange` PLC project uses the `TEST_OC_STAGE` define to select one mutually exclusive stage:

- `INIT`: baseline download state.
- `NO_CHANGE`: same-shape online change.
- `REMOVE_THREAD`: removed secondary thread; work should be repaired to `MainThread`.
- `ADD_DELETE_ENTITY`: entity delete/create; created entity should receive init hooks before `OnOnlineChange`.
- `MOVE_MEMORY`: stable objects are moved inside program memory, not just appended.

Run each scenario as `INIT > TEST`, not as `INIT > TEST > TEST`. Counters, warnings, and latched state are intentionally visible for diagnosis, so chained tests can contaminate each other.

The test report is exposed as JSON in `GVL_OnlineChangeTest.Report.sJson`. Required checks must pass with `all: true` and `panic: 0`.
