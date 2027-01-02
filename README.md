# nnscaffold

Deterministic code generation for swift projects

## Install

Requires macOS 27 or later.

```sh
brew install nikolainobadi/nn/nnscaffold
```

A Homebrew-installed copy of nnscaffold can offer to upgrade to a new minor or major version after a successful interactive command. The notice appears at most once a day. With `--yes`, nnscaffold prints the Homebrew upgrade command for you to run manually.

## CLI tool naming

`nnscaffold cli init` accepts a tool named after its app, ignoring case. For example, a tool named `nelix` beside a `Nelix` Xcode project goes in `NelixCLI/`, with `NelixCLI` and `NelixCLITests` targets, while its executable product remains `nelix`. The `<App>CLI` folder or package name must be available. Tools with other names keep their existing layout.

Root-parent selection displays the executable product's name when one is declared, falling back to the target name otherwise. `--parent` accepts either name for the root command. When a leaf command shares a command group's name, `--parent` selects the group. Multiple groups with the same name still produce an ambiguity error. Existing tools require no architecture catch-up for this naming change.

## Homebrew updates for CLI tools

To add an update prompt when scaffolding a new tool, pass `--homebrew-tap <owner/name>` to `nnscaffold cli init`. For an existing tool, run `nnscaffold cli add-update-prompt --homebrew-tap <owner/name>` from its repository root. You can omit the flag from `add-update-prompt` to enter the tap interactively. Publish the tool to a public Homebrew tap with a formula named after its executable. If a customized file needs manual wiring, the command prints the lines to add. The generated prompt requires NnVersionKit 3.1.0 or later and offers updates to new minor and major versions by default. To change which releases it offers, edit the `policy:` argument in `makeToolUpdater` in the tool's `DefaultContextFactory.swift`.

## Generated CLI tests

`nnscaffold cli add-command --spec` generates `Input`, `Findings`, and facts test helpers with defaults derived from empty values or `testValues`. Fields without either remain required. Generated workflow and inspection tests use these helper defaults.

Flow files list only the performer's use cases and a shared inspector in their Code sections, or "Standard stages only." Leave out the command's own stage types and avoid repeating values owned by code. To catch up an existing tool, remove shared validators, detectors, builders, resolvers, and other helpers from these sections; use "Standard stages only." when no use case or shared inspector remains. Then delete `Tests/<tool>Tests/Main/FlowFilesTests.swift` and regenerate it with `nnscaffold cli add-flow-tests` from the repository root. The generated checks reject a command's own stage types in its Code section; their failure message now names only use cases and shared inspectors.

`nnscaffold cli add-command`, `nnscaffold cli add-prompter`, and `nnscaffold cli add-use-case` use testing modules in generated tests when matching modules are dependencies of the tool's test target. Imports without a matching testing dependency stay unchanged.

New tools include an architecture check for tests importing production modules that have testing equivalents. Generated checks also cover command formatting, immediate picker confirmations, `UseCase` suffixes, dependency minimums, and warnings-as-errors settings. They prohibit `mutating func` and `inout` parameters or closures in both the tool and Core package sources. For existing tools, use `nn-catch-up` to identify affected code. Make domain rules return new values and replace shared-state `(inout State) throws -> Outcome` update closures with `(State) throws -> (state: State, outcome: Outcome)`, writing the returned state inside the atomic update. Regenerate existing checks with `nnscaffold cli add-architecture-tests`.

`cli init`, `mcp init`, and `package init` generate packages targeting macOS 27 or later. For new CLI projects, `cli init` sets minimum versions of NnFileKit 0.12.0 and NnShellKit 2.5.2 in the Core package and SwiftPickerKit 0.16.0 in the tool package. For existing projects, raise each dependency's minimum wherever it appears in either `Package.swift`. Regenerate the checks with `nnscaffold cli add-architecture-tests` to flag lower requirements in both packages.

The generated checks also flag `< /dev/null` in both packages' sources and tests. Remove it from shell commands and mock expectations. Keep any `2>/dev/null` redirects that suppress stderr. NnShellKit 2.5.2 supplies null stdin to `bash` and `run` by default. Use `runAndPrint` for commands that need terminal input.

SwiftPickerKit 0.16.0 asks for confirmation when only one item is available. Empty lists skip the picker. If a selection is required, an empty list throws `PickerNoItemsError`.

