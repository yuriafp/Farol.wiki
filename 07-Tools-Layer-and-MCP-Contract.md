# Layer: Farol.Tools & MCP Contract

`Farol.Tools` serves as the Model Context Protocol (MCP) interface layer. It defines and registers Farol's 30 MCP tools, 7 MCP prompts and 3 skill resources, runs five tools as MCP tasks, validates inputs, manages token budgets, and formats responses into dense, LLM-optimized compact text.

---

## 1. Protocol Conventions & Metadata

- **Naming**: All tool names begin with the prefix `dotnet_` (e.g. `dotnet_check`, `dotnet_find_references`).
- **Language**: Tool names, parameter descriptions, error messages, and responses are in English.
- **Header Mirroring**: Every tool accepts an optional `workspace` parameter that is mirrored into the `Mcp-Param-Workspace` header. When a root holds no single solution and the call names a file (`path`, `edited`, or a `path:line` symbol) but no `workspace`, the workspace is the one in use that holds the file, else the solution nearest above it (AC-44).
- **Path Standards**: Paths in arguments and responses are relative to the root Farol runs in and use forward slashes (`/`). An argument may also be relative to the workspace's folder (AC-42); a response path outside the root, under `Farol:TrustedPaths`, is written in full.
- **Tool Annotations**:
  - `readOnlyHint: true`: Tools that do not modify files or execute arbitrary code.
  - `destructiveHint: true`: `dotnet_code_actions`, `dotnet_migration_plan`, `dotnet_convert_project` and `dotnet_upgrade_package` are annotated destructive because they can write (`apply=true`, `write=true`); a preview writes nothing. The refactoring tools, `dotnet_appsettings` and `dotnet_replace_api` write only with `apply=true` and are neither read-only nor destructive.
- **Structured Output**: Every tool declares an `outputSchema` and returns `structuredContent` built from the same results as its text. Schemas are part of the `mcp-surface.json` snapshot: adding a field is compatible, removing or renaming one needs a new major version.
  - `openWorldHint: true`: Tools that reach the package feeds (`packages`, `package_api`, `upgrade_package`, and `convert_project`, which restores).
  - `dotnet_build` and `dotnet_test` are neither read-only nor destructive: they run the build and tests, and are refused under `--read-only`.

---

## 2. Infrastructure Components

- **`ArgumentCheck`**: Wraps every tool and checks the arguments against its input schema before the SDK binds them. A missing required argument, or one the SDK cannot bind (an object where a string goes), is an `invalid_argument` error that names it. A number written as a string, and null for an optional argument, pass, as the SDK binds them.
- **`ToolGuard`**: Runs every tool body and turns a `FarolException` into an MCP error whose text is the message plus the hint, so the agent reads what to do next.
- **`ToolParameters`**: The parameter conventions shared by every tool (`workspace`, `maxTokens`, `offset`) and the `Mcp-Param-Workspace` header name.
- **`ToolProgress`**: Turns engine progress messages into MCP progress notifications (for example during long workspace loads).

---

## 3. Comprehensive Tool Reference

Every tool also takes `workspace`; tools that return lists take `maxTokens` (default 1,500, up to 8,000), and the longest lists take `offset` for paging.

### Workspace Toolset

#### `dotnet_workspace`
Reports the status of the loaded solution, lists projects that failed to load, identifies the toolchain in use, and indicates whether the background warmup is complete.
- **Inputs**:
  - `action` (*string*, optional): `status` (default: report without waiting, starting a background load if needed), `load` (wait until loaded), `reload` (discard and load again).
  - `workspace` (*string*, optional): Path to solution or project file.
  - `offset` (*int*, optional, 0.6.0): For the rest of the load issues.
- **Output**: While a load runs, the status says that the other `dotnet_*` tools wait for it, how long the load has run, and how long the last load of that workspace in this server took (AC-45). Load issues include analyzers that could not be copied, taken from another SDK, or built for a newer compiler (AC-46, AC-47). Issues that do not fit are grouped by message, with counts and example projects.
- **Annotations**: `readOnlyHint: true`

