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
- when there's one `.xcodeproj`, adds the test targets of every package below the current folder to its test plan (creating it if needed) and links the plan to the scheme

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

**Creates or updates:** `<project>/TestPlans/AllUnitTests.xctestplan`, so it lists the test targets of every package in the folders directly below. It only adds targets, never removes them. Test targets inside the Xcode project aren't added.

**Edits:** links the plan to the project's shared scheme, creating the scheme when there's none.

**Prints:** the targets added, or that the plan is up to date.

Stops when:
- there's no `.xcodeproj`, or several
- no package below has a test target
- the plan can't be read (open it in Xcode so it rewrites the file)
- the scheme has no Test action
- the scheme isn't shared and the project uses the older format (check Shared in Xcode's Manage Schemes)
- a scheme must be created but no target is named like the project

## ios init

```
nnscaffold ios init --bundle-id <identifier> [--header] [--preview]
```

Run it from the folder holding a new Xcode iOS project, before changing anything in it.

**Creates:**
- `<Name>/Sources/App/Launcher/AppLauncher.swift` (the new `@main`, which starts a blank test app during unit tests) and `<Name>/Sources/App/Test/TestApp.swift`
- `<Name>UI/`, a package whose library re-exports NnSwiftUIKit
- `<Name>Testing/`, a package with three libraries that re-export NnTestKit: `<Name>Testing`, `<Name>UITesting`, and `<Name>TestVariables`
- any missing unit and UI test targets, as `<Name>UnitTests` and `<Name>UITests`, each with a starter file

**Moves:** the app file to `Sources/App/Production/`, `ContentView.swift` to `Sources/Features/`, and `Assets.xcassets` to `Resources/`, all inside `<Name>/`. The app file's `@main` is removed.

**Links:**
- `<Name>UI` and `<Name>TestVariables` to the app target
- `<Name>Testing` to the unit test target
- `<Name>UITesting` and `<Name>TestVariables` to the UI test target

**App target settings:**
- iPhone only, iOS 26 minimum
- `<Name>` as the display name, version `0.1.0`
- Swift 6, warnings as errors, portrait only
- the bundle identifier, when given

**Installs:** the NnSwiftUIKit and NnTestKit API skills, the unit testing skill, and the UI testing skill.

| Question | Pass |
| --- | --- |
| Bundle identifier | `--bundle-id com.example.app`. Without a terminal, or when cancelled, Xcode's placeholder stays and the run continues |

**Without git:** in a folder that isn't a git repository, it runs without asking, and nothing can undo the run.

**On failure:** new files are written first and the originals moved last. If a step fails, everything done so far is undone.

Stops when:
- the bundle identifier isn't two or more dot-separated parts of letters, digits, and hyphens
- the project is already set up: `AppLauncher.swift` exists
- the layout isn't the one Xcode created:
  - `<Name>/`, `ContentView.swift`, or `Assets.xcassets` is missing
  - `<Name>/` isn't a synchronized folder of the app target
  - no Swift file directly in `<Name>/` has `@main struct`
- `<Name>UI/` or `<Name>Testing/` already exists
- the test targets can't be resolved:
  - the project has several unit test targets, or several UI test targets
  - a test target to create has a folder or name already in use
- the app folder or `<Name>.xcodeproj` has uncommitted changes (untracked files count)
- one of the shared Xcode conditions below applies

## macos init

```
nnscaffold macos init --bundle-id <identifier> [--header] [--preview]
```

The same as `ios init`, for a new Xcode project to set up as a macOS-only app. The differences:
- **App target settings:**
  - macOS as the only platform, built with the macOS SDK
  - macOS 26 minimum
  - the device family, Mac Catalyst, and orientation settings removed
- **Test targets and packages:** new test targets build for macOS only, and the packages require macOS 26.
- **Installs:** the NnSwiftUIKit and NnTestKit API skills and the unit testing skill (no UI testing skill).

The flags and stop conditions match `ios init`.

## app ui

```
nnscaffold app ui [--header] [--preview]
```

For an existing app project, run from the folder holding the `.xcodeproj`.

**Creates:** `<Name>UI/`, a package whose `<Name>UI` library re-exports NnSwiftUIKit. Its platforms and minimums come from the app target (a `17.4` app gets an iOS 17 package).

**Edits:** adds the package to the project and links `<Name>UI` to the app target. No app setting changes, and nothing in the app folder moves.

**Installs:** the NnSwiftUIKit API skill.

Stops when:
- the project has no app target, or several
- the app target doesn't build for iOS or macOS, or has no deployment target
- `<Name>UI/` already exists
- `<Name>.xcodeproj/project.xcproj` has uncommitted changes
- one of the shared Xcode conditions below applies

## app testing

```
nnscaffold app testing [--header] [--preview]
```

For an existing app project, run from the folder holding the `.xcodeproj`.

**Creates:**
- `<Name>Testing/` with `<Name>Testing`, `<Name>UITesting`, and `<Name>TestVariables`, for the app's platforms
- any missing unit or UI test target, with a starter file

**Links:**
- `<Name>TestVariables` to the app target
- `<Name>Testing` to the unit test target
- `<Name>UITesting` and `<Name>TestVariables` to the UI test target

No app setting changes.

**Installs:** the NnTestKit API skill and the unit testing skill, plus the UI testing skill when the app builds for iOS.

Stops when:
- the app target can't be used:
  - the project has no app target, or several
  - it doesn't build for iOS or macOS, or has no deployment target
- `<Name>Testing/` already exists
- the test targets can't be resolved:
  - the project has several unit test targets, or several UI test targets
  - a test target to create has a folder or name already in use
  - a test target is missing and the app builds for both iOS and macOS (add the target in Xcode, then run it again)
- `<Name>.xcodeproj/project.xcproj` has uncommitted changes
- one of the shared Xcode conditions below applies

## Shared stop conditions

The commands that edit an Xcode project (`package init`, `ios init`, `macos init`, `app ui`, `app testing`) also stop, before changing anything, when:
- there's no `.xcodeproj` in the current folder, or several
- the project is open in Xcode (close it first, so Xcode doesn't overwrite the edit)
- Xcode is running and it can't tell whether the project is open (quit Xcode, or allow the terminal to control Xcode under Automation in System Settings)
- the project has no project file (open it in Xcode once). `ios init`, `macos init`, `app ui`, and `app testing` also stop on the older `project.pbxproj` format: only Xcode's JSON project format is supported
- for `ios init`, `macos init`, `app ui`, and `app testing`: git fails while checking the project's status. A folder that isn't a git repository doesn't stop them