For stores whose updates await while holding a lock, the CLI architecture rules require both `update(_:)` and its change closure to be `async throws`, using `FileSystem.withExclusiveLockAsync(at:_:)`. Replace synchronous lock calls in async updates, including calls bridged through `Task { }`. Synchronous updates continue to use `FileSystem.withExclusiveLock(at:_:)`.

Before extending an existing tool, run `nnscaffold cli status` from the repository root to compare its `.nn-cli-architecture` marker with nnscaffold's version without changing files. When the tool needs a catch-up or its marker needs updating, `cli status` points you to `nn-catch-up` in the `nn-project-updates` plugin. Generated commands use `NnWorkflowCommand` and `NnStatelessResultsFormatter`; `cli init` requires NnArgumentParser 3.0.0 or later. Before adding generated commands to an existing tool, rename its commands' conformance from `NnFormattedWorkflowCommand` to `NnWorkflowCommand` and raise its NnArgumentParser requirement to 3.0.0 together.

`cli init` generates a ConsoleProgressKit dependency of 0.9.0 or later. For terminal-width formatting in an existing tool, raise its ConsoleProgressKit minimum to 0.9.0. The `nn-cli-architecture` workflow allows results formatters to hold `outputWidth: Int?` alongside their `TextStyler`, supplied by the command's computed `resultsFormatter` using `TerminalCapabilities.size(for: .standardOutput)?.width`. Read terminal facts directly from `TerminalCapabilities`, rather than the context factory. When the width is `nil`, leave output unwrapped and untruncated.

`cli add-command`, `cli add-group`, `cli add-helper`, `cli add-prompter`, and `cli add-use-case` require confirmation when an older marker indicates a required architecture catch-up, or when the marker is ahead, missing, or invalid. `cli status` distinguishes an older marker with no catch-up required; when no pending entry affects code and the tool has no stale architecture exceptions, the catch-up workflow records the new version without a refactor report. When confirmation is required, they stop without a terminal; `--yes` does not bypass this check. Use `--ignore-architecture` to explicitly proceed anyway. `--preview` skips the check.

`nnscaffold cli add-flow-tests` runs without architecture confirmation, including without a terminal, so it can be used while catching a tool up. It no longer accepts `--ignore-architecture`; remove that flag from invocations of this command.

When adopting NnArgumentParser 3.0.0, replace uses of `NnCheck`, `NnRunnableCheck`, `NnCheckGroup`, and `NnCheckedWorkflow` with shared inspector helpers and interpreter rules used in each command's inspection. Group assemblies no longer build stages. A shared precondition that prompts needs a type local to the tool and a recorded architecture exception.

To update an existing tool's architecture checks, run this from the repository root:

```sh
nnscaffold cli add-architecture-tests
```

This replaces the tool's generated architecture checks regardless of its architecture marker, without asking for confirmation, including when no terminal is available. This command no longer accepts `--ignore-architecture`; remove that flag from scripts and invocations. Use `--preview` to review the planned changes first. Generated checks require NnArgumentParser 3.0.0 or later and flag commands conforming to `NnFormattedWorkflowCommand` or `NnCustomResultsWorkflowCommand`, as well as commands that implement their own `handleResults`. Replace flagged production imports with their testing modules and add any missing testing modules to the test target's dependencies.

For commands whose results determine success or failure, `nn-cli-architecture` allows the results formatter to also conform to `NnExitCodeResultsFormatter` and implement `exitCode(for:)`. The provided `handleResults` writes the report before exiting with that code. Raise your tool's NnArgumentParser requirement to 3.1.0 or later before adopting this protocol; adoption is optional and existing tools require no catch-up. Commands with their own `handleResults` and an architecture exception solely to choose an exit code can remove both when adopting it.

Use your preferred workflow to plan and test CLI changes. Architecture catch-up reports use a concise **Address** list covering affected code from every pending entry. An entry's **Requires catch-up** flag controls when nnscaffold's `cli` commands require confirmation.

`nnscaffold cli add-command`, `add-helper`, `add-prompter`, and `add-use-case` can generate tests and production code in separate runs. In a tool with a test target, run with `--only tests` first, then rerun with the same arguments and `--only production`. Tests that reference new types compile once those types are generated. Omit `--only` to generate both in one run when a test target is available. With `--only` and `--preview`, you see only the selected files and edits. If `add-use-case` needs manual wiring for a customized performer, it prints the lines for the selected part.

Write the flow file with the command skeleton when committing tests before production code.

Architecture reviews and catch-ups suggest removing exceptions the tool no longer needs. Catch-up checks exceptions even when no architecture changes are pending and requires you to resolve stale exceptions before it advances the version marker. A rule change can make an exception stale when it changes the specific rule the exception cites. When recording a new exception, cite the most specific place that states the rule and summarize it in a few words.

