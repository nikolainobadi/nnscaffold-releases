# skills commands

Commands for the Claude Code skills a project uses.

Contents: sync

## sync

```
nnscaffold skills sync [--preview]
```

Installs the skills a project's tools, servers, and apps need and don't have yet: the ones their `init` commands install today. It also works in the folder of a plain Swift package, such as a library. Use it for a project made before some of those skills existed, or one that wasn't made with nnscaffold. It never removes or updates a plugin, and it doesn't check the architecture marker.

Run it from the folder that holds the `.xcodeproj`, or from a package's own folder when there's no Xcode project. It looks in the current folder, and in the folders directly below it only when the current folder has an `.xcodeproj`. It takes no `--header`, because it writes no Swift files, and it asks nothing. To let the user see what's missing first, run it with `--preview`.

| Flag | Meaning |
| --- | --- |
| `--preview` | list the missing skills and install nothing |

**What counts as a project:**

| Kind | Found by | Skills |
| --- | --- | --- |
| Command-line tool | a `Package.swift` that has an executable target and mentions `NnArgumentParser` | the ones `cli init` installs, plus the NnVersionKit skill when `Package.swift` mentions `NnVersionKit` |
| MCP server | a `Package.swift` that has an executable target and mentions `MCPServerKit` | the ones `mcp init` installs |
| iOS or macOS app | an `.xcodeproj` in the current folder with an app target. Both project file formats work | the ones `ios init` or `macos init` installs, or both sets when the app builds for both |
| Plain Swift package | a `Package.swift` in the current folder that's neither a tool nor a server by the rows above | this skill (`nn-scaffold`), the `nn-architecture` plugin (for naming and splitting types), the unit testing skill, and the `nn-project-updates`, `nnci` (for running tests), and `nnass` (for planning and building changes) plugins |

A plain package in a folder below isn't counted, so an app's local packages aren't listed.

An app is skipped when `<Name>/` holds only Xcode's starter files, meaning every Swift file is `ContentView.swift` or has a name ending in `App.swift`. It's also skipped when it isn't clear whether it builds for iOS or macOS.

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
