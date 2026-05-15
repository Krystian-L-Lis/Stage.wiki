# Changelog

## 4.1.1

### Fixed

- Avoided direct comparisons against interface-valued property results so the framework compiles cleanly on TwinCAT builds that reject expressions like `iSomeItf.OtherItf <> 0`.

## 4.1.0

### Added

- Added online-change repair and validation in `Plant.Run()`.
- Added `I_OnlineChange.OnOnlineChange(bEntityDeleted, bEntityCreated)` for entities that need to refresh derived state after online change.
- Added targeted lifecycle handling for entities created during online change.
- Added broader runtime validation so secondary thread lists, active workers, and idle workers can be checked.
- Added validation support for Stage runtime objects and discoverable interfaces.
- Added `Test_OnlineChange` stages for no-change, removed-thread repair, entity add/delete, and memory-move scenarios.

### Changed

- Startup dispatch is quiet: normal first-start thread assignment does not create warnings.
- Online-change dispatch logs `Plant.Warn` when it repairs safe cases, such as defaulting a bad thread reference to `MainThread`.
- Online-change init hooks now run only for newly created entities; existing copied entities should refresh through `I_OnlineChange`.
- Work attached to a thread that leaves scope is moved to `MainThread` before the thread is detached.
- Already-linked attach attempts are idempotent: they warn, return `None`, and do not panic.
- `Worker.Start()` avoids repeated heavy validation; thread ownership is validated during assignment, repair, and validation phases.
- `Plant.Warn` now uses `Param.MAX_WARN_MSG` for warning-buffer bounds.
- Online-change entity-created/deleted events are latched so copy code does not clear them before `Plant.Run()` handles them.


### Validation

- Plant validation now checks entity lists, thread ownership, execute lists, and worker lists.
- Broken links, cycles, invalid wrappers, invalid entity references, and missing `MainThread` panic before cyclic execution continues.

### Notes

- Online-change repair is intentionally conservative. Stage repairs framework-owned/defaultable thread ownership, but application function blocks still own their own initialization and cache-refresh logic.
