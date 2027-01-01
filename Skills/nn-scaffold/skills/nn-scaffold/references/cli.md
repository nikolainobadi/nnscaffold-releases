# cli commands

Commands for a Swift command-line tool built on NnArgumentParser. The tool lives in its own package (`<tool>/`) beside an app's Xcode project, with a shared `<App>Core` package holding its libraries. `<App>` is the Xcode project's name.

Contents: init · add-command · add-kit · add-group · add-prompter · add-helper · add-use-case · add-flow-tests · add-architecture-tests · add-update-prompt · status · Tests and production in separate runs · Names

Run every `cli` command from the repository root: the folder that holds the `.xcodeproj`, with the tool's package and `<App>Core` directly below it. They don't look for packages in the current folder itself.

Commands marked [check] run the architecture check from `SKILL.md` and accept `--ignore-architecture`. Four of them also take `--only`, described in **Tests and production in separate runs** near the end of this file.

## init

```
nnscaffold cli init <tool> --abstract "<description>" [--homebrew-tap <owner/name>] [--header] [--preview]
```

Creates `<App>Core/` (file and shell Kits, each with a Testing library) and `<tool>/` (the root command, its dependency factory, and the test setup, including the flow-file and architecture-rules tests). It adds both packages to the Xcode project without linking them to the app target, and writes `<tool>/.nn-cli-architecture` with the nnscaffold version. Both `Package.swift` files treat warnings as errors in every target.

It also gives the `CLAUDE.md` beside the `.xcodeproj` a `## <tool> command-line tool` section, which tells an agent to load the `nn-cli-architecture` skill before discussing, planning, or writing a command, and `nn-scaffold` before running `nnscaffold`. It creates the file when there's none, appends the section after a blank line when there is one, and leaves the file alone when it already has that heading. An appended file is reported as edited.

