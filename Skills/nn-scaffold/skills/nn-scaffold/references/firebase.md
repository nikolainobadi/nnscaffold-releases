# firebase commands

Commands for the backend side of a Firebase project. They work on any Firebase project, not only Apple apps, and never deploy anything.

Contents: add-rules, add-functions, add-callable

## add-rules

```
nnscaffold firebase add-rules [--test-folder <name>] [--project-id <id>] [--skip-install] [--preview]
```

Adds Firestore rules that deny everything, the emulator config, and starter rules tests, filling in only what's missing. It doesn't write access rules: the `nn-firestore-rules` skill covers designing, writing, and testing those.

Run it from the top of the project, the folder that holds `firebase.json`, the `.xcodeproj`, or `.git`. It takes no `--header`, because it writes no Swift files.

| Flag | Meaning |
| --- | --- |
| `--test-folder` | the folder for the rules tests, directly below the current folder. Without it, `test` is used when nothing has that name or the folder is empty |
| `--project-id` | the Firebase project ID to save as the default in a new `.firebaserc`. Without it, no `.firebaserc` is written |
| `--skip-install` | don't run `npm install` in the new test folder |

**Creates**, when missing:
- the rules file, at the path `firebase.json` names, or `firestore.rules`. It holds the helpers `isSignedIn`, `isUser`, `changedKeys`, and `dateUnchanged`, and allows nothing
- `firebase.json`, with the rules path and a Firestore emulator on port 8080
- `<test folder>/package.json` and `<test folder>/test.js`, only when no folder directly below has a `package.json` that lists `@firebase/rules-unit-testing`. The tests check that paths no rule mentions are denied
- `.gitignore`, and `.firebaserc` with `--project-id`

**Edits:**
- `firebase.json`: adds the Firestore rules path and the Firestore emulator when they're missing, and leaves everything else as it was
- `.gitignore`: adds `node_modules/` and `*-debug.log` when they aren't ignored

An existing rules file or rules test folder is never changed, so an older rules file may lack some of the helpers.

**Installs:** runs `npm install` in the new test folder, unless npm is missing or `--skip-install` is passed. If the install fails, the new files stay, the command still succeeds, and the report gives the command to run again.

**Prints:** the files created, the lines added to existing files, how the install went, and the next steps, including the command that runs the tests. When nothing is missing from the project, it says so. It also lists any tool the tests need that's missing, with how to install it: Node.js 24.12 or later, npm, Java, and the Firebase CLI. A missing tool doesn't stop the command.

| Question | Pass |
| --- | --- |
| Test folder name, when `test` is already used and the project has no rules tests | `--test-folder <name>`: letters, digits, hyphens, and underscores, not starting with a hyphen. Needed with `--preview` too |

Stops when:
- the current folder has no `firebase.json`, `.xcodeproj`, or `.git`
- `firebase.json` can't be read, or the missing entries can't be added to it safely
- `firebase.json` lists more than one Firestore database (set those up by hand)
- `firebase.json` keeps its rules outside the current folder
- `--test-folder` names a different folder than the rules tests the project already has
- the test folder's name is invalid, or a file or a folder that isn't empty already has it, in any case
- `--project-id` isn't a valid Firebase project ID, or `.firebaserc` exists without that ID as its default project

## add-functions

```
nnscaffold firebase add-functions [--skip-install] [--preview]
```

Adds a TypeScript Cloud Functions project, with tests that run on the emulators, to a Firebase project that has no functions. The new project deploys nothing until a function is added with `add-callable` or by hand. It doesn't write Firestore rules or `.firebaserc`: `add-rules` does, and the two commands can run in either order.

Run it from the top of the project, the folder that holds `firebase.json`, the `.xcodeproj`, or `.git`. It takes no `--header`, because it writes no Swift files, and it asks nothing.

| Flag | Meaning |
| --- | --- |
| `--skip-install` | don't run `npm install` in the new `functions` folder |

