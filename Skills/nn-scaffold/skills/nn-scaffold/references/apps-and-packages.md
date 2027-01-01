# Package, test plan, and app commands

Commands that create and extend Swift packages, the Xcode project's test plan, and iOS and macOS app projects. `<Name>` is the Xcode project's name.

Contents: package init · package add-target · test-plan · ios init · macos init · app ui · app testing · Shared stop conditions

## package init

```
nnscaffold package init <name> --link-to-app-target|--no-link-to-app-target [--header] [--preview]
```

Run it from the folder holding the `.xcodeproj`.

**Creates:** `<name>/` with a `Package.swift`, a `.gitignore`, a `<name>` library, and a `<name>Tests` target.

**Edits:** adds the package to the Xcode project, and links the library to the app target when asked.

**Not done:** the new test target isn't added to the test plan. Run `nnscaffold test-plan` afterward.

| Question | Pass |
| --- | --- |
| Name | the first argument: a letter, then letters and digits. Compared without case |
| Link to the app target | `--link-to-app-target` or `--no-link-to-app-target`. Asked only when the project has exactly one app target |

Stops when:
- the name is invalid or taken
- `--link-to-app-target` is passed but the project has no app target, or several
- one of the shared Xcode conditions below applies

## package add-target

```
nnscaffold package add-target <Name> --kind library|executable|test [--package <folder>] \
  --tests|--no-tests (--dependency <target> ... | --no-dependencies) [--header] [--preview]
```

Run it from the folder that holds the package, not from inside it.

**Creates:** a starter file for the new target and for its tests target.

**Edits:**
- adds both targets to `Package.swift`
- when there's one `.xcodeproj`, adds the project's unit test targets and the test targets of every package below the current folder to its test plan (creating it if needed) and links the plan to the scheme

**Prints:** for a library, a reminder to add it as a dependency where it's used.

| Question | Pass |
| --- | --- |
| Which package | `--package <folder>`. Needed only when there are several |
| Name | the first argument, used exactly as typed: a capital letter, then letters and digits |
| Kind | `--kind library`, `executable`, or `test` |
| Tests target | `--tests` or `--no-tests`. A test target never gets one |
| Dependencies | `--dependency <target>` per library in the package, or `--no-dependencies`. Not asked when the package has no libraries |

Stops when:
- there's no package below the current folder
- `--package` names no package here
- there are several `.xcodeproj`s
- the name is invalid or taken
- `--dependency` and `--no-dependencies` are both passed
- `--tests` is passed with `--kind test`
- a dependency isn't a library in the package

## test-plan

```
nnscaffold test-plan [--preview]
```

Run it from the folder holding the `.xcodeproj`.

**Creates or updates:** `<project>/TestPlans/AllUnitTests.xctestplan`, so it lists the Xcode project's unit test targets and the test targets of every package in the folders directly below. It only adds targets, never removes them. UI test targets aren't added.

**Edits:** links the plan to the project's shared scheme, creating the scheme when there's none.

**Prints:** the targets added, or that the plan is up to date.

Stops when:
- there's no `.xcodeproj`, or several
- neither the project nor any package below has a unit test target
- a newer-format project file can't be read (open the project in Xcode so it rewrites the file)
- the plan can't be read (open it in Xcode so it rewrites the file)
- the scheme has no Test action
- the scheme isn't shared and the project uses the older format (check Shared in Xcode's Manage Schemes)
- a scheme must be created but no target is named like the project

## ios init

```
nnscaffold ios init --bundle-id <identifier> [--header] [--preview]
```

Run it from the folder holding a new Xcode iOS project, before changing anything in it. Running it again does only what's left: each piece of the app folder below is checked on its own and only a missing one is created, edited, or moved, the app target settings are applied again (keeping a version and bundle identifier already set), an existing `<Name>UI/` or `<Name>Testing/` package is reused without editing its `Package.swift`, and links and test targets already in the project are skipped. With nothing left to do, it changes no files, installs the skills, and says the project is already set up.

**Creates:**
- `<Name>/Sources/App/Launcher/AppLauncher.swift` (the new `@main`, which starts a blank test app during unit tests) and `<Name>/Sources/App/Test/TestApp.swift`, when missing
- `<Name>UI/`, a package whose library re-exports NnSwiftUIKit
- `<Name>Testing/`, a package with three libraries that re-export NnTestKit: `<Name>Testing`, `<Name>UITesting`, and `<Name>TestVariables`
- any missing unit and UI test targets, as `<Name>UnitTests` and `<Name>UITests`, each with a starter file
- `.nn-ios-architecture` beside the `.xcodeproj`, holding the nnscaffold version. Written only on the run that creates `AppLauncher.swift`, and never over an existing one

**Moves:** the app file (the one file in `<Name>/` that declares a `struct <Type>: App`) to `Sources/App/Production/` from wherever it is, and `ContentView.swift` to `Sources/Features/` and `Assets.xcassets` to `Resources/` while they're directly in `<Name>/`. The app file's `@main` is removed. When the run also creates the launcher, the app type (`MyApp` in a new Xcode 27 project) is renamed to `<Name>App`; an existing launcher keeps the current name, and so does a `<Name>App` that isn't a valid Swift type name. A missing piece the run doesn't create, such as a deleted `ContentView.swift`, is skipped.

