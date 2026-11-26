# Plan: MbeTable simplification

## Status

Proposal. Nothing here is approved for execution. The analysis ran against `1e26b4d`.
`master` at `af3c91e` adds only `Tests/FbContracts/*` and one palette icon fix, so every
finding still holds. Re-run the measurements in "Method" before starting a step.

## Goal

Make `Recipes/MbeTable` readable, with predictable state and logic testable through
behaviour, by removing layers that decide nothing. No platform constraint is relaxed.

## Verdict

The Recipes tree can shrink to about a third of its size: from 402 `.cs` files and 23,270
lines to about 100 to 120 files and 8,000 to 9,500 lines. The direction has medium
confidence. The numbers are estimates from per-slice projections, not measurements.

The cut is mostly removal. Dependency direction is already correct, so this is a sequence
of moves, not a redesign. The target keeps Microsoft.Extensions.DependencyInjection and has
no state machine and no hand-built composition object, so neither earlier failure returns
(see "History").

OpcTreeManager already has the target style: static pure planners that return `Result`,
immutable plan records, one seam interface with a real fake (`ISubtreeDisconnector`) and
115 tests. MbeTable should converge on it.

## Findings

### Size

| Area (`NtoLib/Recipes/MbeTable`) | Files | Lines |
|---|---|---|
| ModulePresentation | 54 | 4,304 |
| ModuleCore | 84 | 3,613 |
| ModuleConfig | 65 | 3,386 |
| ModuleApplication | 52 | 2,705 |
| ServiceRecipeAssembly | 36 | 1,730 |
| ServiceModbusTCP | 30 | 1,722 |
| ServiceCsv | 23 | 1,084 |
| ModuleInfrastructure | 14 | 962 |
| other (Clipboard, Status, Logger, Utilities, ResultsExtension) | 19 | 757 |
| root (`MbeTableFB.*`, `TableControl.*`, `RecipeFbConfigurationHelper`, `IPinGroupReader`) | 13 | 1,724 |

245 of 390 files have 40 lines or fewer. MbeTable takes 172 of 532 commits.

### Messages pass through layers

On every traced path one hop decides (`PolicyEngine.Decide` inside
`OperationPipelineRunner`) and one translates for display (`StatusPresenter`). The other
hops check `IsFailed`, return the failure and copy warnings forward by hand.

- CSV load crosses 13 method boundaries: 2 decide, 1 translates, 9 pass through.
- The empty-path check runs three times: `RecipeOperationService.cs:175`,
  `CsvService.cs:39` (both `ApplicationFilePathEmptyError`), `RecipeFileService.cs:47`
  (`CsvFilePathEmptyError`), plus `File.Exists` in `TablePresenter.cs:79`.
- The recipe is validated twice on CSV load: `AssemblyPipeline.cs:32` and `CsvService.cs:62`.
  Duplicate warnings are removed only by `.Distinct()` in `StatusPresenter`.
- MbeTable has 169 `IsFailed` checks and about 74 forwarding calls (`ToResult`,
  `WithReasons`, `Result.Fail(x.Errors)`). The exact count depends on the search pattern.

### Error classes are a string catalogue

114 error and warning classes in about 107 files, 1,947 lines. A typical class passes two
strings to `BilingualError`. 106 classes have no reference other than `new`: 91 are
constructed, 15 are never constructed in production, among them
`CoreForLoopInvalidIterationCountWarning`, which is registered in the policy.
`ErrorPolicyRegistry` registers 6 warning classes. Five have severity Warning and
`CoreEmptyRecipeWarning` has severity Info (`ErrorPolicyRegistry.cs:38`). No error subclass
changes a decision: errors block through "is it an `IError`". Commit
`ffb3ad5` chose one class per error to remove numeric codes. Collapsing the catalogue is a
consequence of fixing the hops, not a first step.

### Boundaries

