# cli spec files

`cli add-command --spec <file.json>` and `cli add-use-case --spec <file.json>` read a JSON file that describes the types to generate. Every section can be left out. A key nnscaffold doesn't know stops the run, and the message names the key and where it is.

Contents: Example · Top-level keys · Types and imports · Options · Requirements · Inspector, facts, findings · Models and enums · Helpers · Use cases · Brief, results, errors · Checks that stop the run · add-use-case specs

## Example

An illustrative `tag-release` command that tags the current commit with a version:

```json
{
  "imports": ["AppCoreKit"],
  "arguments": [{ "name": "version", "type": "String?", "help": "The version to tag. Prompts when omitted." }],
  "options": [{ "name": "bump", "type": "BumpKind?", "long": "bump", "help": "…" }],
  "flags": [{ "name": "dryRun", "long": "dry-run", "help": "…" }],
  "requirements": [
    { "name": "bump", "value": "BumpKind", "info": "Void", "prompter": { "name": "BumpKind", "kind": "single" } },
    {
      "name": "version",
      "value": "String",
      "info": { "name": "UnknownVersion", "fields": [{ "name": "latestTag", "type": "String?" }] },
      "prompter": { "name": "Version", "kind": "input" }
    },
    { "name": "pushAction", "value": "PushAction", "info": "Void", "optional": true, "prompter": { "name": "PushAction", "kind": "single" } }
  ],
  "enums": [{ "name": "BumpKind", "cases": ["major", "minor", "patch"] }, { "name": "PushAction", "cases": ["push", "skip"] }],
  "models": [
    { "name": "TagTarget", "fields": [{ "name": "commit", "type": "String" }, { "name": "createdAt", "type": "Date" }] },
    { "name": "PushState", "cases": ["pushed", { "name": "behind", "values": [{ "name": "count", "type": "Int" }] }] }
  ],
  "knownTypes": ["GitClient"],
  "helpers": [
    {
      "name": "VersionBump", "role": "builder", "stage": "inspection",
      "params": [{ "name": "latestTag", "type": "String?" }, { "name": "bump", "type": "BumpKind" }], "returns": "String",
      "examples": [
        { "given": { "latestTag": null, "bump": ".minor" }, "expect": "0.1.0" },
        { "given": { "latestTag": "1.2.3", "bump": ".major" }, "expect": "2.0.0" }
      ]
    },
    {
      "name": "Version", "role": "validator", "stage": "collection",
      "params": [{ "name": "version", "type": "String" }, { "name": "tagNames", "type": "[String]" }],
      "examples": [{ "given": { "version": "1.x", "tagNames": "[]" }, "throws": ".invalidVersion(version: \"1.x\")" }]
    }
  ],
  "useCases": [
    {
      "name": "TagCreator",
      "dependencies": [{ "name": "shell", "type": "any Shell", "from": "context.shell" }],
      "method": { "name": "create", "params": [{ "name": "version", "type": "String" }], "throws": true }
    }
  ],
  "brief": [{ "name": "version", "type": "String" }, { "name": "target", "type": "TagTarget" }, { "name": "pushAction", "type": "PushAction?" }],
  "results": [{ "case": "tagged", "summary": [{ "name": "version", "type": "String" }, { "name": "pushed", "type": "Bool" }] }, { "case": "dryRun" }],
  "facts": [{ "name": "tagNames", "type": "[String]" }, { "name": "workingTreeIsClean", "type": "Bool" }],
  "findings": [{ "name": "headCommit", "type": "String" }, { "name": "dryRun", "type": "Bool" }],
  "errors": [
    { "name": "notAGitRepository", "message": "Run this inside a git repository." },
    { "name": "invalidVersion", "values": [{ "name": "version", "type": "String" }], "message": "'{version}' isn't a version. Use major.minor.patch, such as 1.4.0." }
  ]
}
```

## Top-level keys

| Key | Shape | Generates |
| --- | --- | --- |
| `imports` | `[String]` | imports for the generated files |
| `arguments` | `[{ name, type, help }]` | `@Argument` properties in `<Feature>Options` |
| `options` | `[{ name, type, long?, help }]` | `@Option` properties |
| `flags` | `[{ name, long?, help }]` | `@Flag` properties |
| `optionGroups` | `[{ name, type, input }]` | `@OptionGroup` properties for shared option groups |
| `requirements` | `[{ name, value, info, prompter?, optional? }]` | `<Feature>Requirements`, the collector's `Answers` and `.ask` calls, and prompters |
| `enums` | `[{ name, cases }]` | `String, CaseIterable` enums in `Models/` |
| `models` | `[{ name, fields }]` or `[{ name, cases }]` | structs and enums in `Models/` |
| `knownTypes` | `[String]` | nothing: types from other packages that the type check should accept |
| `helpers` | `[{ name, role, stage, params?, returns?, throws?, examples? }]` | interpreter helpers with their tests |
| `useCases` | `[{ name, dependencies, method }]` | use cases with their tests, wired into the performer |
| `brief` | `[{ name, type }]` | the performer's nested `Brief` struct |
| `results` | `[{ case, summary? }]` | the performer's `Results` enum and the formatter's `switch` |
| `facts` | `[{ name, type }]` | the inspector's `Facts` |
| `findings` | `[{ name, type }]` | `<Feature>Findings` |
| `errors` | `[{ name, values?, message? }]` | the cases of `<Feature>Error` |
| `inspector` | `{ dependencies: [{ name, type, from }] }` | the inspector's stored properties, `init`, and construction |
| `testValues` | `{ "<field>": "<Swift expression>" }` | values the generated tests use for fields with no empty value |

