---
name: nn-scaffold
description: Reference for running the nnscaffold CLI, covering each command's arguments and flags, the --spec JSON formats, where to run it, and what it writes and prints. Use when running, choosing, or troubleshooting an nnscaffold command, or writing its spec file.
---

# nn-scaffold

How to run `nnscaffold`, the command-line tool that generates Swift packages, command-line tools, MCP servers, app project layouts for an Xcode project, starter Firestore rules, and starter Cloud Functions, and installs the Claude Code skills a project is missing. This skill covers what each command accepts, what it does, and when it stops. It does not cover how to design the code it generates.

## Before running anything

- **Install:** `brew install nikolainobadi/nn/nnscaffold`. If `nnscaffold` isn't on the path, stop and tell the user to install it. Don't install it yourself, and never write the files a command would generate by hand.
- **Version:** `nnscaffold --version`. This skill is released with nnscaffold, so its plugin's version is the nnscaffold version it describes. `nnscaffold <command> --help` is the final word on a command's flags.
- **Where to run it:** every command reads the folder it runs in. Most need the folder that holds the `.xcodeproj`, and package and tool commands look in the folders directly below it, not in the current folder. `skills sync` looks in the current folder too. Each command's section in the references says which.

## Shared flags

| Flag | Effect |
| --- | --- |
| `--non-interactive` | Never prompt. A required value that wasn't passed stops the command with an error naming the flag to pass. |
| `--yes` | Treats confirmation prompts as approved. It doesn't stop other prompts, and it doesn't skip the architecture check below. |
| `--preview` | Shows the files and edits the command would make, or the skills `skills sync` would install, and changes nothing. Every command except `cli status` takes it. |
| `--header` / `--no-header` | `--header` adds a header comment (file name, module, author, date) to each new file. The command stops if git has no `user.name`. Off by default. Every command except `cli status`, `test-plan`, `skills sync`, and the `firebase` commands (`add-rules`, `add-functions`, `add-callable`) takes it. |
| `--only tests` / `--only production` | Writes only the tests or only the production code. Run `tests` first, then `production`. Only `cli add-command`, `add-helper`, `add-prompter`, and `add-use-case` take it: see **Tests and production in separate runs** in [references/cli.md](references/cli.md). |

Without a terminal (an agent's shell, a script), a question left unanswered stops the command, so pass every value a command would ask for. Each command's "Skipping the questions" table lists the flag for each question. Add `--non-interactive` to make that explicit.

Pass `--header` when the project's existing Swift files start with a header comment, and leave it off otherwise.

## The architecture check

`cli add-command`, `add-group`, `add-prompter`, `add-helper`, and `add-use-case` first read the tool's `<tool>/.nn-cli-architecture` marker. When the marker is missing, isn't a version, is newer than nnscaffold, or isn't newer than the last version that needs a catch-up, they ask whether to continue. Without a terminal, they stop and name `--ignore-architecture`. `cli status` prints the same comparison. Pass `--ignore-architecture` only when the user says to continue without catching up. `--preview` skips the check.

## After a command runs

- **Placeholders:** generated code holds stubs such as `fatalError("nnscaffold: implement …")` and descriptions such as `nnscaffold: describe <tool>`. The report prints a search that lists them, and the work isn't done while any remain.
- **Tests to write:** commands that generate tests list the test files still to write under `Tests to write:`.
- **Failures:** a command that stops changes nothing. Report its message, fix what it names, and run it again. Don't create or repair its files by hand to get past it.
- **Skill installs:** `cli init`, `cli add-update-prompt`, `mcp init`, `ios init`, `macos init`, `app ui`, `app testing`, and `skills sync` install Claude Code plugins with `claude plugin install`. A failed install doesn't fail the command, and the report gives the command to install it by hand.

## Commands

Read the reference for a command group completely before running any command in it, or before writing a spec. If a reference can't be read, say so and fall back on `nnscaffold <command> --help`.

| Group | Commands | Reference |
| --- | --- | --- |
| `cli`: Swift command-line tools | `init`, `add-command`, `add-kit`, `add-group`, `add-prompter`, `add-helper`, `add-use-case`, `add-flow-tests`, `add-architecture-tests`, `add-update-prompt`, `status` | [references/cli.md](references/cli.md) |
| `--spec` files for `cli add-command` and `cli add-use-case` | | [references/cli-spec.md](references/cli-spec.md) |
| `mcp`: Swift MCP servers, and registering one with Claude Code | `init`, `add-feature`, `add-capability` | [references/mcp.md](references/mcp.md) |
| Packages, test plans, and apps | `package init`, `package add-target`, `test-plan`, `ios init`, `macos init`, `app ui`, `app testing` | [references/apps-and-packages.md](references/apps-and-packages.md) |
| `firebase`: Firestore rules, Cloud Functions, emulator config, and their tests | `add-rules`, `add-functions`, `add-callable` | [references/firebase.md](references/firebase.md) |
| `skills`: installing the Claude Code skills an existing project is missing | `sync` | [references/skills.md](references/skills.md) |

Read `cli-spec.md` completely before writing or changing a spec file, even when `cli.md` is already loaded.

Paths in this skill resolve from the directory containing this file.