Dependencies point one way: Presentation to Application to Core, Services to Core. Nothing
in Core or the Services references Application or Presentation. Four cycles exist, all
caused by type placement:

- Core and Config use each other's entities and definitions.
- Core uses `ModuleInfrastructure`. `IActionTargetProvider` lives there. Its Core
  consumers are `RecipeMutator` and `ComboboxDataProvider`, and `AssemblyValidator` and
  `TargetAvailabilityValidator` use it too. `TimerService.cs:7` imports
  `ModuleInfrastructure.PinDataManager`.
- `ServiceModbusTCP` uses `ModuleInfrastructure` only for `RuntimeOptions`.
- `ServiceStatus` uses `ModulePresentation` only for `ColorScheme`.

One split is misplaced. `ServiceRecipeAssembly` holds `CsvAssemblyStrategy` and
`ModbusAssemblyStrategy` away from `ServiceCsv` and `ServiceModbusTCP`. Each strategy has
exactly one consumer. `ModuleApplication/Operations/{Csv,Modbus}` wraps each again, and the
second wrapper causes the double validation. Shared code is `AssemblyValidator` (CSV,
Modbus, clipboard) and `AssemblyPipeline` (CSV, Modbus). The clipboard has its own parser.

### Duplicated mechanisms

- Two deciders run a similar policy loop: `StateProvider.EvaluateUnsafe`
  (`StateProvider.cs:236-271`) before an operation and `PolicyEngine.Decide` after it. They
  disagree on Info: `StateProvider.cs:263-267` blocks an Info reason as an error, and
  `PolicyEngine.cs:36-43` ignores it.
- Two busy gates guard the same operations: `BusyStateManager.Enter()`
  (`TablePresenter.cs:84,101,113,121`) and `StateProvider.BeginOperation`
  (`OperationPipelineRunner.cs:142`).
- Three status layers: `StatusPresenter`, `StatusService`, `IStatusSink`. The runner uses
  both the presenter instance (`OperationPipelineRunner.cs:110,214,220`) and its static
  builders (`:219,225,272`).
- `TablePresenter.cs:115` awaits with `ConfigureAwait(false)` inside `using (_busy.Enter())`,
  so the busy gate exits on a thread-pool thread. Not checked at runtime.
- `PolicyReasonsSinkAdapter` is registered (`DiContainer.cs:308`) and never called.
- `StateProvider._stepCount` is never set: `SetStepCount` has no callers.

### State holders

| Holder | Keeps | Notifies through |
|---|---|---|
| `RecipeStateManager` | current and last valid snapshot | nothing |
| `RecipeFacade` | owns and mutates the recipe | |
| `RecipeOperationService` | | 6 events |
| `StateProvider`, `PolicyEngine`, `BusyStateManager` | active operation, PLC flags, sticky warnings | 2 events |
| `RecipeRuntimeStatePoller` | `RecipeActive`, `EnaSendOk`, step phase | 3 events |
| `ThreadSafeRowExecutionStateProvider` | current executing line | 1 event |
| `TimerService` | step and total time left | 1 event |
| `DefaultedCellTracker` (279 lines), `MarkIndexShifter` (70) | cells reset to defaults, keyed by row index | 1 event, subscribes to 5 |
| `DesignTimeColorSchemeProvider` | colours | 1 event |

`TableRenderCoordinator` alone subscribes to 9 events (5 grid events, 4 service events). The PLC flags arrive on the scan
thread, the rest on the UI thread.

### Composition

`DiContainer.cs` is a flat catalogue of 103 `AddSingleton` calls, with no transient or
scoped registration. It is acceptable. The defects are how the container is used:

- `MbeTableFB.ServiceProvider` is public, and the control pulls from it
  (`TableControl.Lifecycle.cs:41-49`).
- `FactoryColumnRegistry.cs:41-42` resolves by `Type` at runtime, with no compile-time check.
- `FactoryColumnComboBoxBase`, `ActionComboBox`, `TargetComboBox` and `RuntimeServiceHost`
  take `IServiceProvider`.