Once you resolve all **Address** items and your tool's tests pass, `nn-catch-up` records the CLI architecture skill's version in `.nn-cli-architecture` without asking for confirmation.

A CLI performer can use `ProgressDisplay.track` to show one progress activity per call to a library use case. Use a use case in the executable target when the activity needs to report progress updates as it runs.

When editing Swift files under the architecture guidance, sort imports by module-name length, alphabetically on ties, with `@testable` imports last. Adopt named factories for repeated value construction, shared ownership of sibling commands' checks and errors, grouped values, and defaulted test helpers as affected code is edited.

## MCP server setup

`nnscaffold mcp init` generates servers that require MCPServerKit 1.0.0 or later. `nnscaffold mcp add-capability` generates code for the 1.0 API and stops before editing if it detects an older requirement in `Package.swift`. For an existing server on MCPServerKit 0.x, follow the migration guidance in `references/catch-up.md` in the `nn-mcp-architecture` skill, then rerun the command. For a local or branch dependency, check that it supports the 1.0 API before generating a capability.

In an Xcode project, omitting the server name uses `<ProjectName>MCPServer` when that name is valid and available. Pass a different name as the first argument to override it.

`mcp init` records the nnscaffold version in `.nn-mcp-architecture` inside the server package so `nn-catch-up` can identify pending architecture changes.

## macOS app setup