#### `dotnet_overview`
Provides a high-level map of an unfamiliar solution in a single call.
- **Inputs**:
  - `workspace` (*string*, optional): Target workspace path.
  - `maxTokens` (*int*, optional): Maximum token budget (default: 1500).
- **Output**: Total project count, languages (C#, VB), formats (SDK-style vs classic), target frameworks, app models (WebForms, MVC, WCF, WPF, WinForms), package management (CPM, packages.config), and the recommended working build command.
- **Annotations**: `readOnlyHint: true`

---

### Navigation Toolset

#### `dotnet_find_symbols`
Finds symbol declarations across the solution using fast parallel matching.
- **Inputs**:
  - `query` (*string*, required): Exact name, prefix, substring, or camel-case humps (`OrdCalc` $\rightarrow$ `OrderCalculator`).
  - `kind` (*string*, optional): `any` (default), `type`, `class`, `interface`, `struct`, `enum`, `record`, `delegate`, `method`, `property`, `field` or `event`.
  - `project` (*string*, optional): Restrict search to a specific project.
  - `maxTokens` (*int*, optional): Token limit (default: 1500).
- **Annotations**: `readOnlyHint: true`

#### `dotnet_symbol`
Inspects a specific symbol's signature, documentation comments, and implementation source.
- **Inputs**:
  - `symbol` (*string*, required): Symbol name, dotted name, documentation comment ID, `path:line`, or `path:code` (0.6.0; every tool that takes a symbol does).
  - `include` (*string*, optional): comma-separated: `signature` (always), `docs`, `source`; default `signature,docs`.
  - `workspace` (*string*, optional): Target workspace path.
- **Output**: Full signature, XML documentation summary, originating project/package, and source from the workspace, or decompiled with `ICSharpCode.Decompiler` for an external member; an external type returns a skeleton of its member signatures. Ambiguous queries return candidate lists (`AC-9`).
- **Annotations**: `readOnlyHint: true`

#### `dotnet_find_references`
Discovers compiler-accurate references across C#, VB.NET, and markup files.
- **Inputs**:
  - `symbol` (*string*, required): Symbol to search.
  - `kinds` (*string*, optional): Filter by reference kinds (`call`, `new`, `read`, `write`, `method group`, `reference`, `markup`).
  - `maxTokens` (*int*, optional): Token limit (default: 1500).
- **Features**: Includes object instantiations (`new`), tracks references through implemented interface members or base overrides (`AC-37`), and indexes markup references (.aspx, .xaml, .svc, .asmx).
- **Annotations**: `readOnlyHint: true`

#### `dotnet_hierarchy`
Navigates type inheritance and interface implementation graphs.
- **Inputs**:
  - `symbol` (*string*, required): Target type or member.
  - `direction` (*string*, optional): `all` (default), `base`, `derived` (downwards, including implementations) or `implementations`.
- **Annotations**: `readOnlyHint: true`

#### `dotnet_call_hierarchy`
Generates a recursive tree of callers or callees.
- **Inputs**:
  - `symbol` (*string*, required): Target method or property.
  - `direction` (*string*, optional): `callers` (default) or `callees`.
  - `depth` (*int*, optional): Traversal depth (1 to 3, default: 1).
- **Output**: Formatted tree showing signatures, files, lines and up to 5 call sites (file:line) per node.
- **Annotations**: `readOnlyHint: true`

#### `dotnet_outline`
Extracts a structural outline of a file or type without function bodies.
- **Inputs**:
  - `path` (*string*, optional): File path relative to the root, as responses write paths.
  - `symbol` (*string*, optional): Qualified type name.
- **Annotations**: `readOnlyHint: true`

---

### Verify Toolset

#### `dotnet_check`
Evaluates compiler diagnostics introduced by agent edits, suppressing pre-existing legacy warnings.
- **Inputs**:
  - `scope` (*string*, optional): `changed` (default), `file`, `project`, `solution`.
  - `path` (*string*, optional): Source file for `scope=file`.
  - `project` (*string*, optional): Project name for `scope=project`.
  - `includeExisting` (*bool*, optional): If true, lists pre-existing baseline diagnostics.
  - `format` (*string*, optional): `text` (default), or `hook`: the JSON a Claude Code `PostToolUse` hook returns: the new errors as a blocking reason, new warnings as added context, `{}` when the edits are clean, a note while the workspace loads.
  - `edited` (*string*, optional): For editor hooks: the file just edited, read before checking so the answer never lags the edit.
  - `analyzers` (*bool*, optional): Also run the projects' analyzers (CA/IDE rules, NuGet analyzers) on the edited files (the file or the project's files with `scope=file|project`), as the build reports them. Default: `Farol:CheckAnalyzers`.