- Tests repeat the registrations by hand: `TestServiceProviderFactory.cs` (70 lines) and
  `ApplicationTestServiceProviderFactory.cs` (156 lines).

### History

- Before `a646c7b` (2025-08-28), `Composition/ServiceProvider.cs` (248 lines) was a
  service locator with 45 public settable properties. That is why the handwritten era
  hurt. It is not evidence against composing objects by hand in general.
- `ea0c537` (2025-08-22) added a Redux-style state machine (commands, effects,
  dispatchers). `69951ea` (2025-08-29) added 5 reducers and `ICommandReducer`. `772c032`
  (committed 2025-10-21) removed it. Today's code is a rule check
  plus a gate, not a state machine.
- `9b6ca1c` (2026-02-18) collapsed an eight-boundary dispatch pipeline. `424cc76`
  (2026-02-19) pruned single-implementation interfaces.

## Bugs to fix before the refactor

| Bug | Evidence |
|---|---|
| A warning-blocked operation returns Ok. Callers raise `RecipeSaved` or `RecipeSent`, and the defaulted-cell marks are cleared although nothing was saved or sent | `OperationPipelineRunner.cs` `ToBlockedResult`, `RecipeOperationService.cs:211-214,257-260` |
| A failed paste is silent | `TableInputActions.cs:80` discards the Result. The clipboard assembly runs outside the pipeline, `RecipeOperationService.cs:388-392` |
| After a Modbus send or receive, `SetRecipeConsistent` and the consistency pin write run on a thread-pool thread | `ModbusTransport.cs:138` and `OperationPipelineRunner.cs:112` (`ConfigureAwait(false)`), `OperationPipelineRunner.cs:258`, `RuntimeServiceHost.cs:62-65` |
| A config failure shows two MessageBoxes | `RecipeFbConfigurationHelper.cs:68,75` and `MbeTableFB.cs:89` |
| A failed config load is cached, so a fixed YAML loads only after the cache resets | `Lazy` with `ExecutionAndPublication`, `MbeTableFB.Configuration.cs:31-32` |
| The `ColorScheme` DI singleton loses design-time colours, and one control disposes shared `ColorScheme.Default` fonts | `DiContainer.cs:333`, `TableControl.Lifecycle.cs:435-438`. Not rechecked by hand |

## Target architecture

Dependencies point one way: shells, runtime bridge, application, IO adapters, core, config.

### Config

- Static `ConfigurationLoader.Load(dir)` returns the configuration and the compiled
  formulas. `LoadedConfiguration` and the FB field `_compiledFormulas` go.
- Four static section readers (`ReadProperties`, `ReadColumns`, `ReadPinGroups`,
  `ReadActions`) validate and build domain records in one pass. They replace 4 validators,
  4 mappers, `IEntityMapper`, `FileLoader`, `IFileLoader`, `ISectionValidator`,
  `IYamlDeserializer` and 5 YamlConfig wrappers.
- Static `CrossReferences` validates defaults through `PropertyType.Parse`, so config and
  runtime agree. `NumberParser` and its interface go.
- Static `FormulaCompiler` holds the formula rules and solves once with AngouriMath. The
  per-call `Simplify` in `FormulaPrecompiler.cs:274` goes.
- One `ConfigError`, one `ConfigException`, DTOs grouped per YAML file.
- `PlcMapping.Area` becomes `enum PlcArea { Int, Float }`, which removes three different
  case rules.

### Core (about 12 files)

- `record Step(short ActionId, DeployDuration Duration, ImmutableDictionary<ColumnIdentifier, Property> Values)`
  with applicable columns only. Today a null entry stands for each non-applicable column.
- One `PropertyType` record with Parse, Validate and Format replaces 4 definition classes
  and the stringify-and-reparse in `Property.cs:70`.