`nnscaffold macos init` sets up a new Xcode project as a macOS app: it moves the app folder into the standard layout, adds an `AppLauncher` and blank `TestApp` for unit tests, creates UI, macOS, and Testing packages and a missing unit test target, and links the packages to the appropriate targets. Pass `--ui-tests` to create a missing UI test target. The command reuses an existing UI test target with either invocation. Without a UI test target, a new Testing package contains only `<Name>Testing`. It also installs the `nn-swift-ui-kit`, `nn-test-kit`, `nn-testing`, `nn-scaffold`, and `nn-macos-architecture` skills and the `nn-project-updates`, `nnci`, and `nnass` plugins when the `claude` command is available. See [Skills](#skills) for marketplace requirements.

The `<Name>MacOS` package starts with a library linked to the app and a `<Name>MacOSTests` target. The command reuses the package on reruns, including after you replace the starter library with your own feature libraries. If the app still uses Xcode’s starter scene body, the command creates `MainScene.swift` and `SettingsScene.swift` and moves the starter `ContentView.swift` beside the main scene when present.

Each generated scene applies `withNnErrorHandling()` to its root content so it can display its own error alerts. For existing or custom macOS scenes, add the modifier to the root content of each scene, including Mac-only scenes in apps that also build for iOS.

Run it from the project folder with Xcode closed. The project must use Xcode's JSON project format and a synchronized app folder. Before applying setup, commit or stash changes, including untracked files, in the top-level folders the command will modify. The app, its hosted tests, and generated packages target macOS 27. The app uses Swift 6 and treats warnings as errors.

Rerun `nnscaffold macos init` or `nnscaffold ios init` to finish a partially scaffolded project. Both reuse existing packages that expose the required libraries and add missing test targets, package registrations, and links.

During new app setup, `macos init` and `ios init` record the nnscaffold version beside the Xcode project in `.nn-macos-architecture` or `.nn-ios-architecture`, respectively. An app with an existing `AppLauncher.swift` or architecture marker skips this step.

```sh
nnscaffold macos init --preview
nnscaffold macos init --bundle-id com.example.MyApp
```

`--preview` shows the planned changes without writing files or installing skills. Replace `com.example.MyApp` with your app's bundle identifier. Both `macos init` and `ios init` use `--bundle-id` only when the identifier is missing or still set to Xcode's placeholder. In that case, omit the flag to choose interactively. To change a configured identifier, edit it in Xcode.

## Firebase backend setup

Run these commands from the Firebase project root to scaffold a backend for local emulator testing. Pass `--preview` to any of them to review the changes before applying them.

- `nnscaffold firebase add-rules` fills in missing Firestore rules, emulator configuration, and starter tests for a single-database project. It preserves existing rules and tests. New rules deny all access until you define what your app needs.
- `nnscaffold firebase add-functions` creates a TypeScript Cloud Functions project with emulator tests for a project without an existing functions setup.
- `nnscaffold firebase add-callable <name> --feature <feature>` adds a callable, its test, and its export to a project with `functions/src/index.ts`. The starter callable refuses every request until you implement it.

## Existing app setup

`nnscaffold app ui` creates `<Name>UI/` and links its library to an existing iOS or macOS app. `nnscaffold app testing` creates `<Name>Testing/`, adds missing unit and UI test targets, and links the testing libraries to the appropriate targets. Both derive package platforms and deployment target major versions from the app target and preserve app settings and source folders. Rerun either command to reuse an existing package that provides the required libraries and add missing package registrations or links.

Run these commands from the folder containing your Xcode project, with Xcode closed. They require a JSON-format project with one app target. Before applying changes, commit or stash changes, including untracked files, in the top-level folders the command will modify. For an app supporting both iOS and macOS, add any missing test targets in Xcode before running `app testing`.

```sh
nnscaffold app ui --preview
nnscaffold app testing --preview
```

Remove `--preview` to apply the changes and install the skills: `app ui` installs `nn-swift-ui-kit`; `app testing` installs `nn-test-kit` and `nn-testing`, plus `nn-ui-testing` when the app supports iOS.

## Xcode test plans

`nnscaffold cli init`, `nnscaffold macos init`, and `nnscaffold mcp init` create or update `AllUnitTests.xctestplan` when run in an Xcode project and link it to the shared scheme. Rerun `macos init` on an existing scaffold to pick up the app’s unit test target and `<Name>MacOSTests` when present. If the test plan or scheme needs repair, setup continues and the report tells you what to fix before running `nnscaffold test-plan`.

Run `nnscaffold test-plan` from the folder containing the Xcode project to update the plan directly. It includes unit test targets from the Xcode project and nearby Swift packages. `nnscaffold cli add-kit` and `nnscaffold package add-target` also include the Xcode project’s own unit test targets when updating the plan.

## Skills

`cli init` and `mcp init` create or append a project-specific section in `CLAUDE.md`, directing agents to load the architecture skill before design, planning, or coding, and `nn-scaffold` before running nnscaffold. The file lives beside the Xcode project, or inside a standalone MCP server package. An existing section with the same heading is preserved. The catch-up workflow includes missing guidance for existing tools in its **Address** list.

Skill installation requires the `claude` command. Register the public marketplace before installing skills:

```sh
claude plugin marketplace add nikolainobadi/nn-skills-marketplace
```

This replaces `nn-swift-skills`. Update existing package plugin references to the kebab-case names: `nn-argument-parser`, `nn-file-kit`, `nn-shell-kit`, `swift-picker-kit`, `console-progress-kit`, `mcp-server-kit`, `nn-swift-ui-kit`, and `nn-test-kit`. The last replaces the former `NnTesting` API reference plugin.

Register `nn-private-skills-marketplace` before using commands that install architecture, project update, test-writing, or Firebase skills. `cli init` installs `nn-cli-architecture` and `mcp init` installs `nn-mcp-architecture` from this private marketplace; both also install `nn-scaffold` from `nn-skills-marketplace`, as do `ios init` and `macos init`. `ios init` and `macos init` install `nn-ios-architecture` and `nn-macos-architecture`, respectively, from the private marketplace. `cli init`, `mcp init`, and `macos init` install `nn-testing`; `ios init` also installs `nn-ui-testing`. The debug-only `ios firebase` command installs `nn-fire-kit` and `nn-login-ui`, including with `--skip-project-setup`; its preview lists the planned skills. After a run with `--skip-project-setup`, rerun `nnscaffold ios firebase` without that flag to add the Firebase project and local configuration. The command reuses the Networking and LoginKit packages and login screen when the local login wiring is complete.

Use the architecture skills for project structure and your preferred workflow for planning and implementation. The `nn-architecture` skill defines the formats for architecture exceptions and changelogs.

To install missing Claude Code skills for an existing NnArgumentParser tool, MCPServerKit server, iOS or macOS app, or plain Swift package, run `nnscaffold skills sync --preview` from the folder containing the `.xcodeproj` or `Package.swift`. Run `nnscaffold skills sync` from the same folder to install the listed skills for that project. From an Xcode project folder, sync also picks up supported tools and servers in immediate subfolders.

Sync uses the corresponding `init` commands’ skill sets and adds reference skills for supported Swift package dependencies. It checks the current folder’s `Package.swift` and, when run beside an `.xcodeproj`, also checks app project files and `Package.swift` files in immediate subfolders. Plugins explicitly disabled in `.claude/settings.json` stay disabled. If your app still contains only Xcode’s starter files, run `nnscaffold ios init` or `nnscaffold macos init` first.

For iOS and macOS apps, sync also installs `nn-firebase-backend` from `nn-private-skills-marketplace` when it detects NnFireKit, `firebase.json` or `.firebaserc` at the project root, or `GoogleService-Info.plist` in the app’s source folder.

`cli init`, `mcp init`, `ios init`, and `macos init` install the Claude Code plugins `nnci` for running tests and `nnass` for planning and building changes. `nnci` comes from `nn-skills-marketplace` and `nnass` from `nn-private-skills-marketplace`. For a plain Swift package, sync installs those plugins along with any missing `nn-scaffold`, `nn-architecture`, `nn-testing`, and `nn-project-updates` plugins.

When the report lists workflow setup steps, open a new Claude Code session in the indicated folder. If the report suggests `nnscaffold test-plan` and the app has no test plan, run that first. Then run `/nnci:setup`, commit the setup changes, and run `/nnass:setup`.

`cli init`, `mcp init`, `ios init`, and `macos init` install `nn-project-updates` for new projects. For an existing project, register the private marketplace, then run this from the project root to enable the plugin for that project:

```sh
claude plugin install nn-project-updates@nn-private-skills-marketplace --scope project
```

The plugin replaces the standalone `nn-package-updates` plugin. Uninstall the standalone plugin if you have it. Run `/nn-project-updates:nn-catch-up` from the repository root to review tracked CLI tools, MCP servers, iOS apps, and macOS apps together. The catch-up skill moved from `nn-architecture` and still uses the same architecture markers and exception files.

To resume an unfinished catch-up in another session, commit the `.nn-<kind>-architecture-catch-up.md` file beside the project's architecture marker with your changes, then ask `nn-catch-up` to continue. The file tracks individual findings as checkboxes. If it uses the older plan table, the skill carries forward the findings that still apply. The skill removes the catch-up file when it advances the marker after the catch-up.

When catching up an iOS or macOS app that still uses `project.pbxproj`, start with `references/xcode-project-format.md` in the `nn-app-architecture` skill for guidance on converting to the JSON `project.xcproj` format. Check that everyone who opens the project and every CI job can use the new format. If anyone still needs Xcode 26, keep the existing format and record an architecture exception.

Run `/nn-project-updates:nn-package-updates` to check your own Swift packages in SwiftPM and Xcode projects. The skill explains what updates require and updates lockfiles on request. `nn-catch-up` also reports available package updates. Those updates are optional for advancing an architecture marker.

The `nn-firebase-backend` plugin includes `nn-firestore-rules` and `nn-cloud-functions` for designing and testing Firebase backends, including guidance for migrating JavaScript functions to TypeScript. It is distributed through `nn-private-skills-marketplace`.

The `nn-ios-architecture` skill puts new iOS features in `<Name>iOS`, with one library per feature. Keep feature libraries independent and put code they share in support libraries. During catch-up, rename an existing `<Name>Features` package to `<Name>iOS` or follow the iOS architecture skill's `references/combining-packages.md` to move separate feature packages into `<Name>iOS` one library at a time. For apps that ship on both iOS and macOS, put feature and support libraries used by both platforms in `<Name>Core` and platform-specific feature libraries in `<Name>iOS` and `<Name>MacOS`.

For an iOS app without an architecture marker, `nn-catch-up` loads `nn-ios-first-catch-up` to review the whole app in parts. It saves findings as it goes, puts them in the order they need to be addressed, and highlights bugs users could notice.

The `nn-ios-architecture` and `nn-macos-architecture` plugins depend on `nn-app-architecture` for shared SwiftUI rules on view models, navigation, error handling, and load states. Existing iOS rule numbers still apply to exceptions and catch-up findings. The macOS skill puts models, storage, and other non-UI logic in `<Name>Core`. It also uses view models for selections and typed IDs for windows, including in Mac-only code in cross-platform apps. It calls for loading data on demand, keeping previous content visible during reloads and after failures, and reloading affected screens after a save. Catch-ups check both the shared and platform rules. For a macOS app without an architecture marker, `nn-catch-up` reviews the app target and its local packages.

The `nn-scaffold` reference skill covers command arguments, flags, spec formats, working directories, and stopping conditions. To install it manually, run the following command.

```sh
claude plugin install nn-scaffold@nn-skills-marketplace --scope project
```

## Releases

Builds and release notes for every version are on the [releases page](https://github.com/nikolainobadi/nnscaffold-releases/releases).