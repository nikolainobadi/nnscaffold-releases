# mcp commands

Commands for a Swift MCP server built on MCPServerKit. A server is a package whose `Package.swift` mentions `MCPServerKit` and has an executable target.

Contents: init · add-feature · add-capability · Registering a server with Claude Code

## init

```
nnscaffold mcp init [<Name>] [--header] [--preview]
```

Run it from the folder that should hold `<Name>/`. With one `.xcodeproj` there, the package is also added to the project, without linking it to a target. With none, the server stands alone.

**Default name:** without `<Name>`, a server beside an `.xcodeproj` is named after it, with `MCPServer` added: `Todo.xcodeproj` gives `TodoMCPServer`. A name you pass is used as is. The command asks for the name when there's no project, or when the default is invalid (`my-app.xcodeproj`) or already taken.

**Creates:**
- `<Name>/Package.swift`, requiring MCPServerKit 1.0.0 or later and treating warnings as errors in every target
- `<Name>/Sources/<Name>/Main/<Name>.swift`, holding `@main` and an empty `static func makeFeatures() -> [FeatureModule]`. Keep that signature as generated, because `add-feature` finds it by it
- a test target with a shared `extractText` helper
- `<Name>/.nn-mcp-architecture`, holding the nnscaffold version
- a `## <Name> MCP server` section in `CLAUDE.md`, which tells an agent to load the `nn-mcp-architecture` skill before discussing, planning, or writing a feature or tool, and `nn-scaffold` before running `nnscaffold`. The file is the one beside the `.xcodeproj`, or `<Name>/CLAUDE.md` for a standalone server. It's created when there's none, gets the section appended after a blank line when there is one, and is left alone when it already has that heading. An appended file is reported as edited.

