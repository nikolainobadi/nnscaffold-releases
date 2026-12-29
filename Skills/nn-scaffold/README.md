# nn-scaffold

A Claude Code skill that teaches an agent how to run [nnscaffold](https://github.com/nikolainobadi/nnscaffold-releases), the tool that generates Swift packages, command-line tools, MCP servers, app project layouts for an Xcode project, starter Firestore rules, and starter Cloud Functions, and installs the Claude Code skills a project is missing. It covers each command's arguments and flags, the `--spec` JSON formats, which folder to run each command from, what each command writes and prints, and when it stops. It doesn't cover how to design the code nnscaffold generates.

## Contents

- [Installation](#installation)
- [Invoking it](#invoking-it)
- [Files](#files)
- [Requirements](#requirements)
- [Maintenance](#maintenance)

## Installation

The skill ships as a plugin in the `nn-skills-marketplace` marketplace:

```bash
claude plugin marketplace add nikolainobadi/nn-skills-marketplace
claude plugin install nn-scaffold@nn-skills-marketplace --scope project
```

## Invoking it

The skill activates on its own for requests that run or ask about an nnscaffold command. Examples:

- "Add a `Manifest` Kit to the Core package with nnscaffold" → reads `references/cli.md` and runs `nnscaffold cli add-kit Manifest` with every flag passed.
- "Write the spec for this new command" → reads `references/cli-spec.md` and writes the JSON file for `cli add-command --spec`.
- "Set this new iOS project up with nnscaffold" → reads `references/apps-and-packages.md` and runs `nnscaffold ios init`.
- "Make sure this older project has all the skills it should" → reads `references/skills.md` and runs `nnscaffold skills sync --preview` before installing anything.

## Files

| File | Role |
| --- | --- |
| `skills/nn-scaffold/SKILL.md` | Installing nnscaffold, the flags every command shares, the architecture check, what to do after a run, and which reference to read for each command group |
| `skills/nn-scaffold/references/cli.md` | The `cli` commands for Swift command-line tools |
| `skills/nn-scaffold/references/cli-spec.md` | The `--spec` JSON format for `cli add-command` and `cli add-use-case` |
| `skills/nn-scaffold/references/mcp.md` | The `mcp` commands for Swift MCP servers, and registering a server with Claude Code |
| `skills/nn-scaffold/references/apps-and-packages.md` | `package`, `test-plan`, `ios`, `macos`, and `app` |
| `skills/nn-scaffold/references/firebase.md` | The `firebase` commands for Firestore rules, Cloud Functions, emulator config, and their tests |
| `skills/nn-scaffold/references/skills.md` | `skills sync`, which installs the Claude Code skills an existing project is missing |

## Requirements

- **nnscaffold:** install with `brew install nikolainobadi/nn/nnscaffold`. The skill tells the agent to stop when it's missing rather than write generated files by hand.
- **Skill installs:** several commands install Claude Code plugins with `claude plugin install`. They need the `claude` command on the path.

## Maintenance

The source lives at `nnscaffold/Skills/nn-scaffold/` in the CodeScaffold repository. The source for each command's behavior is the command's flow file in `nnscaffold/Flows/` and its `Options` type in `nnscaffold/Sources/`. A change to a command's flags, spec format, or generated output updates this skill in the same change. Don't change the version in `plugin.json` by hand: each nnscaffold release sets it.
