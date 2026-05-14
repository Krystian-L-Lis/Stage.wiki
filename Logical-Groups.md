# Logical Groups

This page groups the API by TwinCAT declaration type and by how it is used.

For direct code-hint copy work, use [Comment Snippets](Comment-Snippets).

## By PLC Declaration Type

### Programs

- [`Plant`](Core-Runtime#program-plant) - startup, diagnostics, entity iteration, and main-thread execution.
- [`Strf`](Strings#program-strf) - string formatting helpers.
- [`Math`](Math#program-math) - numeric helpers.

### Function Blocks

- [`Execute`](Cyclic-Execution#function_block-execute) - registers cyclic work.
- [`Entity`](Entity-Discovery#function_block-entity) - registers discoverable objects.
- [`Worker`](Jobs-And-Workers#function_block-worker) - registers startable jobs.
- [`Thread`](Core-Runtime#function_block-thread) - runs work assigned to a TwinCAT task.
- [`Strb`](Strings#function_block-strb), [`Path`](Paths#function_block-path), [`Argbb`](Colors#function_block-argbb) - utility builders.

### Interfaces

- [`I_Execute`](Cyclic-Execution#interface-i_execute) - cyclic execution contract.
- [`I_PreInit`, `I_Init`, `I_PostInit`](Lifecycle-Hooks) - lifecycle hooks for startup and newly created entities.
- [`I_OnlineChange`](Online-Change#i_onlinechange) - online-change refresh callback.
- [`I_Generic`](Entity-Discovery#interface-i_generic), [`I_Entity`](Entity-Discovery#interface-i_entity) - discovery.
- [`I_Job`](Jobs-And-Workers#interface-i_job), [`I_Worker`](Jobs-And-Workers#interface-i_worker) - jobs.
- [`I_Thread`](Core-Runtime#interface-i_thread), [`I_Debug`](Core-Runtime#interface-i_debug) - runtime support.
- [`I_Strb`](Strings#interface-i_strb), [`I_Path`](Paths#interface-i_path) - utility surfaces.

### Functions And Types

- [`IsOk`, `IsErr`, `IsNone`, `IsSome`, `IsFail`](Results#result-helper-functions) - `Result` predicates.
- [`GetUnixTime`, `GetTaskCycleTime`](Time) - timing helpers.
- [`GenArgb`](Colors#function-genargb) - packed ARGB generator.
- [`Result`](Results#type-result), [`JobState`](Jobs-And-Workers#enum-jobstate), [`Str`, `Ch`](Strings), [`Argb`](Colors#type-argb) - common types.

## By Functionality

- Startup and runtime: [`Plant`](Core-Runtime), [`Thread`](Core-Runtime), [`SubPlant`](Core-Runtime)
- Cyclic work: [`I_Execute`](Cyclic-Execution), [`Execute`](Cyclic-Execution)
- Discovery: [`I_Generic`](Entity-Discovery), [`Entity`](Entity-Discovery), `Plant.NextEtt`
- Startable procedures: [`I_Job`](Jobs-And-Workers), [`Worker`](Jobs-And-Workers)
- Online change: [`I_OnlineChange`](Online-Change), [`Lifecycle Hooks`](Lifecycle-Hooks)
- Utilities: [`Results`](Results), [`Strings`](Strings), [`Paths`](Paths), [`Time`](Time), [`Math`](Math), [`Colors`](Colors)

