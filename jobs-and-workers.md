# Jobs And Workers

## Copy-Paste Comments

Full snippet set: [Comment Snippets - Jobs And Workers](../comment-snippets.md#jobs-and-workers).

```iecst
// Startable job contract processed by Worker.
INTERFACE I_Job EXTENDS I_Debug
// Called once when the worker enters Init.
METHOD JobInit
// Called every worker cycle while Busy.
METHOD JobExecute
// Called once when the worker leaves Done.
METHOD JobExit

// Registers an I_Job owner as a startable worker.
FUNCTION_BLOCK FINAL Worker IMPLEMENTS I_Worker

// Starts idle job; returns Ok attached, None command busy, Error invalid state or job.
METHOD Start : Result

// Requests stop; Busy moves to Done and calls JobExit before returning Idle.
METHOD Stop

// Thread that processes this worker; can change while Idle.
PROPERTY Thread : I_Thread
```

Workers run startable jobs. A job is inactive while idle, attaches to its thread when started, executes until stopped, then detaches and returns to idle.

## `INTERFACE I_Job`

```iecst
INTERFACE I_Job EXTENDS I_Debug
METHOD JobInit
METHOD JobExecute
METHOD JobExit
```

```iecst
(*
Defines a startable job with one-cycle initialization, repeated execution while busy, and one-cycle exit cleanup.
*)
```

Implement `I_Job` for procedures that are started by command and then processed by a `Worker` until they stop or complete.

## `FUNCTION_BLOCK Worker`

```iecst
FUNCTION_BLOCK FINAL Worker IMPLEMENTS I_Worker
VAR
    _iThread: I_Thread := _Plant.MainThread;
    _iJob: I_Job;
    _eState: JobState;
END_VAR
```

```iecst
(*
Registers an I_Job function block as a startable worker that is processed by a Stage thread until the job returns to Idle.
*)
```

Place a `Worker(THIS^)` member inside a function block that implements `I_Job`. Unlike `Execute`, workers are processed only after `Start()` attaches them to their assigned thread.

```iecst
METHOD Start : Result
```

Requests the job to start. Returns `Ok` when the worker attaches to its thread, `None` when the command lock is busy, or `Error` when the job cannot start from the current state.

```iecst
METHOD Stop
```

Requests the job to stop. A busy worker transitions to `Done`, calls `JobExit`, detaches from the thread, and returns to `Idle`.

```iecst
PROPERTY State : JobState
PROPERTY Thread : I_Thread
```

`State` returns the current worker state. `Thread` selects where the worker is processed; it can be changed while the worker is idle.

## `INTERFACE I_Worker`

```iecst
INTERFACE I_Worker EXTENDS _I_Worker
METHOD Start : Result
METHOD Stop
PROPERTY State : JobState
```

```iecst
(*
Exposes the public command surface for a Worker so other function blocks can start, stop, and inspect a registered job.
*)
```

Use `I_Worker` when another component needs to command a worker without knowing the concrete function block type.

## `ENUM JobState`

```iecst
{attribute 'qualified_only'}
{attribute 'strict'}
{attribute 'to_string'}
TYPE JobState :
(
    Idle,
    Init,
    Busy,
    Done
) BYTE;
END_TYPE
```

```iecst
(*
Represents the Worker lifecycle state: idle, initializing, executing, or finishing.
*)
```

`JobState` is `qualified_only`; compare values as `JobState.Idle`, `JobState.Init`, `JobState.Busy`, and `JobState.Done`.

## State Flow

```text
Idle -> Start() -> Init -> JobInit() -> Busy -> JobExecute()
Busy -> Stop() -> Done -> JobExit() -> Idle
```

## Example

```iecst
FUNCTION_BLOCK ApplyMould IMPLEMENTS I_Job, I_Procedure
VAR
    _worker: Worker(THIS^);
    _ett: Entity(THIS^);
END_VAR
```

```iecst
METHOD JobInit
// Reset procedure state before the first busy cycle.
```

```iecst
METHOD JobExecute
// Run one step of the procedure.
IF bComplete THEN
    _worker.Stop();
END_IF
```

```iecst
METHOD JobExit
// Clear command bits, release outputs, and publish final state.
```

## Fast Thread Example

```iecst
FUNCTION_BLOCK RecordInside IMPLEMENTS I_Procedure, I_Job
VAR
    _worker: Worker(THIS^) := (Thread := FAST.Thread);
    _ett: Entity(THIS^);
END_VAR
```