`add-use-case` accepts only `useCases`, `imports`, and `knownTypes`.

## Types and imports

- **Types:** write them as in Swift. An optional property's `?` is part of its type, and a flag's Input field is `Bool`.
- **Test values:** every Input field and fact needs a value for the generated tests. Optional types, `String`, `Bool`, `Int`, `Date`, and arrays get an empty one. Any other type needs an entry in `testValues`. The value is the field's default in its test factory helper, and a finding with an empty value gets one too.
- **`testValues`** maps an Input field or fact name to the Swift expression the tests use, such as `{ "tool": "makeToolFacts()", "scaffold": "makeScaffoldInput(previewRequested: false)" }`. The expression is written as given, so a factory it calls must exist in `Tests/<tool>Tests/Shared/`. A key that names no Input field or fact stops the run.
- **`imports`** names the modules the field types come from, including the module of a factory type a dependency uses (the tool's file kit for `FileSystem`). Which files import what:
  - A file imports `Foundation` when its own fields use `Date`, `URL`, `UUID`, or `Data`, and the command file does when a dependency's `from` builds one (`Date()`).
  - The command file imports every module in `imports` when `makeWorkflow()` builds at least one inspector or use-case dependency from a `from`.
  - A helper file never imports `NnArgumentParser`. It gets the spec's imports only when its parameters or return type name a type that isn't a Swift or Foundation built-in or generated by the spec. Its tests get them in that case too, when it has examples.

## Options

- **`long`** is the flag's name. Leaving it out uses the property name in kebab-case.
- **Enums as option types:** an enum used as an argument or option type also conforms to `ExpressibleByArgument`.
- **`optionGroups`:** `{ "name": "scaffold", "type": "ScaffoldOptions", "input": "ScaffoldInput" }` adds:
  - `@OptionGroup var scaffold: ScaffoldOptions`
  - an Input field `scaffold: ScaffoldInput`
  - `scaffold: scaffold.makeInput()` in `makeInput()`

## Requirements

- **Order:** requirements are asked in the order listed.
- **`value`:** the type of the answer.
- **`info`:** what the next stage gets when the value is unknown. It is either an existing type written as in Swift (`Void`, `[String]`), or `{ "name", "fields" }`. An object is written as a struct nested in `<Feature>Requirements`, and every other file names it `<Feature>Requirements.<Name>`.
- **`prompter`** can take one of two shapes, or be left out:
  - **New:** `{ "name", "kind" }` creates a new prompter of that kind (`input`, `single`, or `multi`), with its tests. Its options are filled in when the value type is one of the spec's enums.
  - **Existing:** `{ "existing": "<Type>", "method": "<method>" }` uses a prompter the tool already has. The collector gets its property, built with `.init(picker: picker)`, and asks with `requirements.<name>.ask(<name>Prompter.<method>)`. No prompter file is created.
  - **Left out:** the requirement gets a placeholder ask.
- **The prompter's `flagHint`** names the option or flag with the requirement's name, or the argument as `<name>`. When the input has a different name, set `"flag"` on the prompter to the hint, such as `"<version>"` or `"--executable"`.
- **`"optional": true`** makes it `NnRequirement<…>?`. The collector asks with `requirements.<name>?.ask(...)`, and the test factory takes it as optional.

## Inspector, facts, findings

- **`facts`** fill the inspector's `Facts` and the facts test factory, which takes every fact with its test value as the default. They get `public` fields and a `public init` when the inspector lives in a Kit. With `--inspector`, which generates no inspector, they're ignored.
- **`inspector.dependencies`** take the same `{ name, type, from }` shape as a use case's dependencies. Each one becomes:
  - a stored property and `init` parameter
  - a construction in `makeWorkflow()` from its `from` expression
  - a parameter of the inspector test's `makeSUT`

  A spec with inspector dependencies puts the inspector in the feature folder, so `--inspector` or a Kit `--inspector-location` stops the run.
- **`findings`** fill `<Feature>Findings`.

## Models and enums

- **`enums`** become `String, CaseIterable` files in `Models/`.
- **`models`:** each is written to `Models/<Name>.swift`.
  - A model with `fields` becomes a `Sendable, Equatable` struct.
  - One with `cases` becomes a `Sendable, Equatable` enum. Each case is a name or `{ "name", "values" }` with associated values.

## Helpers

Each helper is written with its tests to `Interpreters/<Stage>/`, exactly as `cli add-helper` writes it:
- `name` without the role suffix
- `role` and `stage`
- `params` as `[{ name, type }]`
- `returns` and `throws`

Use this instead of running `add-helper` for each one.

`examples` become the helper's tests:
- **`given`:** one value for every parameter (`value` when the helper has no `params`).
- **One outcome per example:** either `expect` (the return value) or `throws` (the `<Feature>Error` thrown, which needs `"throws": true` or the validator role).
- **How values are written into the test:**
  - For a `String` or `String?` type, a JSON string is the text itself: `"main"` becomes `"main"`, quoted and escaped.
  - For any other type, a JSON string is Swift source written as given: `".behind"`, `"[]"`, `".invalidVersion(version: \"1.x\")"`.
  - Numbers and booleans are written as they are, and `null` becomes `nil`.
- **Test shape:**
  - The `expect` examples become one `@Test(arguments:)` and the `throws` examples another.
  - Each starts with `.disabled("nnscaffold: implement <Helper>.<method>, then remove this trait")`, so the stub's `fatalError` can't crash the run. Remove the trait once the body is written.
  - A helper with examples can't have a parameter named `expected`.
  - A helper without examples gets a `makeSUT`-only test file.

## Use cases

- **`name`** is the full type name, such as `TagCreator`. One ending in `UseCase` or using a catch-all word stops the run.
- **Performer property:** the performer holds the use case as the type name with its whole leading acronym lowercased: `TagCreator` gives `tagCreator`, and `URLFetcher` gives `urlFetcher`.
- **`dependencies`:** `[{ name, type, from }]`. Each becomes a stored property and `init` parameter, and `from` is the expression `makeWorkflow()` passes for it (`context.shell`, or something built in `makeWorkflow()`).
- **`method`:** `{ name, params, returns?, throws?, async? }`. Its body is a stub to fill in.
- **Wiring:**
  - The performer gets a property and `init` parameter for every use case.
  - `makeWorkflow()` builds each one.
  - The performer test's `makeSUT` takes them.
- **Shared dependencies:**
  - When the same `from` appears in several inspector or use-case dependencies that all have the same `name`, `makeWorkflow()` builds it once as `let <name> = <from>` and passes `<name>` to each.
  - A `from` that only reads a value (`context.shell`, `options.spec`) is passed as it is.
  - Dependencies with different names are each built from their own `from`.

## Brief, results, errors

- **`brief`** fills the performer's nested `Brief` struct. A passthrough command has no `brief`.
- **`results`:** one `Results` case per entry, named by `case`.
  - **With a `summary`:** `"case": "tagged"` becomes `case tagged(TaggedSummary)` plus a nested `struct TaggedSummary`. A case without a summary is a plain case.
  - **The formatter** gets a `switch` with a stub in each arm.
  - **The workflow tests' mock performer** returns a case without a summary, or one whose summary fields all have empty values. When no case qualifies, the run stops.
- **`errors`** become `<Feature>Error` cases.
  - A `message` is the case's `errorDescription`, with `{name}` for each value it shows. Every placeholder must name one of the case's `values`.
  - A case without a `message` keeps a placeholder.

## Checks that stop the run

- **Unknown key:** a key nnscaffold doesn't know, at any level.
- **Unknown type:** a type that isn't one of these:
  - a Swift or Foundation built-in
  - a factory product (`Shell`, `FileSystem`, `Directory`, `CommandLinePicker`, `ProgressDisplay`)
  - one of the spec's enums or models, or a nested Info type
  - one of the feature's generated types
  - a type declared in the tool's target or its Core package
  - a type listed in `knownTypes`

  List types from other packages (`GitClient`) in `knownTypes`.
- **Missing imports:** a factory product named while `imports` is empty. Add the tool's ShellKit for `Shell`, its FileKit for `FileSystem` or `Directory`, `SwiftPickerKit` for `CommandLinePicker`, and `ConsoleProgressKit` for `ProgressDisplay`.
- **Bad type name:** a use case, helper, model, or enum named with a catch-all word such as Manager or Helper.
- **Spec contradicts a flag:**
  - Requirements or a `brief` make the command collecting, so `--passthrough` stops the run.
  - Arguments, options, or flags make it take options, so `--no-options` stops the run.

## add-use-case specs

An `add-use-case` spec holds a `useCases` list in the shape above, and may also hold `imports` and `knownTypes`. Any other section stops the run. One file can list several use cases for the same command. Every use case is checked before anything is written. How they're wired into the performer is under **add-use-case** in [cli.md](cli.md).

```json
{
  "imports": ["AppShellKit"],
  "useCases": [
    {
      "name": "TagPusher",
      "dependencies": [{ "name": "shell", "type": "any Shell", "from": "context.shell" }],
      "method": { "name": "push", "params": [{ "name": "version", "type": "String" }], "throws": true }
    }
  ]
}
```