- **Output**: Newly introduced compiler errors and warnings with `file:line` locations and descriptions. For a file that changed while the workspace loaded, all of its errors and warnings are listed as new, with a line saying so (AC-48).
- **Annotations**: `readOnlyHint: true`

#### `dotnet_code_actions`
Surfaces Visual Studio lightbulb quick-fixes and refactorings.
- **Inputs**:
  - `path` (*string*, required): File path relative to the root, as responses write paths.
  - `text` (*string*, optional, 0.6.0): The code as the file writes it, instead of `line` and `column`; `startLine` picks one of several matches.
  - `line` (*int*): 1-indexed line number; required without `text`.
  - `column` (*int*, optional): 1-indexed column number.
  - `diagnosticId` (*string*, optional): Specific compiler error ID (e.g. `CS0246`).
  - `action` (*string*, optional): Action number or title to preview or apply.
  - `apply` (*bool*, optional): If true, writes changes atomically and runs an immediate check.
- **Annotations**: `destructiveHint: true` (it can write with `apply=true`; a preview writes nothing)

---

### Refactoring Toolset

Each tool previews a unified diff and writes nothing; `apply=true` writes it atomically (refused under `--read-only`, and with `conflict` when a file changed since the preview) and returns a fresh `dotnet_check`. Since 0.6.0 a preview that does not fit opens with the files it changes and their changed lines, then pages through the diff by whole files with `offset`; `apply=true` writes all of it either way. Code a source generator writes is left to the generator, which writes it again. Details in [Phase 2](11-Phase-2-Refactorings-Analyzers-Loaders-and-Index).

#### `dotnet_rename`
- **Inputs**: `symbol`, `newName`, `renameFile` (*bool*, optional), `apply`.
- **Effect**: Renames a type, member, parameter or local in every C# and VB file and in WebForms and XAML markup, with the file named after a type. Refuses a name that clashes or would rebind a reference.

#### `dotnet_change_signature`
- **Inputs**: `symbol`, `parameters` (the new list: existing parameters by name in their new order, new ones with a type and the value callers pass; a parameter left out is removed; since 0.6.0 a new one can carry a `doc` for its `<param>`), `apply`.
- **Effect**: Updates the declaration, overrides, implementations and every call site in C# and VB.

#### `dotnet_move_type`
- **Inputs**: `symbol`, `toNamespace` and/or `toFile`, `apply`.
- **Effect**: Moves a top-level type, adding the `using`/`Imports` its users need and updating classic project files.

#### `dotnet_extract_method`
- **Inputs**: `path`, `startLine`, `endLine`, `name`, `apply`.
- **Effect**: An expression or whole statements into a new method, through Roslyn's extract method, in C# and VB. Since 0.5.0 the code is given as `text`, found with flexible whitespace (a line range of whole statements still works); a text that occurs more than once is refused with its lines, and `startLine` picks one.

#### `dotnet_inline_method` (0.7.0)
- **Inputs**: `symbol`, `callSite` (*string*, optional: the one call to inline), `apply`.
- **Effect**: Replaces every call of a method with its body and removes it, or replaces one call, in C# and VB. The body is one expression or statement, and the calls are in the method's own type. A call Farol can tell would do something else is refused; one it cannot be sure of gets a note.

#### `dotnet_introduce` (0.7.0)
- **Inputs**: `kind` (`variable` | `parameter`), `path`, `text` (the expression), `name`, `startLine` (picks one of several matches), `allOccurrences`, `overload`, `apply`.
- **Effect**: Puts an expression in a local variable, or makes it a parameter every caller passes; `overload=true` keeps the old signature as an overload.