- Static `StepFactory` and static `RecipeEdits`. The range check runs once, not three times.
- One `StepCellParser` for CSV and clipboard. Today `CsvAssemblyStrategy.cs:91-169` and
  `ClipboardStepsTransformer.cs:31-98` are two drifting copies.
- Static `Formulas.Apply` replaces `FormulaEngine`, `FormulaApplicationCoordinator` and
  `StepVariableAdapter`.
- Static `RecipeAnalysis.Analyze` returns start times, total, depth, loops and
  `RecipeIssue` values. It replaces `RecipeAnalyzer`, `LoopParser`, `LoopSemanticEvaluator`,
  `TimingCalculator`, `StructureValidator` and `ForLoopNestingProvider`, and fixes the two
  disagreeing SingleIteration formulas in `TimingCalculator.cs:47-62` and `:66-85`.
- `RecipeStore` with one `Current` replaces `RecipeFacade._recipe` and
  `RecipeStateManager`.
- Static `TimeLeft.Compute(RuntimeSample, RecipeAnalysis)`.
- `AssemblyValidator` moves here and runs once per path.

### Application

- `RecipeOperationService`: each operation is `Run(name, longRunning, body)` with a body of
  3 to 10 lines. `OperationPipelineRunner` goes. A blocked operation returns Fail.
- `SessionState`: `EnaSendOk` and `RecipeActive` under one lock (scan-thread writer), the
  busy operation, the consistency flag, one `Changed` event.
- Static `Permissions.Evaluate(operation, state, issues)` is the only decision point. It
  replaces `StateProvider.EvaluateUnsafe`, `PolicyEngine`, `ErrorPolicyRegistry` and its
  types, `OperationScopesMap` and `ReasonSequenceComparer`.
- `StatusService` plus static `StatusText`.
- A stateless `RecipeCells` reader over `store.Current` replaces `RecipeViewModel`.
- One `RecipeChange` event replaces 6.

### IO adapters

- CSV: static `RecipeCsvCodec` plus `RecipeCsvFile`, which keeps the atomic temp-file
  replace from `RecipeFileService.cs:120-160` and the hash header lines.
- Clipboard: `ClipboardRecipeReader` plus `IClipboardRawAccess`.
- Modbus: static `PlcRecipeCodec`, `ModbusSession` (connect retry, chunked reads and writes
  at 123 registers), `PlcRecipeChannel` behind one interface as the test seam. Polly,
  `IDisconnectStrategy`, the two locks, `RecipeComparator` and `ModbusTcpService` go.

### Runtime bridge and presentation

- `RecipeRuntime` (FB side) owns the container and exposes
  `Attach(TableControlParts) : IDisposable`, `CanSendToPlc` and `RunCycle`.
- `UpdateData` calls `RunCycle` and writes the output pins, so pins are written only on
  the scan thread. `RuntimeServiceHost` and the poller events go.
- `TableSession` (control side) comes from `Attach`.
- `GridController` is the only subscriber to grid events. Static `CellStyle.Compute`. One
  command table for keys, menu and hotkey replaces 5 input classes and `BusyStateManager`.
- Kept: `RecipeComboBoxCell`, `DefaultedCellTracker` (no lock, no interface),
  `MarkIndexShifter`, `ColorScheme`, one `RowExecutionState`.

### Shells

`MbeTableFB`, `MbeTableEditorFB`, `TableControl` and `MbeTableEditorControl` keep their
GUIDs, serialized fields, Designer files, the two init triggers and one attachment field.
The editor graph comes from `RecipeServices.Build(plc: null)`, which replaces the
`ConfigureServices`/`ConfigureEditorServices` fork, `IRuntimeOptionsProvider`,
`EditorRuntimeOptionsProvider`, `StaticRowExecutionStateProvider` and `IPinGroupReader`.

## State model

