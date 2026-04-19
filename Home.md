# Stage API Reference

_Rustdoc-style reference for the Stage TwinCAT 3 PLC library._

## Goal

Stage provides scaffolding for TwinCAT 3 PLC applications: registration, runtime discovery, cyclic execution, startable jobs, task assignment, diagnostics, and small utility helpers.

The descriptions are short enough to copy into TwinCAT declarations as code-hint comments.

## Topics

- [Logical Groups](Logical-Groups) - browse by PLC declaration type or functionality
- [Comment Snippets](Comment-Snippets) - concise comments and signatures for copying into TwinCAT
- [Usage Model](Usage-Model) - normal Stage application wiring
- [Core Runtime](Core-Runtime) - `Plant`, `Thread`, `I_Thread`, `I_Debug`, `DebugStruct`, `SubPlant`
- [Cyclic Execution](Cyclic-Execution) - `I_Execute`, `Execute`
- [Lifecycle Hooks](Lifecycle-Hooks) - `I_PreInit`, `I_Init`, `I_PostInit`
- [Entity Discovery](Entity-Discovery) - `I_Generic`, `I_Entity`, `Entity`
- [Jobs And Workers](Jobs-And-Workers) - `I_Job`, `Worker`, `I_Worker`, `JobState`
- [Results](Results) - `Result`, `Ok`, `None`, `Error`, helper functions
- [Strings](Strings) - `Str`, `Ch`, `Strb`, `I_Strb`, `Strf`
- [Paths](Paths) - `Path`, `I_Path`
- [Time](Time) - `GetUnixTime`, `GetTaskCycleTime`
- [Math](Math) - `Math`
- [Colors](Colors) - `Argb`, `GenArgb`, `Argbb`
- [Configuration](Configuration) - `Param`
- [Examples And Patterns](Examples-And-Patterns) - usage from `Example/GatesBeltMeasurement`

## Item Index

| Item | Kind | Topic |
| --- | --- | --- |
| `Plant` | `PROGRAM` | [Core Runtime](Core-Runtime) |
| `Thread` | `FUNCTION_BLOCK` | [Core Runtime](Core-Runtime) |
| `SubPlant` | `FUNCTION_BLOCK` | [Core Runtime](Core-Runtime) |
| `I_Execute`, `Execute` | `INTERFACE`, `FUNCTION_BLOCK` | [Cyclic Execution](Cyclic-Execution) |
| `I_PreInit`, `I_Init`, `I_PostInit` | `INTERFACE` | [Lifecycle Hooks](Lifecycle-Hooks) |
| `I_Generic`, `I_Entity`, `Entity` | discovery API | [Entity Discovery](Entity-Discovery) |
| `I_Job`, `Worker`, `I_Worker`, `JobState` | job API | [Jobs And Workers](Jobs-And-Workers) |
| `Result` and helpers | result API | [Results](Results) |
| `Strb`, `Strf`, `Path`, `Math`, time, color helpers | utilities | [Logical Groups](Logical-Groups) |

