# Jobs And Workers

Workers run startable jobs. A job is inactive while idle, attaches to its thread when started, executes until stopped, then detaches and returns to idle.

## `INTERFACE I_Job`

```iecst
// Startable job contract processed by Worker.
INTERFACE I_Job EXTENDS I_Debug

// Called once when the worker enters Init.
METHOD JobInit

// Called every worker cycle while Busy.
METHOD JobExecute

// Called once when the worker leaves Done.
METHOD JobExit
```

## `FUNCTION_BLOCK Worker`

```iecst
// Registers an I_Job owner as a startable worker.
FUNCTION_BLOCK FINAL Worker IMPLEMENTS I_Worker
```

Methods:

- `Start` - returns `Ok` when attached, `None` when command busy, `Error` for invalid state or missing job.
- `Stop` - requests shutdown; busy jobs move to `Done`, call `JobExit`, and return to `Idle`.

Properties:

- `State : JobState` - current worker state.
- `Thread : I_Thread` - thread that processes this worker; can change while `Idle`.

## `INTERFACE I_Worker`

```iecst
// Public command interface for a Worker.
INTERFACE I_Worker EXTENDS _I_Worker
```

Public members:

- `Start() : Result`
- `Stop()`
- `State : JobState`
- `Thread : I_Thread`

## `ENUM JobState`

```iecst
TYPE JobState :
(
    Idle, // Not attached to a thread.	
    Init, // On JobInit call.
    Busy, // Calls JobExecute each worker cycle.
    Done, // Detaches from the thread.
    PreInit, // Attached to thread, before JobInit is called.
    PreExit // Between Stop and JobExit call. Will call JobExit and detach.
) BYTE;
END_TYPE
```

## Example

```iecst
FUNCTION_BLOCK FindBelt IMPLEMENTS I_Job, I_Procedure
VAR
    _worker: Worker(THIS^);
    _ett: Entity(THIS^);
END_VAR
```

## Online Change Notes

`Worker(THIS^)` is the recommended and online-change-safe pattern. Passing another object as the owner is advanced usage; Stage can repair its managed worker model, but it cannot prove arbitrary external object lifetimes.

If a worker's assigned thread disappears or is invalid after an online change, Stage assigns the worker to `MainThread` and records a warning. If an active worker was attached to a thread that leaves scope, Stage moves it to `MainThread` before cyclic execution continues.

`JobInit`, `JobExecute`, and `JobExit` are worker state callbacks. They are separate from the Plant lifecycle hooks described in [Lifecycle Hooks](Lifecycle-Hooks).