**Creates:**
- `functions/package.json`, for Node 24, with the scripts `build`, `test`, and `test:rules`
- `functions/tsconfig.json` for the code that is deployed, and `functions/tsconfig.test.json`, which also builds the tests
- `functions/.gitignore`, which covers the packages, both build folders, and the emulator logs. The project's own `.gitignore` isn't touched
- `functions/src/index.ts`, which starts the Admin SDK and limits each function to 10 instances. It exports nothing yet
- `functions/test/emulatorCheck.ts`, which stops the tests unless they run on the emulators with a `demo-` project
- `functions/test/support.ts`, with the test helpers `call`, `assertRefused`, `uniqueId`, `seed`, `read`, and `clearEmulators`
- `functions/test/index.test.ts`, which checks that the Admin SDK starts once and that every exported function has an instance limit
- `firebase.json`, when it's missing, with the two entries below

**Edits** `firebase.json`, leaving everything else as it was:
- adds the `functions` entry, which builds the code before a deploy and keeps the source and tests out of the upload
- adds the Auth emulator on port 9099 and the Firestore emulator on port 8080, when they're missing

**Installs:** runs `npm install` in `functions`, unless `--skip-install` is passed. If the install fails, including when npm is missing, the new files stay, the command still succeeds, and the report gives the command to run again.

**Prints:** the files created, the lines added to `firebase.json`, how the install went, and the next steps, including the command that runs the tests. It doesn't check for the tools the tests need: Node.js, npm, Java, and the Firebase CLI.

Stops when:
- the current folder has no `firebase.json`, `.xcodeproj`, or `.git`
- `firebase.json` can't be read, or the entries can't be added to it safely. For the second, add only the emulators by hand, because a `functions` entry would stop the next run
- a file, or a folder that isn't empty, is already named `functions`, in any letter case. For a JavaScript project, the `nn-cloud-functions` skill covers moving it to TypeScript
- `firebase.json` already has a `functions` entry

## add-callable

```
nnscaffold firebase add-callable <name> --feature <feature> [--preview]
```

Adds a callable Cloud Function, its test, and its export. The function checks that the caller is signed in and that the data has fields, then refuses every call with `permission-denied` until it's written. The `nn-cloud-functions` skill covers designing, writing, and testing it.

Run it from the top of the project, the folder that holds `functions`. It works in any project with a `functions/src/index.ts`, not only one that `add-functions` made. It takes no `--header`, because it writes no Swift files, and it asks nothing: a missing name or `--feature` stops it.

| Argument or flag | Meaning |
| --- | --- |
| `<name>` | the function's name, which the app calls it by, such as `transferOwnership` |
| `--feature` | the folder for the function, below `functions/src`, such as `groups`. It's created when it's missing |

Both are lowerCamelCase: a lowercase letter, then letters and digits, up to 63 characters in all.

**Creates:**
- `functions/src/<feature>/<name>.ts` and `functions/test/<feature>/<name>.test.ts`. The test passes as it is, and its last case, `refuses every call until it's written`, is there to be replaced
- whichever of these are missing from `functions/src/shared/`: `callerIdentity.ts`, `callableInput.ts`, `refusal.ts`, and `callableErrors.ts`
- `functions/test/support.ts`, when it's missing

An existing shared file or `support.ts` is never changed, so an older one may lack a function the new files import.

**Edits** `functions/src/index.ts`: adds the export at the end, because exports have to come after `setGlobalOptions`.

**Prints:** the files created, the export added, and the next steps, including the command that runs the tests.

Stops when:
- the current folder has no `functions/src/index.ts`
- the name or the feature isn't in the form above, or the feature is `shared`
- `functions/src/index.ts` already exports that name, or it uses `export *` and any file below `functions/src` exports the name
- `functions/test/support.ts` exists without `call`, `assertRefused`, or `uniqueId`, or its `call` or `assertRefused` takes different arguments. The message names the helpers to rename and to copy
- the function's file or its test already exists