**Test plan:** with an `.xcodeproj`, it creates `<App>/TestPlans/AllUnitTests.xctestplan`, or adds the unit test targets missing from it (existing packages', the new server's, and the Xcode project's own), and links it to the `<App>` scheme, so there's no need to run `nnscaffold test-plan` afterward. When it can't, such as when the scheme isn't shared, it still creates the server, leaves the test plan and scheme alone, and reports the problem and the fix. Make that fix, then run `nnscaffold test-plan`; don't run `mcp init` again. A standalone server gets no test plan, and the report doesn't mention one.

**Installs:** the MCPServerKit API skill, the nnscaffold skill, the MCP architecture skill, the `nn-project-updates` plugin (for catching the server up later), the unit testing skill, the `nnci` plugin (for running tests), and the `nnass` plugin (for planning and building changes) with `claude plugin install`, in the folder holding the `.xcodeproj`, or in `<Name>/` for a standalone server. The `nnci` and `nnass` tools themselves aren't installed or set up, only their plugins.

**Prints:** the files created and edited, the tests added to the test plan when there's an `.xcodeproj`, the skills installed, and the command to add the first feature.

**Setup steps:** the report ends with the steps for setting up nnci and nnass, in a new Claude Code session: run `/nnci:setup`, commit the changes, then run `/nnass:setup`. Pass them on to the user, and run them only when asked. `--preview` doesn't show them.
- For a standalone server, they're always shown, and they're for `<Name>/`, not the current folder.
- With an `.xcodeproj`, they're for the current folder, and are left out when it has `.nnci/nnci.json`.

| Question | Pass |
| --- | --- |
| Server name, when there's no default | the first argument: a capital letter, then letters and digits (`TodoServer`) |

Stops when:
- the folder has several `.xcodeproj`s
- the project is open in Xcode, or it can't tell
- the project has no project file
- the name is invalid
- a folder or registered package already has the name, in any case

## add-feature

```
nnscaffold mcp add-feature <Feature> [--server <folder>] [--header] [--preview]
```

Run it from the server's package folder, or the folder directly above it.

**Creates**, under `Sources/<Server>/Features/<Feature>/`:
- `Feature/<Feature>Feature.swift`, with `module(using backend:)` and an empty `capabilities` list
- `Shared/<Feature>Backend.swift`
- `Shared/<Feature>ToolError.swift`

**Edits:** adds `<Feature>Feature.module(using: <Feature>Backend())` to the `return [` list in `makeFeatures()`.

**Prints:** the command to add the first capability.

| Question | Pass |
| --- | --- |
| Which server | `--server <folder>`, or `--server .` for the current folder. Needed only when there are several |
| Feature name | the first argument: a capital letter, then letters and digits (`Recipes`) |

Stops when:
- no server is found in the current folder or directly below it
- `--server` matches none of the servers found
- the name is invalid, or the server already has it (in any case)
- the main file has no `static func makeFeatures() -> [FeatureModule] {`, which is usual for servers not made by `mcp init`
- that function has no `return [` (for example, it ends in `return features`)

## add-capability

```
nnscaffold mcp add-capability <Noun> --feature <Feature> --kind read|write \
  --tool <tool_name> [--tool <tool_name>]... [--server <folder>] [--header] [--preview]
```

Run it from the same places as `add-feature`. The noun and kind name the capability: `Recipe` with `write` gives `RecipeWrite/`, `RecipeWriteToolHandler`, and `RecipeWriter`.

**Creates**, under `Sources/<Server>/Features/<Feature>/Capabilities/<Noun><Kind>/`:
- `<Noun><Kind>ToolDescriptor.swift`, with one case per tool
- `<Noun><Kind>ToolHandler.swift`, with one method per tool and the handler's protocol
- `<Backend>+<Noun><Reader|Writer>.swift`, the backend's conformance with one stub per tool

**Also creates:** `Tests/<Server>Tests/Features/<Feature>/<Noun><Kind>ToolHandlerTests.swift`, with a `makeSUT`, a mock conformer, and no test cases.

**Edits:** adds `.init(handler: <Noun><Kind>ToolHandler(<reader|writer>: backend))` to the `capabilities: [` list in the feature's `module(using backend:)`.

**Placeholders:**
- each tool's description reads `nnscaffold: describe <tool>`
- its schema starts empty
- its backend method calls `fatalError("nnscaffold: implement <Backend>.<method>")`

**Annotations:** read tools are marked read-only and idempotent. Write tools are marked destructive and not idempotent, and the report says to review each one.

**Prints:** the search that lists the placeholders.

| Question | Pass |
| --- | --- |
| Which server | `--server <folder>` |
| Feature | `--feature <Feature>`, matched exactly |
| Kind | `--kind read` or `--kind write` |
| Noun | the first argument: a capital letter, then letters and digits |
| Tool names | `--tool <tool_name>` once per tool, lowercase snake_case |

Stops when:
- no server is found, `--server` matches none, or the server has no features
- the server's `Package.swift` requires MCPServerKit below 1.0.0. A local path, branch, revision, or version range isn't checked
- the feature doesn't exist, or its Feature file has no `module(using backend: <Type>)` or no `capabilities: [` inside it
- the noun is invalid
- the capability folder `<Noun><Kind>` already exists, in any case
- no tool names are given, or one isn't snake_case, is repeated, or is already used in the server

## Registering a server with Claude Code

`nnscaffold` doesn't register the servers it creates. Do this only when the user asks. For any other client, give the executable's path and say that this skill doesn't cover it.

1. In the server's package folder, run `swift build -c release`. The executable is `.build/release/<Name>`.
2. Register it by its absolute path:

   ```
   claude mcp add -s user <Name> -- <absolute path to .build/release/<Name>>
   ```

   `-s user` makes it available in every project. Use `-s project` only when the user asks for it. Pass each value the server needs at startup as `-e KEY=value`, between `<Name>` and `--`.
3. Run `claude mcp list` and check that the server shows as connected. If it doesn't, run the executable directly: a missing value prints one line to stderr that names it.

Claude Code picks up the server in its next session.
