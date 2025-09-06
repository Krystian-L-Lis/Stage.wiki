#Guide #Jobs  
# Overview
## Job
A unit of work with a lifecycle (`Idle → Enqueue → Ready → Running → Completed/Aborted`). Extend `Job` and override hooks to implement your logic.
## Worker
A scheduler/queue that holds jobs and runs them. Use a `LoopWorker` to spread work across cycles, or a `BlockingWorker` to finish one job before moving on.
## Example
**Goal**: run a small job over several PLC cycles.
- `LoopWorker.Run()` executes **one** job per call, then **defers** it to the back of the queue so others get a turn. Great for time-slicing.
- `Done()` is the signal that the job reached `Completed`. The worker will dequeue terminal states.
```
// --- Job implementation ---
FUNCTION_BLOCK MyJob EXTENDS Job
VAR
    step : INT;
END_VAR

// Called when job is enqueued -> Ready
METHOD PROTECTED OnStart
step := 0;

// Called each time the worker executes this job
METHOD PROTECTED OnRun
IF step < 10 THEN
    // Do a small chunk of work per cycle
    step := step + 1;
ELSE
    // Tell base class we’re done; moves to Completed
    Done();
END_IF

// --- Cyclic program using a LoopWorker ---
PROGRAM MAIN
VAR
    worker : LoopWorker;
    res    : Result;
    job    : MyJob;
END_VAR

// One-time wiring (e.g., first scan)
IF job.Worker = 0 THEN
    job.Worker := worker.Base; // must be Idle to set Worker
    res := job.Start();        // enqueues; expect Result.Ok
END_IF

// Called every PLC cycle
worker.Run();                  // runs first job, then defers it

```


<p align="center">
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/State">&lt; Previous</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Home">Home</a> | 
  <a>Next &gt;</a>
</p>