| State | Owner | Writer thread | Readers learn by | Stored or derived |
|---|---|---|---|---|
| Recipe and analysis | `RecipeStore.Current` (volatile) | UI | `RecipeChange` event | stored once |
| Permissions | none | none | `Permissions.Evaluate` at call time | derived |
| PLC flags | `SessionState` (lock) | scan | `SessionState.Changed`, marshalled with `BeginInvoke`, 80 ms debounce | stored |
| Busy operation | `SessionState` | UI, try/finally in `Run` | `SessionState.Changed` | stored, one gate |
| Consistent with PLC | `SessionState` (volatile) | UI | pulled by `RunCycle` on the scan thread | stored |
| Current PLC line | `RowExecutionState` (Interlocked) | scan | one subscriber, one `BeginInvoke` | stored |
| Defaulted marks | `DefaultedCellTracker` | UI | `MarksChanged` | stored |
| Colours | control field | UI | `ApplyScheme` | stored once |
| Cell style | none | none | `CellStyle.Compute` in `CellFormatting` | derived |
| Config | FB field, caches success only | `ToRuntime`, `CreatePinMap` | read at composition | stored |
| Logger | one Serilog logger per FB | composition | constructor | stored. The static `Log.Logger` (`LoggingBootstrapper.cs:34`) goes |

## Error model

- Failures become values where they happen. Per-module factory files build
  `BilingualError` and `BilingualWarning` (`CoreErrors`, `CsvErrors`, `ModbusErrors`,
  `AppErrors`).
- A typed class survives only where code branches on the type, about 5 in total.
- Recipe structure issues are data: `RecipeIssue(RecipeIssueKind, BilingualWarning)` with
  kinds EmptyRecipe, UnclosedFor, OrphanEndFor, DepthExceeded, InvalidIterations.
- `Run` presents once: errors, then warnings, then success, through `StatusService`.
- A config failure shows one MessageBox per boundary. The two boundaries are the
  design-time `CreatePinMap` and `ToRuntime`.

## Testing

- Pure functions get table-driven tests: `RecipeAnalysis.Analyze`, `RecipeEdits`,
  `Formulas.Apply`, `TimeLeft.Compute`, `PropertyType`, `StepCellParser`,
  `Permissions.Evaluate`, `StatusText`, both codecs, `CellStyle.Compute`.
- `RecipeOperationService` is tested with the real store, a temp-dir CSV file, a fake PLC
  channel, a fake clipboard and a recording sink.
- `RecipeServices.Build(plc: null)` proves the editor graph has no PLC service.
- `TestServiceProviderFactory`, most of `ApplicationTestServiceProviderFactory`, the editor
  glue tests and most of `RecipeOperationServiceEventContractTests` go.
- Rendezvous, `ToRuntime`/`ToDesign` cycles and pin writes stay MasterSCADA-only checks.
- `Tests/FbContracts` (added in `af3c91e`) pins FB discovery, GUIDs and embedded resources.
  It is the safety net for the build and shell steps.

## Keep list

| Part | Reason |
|---|---|
| Two init triggers, idempotent attach | Primer section 8: triggers are asymmetric |
| Container rebuilt per `ToRuntime`, `[NonSerialized]` graph | `known_issues/07` |
| Microsoft.Extensions.DependencyInjection | the handwritten object before `a646c7b` failed |
| `RunILRepack` gate, separate `System.Resources.Extensions` | `known_issues/02` |
| GUIDs and serialized field names | saved projects and mnemoschemes |
| XML VisualMap pins 1003-1014 and `UpdateUiConnectionPins` | no C# reads them, but a mnemoscheme may bind them. Keep until a project search proves nothing does |
| Live read of FB properties | `FBOptions.EnableChangeConfigInRT` |
| Virtual-mode grid, custom combo paint | grid size, white combo background |
| `MarkIndexShifter` | `Step` has no identity, so marks cannot travel with it |
| AngouriMath | documented user feature, `Docs/mbe-table.md` |
| CsvHelper, atomic replace, hash header lines | existing field files must still verify |
| Modbus chunk of 123 registers, `Task.Run` around EasyModbus | FC16 limit, synchronous library |
| 80 ms permission debounce | keep until the scan period is measured |

