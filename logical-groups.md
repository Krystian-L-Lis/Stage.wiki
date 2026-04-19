# Logical Groups

This page groups the API two ways: by TwinCAT declaration type and by the role each item plays in a Stage application.

For direct code-hint copy work, use [Comment Snippets](../comment-snippets.md).

## By PLC Declaration Type

### Programs

- [`Plant`](core-runtime.md#program-plant) - application-wide startup, diagnostics, entity iteration, and main thread execution.
- [`Strf`](strings.md#program-strf) - string formatting helpers.
- [`Math`](math.md#program-math) - numeric helpers.

### Function Blocks

- [`Execute`](cyclic-execution.md#function_block-execute) - registers an `I_Execute` owner for cyclic execution.
- [`Entity`](entity-discovery.md#function_block-entity) - registers an `I_Generic` owner for runtime discovery.
- [`Worker`](jobs-and-workers.md#function_block-worker) - registers an `I_Job` owner as a startable worker.
- [`Thread`](core-runtime.md#function_block-thread) - runs executors and active workers assigned to a TwinCAT task.
- [`Strb`](strings.md#function_block-strb) - chainable string builder.
- [`Path`](paths.md#function_block-path) - generated path identifier.
- [`Argbb`](colors.md#function_block-argbb) - ARGB component builder.
- [`SubPlant`](core-runtime.md#function_block-subplant) - reserved, not part of the current recommended workflow.

### Interfaces

- [`I_Execute`](cyclic-execution.md#interface-i_execute) - cyclic execution contract.
- [`I_PreInit`](lifecycle-hooks.md#interface-i_preinit), [`I_Init`](lifecycle-hooks.md#interface-i_init), [`I_PostInit`](lifecycle-hooks.md#interface-i_postinit) - startup lifecycle hooks.
- [`I_Generic`](entity-discovery.md#interface-i_generic) - common discoverable interface base.
- [`I_Entity`](entity-discovery.md#interface-i_entity) - registered entity handle.
- [`I_Job`](jobs-and-workers.md#interface-i_job) - startable job contract.
- [`I_Worker`](jobs-and-workers.md#interface-i_worker) - public worker command surface.
- [`I_Thread`](core-runtime.md#interface-i_thread) - execution thread identity.
- [`I_Debug`](core-runtime.md#interface-i_debug) - diagnostic marker.
- [`I_Strb`](strings.md#interface-i_strb) - string builder chaining surface.
- [`I_Path`](paths.md#interface-i_path) - path reader and option surface.

### Functions

- [`IsOk`, `IsErr`, `IsNone`, `IsSome`, `IsFail`](results.md#result-helper-functions) - `Result` predicates.
- [`GetUnixTime`](time.md#function-getunixtime) - system time as Unix-relative 100 ns ticks.
- [`GetTaskCycleTime`](time.md#function-gettaskcycletime) - current task cycle time in seconds.
- [`GenArgb`](colors.md#function-genargb) - packed ARGB generator.

### Data Types

- [`Result`](results.md#type-result) - compact status code.
- [`JobState`](jobs-and-workers.md#enum-jobstate) - worker lifecycle state.
- [`Str`](strings.md#type-str), [`Ch`](strings.md#type-ch) - string aliases.
- [`Argb`](colors.md#type-argb) - packed color alias.
- [`DebugStruct`](core-runtime.md#struct-debugstruct) - diagnostic message entry.

### Global Lists And Constants

- [`Param`](configuration.md#gvl-param) - panic and warning buffer limits.
- Result constants [`Ok`, `None`, `Error`](results.md#result-constants) - generic status values.

## By Functionality

### Startup And Main Runtime

- [`Plant.Run`](core-runtime.md#program-plant) initializes Stage and runs the main thread.
- [`I_PreInit`, `I_Init`, `I_PostInit`](lifecycle-hooks.md) add ordered one-shot startup hooks.
- [`Plant.Panic`, `Plant.Warn`](core-runtime.md#program-plant) publish startup and runtime diagnostics.

### Automatic Cyclic Execution

- Implement [`I_Execute`](cyclic-execution.md#interface-i_execute).
- Add an [`Execute(THIS^)`](cyclic-execution.md#function_block-execute) member.
- Assign `Execute.Thread` when the function block should run outside the main task.

### Runtime Discovery And Dependency Lookup

- Define application interfaces that extend [`I_Generic`](entity-discovery.md#interface-i_generic).
- Add an [`Entity(THIS^)`](entity-discovery.md#function_block-entity) member.
- Iterate with [`Plant.NextEtt`](core-runtime.md#program-plant) and query with `__QUERYINTERFACE`.

### Startable Procedures

- Implement [`I_Job`](jobs-and-workers.md#interface-i_job).
- Add a [`Worker(THIS^)`](jobs-and-workers.md#function_block-worker) member.
- Start work with `Start`, stop it with `Stop`, and watch [`JobState`](jobs-and-workers.md#enum-jobstate).

### Multi-Task Execution

- Declare a [`Thread`](core-runtime.md#function_block-thread) in a PLC program mapped to the desired task.
- Call `Thread.Run()` from that program.
- Set `Execute.Thread` or `Worker.Thread` to that thread during initialization.

### Formatting And Identifiers

- Use [`Strb`](strings.md#function_block-strb) for chainable string construction.
- Use [`Strf`](strings.md#program-strf) for formatting, padding, and simple time text.
- Use [`Path`](paths.md#function_block-path) for generated instance-path identifiers.

### Math, Time, And Color Helpers

- Use [`Math`](math.md#program-math) for scaling, smoothing, filtering, random values, and rounding.
- Use [`GetUnixTime`](time.md#function-getunixtime) and [`GetTaskCycleTime`](time.md#function-gettaskcycletime) for timing.
- Use [`GenArgb`](colors.md#function-genargb) or [`Argbb`](colors.md#function_block-argbb) for packed ARGB values.
