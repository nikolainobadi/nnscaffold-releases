# skills commands

Commands for the Claude Code skills a project uses.

Contents: sync

## sync

```
nnscaffold skills sync [--preview]
```

Installs the skills a project's tools, servers, and apps need and don't have yet: the ones their `init` commands install today, the reference skill of each of the user's own Swift packages the project uses, and the Firebase backend skill for an app that uses Firebase. It also works in the folder of a plain Swift package, such as a library. Use it for a project made before some of those skills existed, or one that wasn't made with nnscaffold. It never removes or updates a plugin, and it doesn't check the architecture marker.

Run it from the folder that holds the `.xcodeproj`, or from a package's own folder when there's no Xcode project. It looks in the current folder, and in the folders directly below it only when the current folder has an `.xcodeproj`. It takes no `--header`, because it writes no Swift files, and it asks nothing. To let the user see what's missing first, run it with `--preview`.

| Flag | Meaning |
| --- | --- |
| `--preview` | list the missing skills and install nothing |

**What counts as a project:**

| Kind | Found by | Skills |
| --- | --- | --- |
| Command-line tool | a `Package.swift` that has an executable target and mentions `NnArgumentParser` | the ones `cli init` installs |
| MCP server | a `Package.swift` that has an executable target and mentions `MCPServerKit` | the ones `mcp init` installs |
| iOS or macOS app | an `.xcodeproj` in the current folder with an app target. Both project file formats work | the ones `ios init` or `macos init` installs, or both sets when the app builds for both |
| Plain Swift package | a `Package.swift` in the current folder that's neither a tool nor a server by the rows above | this skill (`nn-scaffold`), the `nn-architecture` plugin (for naming and splitting types), the unit testing skill, and the `nn-project-updates`, `nnci` (for running tests), and `nnass` (for planning and building changes) plugins |

A plain package in a folder below isn't counted as a project, so an app's local packages aren't listed. The packages it uses still count, as below.

An app is skipped when `<Name>/` holds only Xcode's starter files, meaning every Swift file is `ContentView.swift` or has a name ending in `App.swift`. It's also skipped when it isn't clear whether it builds for iOS or macOS.

**Package skills:** every kind of project also gets the reference skill of each of these packages it uses:

| Package | Plugin |
| --- | --- |
| NnArgumentParser | `nn-argument-parser` |
| NnFileKit | `nn-file-kit` |
| NnShellKit | `nn-shell-kit` |
| SwiftPickerKit | `swift-picker-kit` |
| ConsoleProgressKit | `console-progress-kit` |
| MCPServerKit | `mcp-server-kit` |
| NnSwiftUIKit | `nn-swift-ui-kit` |
| NnTestKit | `nn-test-kit` |
| NnVersionKit | `nn-version-kit` |
| NnFireKit | `nn-fire-kit` |
| NnLoginUI | `nn-login-ui` |
| NnCredentialKit | `nn-credential-kit` |
| NnGoogleAdsKit | `nn-google-ads-kit` |
| NnReminderKit | `nn-reminder-kit` |
| NnGitKit | `nn-git-kit` |
| NnDeepLinksKit | `nn-deep-links-kit` |
| FunConnectKit | `fun-connect-kit` |

A package is in use when its name appears in one of these files:
- the current folder's `Package.swift`
- when the current folder has an `.xcodeproj`, the `Package.swift` of each folder directly below it, and the app's Xcode project file

These files count even when the app itself is skipped, as long as the command found something else to sync. A package's own `Package.swift` doesn't make it need its own skill, and a name at the end of a longer one, such as `iEarnedFunConnectKit`, doesn't count. A package that isn't in the table adds nothing, because it has no reference skill that `skills sync` knows about.

**Firebase backend skill:** `nn-firebase-backend` (Firestore rules and Cloud Functions) is added only when the command found an iOS or macOS app that isn't skipped, and one of these is true:
- the current folder has `firebase.json` or `.firebaserc`
- `GoogleService-Info.plist` is anywhere in an app's `<Name>/` folder
- NnFireKit is in use

**Installs:** each missing skill with `claude plugin install --scope project`, always in the current folder, even for a package in a folder below. A skill counts as installed when `enabledPlugins` in the current folder's `.claude/settings.json` lists it. One set to `false` was turned off on purpose, so it's left alone. Plugins enabled only in the user's own settings or in `.claude/settings.local.json` don't count.

**Prints:** the projects it found, then one of these:
- the result of each install. A failed one doesn't stop the others or fail the command, and its line gives the command to run by hand. When the `claude` command isn't found, it stops installing and says so once
- with `--preview`, the skills it would install
- that every required skill is already installed

After that, it lists the skills that are turned off and the apps it skipped, if there are any.

**Setup steps:** when the current folder has no `.nnci/nnci.json`, the report ends with the steps for setting up nnci and nnass there, in a new Claude Code session: run `/nnci:setup`, commit the changes, then run `/nnass:setup`. When it found an iOS or macOS app, they start with `nnscaffold test-plan`, for an app that has no test plan yet. Pass them on to the user, and run them only when asked.

The steps are left out when:
- the current folder has `.nnci/nnci.json`
- `.claude/settings.json` turns off the `nnci` or `nnass` plugin
- `--preview` lists missing skills. With none missing, it shows the steps

Stops, before installing anything, when:
- the current folder has no `Package.swift` and no app, and there are no tools or servers in the folders below
- the only tools or servers are in the folders below, and the current folder has no `.xcodeproj` and no `Package.swift`. The message names the folders to run it in
- the only thing it found is an app with just Xcode's starter files (run `ios init` or `macos init` first)
- the only thing it found is an app that builds for neither iOS nor macOS
- `.claude/settings.json` isn't valid JSON, or its `enabledPlugins` isn't an object
