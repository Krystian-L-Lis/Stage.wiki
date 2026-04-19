# Stage API Reference

_Rustdoc-style reference for the Stage TwinCAT 3 PLC library._

## Goal

Stage is a framework for writing scalable Structured Text applications in TwinCAT 3. It does not provide ready-made devices, axes, sensors, or process logic. Instead, it provides a runtime scaffold for registration, discovery, cyclic execution, startable jobs, task assignment, diagnostics, and small utility helpers.

The descriptions in these pages are written so they can later be copied into TwinCAT declarations as block comments or line comments for code hints.

## Topics

- [Logical Groups](logical-groups.md) - browse by PLC declaration type or by functionality
- [Comment Snippets](../comment-snippets.md) - concise comments and signatures for copying into TwinCAT
- [Usage Model](usage-model.md) - how a Stage application is normally wired
- [Core Runtime](core-runtime.md) - `Plant`, `Thread`, `I_Thread`, `I_Debug`, `DebugStruct`, `SubPlant`
- [Cyclic Execution](cyclic-execution.md) - `I_Execute`, `Execute`
- [Lifecycle Hooks](lifecycle-hooks.md) - `I_PreInit`, `I_Init`, `I_PostInit`
- [Entity Discovery](entity-discovery.md) - `I_Generic`, `I_Entity`, `Entity`
- [Jobs And Workers](jobs-and-workers.md) - `I_Job`, `Worker`, `I_Worker`, `JobState`
- [Results](results.md) - `Result`, `Ok`, `None`, `Error`, result helper functions
- [Strings](strings.md) - `Str`, `Ch`, `Strb`, `I_Strb`, `Strf`
- [Paths](paths.md) - `Path`, `I_Path`
- [Time](time.md) - `GetUnixTime`, `GetTaskCycleTime`
- [Math](math.md) - `Math`
- [Colors](colors.md) - `Argb`, `GenArgb`, `Argbb`
- [Configuration](configuration.md) - `Param`
- [Examples And Patterns](examples-and-patterns.md) - patterns from `Example/GatesBeltMeasurement`

## Item Index

| Item | Kind | Topic |
| --- | --- | --- |
| `Plant` | `PROGRAM` | [Core Runtime](core-runtime.md) |
| `Thread` | `FUNCTION_BLOCK` | [Core Runtime](core-runtime.md) |
| `I_Thread` | `INTERFACE` | [Core Runtime](core-runtime.md) |
| `I_Debug` | `INTERFACE` | [Core Runtime](core-runtime.md) |
| `DebugStruct` | `STRUCT` | [Core Runtime](core-runtime.md) |
| `SubPlant` | `FUNCTION_BLOCK` | [Core Runtime](core-runtime.md) |
| `I_Execute` | `INTERFACE` | [Cyclic Execution](cyclic-execution.md) |
| `Execute` | `FUNCTION_BLOCK` | [Cyclic Execution](cyclic-execution.md) |
| `I_PreInit` | `INTERFACE` | [Lifecycle Hooks](lifecycle-hooks.md) |
| `I_Init` | `INTERFACE` | [Lifecycle Hooks](lifecycle-hooks.md) |
| `I_PostInit` | `INTERFACE` | [Lifecycle Hooks](lifecycle-hooks.md) |
| `I_Generic` | `INTERFACE` | [Entity Discovery](entity-discovery.md) |
| `I_Entity` | `INTERFACE` | [Entity Discovery](entity-discovery.md) |
| `Entity` | `FUNCTION_BLOCK` | [Entity Discovery](entity-discovery.md) |
| `I_Job` | `INTERFACE` | [Jobs And Workers](jobs-and-workers.md) |
| `Worker` | `FUNCTION_BLOCK` | [Jobs And Workers](jobs-and-workers.md) |
| `I_Worker` | `INTERFACE` | [Jobs And Workers](jobs-and-workers.md) |
| `JobState` | `ENUM` | [Jobs And Workers](jobs-and-workers.md) |
| `Result` | `TYPE` | [Results](results.md) |
| `Str`, `Ch` | `TYPE` | [Strings](strings.md) |
| `Strb`, `I_Strb`, `Strf` | `FUNCTION_BLOCK`, `INTERFACE`, `PROGRAM` | [Strings](strings.md) |
| `Path`, `I_Path` | `FUNCTION_BLOCK`, `INTERFACE` | [Paths](paths.md) |
| `GetUnixTime`, `GetTaskCycleTime` | `FUNCTION` | [Time](time.md) |
| `Math` | `PROGRAM` | [Math](math.md) |
| `Argb`, `GenArgb`, `Argbb` | `TYPE`, `FUNCTION`, `FUNCTION_BLOCK` | [Colors](colors.md) |
| `Param` | `GVL` | [Configuration](configuration.md) |