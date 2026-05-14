# Stage API Reference

_Reference for the Stage TwinCAT 3 PLC library._

## Goal

Stage provides scaffolding for TwinCAT 3 PLC applications: registration, runtime discovery, cyclic execution, startable jobs, task assignment, diagnostics, and small utility helpers.

The descriptions are short enough to copy into TwinCAT declarations as code-hint comments.

## Topics

- [Logical Groups](Logical-Groups) - browse by PLC declaration type or functionality
- [Usage Model](Usage-Model) - normal Stage application wiring
- [Core Runtime](Core-Runtime) - `Plant`, `Thread`, `I_Thread`, `I_Debug`, `DebugStruct`
- [Cyclic Execution](Cyclic-Execution) - `I_Execute`, `Execute`
- [Lifecycle Hooks](Lifecycle-Hooks) - startup and new-entity hooks
- [Online Change](Online-Change) - repair, validation, warnings, and `I_OnlineChange`
- [Entity Discovery](Entity-Discovery) - `I_Generic`, `I_Entity`, `Entity`
- [Jobs And Workers](Jobs-And-Workers) - `I_Job`, `Worker`, `I_Worker`, `JobState`
- [Changelog](Changelog) - notable framework changes
- [Results](Results) - `Result`, `Ok`, `None`, `Error`, helper functions
- [Strings](Strings) - `Str`, `Ch`, `Strb`, `I_Strb`, `Strf`
- [Paths](Paths) - `Path`, `I_Path`
- [Time](Time) - `GetUnixTime`, `GetTaskCycleTime`
- [Math](Math) - `Math`
- [Colors](Colors) - `Argb`, `GenArgb`, `Argbb`
- [Configuration](Configuration) - `Param`

## Item Index

| Item | Kind | Topic |
| --- | --- | --- |
| `Plant` | `PROGRAM` | [Core Runtime](Core-Runtime) |
| `Thread` | `FUNCTION_BLOCK` | [Core Runtime](Core-Runtime) |
| `SubPlant` | `FUNCTION_BLOCK` | [Core Runtime](Core-Runtime) |
| `I_Execute`, `Execute` | `INTERFACE`, `FUNCTION_BLOCK` | [Cyclic Execution](Cyclic-Execution) |
| `I_PreInit`, `I_Init`, `I_PostInit` | lifecycle interfaces | [Lifecycle Hooks](Lifecycle-Hooks) |
| `I_OnlineChange` | `INTERFACE` | [Online Change](Online-Change) |
| `I_Generic`, `I_Entity`, `Entity` | discovery API | [Entity Discovery](Entity-Discovery) |
| `I_Job`, `Worker`, `I_Worker`, `JobState` | job API | [Jobs And Workers](Jobs-And-Workers) |
| `Result` and helpers | result API | [Results](Results) |
| `Strb`, `Strf`, `Path`, `Math`, time, color helpers | utilities | [Logical Groups](Logical-Groups) |