## Migration plan

Each step is one `feature/<n>` branch and one PR. The check always includes "solution builds,
all tests green". SCADA means a manual MasterSCADA runtime check as well.

| # | Step | Removes (approx.) | Check | Risk | Needs |
|---|---|---|---|---|---|
| 1 | Default compile globs. Keep `EnableDefaultEmbeddedResourceItems=false` and explicit XML/BMP | 530 csproj lines | `Tests/FbContracts` green; merged DLL type list unchanged | low | none |
| 2 | Remove about 20 unused PackageReferences, Moq, the dead `LangVersion 9.0` in `NtoLib/Directory.Build.props:3` | about 25 lines | merged DLL references unchanged | medium | 1 |
| 3 | Dead code: `PolicyReasonsSinkAdapter`, `RecipeReader`, never-constructed reasons, `SetStepCount`, unused members | about 35 files | build and tests | low | none |
| 4 | Fix: `ToBlockedResult` returns Fail. `PolicyEngine` stays until step 9 | none | test: blocked Save returns Fail, no `RecipeSaved` | low | none |
| 5 | Fix: paste failure reaches the status label. Fix colours and fonts | 1 registration | paste test; SCADA for colours and fonts | low | none |
| 6 | Config loader rewrite, one MessageBox per boundary, success-only cache | about 45 files | 51 fixture tests green with unchanged Section/Context; SCADA: bad YAML shows one dialog, fixed YAML loads next cycle | medium | none |
| 7 | Core model: `PropertyType`, `Step`, `StepFactory`, `RecipeEdits`, `StepCellParser` | about 15 files | round trips: formula result and Modbus float without rounding | medium | 6 |
| 8 | Core analysis: `RecipeAnalysis`, `RecipeStore`, `Formulas.Apply`, `TimeLeft`, `RecipeIssueKind` | about 15 files | timer tests retargeted; loop and depth table tests | medium | 7 |
| 9 | Application: `SessionState`, `Permissions`, `Run`/`Present`, one event, status. Remove `ConfigureAwait(false)` and `RunSync` (`OperationPipelineRunner.cs:80`) together, or the UI thread can deadlock | about 20 files | `Permissions` table test; SCADA: buttons follow PLC state | medium | 8 |
| 10 | CSV and clipboard adapters, one path check, one validation | about 25 files | codec round trip; an existing field CSV verifies its hash | medium | 7 |
| 11 | Modbus codec, session and channel; register-array verify; remove Polly | about 28 files | codec round trip; SCADA with a real PLC: send, verify, receive, cable-pull retry. Issue #143 (Modbus bench) helps here | medium-high | 7, 9 |
| 12 | Runtime bridge: `RunCycle` in `UpdateData`, pins only on the scan thread, per-FB logger, `RecipeServices.Build(plc?)` | about 12 files | `RunCycle` tests; SCADA: timer and consistency pins update; two recipe FBs log separately | medium | 9 |
| 13 | `GridController` replaces presenter, adapters and rendering. `RecipeViewModel` goes here | about 15 files | `CellStyle` tests; SCADA: edit gating, current-line highlight | high | 12 |
| 14 | One command table replaces 5 input classes and `BusyStateManager` | about 8 files | SCADA: Ctrl+C/X/V/N, context menu | medium | 13 |
| 15 | `RecipeRuntime.Attach` returns `TableSession`. `RecipeRuntime` disposes its attachment first; `TableSession.Dispose` is safe to call twice. Stop and redesign if the `TableSession` constructor needs more than about 8 parameters | about 20 files, about 300 lines per control shell | SCADA: ToRuntime, ToDesign, ToRuntime keeps colours; close the mnemoscheme during an operation | high | 14 |
| 16 | Rest of project in several branches: Valve/Pump sprites and status, ClockGenerator and NumericBox threading, ConfigLoader, LinkSwitcher reuse, TrendPens. Ask the owner before Spectrometer | about 25 files | table tests; SCADA: valve reacts to a quality-only change; GDI handle count flat | medium | 1 |