It creates `<App>/TestPlans/AllUnitTests.xctestplan`, or adds the unit test targets missing from it (existing packages', the new tool's, and the Xcode project's own), and links it to the `<App>` scheme, so there's no need to run `nnscaffold test-plan` afterward. When it can't, such as when the scheme isn't shared, it still creates the packages, leaves the test plan and scheme alone, and reports the problem and the fix. Make that fix, then run `nnscaffold test-plan`; don't run `cli init` again.

A tool named after the app, ignoring case (`nelix` for a `Nelix` project), goes in `<App>CLI/` instead of `<tool>/`: the package and its targets are `<App>CLI` and `<App>CLITests`, and its `Package.swift` declares `.executable(name: "<tool>", targets: ["<App>CLI"])`, so the built command is still `<tool>`. The other `cli` commands find it the same way, and `--parent <tool>` still names its root command.

`--homebrew-tap <owner/name>` adds a prompt that offers Homebrew updates after a command succeeds. Pass it when the tool is published to a public tap as a formula named after the tool; `owner/homebrew-tools` and `owner/tools` mean the same tap. It's optional and never asked for. With it, the command also:
- writes `ToolUpdater.swift`, `UpdateChecker.swift`, `HomebrewFormula.swift`, `HomebrewToolUpdater.swift`, and `SkippingToolUpdater.swift` in the tool's `Main/`, and `MockToolUpdater.swift`, `HomebrewFormulaTests.swift`, and `HomebrewToolUpdaterTests.swift` in its tests
- wires the updater into the root command, `DefaultContextFactory`, and `MockContextFactory`
- adds the NnVersionKit dependency and installs its plugin

The generated tool looks for a new version while a command runs and drops the lookup when the process exits, so a tool whose commands all finish first may never show the prompt. The prompt appears for a new minor or major version, not for a patch release alone. To change that, edit the `policy:` in `makeToolUpdater` in `DefaultContextFactory.swift`.

It then installs the tool's Claude Code plugins, including `nn-cli-architecture`, `nn-project-updates` (for catching the tool up later), `nnci` (for running tests), and `nnass` (for planning and building changes), lists them in the report, and prints the command to add the first command. The `nnci` and `nnass` tools themselves aren't installed or set up, only their plugins.

When the current folder has no `.nnci/nnci.json`, the report ends with the steps for setting up nnci and nnass there, in a new Claude Code session: run `/nnci:setup`, commit the changes, then run `/nnass:setup`. Pass them on to the user, and run them only when asked. A project that has the file gets no steps, and `--preview` doesn't show them.

| Question | Pass |
| --- | --- |
| Tool name | the first argument: lowercase words of letters and digits, each starting with a letter, with single hyphens between them (`fetch-tool`) |
| Description | `--abstract` |

Stops when:
- there's no `.xcodeproj`, or several
- the project is open in Xcode, or it can't tell (quit Xcode, or allow the terminal under Automation in System Settings)
- the project has no project file (open it in Xcode once)
- `<App>Core` already exists
- the name is invalid or taken
- the tool is named after the app and `<App>CLI` already exists
- the description is empty
- `--homebrew-tap` isn't `owner/name`

## add-command [check]

```
nnscaffold cli add-command <name> --parent <parent> --abstract "<description>" \
  --passthrough|--no-passthrough --options|--no-options \
  (--inspector-location <feature|Kit> | --inspector <TypeName>) \
  [--spec <file.json>] [--only tests|production] [--header] [--preview] [--ignore-architecture]
```

Adds a command's feature folder, its test files, and its registration in the parent's `subcommands`.

| Flag | Meaning |
| --- | --- |
| `<name>` | kebab-case, such as `add-target`. See **Names** below for commands under a group |
| `--parent` | the group to register under, or the tool's name for the root command |
| `--abstract` | the one-line description shown in `--help` |
| `--passthrough` / `--no-passthrough` | whether the command asks nothing (`--passthrough`) or collects input |
| `--options` / `--no-options` | whether the command takes arguments or flags (generates `<Feature>Options` and `<Feature>Input`) |
| `--inspector-location` | `feature` for the feature folder, or a Kit in the Core package by full or short name (`ConfigKit`). Asked only when there's a Core package |
| `--inspector` | an existing inspector type to reuse instead of generating one, such as `CommandLineToolInspector` |
| `--spec` | a JSON file that fills in the generated types: [cli-spec.md](cli-spec.md) |

`--inspector` and `--inspector-location` can't be passed together.

**With a spec:**
- Requirements or a `brief` mean the command collects input, so `--passthrough` stops the run.
- Arguments, options, or flags mean it takes options, so `--no-options` stops the run.
- A spec whose `inspector` has dependencies puts the inspector in the feature folder, so `--inspector` or a Kit `--inspector-location` stops the run.

**Writes:**
- The feature folder inside the parent's folder: `Command/`, `Workflow/` (the workflow and an error enum), the inspector (or its `Extensions/` conformance for a Kit inspector), `Models/`, both interpreters, `Collector/` (left out for `--passthrough`), `Performer/`, and `Formatter/`. With `--options`, it also writes `<Feature>Options` and `<Feature>Input`.
- When the tool has `Tests/<tool>Tests/`, matching test files in a mirrored folder, plus `Shared/TestFactory+<Feature>.swift`. Each holds an empty test struct and its `makeSUT`.
- With `--inspector`, no inspector files. The generated code names the existing inspector and its `Facts`, and the workflow tests reuse its existing facts factory.

**Prints:**
- the files created and the parent edit
- the search that lists the `nnscaffold: implement` stubs
- the test files to write, under `Tests to write:`

Stops when:
- there's no `.xcodeproj` in the current folder, or there are several Core packages
- `--parent` names neither the root nor a group
- the name isn't kebab-case, or the parent already has it
- the abstract is empty
- a new file would share a name with an existing file in the tool
- the spec is missing, unreadable, or invalid (the message names the key and where it is)
- a flag contradicts the spec
- `--inspector` names no existing inspector, no command builds it yet, or the tests can't fill in its `Facts`
- `--inspector-location` names a Kit that doesn't exist, or there's no Core package
- the architecture check fails

A Kit that `--inspector-location` names must exist first: create it with `add-kit`. A group that `--parent` names must exist first: create it with `add-group`.

## add-kit

```
nnscaffold cli add-kit <Name> --testing-library|--no-testing-library \
  (--dependency <Kit> ... | --no-dependencies) [--header] [--preview]
```

Adds `<App><Name>Kit`, its `<App><Name>KitTests` target, and with `--testing-library` an `<App><Name>Testing` library for test doubles to `<App>Core/Package.swift`, with a starter file for each. A trailing `Kit` in the name is dropped. When the folder has one `.xcodeproj`, it adds the new test target, the project's unit test targets, and every package's test targets to the `AllUnitTests` test plan (creating it if needed) and links the plan to the scheme. The new test target also depends on each dependency's Testing library, when it has one.

It doesn't link the Kit to the tool: add `<App><Name>Kit` to the tool target's dependencies in the tool's `Package.swift`. Never add Kit targets to the Core manifest by hand.

| Question | Pass |
| --- | --- |
| Name | the first argument: a capital letter, then letters and digits |
| Testing library | `--testing-library` or `--no-testing-library` |
| Dependencies | `--dependency <Kit>` per Kit (with or without the app prefix, such as `FileKit`), or `--no-dependencies`. Not asked when the Core package has no Kits |

Stops when:
- there's no Core package below the current folder, or several
- there are several `.xcodeproj`s
- the name is invalid, or one of its targets exists
- `--dependency` and `--no-dependencies` are both passed
- a dependency isn't a Kit in the Core package

## add-group [check]

```
nnscaffold cli add-group <name> --parent <parent> --abstract "<description>" [--header] [--preview] [--ignore-architecture]
```

Writes a group command (a `ParsableCommand` with only its `configuration`) in a new folder inside the parent's folder (`Features/<Group>/<Group>.swift` under the root) and registers it in the parent's `subcommands`. It prints `nnscaffold cli add-command <name> --parent <group>` as the next step.

| Question | Pass |
| --- | --- |
| Parent | `--parent <group>`, or the tool's name for the root |
| Name | the first argument, kebab-case |
| Description | `--abstract` |

Stops when:
- there's no tool package below the current folder, or several
- `--parent` names neither the root nor a group
- the name isn't kebab-case, or is taken under the parent
- the description is empty
- the new file's name is already used in the tool
- the architecture check fails

## add-prompter [check]

```
nnscaffold cli add-prompter <Value> --feature <path> --kind input|single|multi \
  (--requirement <field> | --no-requirement) [--only tests|production] [--header] [--preview] [--ignore-architecture]
nnscaffold cli add-prompter <Value> --feature <path> --kind input|single|multi --stage perform \
  [--only tests|production] [--header] [--preview] [--ignore-architecture]
```

Writes `<Value>Prompter.swift`, the type that asks one question, and its test file when the tool has a test target.

| Flag | Meaning |
| --- | --- |
| `<Value>` | UpperCamelCase without the `Prompter` suffix, such as `TargetKind` |
| `--feature` | a feature folder (`AddTarget`, or a full path such as `CommandLineTool/AddCommand` when the name matches several), `<Group>/Shared`, or `shared` |
| `--kind` | `input` (typed text), `single` (one choice), or `multi` (several choices) |
| `--stage` | `collect` (the default: asked by the collector before the work starts) or `perform` (a follow-up a use case asks after the work produced something) |
| `--requirement` | the field in the feature's `<Feature>Requirements` that the prompter answers. Its value and info types become the prompter's |
| `--no-requirement` | generate with plain `String` types, without asking |

**Placement and types:**
- A collect prompter goes in the folder's `Prompters/` folder. A perform prompter goes in `FollowUps/`, answers no requirement, uses plain `String` values, and works in a feature with no `Collector/`.
- When the requirement's value is a `String`, `CaseIterable` enum, the prompter gets its options, display names, a `flagHint`, and a test per case. Only the prompt text is left to write.
- The requirement question is skipped for `shared` folders and for `--stage perform`.

**Prints:**
- the `.ask` line to add to the collector (when a requirement was used), or, for a perform prompter, a reminder to ask it from the use case inside the progress display's `suspended { }`
- nothing existing is edited

Stops when:
- `--requirement` is combined with `--no-requirement` or with `--stage perform`
- the name isn't UpperCamelCase, ends in `Prompter`, or uses a catch-all word (Manager, Helper, and similar)
- the folder matches no feature or several, or is a feature that asks nothing without `--stage perform`
- the requirement field doesn't exist, is used with a shared folder, or doesn't fit the kind (`input` needs a `String`, `single` one value, `multi` an array)
- the file name is taken
- the architecture check fails

## add-helper [check]

```
nnscaffold cli add-helper <Name> --feature <path> --role detector|validator|classifier|builder \
  --stage inspection|collection|shared [--param <name:Type>]... [--returns <Type>] [--throws] \
  [--only tests|production] [--header] [--preview] [--ignore-architecture]
```

Writes `enum <Name><Role>` with one static stub method, and its test file when the tool has a test target.

| Flag | Meaning |
| --- | --- |
| `<Name>` | UpperCamelCase without the role suffix: `Scheme`, not `SchemeBuilder` |
| `--feature` | a feature folder, `<Group>/Shared`, or `shared` |
| `--role` | `detector` (`detect`), `validator` (`validate`), `classifier` (`classify`), or `builder` (`make`) |
| `--stage` | which interpreter uses it: `inspection`, `collection`, or `shared` |
| `--param name:Type` | one per parameter, such as `ahead:Int?`. Without any, the method takes one `_ value: String`. A single parameter has no label |
| `--returns` | the return type. Required for a classifier or builder. A detector without it returns its first parameter's type as an optional |
| `--throws` | the method throws. A validator always throws |

**Placement:**
- In a feature, the files go in `Interpreters/Inspection/`, `Interpreters/Collection/`, or `Interpreters/Shared/` by stage.
- A shared folder with loose helpers takes only `--stage shared`, and the files go straight into its `Interpreters/`. A shared folder split into stage folders takes any stage.

**Imports:** `Foundation` is imported for `Date`, `URL`, `UUID`, or `Data`, and nothing else is. A type from a Kit needs its import added by hand.

Nothing existing is edited.

Stops when:
- the name is invalid, ends in the role's suffix, or uses a catch-all word
- the folder matches no feature or several
- `--stage inspection` or `collection` is used with an unsplit shared folder
- a classifier or builder has no `--returns`
- the file name is taken
- the architecture check fails

## add-use-case [check]

```
nnscaffold cli add-use-case --feature <Feature> --spec <file.json> [--only tests|production] \
  [--header] [--preview] [--ignore-architecture]
```

Adds the use cases in the spec's `useCases` list to an existing command. The spec format is in [cli-spec.md](cli-spec.md). `--spec` is required.

**Writes:**
- `UseCases/<Name>.swift` for each use case in the feature, and `<Name>Tests.swift` in the mirrored test folder.
- Wires each one into the performer, when the generated files still have their generated shape:
  - the performer is `struct <Feature>Performer { }`, or its generated properties and `init`
  - the command's `makeWorkflow()` has exactly one `performer: .init(...)` line, whose labels match those properties in order
  - the performer tests' `makeSUT` is the generated one

**When all three hold**, it adds:
- the performer properties and `init` parameters
- the construction arguments in `makeWorkflow()`
- the `makeSUT` parameters
- `let context = <Root>.makeContext()` when a dependency reads `context` and there's no such line yet
- the imports the spec's modules need in the command file

**Otherwise** it edits none of these and prints the lines to add, grouped by file. Whitespace counts, so a reformatted line takes this path.

A dependency is built once when its `name` and `from` match another new use case's dependency or an argument already in `makeWorkflow()`: it becomes `let <name> = <from>` before `return .init(`.

With `--preview`, it shows the files and a diff of each edit.

Stops when:
- the spec is missing, invalid, lists no use cases, or has sections other than `useCases`, `imports`, and `knownTypes`
- a name is invalid, repeated, ends in `UseCase`, or uses a catch-all word
- a type is neither declared in the tool nor listed in `knownTypes`
- a factory product (`Shell`, `FileSystem`, `Directory`, `CommandLinePicker`, `ProgressDisplay`) is named with empty `imports`
- `--feature` matches no command, several, or a shared folder
- the feature has no performer
- a file name or performer property is taken
- the architecture check fails

The spec is checked before the feature question.

## add-flow-tests

```
nnscaffold cli add-flow-tests [--header] [--preview]
```

Adds `Tests/<tool>Tests/Main/FlowFilesTests.swift` to a tool created before `cli init` wrote it. The test fails for every leaf command without a `Flows/<command path>.md` file, and for every flow file without a command, and for every flow file whose Code line names the command's own stage types (`<Feature>Inspector`, `<Feature>Performer`, and the rest), so the tool's `swift test` fails until each command has one. It never writes flow files. It runs whatever the marker says, and has no architecture check.

Stops when:
- there's no tool package below the current folder, or several
- the tool has no `Tests/<tool>Tests/`
- the test already exists, or another file has its name

## add-architecture-tests

```
nnscaffold cli add-architecture-tests [--header] [--preview]
```

Creates `Tests/<tool>Tests/Main/ArchitectureRulesTests.swift`, replaces it when it differs from the current version, or does nothing when it matches. The file is generated and never edited by hand, so a replacement doesn't ask first. It runs whatever the marker says, and has no architecture check. Without `--header`, a replacement drops an existing header. After a write, the tool's `swift test` fails once for each rule the code breaks, naming the file and the rule.

Stops when:
- there's no tool package below the current folder, or several
- the tool has no `Tests/<tool>Tests/`
- another file is already named `ArchitectureRulesTests.swift`
- the file changes between reading and writing

## add-update-prompt [check]

```
nnscaffold cli add-update-prompt [--homebrew-tap <owner/name>] [--header] [--preview] [--ignore-architecture]
```

Adds the Homebrew update prompt to an existing tool: the same files, wiring, dependency, and plugin that **init** lists under `--homebrew-tap`. The formula is named after the tool's command (`nelix`, not `NelixCLI`).

It edits `Package.swift`, the root command's file, `DefaultContextFactory.swift`, and `MockContextFactory.swift`. A file that is missing or doesn't have the shape `cli init` generates is left unchanged, and the report prints the lines to add to it. The other files are still written, so the tool doesn't build until those lines are added. Add them as printed.

| Question | Pass |
| --- | --- |
| Homebrew tap | `--homebrew-tap <owner/name>` |

Stops when:
- there's no tool package below the current folder, or several
- the tool has no `@main` root command, or several
- the tool already declares `ToolUpdater`, so it has the prompt; to change the tap, edit `makeToolUpdater` in `DefaultContextFactory.swift`
- the tool or the Core package declares another type the prompt needs (`ToolUpdateOutcome`, `UpdateChecker`, `HomebrewFormula`, `HomebrewToolUpdater`, or `SkippingToolUpdater`)
- the tool has no `Tests/<tool>Tests/`, or another test file is named `HomebrewFormulaTests.swift` or `HomebrewToolUpdaterTests.swift`
- `DefaultContextFactory.swift` is missing, or imports no module whose name ends in `ShellKit`
- the tap isn't `owner/name`
- the architecture check fails

## status

```
nnscaffold cli status
```

Prints one line comparing the tool's `.nn-cli-architecture` marker with nnscaffold's version, as version numbers (`0.9.0` is behind `0.15.0`):
- **up to date**
- **behind, no catch-up required:** the marker is behind, but newer than the last version that needs a catch-up
- **behind:** catch up with the nn-catch-up skill, from the nn-project-updates plugin
- **ahead:** update nnscaffold
- **no marker, or a marker that isn't a version:** catch up with the nn-catch-up skill

It changes nothing and always exits successfully. It stops only when there's no tool package below the current folder, or several.

## Tests and production in separate runs

`add-command`, `add-helper`, `add-prompter`, and `add-use-case` write tests and production code in one run. To get them separately, run the command twice with the same arguments: first with `--only tests`, then with `--only production`. `--only` is never asked for.

| Command | `--only tests` | `--only production` |
| --- | --- | --- |
| `add-command` | the test files and `Shared/TestFactory+<Feature>.swift` | the feature folder, a new Kit inspector in the Core package if there is one, and the parent's `subcommands` edit |
| `add-helper`, `add-prompter` | the test file | the helper or prompter |
| `add-use-case` | the use cases' test files and the performer tests' `makeSUT` edit | the use cases, and the edits to the performer and the command file |

- **Between the runs,** tests that name the new types don't compile, because those types don't exist yet.
- **Placeholders crash the test run.** Each generated `fatalError("nnscaffold: implement …")` stops the whole run when a test reaches it, which hides the other tests' results.
- **A helper's example tests** are generated with a `.disabled` trait, so they don't run until it's removed.
- **After `add-command` registers the command,** `FlowFilesTests` fails until the command has a flow file.
- **What each run prints:** the tests run lists `Tests to write:` and ends with a reminder to run again with `--only production`. The production run prints the search for the `nnscaffold: implement` stubs, and for `add-prompter`, how to ask the prompter. When `add-use-case` can't edit a performer that was changed by hand, each run prints only its own lines to add.
- **With `--preview`,** only that part's files and edits are shown.

Besides the command's own reasons to stop:
- `--only tests` stops when the tool has no `Tests/<tool>Tests/`.
- `--only tests` stops when any file name is taken, including a production file's. `--only production` checks only the production files, so the tests from the first run don't stop it.
- `--only tests` stops after a production run: `add-command` finds its name taken, `add-use-case` finds the performer property taken, and `add-helper` and `add-prompter` find the file name taken.

## Names

- **Commands and groups:** kebab-case. Under a group, a name that starts with the group's name drops that prefix when it registers: `cli-add-flow-tests` under `cli` registers as `add-flow-tests` and gets a `CliAddFlowTests` feature folder.
- **Type names:** prompters, helpers, use cases, models, and enums are UpperCamelCase. A name that uses a catch-all word such as Manager or Helper stops the run.
- **When names are checked:** a name typed at a prompt is checked only after every question is answered.