**Links:**
- `<Name>UI` and `<Name>TestVariables` to the app target
- `<Name>Testing` to the unit test target
- `<Name>UITesting` and `<Name>TestVariables` to the UI test target

**App target settings** (applied on every run):
- iPhone only, iOS 26 minimum, also set on every test target hosted by the app
- `<Name>` as the display name
- version `0.1.0`, only while the version is Xcode's default `1.0`
- Swift 6, warnings as errors, portrait only
- the bundle identifier, when given. It's asked for only while it's Xcode's placeholder: a bundle identifier already set is kept, and `--bundle-id` is ignored

**Installs:** the NnSwiftUIKit and NnTestKit API skills, the unit testing skill, the UI testing skill, this skill (`nn-scaffold`), the `nn-ios-architecture` skill, the `nn-project-updates` plugin (for catching the app up later), the `nnci` plugin (for running tests), and the `nnass` plugin (for planning and building changes). The `nnci` and `nnass` tools themselves aren't installed or set up, only their plugins.

**Setup steps:** when the current folder has no `.nnci/nnci.json`, the report ends with the steps for setting up nnci and nnass there, in a new Claude Code session: run `nnscaffold test-plan` if the app has no test plan yet, run `/nnci:setup`, commit the changes, then run `/nnass:setup`. Pass them on to the user, and run them only when asked. A rerun with nothing left to do shows them too. A project that has the file gets no steps, and `--preview` doesn't show them.

| Question | Pass |
| --- | --- |
| Bundle identifier | `--bundle-id com.example.app`. Without a terminal, or when cancelled, Xcode's placeholder stays and the run continues |

**Without git:** in a folder that isn't a git repository, it runs without asking, and nothing can undo the run.

**On failure:** new files are written first and the originals moved last. If a step fails, everything done so far is undone.

Stops when:
- the bundle identifier isn't two or more dot-separated parts of letters, digits, and hyphens
- the layout can't be read:
  - `<Name>/` is missing, or isn't a synchronized folder of the app target
  - `<Name>/` has no file that declares a `struct <Type>: App`, or has two or more
  - a file to move would land on one that's already there
- `<Name>UI/` or `<Name>Testing/` exists but isn't a package, or lacks a library the project links from it
- the test targets can't be resolved:
  - the project has several unit test targets, or several UI test targets
  - a test target to create has a folder or name already in use
- a top-level folder the run changes (`<Name>/` when a piece of the layout changes, `<Name>.xcodeproj` when the project is edited) has uncommitted changes (untracked files count)
- one of the shared Xcode conditions below applies

## macos init

```
nnscaffold macos init --bundle-id <identifier> [--ui-tests] [--header] [--preview]
```

The same as `ios init`, for a new Xcode project to set up as a macOS-only app. The differences:
- **App target settings:**
  - macOS as the only platform, built with the macOS SDK
  - macOS 27 minimum, also set on every test target hosted by the app
  - the device family, Mac Catalyst, and orientation settings removed
  - the iOS-only scene manifest, indirect input events, launch screen, and status bar style settings Xcode's template scopes to the iOS SDKs removed
  - the runpath set to `@executable_path/../Frameworks`, replacing the template's iOS value and its macOS override
- **Test targets and packages:** new test targets build for macOS only, and the packages require macOS 27.
- **Scenes:** while the app's body is exactly Xcode's starter body (`WindowGroup { ContentView() }`), creates `Scenes/Main/MainScene.swift` and `Scenes/Settings/SettingsScene.swift` in `<Name>/Sources/`, replaces the body with `MainScene()` and `SettingsScene()`, and moves `ContentView.swift` to `Scenes/Main/` instead of `Features/`. `MainScene` shows `ContentView`, and `SettingsScene` holds a `TabView` with one placeholder "General" tab. The content of each already has its own `withNnErrorHandling()`, which comes from `<Name>UI`, so don't add another.
  - **Skipped:** any other body, such as one with a modifier, another view, or a second scene, is left alone and gets no scene files, and `ContentView.swift` moves to `Features/` as in `ios init`. That includes the body a first run leaves, so a rerun changes nothing. The command never adds `withNnErrorHandling()` to scenes you write yourself, so give the content of each one its own.
  - **Stops:** when the body is the starter one and either scene file already exists at its path.
- **macOS package:** also creates `<Name>MacOS/`, a package for the app's macOS features, and links its library to the app target. It starts with an empty `<Name>MacOS` library that depends on `<Name>UI`, and an empty `<Name>MacOSTests` target that also depends on `<Name>Testing`.
  - **On a rerun:** an existing package that still has the `<Name>MacOS` library is reused like the other two. One without it is left alone, along with its links, so you can replace the starter library with feature libraries. A `<Name>MacOS/` folder with no `Package.swift` stops the run.