Steps 3, 4, 5, 6 and 16 do not depend on the MbeTable chain. Steps 10 and 11 can run in
parallel after step 7.

## Behaviour changes that need owner sign-off

1. An empty recipe blocks Save and Send at startup. Today the sticky list is empty until
   the first operation. Decide also the severity of an empty recipe: it is Info in the
   registry, `StateProvider` blocks it as an error, and `PolicyEngine` ignores it.
2. A blocked operation returns Fail.
3. Save writes the current recipe, not `LastValidSnapshot` (`RecipeOperationService.cs:228`).
4. A stray EndFor gets its own message. Today it says "Незакрытый ForLoop" (`LoopParser.cs:66`).
5. A For with iterations of 0 or less reports an issue instead of running once.
6. The editor FB falls back to `AppContext.BaseDirectory/NtoLibTableConfig` for a blank
   `ConfigDirPath`, as `MbeTableFB.Configuration.cs:44-47` does. Today the editor throws
   (`MbeTableEditorFB.Configuration.cs:39-44`).

## Decisions taken during review

- The release workflow runs no tests, but tags point only at CI-green `master` commits.
  This is a documentation problem and goes to the docs chore.
- The error-class collapse waits for the boundary steps.
- Pure DI (no container) was considered and rejected. `TableControlServices` is already the
  typed bundle, and the `ActivatorUtilities` defence in `architecture.md` holds for
  widget-bound objects.
- A single immutable session store for all state was considered. The plan keeps two owners
  (`RecipeStore`, `SessionState`) because the recipe changes on the UI thread and the PLC
  flags on the scan thread.
- No shared base class for the FB or control shells, per the project `CLAUDE.md`. Open
  point: `Tests/FbContracts` already allows abstract FB bases without a GUID
  (`AbstractFbBase_HasNoGuid`), so the rule may be stricter than the platform needs.

## Docs chore

- `CLAUDE.md` says the release runs tests. `release.yml` has no `dotnet test` step. The
  job name "Build, Test & Release" and the `ILRepack.targets` comment repeat the claim.
- `CLAUDE.md` names Moq and `Xunit.SkippableFact`. Neither is used. `architecture.md`
  describes `[SkippableTheory]`, which does not exist.
- `CLAUDE.md` names `action-gh-release@v2`. The workflow uses v3.
- `CLAUDE.md` says Tests cannot reference the vendor SDK. `Tests.csproj` references
  MasterSCADALib, FB and InSAT.Library.
- The primer section 11 table names `known_issues/13`, `14` and `15`. The directory ends
  at 12.
- `.github/instructions/csharp.instructions.md` names `Build/Package.ps1`, which no longer
  exists.

## Not checked

- Whether any mnemoscheme binds pins 1003-1014.
- Whether `SetPinValue` is safe off the scan thread.
- Font disposal across two controls, Serilog cross-talk between two FBs.
- The scan period, which decides whether the debounce stays.
- `TimerService` internals and references within one namespace.

## Method

- Counts come from `find`, `wc -l`, `grep` and small regex scripts over
  `NtoLib/Recipes/MbeTable` at `1e26b4d`. Same-namespace references are invisible to the
  `using`-based dependency counts, so those counts are minimums.
- Seven read-only surveys covered composition, config, core, application, IO,
  presentation and the rest of the project. One synthesis combined them. An independent
  model review challenged the synthesis, and its corrections are folded in.
- A second agent checked about 75 claims against `af3c91e` and confirmed about 62. The
  corrections it found are applied here.
- Not traced by the checker: the 13-hop CSV path, the unused-package count, the 51 config
  fixture tests, and font disposal across controls.
- Size targets are projections, not measurements.