#### `dotnet_extract_interface` (0.7.0)
- **Inputs**: `type`, `name`, `members` (*string*, optional; default: every public instance member), `apply`.
- **Effect**: Writes the interface to a new file next to the type and implements it, in C# and VB.

#### `dotnet_pull_members_up` (0.7.0)
- **Inputs**: `members`, `to` (a base class or interface the type has) or `newBaseClass`, `abstract`, `apply`.
- **Effect**: Moves C# members to a base class, or declares them in an interface; `abstract=true` leaves the code in the type. Refused when a type below the base would not compile or code would bind to other members.

#### `dotnet_convert_project`
- **Inputs**: `project`, `kind` (`sdk_style` | `package_reference` | since 0.7.0 `target`), `targetFramework` (with `kind=target`, for example `net48;net10.0`; default: the migration plan's), `apply`.
- **Effect**: `target` sets an SDK-style project's target frameworks and lists the new errors by framework. The other kinds change the project file's format, not what it builds; with `apply=true` it restores, reloads and compares files, references, packages and errors before and after.
- **Annotations**: `destructiveHint: true`

### Build & Test Toolset

#### `dotnet_build`
Builds the workspace or project using the correct toolchain (`dotnet build` or Visual Studio `MSBuild.exe`).
- **Inputs**:
  - `project` (*string*, optional): Project name, as `dotnet_overview` lists it.
  - `configuration` (*string*, optional): Build configuration (default: `Debug`).
- **Output**: Status, exit code, elapsed duration, toolchain used, and deduplicated compiler errors/warnings extracted from the binary log.
- **Annotations**: Blocked under `--read-only`.

#### `dotnet_test`
Executes unit tests and reports failures concisely.
- **Inputs**:
  - `project` (*string*, optional): Test project name; default: every test project.
  - `filter` (*string*, optional): Only tests whose fully qualified name contains this text.
  - `affectedBy` (*string*, optional): Set to `changes` or a symbol name to run only impacted tests.
  - `configuration` (*string*, optional): Build configuration (default: `Debug`).
- **Output**: Summary counts, failure messages, and filtered user-code stack frames.
- **Annotations**: Blocked under `--read-only`.

---

### Packages Toolset

#### `dotnet_packages`
Analyzes direct and transitive package dependencies across projects.
- **Inputs**:
  - `project` (*string*, optional): Project name, as `dotnet_overview` lists it.
  - `include` (*string*, optional): `all` (default: direct and transitive), `direct`, `vulnerable`, `deprecated`, `outdated`; problem filters combine as 'any of'.
- **Features**: Supports CPM (`Directory.Packages.props`) and `packages.config`, traces transitive dependency chains, and displays security advisories.
- **Annotations**: `openWorldHint: true`

#### `dotnet_package_api`
Extracts the verified public API surface and XML documentation of an exact package version.
- **Inputs**:
  - `package` (*string*, required): NuGet package ID (e.g. `Newtonsoft.Json`).
  - `version` (*string*, optional): Exact version string.
  - `query` (*string*, optional): Type or member to find: exact name, prefix, camel-case humps or substring (best match only), `Type.Member`, or a documentation comment ID.
  - `targetFramework` (*string*, optional): Target framework folder to inspect.
- **Annotations**: `openWorldHint: true`

#### `dotnet_upgrade_package` (0.7.0)
Changes a package's version where it is set: the project file, `Directory.Packages.props`, a property either uses, or `packages.config` with the classic project's paths and binding redirects.
- **Inputs**: `package`, `version` (*string*, optional; default: the newest stable version every target framework accepts), `project` (*string*, optional), `apply`.
- **Output**: The diff and the package's API that the code uses and the new version removed, changed or made obsolete; with `apply=true` it restores, reloads and lists the new errors.
- **Annotations**: `destructiveHint: true`, `openWorldHint: true`

---

### Legacy Modernization Toolset

#### `dotnet_legacy_inventory`
Inventories legacy technologies, frameworks, and API usages.
- **Inputs**:
  - `project` (*string*, optional): Project name, as `dotnet_overview` lists it.
- **Output**: Counts and locations of classic projects, .NET Framework targets, packages.config, WebForms, ASMX, WCF, WinForms, WPF, `BinaryFormatter`, `System.Configuration`, binding redirects, and legacy hotspots.
- **Annotations**: `readOnlyHint: true`

#### `dotnet_config_inspect`
Inspects XML configuration files (`web.config`, `app.config`) with credentials masked.
- **Inputs**:
  - `path` (*string*, optional): Path to configuration file. If omitted, lists all configuration files.
- **Output**: App settings, connection strings (passwords masked), WCF service models, and the modern `appsettings.json` structural mapping.
- **Annotations**: `readOnlyHint: true`

#### `dotnet_appsettings` (0.7.0)
Writes the app settings and connection strings of a `web.config` or `app.config` to `appsettings.json`, and what its transforms set to `appsettings.<Name>.json`.
- **Inputs**: `config`, `project` (*string*, optional: where the files go), `apply`.
- **Output**: The diff, the secrets it left empty with their `dotnet user-secrets` commands, and the `ConfigurationManager` reads to replace. The config files never change.

#### `dotnet_replace_api` (0.7.0)
Replaces obsolete cryptography types (`SYSLIB0021`, `SYSLIB0023`) with factories .NET Framework and .NET both have.
- **Inputs**: `scope` (*string*, optional), `entries` (*string*, optional: the catalog entries to apply), `apply`.
- **Output**: The diff, and the uses it leaves with the reason.

#### `dotnet_portability`
Identifies .NET Framework APIs that are missing or obsolete on modern .NET targets.
- **Inputs**:
  - `targetFramework` (*string*, optional): Target framework (default: `net10.0`).
  - `project` (*string*, optional): Project name, as `dotnet_overview` lists it.
- **Output**: Grouped by technology, lists missing APIs, obsolete APIs with diagnostic codes, locations, and modern replacements.
- **Annotations**: `readOnlyHint: true`

#### `dotnet_migration_plan`
Generates a structured, dependency-ordered modernization strategy.
- **Inputs**:
  - `targetFramework` (*string*, optional): Migration target (default: `net10.0`).
  - `write` (*bool*, optional): If true, writes `assessment.md`, `plan.md`, and `tasks.md` to `docs/modernization/`.
- **Annotations**: `destructiveHint: true` (it can write with `write=true`; without it, nothing is written)

---

## 4. MCP Prompts Reference

Farol serves 7 MCP prompts that clients expose as slash commands: the four below, and since 0.3.0 the three skills (section 5).

1. **`explore`** (`Explore a .NET solution`):
   Guides the agent to map the solution using `dotnet_overview`, search declarations using `dotnet_find_symbols`, inspect signatures via `dotnet_symbol`, and trace references via `dotnet_find_references` and `dotnet_call_hierarchy`.
2. **`verify_changes`** (`Verify my .NET edits`):
   Chains `dotnet_check` (scope `changed`) to verify new compiler errors, followed by `dotnet_build` for analyzer warnings, and `dotnet_test` with `affectedBy='changes'` to run affected unit tests.
3. **`upgrade_package`** (`Upgrade a NuGet package`):
   Audits current package usage via `dotnet_packages`, previews and applies the new version with `dotnet_upgrade_package` (since 0.7.0), which lists the API it breaks, and verifies the upgrade with `dotnet_check` and `dotnet_test`.
4. **`modernize`** (`Plan a .NET Framework modernization`):
   Executes the full modernization playbook: `dotnet_legacy_inventory`, `dotnet_portability`, `dotnet_config_inspect`, and `dotnet_migration_plan`.

---

## 5. Skills: Resources and Prompts (0.3.0)

The playbook is three skills. Each is one file, `plugins/farol/skills/<name>/SKILL.md`, embedded in `Farol.Tools`, so every client gets the same text as the Claude Code plugin:

| Skill | For | Resource | Prompt |
|---|---|---|---|
| `modernize` | Moving .NET Framework code to modern .NET: inventory, portability, configuration, the plan, conversions | `farol://skills/modernize` | `skill_modernize` |
| `maintain-legacy` | Changing .NET Framework code that stays there: WebForms, WCF, packages.config, VB | `farol://skills/maintain-legacy` | `skill_maintain_legacy` |
| `refactor` | Renames, signatures, moves, extractions, inlining, new variables and parameters, interfaces and base classes through Farol's write path, checked after each step | `farol://skills/refactor` | `skill_refactor` |

A resource is the file byte for byte (`text/markdown`, front matter included). A prompt is its body without the front matter. The server instructions point agents at them.

---

## 6. MCP Tasks (0.3.0)

`dotnet_build`, `dotnet_test`, `dotnet_workspace`, `dotnet_convert_project` and, since 0.7.0, `dotnet_upgrade_package` declare `execution.taskSupport: "optional"` (MCP specification 2025-11-25). A client that sends `task` with the `tools/call` gets a `CreateTaskResult` at once, while the tool keeps running:

- `tasks/get` reads the status (`working`, `completed`, `failed`, `cancelled`) and the status message, which is the tool's last progress message. `notifications/tasks/status` reports changes, at most one per second.
- `tasks/result` returns the result a synchronous call would have returned. `tasks/list` pages the session's tasks, newest first.
- `tasks/cancel` stops the work. A build or test stops with its process tree; a convert puts back every file it wrote and reloads.
- A call refused by its checks (arguments, `--read-only`, a workspace another task is building) gets its synchronous answer and no task. While a build, test or convert task holds a workspace, another build or test of it is refused with `conflict` naming the task.
- Ended tasks stay in memory for `Farol:TaskRetentionMinutes` (default 60, from 1 to 1440) or the client's shorter `ttl`, at most 100 per session. `Farol:Tasks=false` turns tasks off.

Implementation: the C# SDK 2.4.0 has no task types, so `Infrastructure/Tasks` builds them on the SDK's message filters:

- An incoming filter runs the call under a request id of its own (`farol-task-<id>`), with the task's cancellation.
- An outgoing filter keeps that call's response for `tasks/result` and turns its progress into status messages. It also adds the `tasks` capability and each tool's `execution` to the server's answers.
- A tool tells the filter it accepted the call (`TaskCall.Admit`) after its checks. That is when the client gets the task.

Since 0.4.0 Farol also serves the tasks extension of MCP 2026-07-28 (section 7). Claude Code 2.1.336 speaks 2026-07-28 and declares the extension when it connects, but not on `tools/call`, so it still gets the five tools' answers synchronously.

---

## 7. The Tasks Extension of MCP 2026-07-28 (0.4.0)

MCP 2026-07-28 replaced the 2025-11-25 tasks with an extension, `io.modelcontextprotocol/tasks` ([spec 004](https://github.com/yuriafp/Farol/blob/main/docs/specs/004-tasks-extension.md)). Farol serves both forms, chosen by the protocol version in the request's `_meta`:

- `server/discover` announces the extension in `capabilities.extensions`. A client declares it on each request, in `_meta["io.modelcontextprotocol/clientCapabilities"].extensions`.
- The server decides when a call becomes a task. A call of one of the five tools that declares the extension runs synchronously; if it outlasts `Farol:TaskAfterSeconds` (default 2 s, from 0 to 3600, counted from the call's admission), the answer is a flat `CreateTaskResult` (`resultType: "task"`, `taskId`, `status`, `ttlMs`, `pollIntervalMs`). Once the switch is decided, the answer is always the task.
- `tasks/get` returns the task with the result (`completed`) or the error (`failed`) inline once it ends; a result with `isError` counts as `completed`. `tasks/cancel` and `tasks/update` answer with an empty acknowledgement.
- `tasks/result` and `tasks/list` answer -32601. A task method without the declaration answers -32021 with the capability it needs; an unknown or expired id, or one of the other form, answers -32602.
- `subscriptions/listen` with `notifications.taskIds` subscribes to `notifications/tasks`, sent with the full task at each status change and at most once per second while it works. No `notifications/progress` goes out for an extension task.
- A `notifications/cancelled` for the original request stops a call that has not become a task, with no answer; after the switch, the client cancels with `tasks/cancel`.
- The workspace claim moves from the synchronous call to the task at the switch. A build or test that waits behind another reports "waiting for another build or test run" in its progress, and an extension call is refused before admission while a task holds the workspace.

Implementation: the same message filters as section 6 serve the extension; a task records its form, so an id of one form is unknown to the other's methods.