- **Test plan:** creates `<Name>/TestPlans/AllUnitTests.xctestplan`, or adds the unit test targets missing from it (existing packages', `<Name>MacOSTests`, and the Xcode project's own, including a new `<Name>UnitTests`), and links it to the `<Name>` scheme, so there's no need to run `nnscaffold test-plan` afterward. UI test targets are left out. `ios init` doesn't do this.
  - **When it can't:** such as when the scheme has no Test action, it still sets up the app, leaves the test plan and scheme alone, and reports the problem and the fix. Make that fix, then run `nnscaffold test-plan`.
  - **On a rerun:** a project set up before this existed gets only the test plan and the scheme link.
- **Marker:** writes `.nn-macos-architecture` beside the `.xcodeproj` in place of `.nn-ios-architecture`, under the same conditions. It's still written when the test plan can't be updated.
- **UI tests are opt-in:** a missing UI test target is created only with `--ui-tests`. Without it, the Testing package has only `<Name>Testing`, the app target links no testing library, and no `<Name>UITests/` folder or name can stop the run. A UI test target already in the project is reused and linked either way, with `<Name>UITesting` and `<Name>TestVariables`.
- **Installs:** the NnSwiftUIKit and NnTestKit API skills, the unit testing skill, this skill (`nn-scaffold`), the `nn-macos-architecture` skill in place of `nn-ios-architecture`, and the `nn-project-updates`, `nnci`, and `nnass` plugins (no UI testing skill). As with `ios init`, the `nnci` and `nnass` tools themselves aren't installed or set up.
- **Setup steps:** the same as for `ios init`, without the `nnscaffold test-plan` step.

`--bundle-id`, `--header`, and `--preview` work as in `ios init`, and so do the stop conditions, apart from the UI test target ones above.

## app ui

```
nnscaffold app ui [--header] [--preview]
```

For an existing app project, run from the folder holding the `.xcodeproj`.

**Creates:** `<Name>UI/`, a package whose `<Name>UI` library re-exports NnSwiftUIKit. Its platforms and minimums come from the app target (a `17.4` app gets an iOS 17 package). An existing `<Name>UI/` whose `Package.swift` provides the `<Name>UI` library is reused and never edited.

**Edits:** adds the package to the project and links `<Name>UI` to the app target, skipping what the project already has. No app setting changes, and nothing in the app folder moves.

**Installs:** the NnSwiftUIKit API skill.

**Rerun:** running it again does only what's left. When the package is already in the project and linked, it changes no files, says the app is already set up, and installs the skill again.

Stops when:
- the project has no app target, or several
- the app target doesn't build for iOS or macOS, or has no deployment target
- `<Name>UI/` exists but has no `Package.swift`, or its `Package.swift` lacks the `<Name>UI` library
- the run changes the project and `<Name>.xcodeproj/project.xcproj` has uncommitted changes
- one of the shared Xcode conditions below applies

## app testing

```
nnscaffold app testing [--header] [--preview]
```

For an existing app project, run from the folder holding the `.xcodeproj`.

**Creates:**
- `<Name>Testing/` with `<Name>Testing`, `<Name>UITesting`, and `<Name>TestVariables`, for the app's platforms. An existing `<Name>Testing/` whose `Package.swift` provides every library the test targets link is reused and never edited
- any missing unit or UI test target, with a starter file

**Links:**
- `<Name>TestVariables` to the app target
- `<Name>Testing` to the unit test target
- `<Name>UITesting` and `<Name>TestVariables` to the UI test target

No app setting changes, and links the project already has are skipped.

**Installs:** the NnTestKit API skill and the unit testing skill, plus the UI testing skill when the app builds for iOS.

**Rerun:** running it again does only what's left. When the package, test targets, and links are all in place, it changes no files, says the app is already set up, and installs the skills again.

Stops when:
- the app target can't be used:
  - the project has no app target, or several
  - it doesn't build for iOS or macOS, or has no deployment target
- `<Name>Testing/` exists but has no `Package.swift`, or its `Package.swift` lacks a library the test targets link
- the test targets can't be resolved:
  - the project has several unit test targets, or several UI test targets
  - a test target to create has a folder or name already in use
  - a test target is missing and the app builds for both iOS and macOS (add the target in Xcode, then run it again)
- the run changes something and a top-level folder it changes has uncommitted changes
- one of the shared Xcode conditions below applies

## Shared stop conditions

The commands that edit an Xcode project (`package init`, `ios init`, `macos init`, `app ui`, `app testing`) also stop, before changing anything, when:
- there's no `.xcodeproj` in the current folder, or several
- the project is open in Xcode (close it first, so Xcode doesn't overwrite the edit)
- Xcode is running and it can't tell whether the project is open (quit Xcode, or allow the terminal to control Xcode under Automation in System Settings)
- the project has no project file (open it in Xcode once). `ios init`, `macos init`, `app ui`, and `app testing` also stop on the older `project.pbxproj` format: only Xcode's JSON project format is supported
- for `ios init`, `macos init`, `app ui`, and `app testing`: git fails while checking the project's status. A folder that isn't a git repository doesn't stop them
