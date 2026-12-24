# Phase 2: Refactorings, Analyzers, Loaders & the Persistent Index

Farol 0.2.0 completes Phase 2 of the project ([spec 002](https://github.com/yuriafp/Farol/blob/main/docs/specs/002-phase-2.md), [plan](https://github.com/yuriafp/Farol/blob/main/docs/plans/phase-2.md)). Phase 1 gave agents compiler-accurate reading and a fast edit check; Phase 2 lets them change code through the compiler, run the projects' analyzers, open legacy solutions where no Visual Studio exists, and get answers before a large solution has loaded.

---

## 1. Refactorings Through One Write Path

0.2.0 brought five tools that change code; the [tools page](07-Tools-Layer-and-MCP-Contract) has those later versions added. All of them share the write path the lightbulb (`dotnet_code_actions`) already used:

1. **Preview first.** A call without `apply` returns a unified diff and writes nothing. The preview is recorded with the text of every file it touches.
2. **Apply.** `apply=true` computes the change again, and refuses with `conflict` when a file changed since the preview. Writes are atomic, per file.
3. **Check.** The answer ends with a fresh `dotnet_check` of the result (`scope=changed`), so the agent sees at once whether the change compiles, dependent projects included.
4. **Read-only.** Under `--read-only` every `apply=true` is refused with an explanation.

| Tool | What it changes | Refuses |
|---|---|---|
| `dotnet_rename` (`symbol`, `newName`, `renameFile`) | A type, member, parameter or local in every C# and VB file and in WebForms (`.aspx`, `.ascx`, `.master`) and XAML markup; renames the file named after a type, with its `.xaml`/`.resx` and the project items of classic projects | A name that clashes with a declaration, or one that would make an existing reference bind to something else |
| `dotnet_change_signature` (`symbol`, `parameters`) | Reorders, removes and adds parameters (a new one with the value callers pass) in the declaration, overrides, implementations and every call in C# and VB, named and omitted arguments included | Primary constructors, families that cross languages, a member that also implements an interface it cannot change |
| `dotnet_move_type` (`symbol`, `toNamespace`, `toFile`) | Moves a top-level type to another namespace and/or file, adds the `using`/`Imports` its users need, rewrites names written with the old namespace, and updates classic project files | Linked files of classic projects |
| `dotnet_extract_method` (`path`, `startLine`, `endLine`, `name`) | Whole statements into a new method with the parameters and return value they need, through Roslyn's extract method, in C# and VB | Ranges that are not whole statements |
| `dotnet_convert_project` (`project`, `kind`) | `sdk_style`: a classic `.csproj`/`.vbproj` to SDK-style with the same .NET Framework target; `package_reference`: `packages.config` to `PackageReference`. Restores, reloads the workspace and compares files, references, packages and errors before and after | Projects the SDK format cannot build the same way (web application projects, `Choose` blocks, central package management) |

A rename or move is recorded in the workspace's load (`Renames`, `Moves`), so the check's baseline follows the file: an error that existed before the rename is still pre-existing after it.

---

## 2. Analyzers in `dotnet_check`

`analyzers=true` (or `Farol:CheckAnalyzers=true`, which also turns them on in the plugin's edit hook) runs the analyzers the projects reference — the SDK's CA rules, code style when the build enforces it, NuGet analyzers — as the build would report them: severities from the compilation options and `.editorconfig`, warnings as errors applied, suppressions honored.

- **Which files.** With `scope=changed` (the default and the hook's), the edited files; with `scope=file`, the file; with `scope=project`, the project's files. Files that bind to a changed declaration keep the compiler's check: analyzing each of them took seconds on large solutions (spec 002 log, 2026-11-30).
- **Baseline.** Like compiler diagnostics, only analyzer findings new since the load are reported. A file's load-time analyzer diagnostics are computed once per load, beside the current pass, and awaited only when the pass finds something in that file.
- **One analysis per compilation.** `CompilationWithAnalyzers` clones the compilation, whose symbols are then bound again. Farol keeps one analysis per compilation with every analyzer of the project and asks it for each analyzer assembly's subset, so the load's compilation is analyzed by every check without being cloned again.
- **Isolation and limits.** Each analyzer assembly runs as its own group under `Farol:AnalyzerTimeoutSeconds` (default 10). An analyzer that throws is named with its exception; one that does not finish is named as unfinished and abandoned, and its compilation's analysis is dropped so the next check starts fresh. Rules that could not run at load are never called new.
- **The answer** says how many analyzers ran, on how many files, and how long they took.

---

## 3. Loading Without Visual Studio

Phase 1 needed Visual Studio's (or Build Tools') MSBuild to evaluate .NET Framework projects. Phase 2 adds two loaders; `Farol:Loader` chooses (`auto`, `msbuild`, `heuristic`).

### The Heuristic Loader

Where no MSBuild can evaluate the projects (Linux, macOS, or Windows with the .NET SDK alone), `auto` falls back to reading the project files directly:

- Classic project files: `Compile` items, references, `ProjectReference`s, defines, language version and options.
- Packages from `packages.config` and `PackageReference`, resolved from the NuGet cache.
- .NET Framework reference assemblies from the `Microsoft.NETFramework.ReferenceAssemblies` package, restored on the first load (in `--offline`, only from the cache; otherwise the load says what is missing).
- WebForms and XAML markup, indexed as on Windows.

Answers say the load is heuristic (`load: heuristic` in `dotnet_overview`, `heuristic load` in `dotnet_check`). Navigation and `dotnet_check` work; `dotnet_build` and `dotnet_test` need MSBuild. CI runs the whole suite on Linux with the legacy fixtures loaded this way, and smoke-tests the package there.

### The Binary Log Loader

A `.binlog` named as the `workspace` (or as `Farol:Binlog`) loads the solution from the compiler calls the build recorded: projects, files, references and options exactly as that build compiled them, on any OS, without evaluating anything.

---

## 4. The Persistent Index

After a load and its warm-up, Farol writes an index of each workspace (SQLite through `Microsoft.Data.Sqlite`) to a temporary file and moves it into place under `Farol/index/<hash of the workspace path>/index.db` in the local application data folder (`Farol:IndexDirectory` moves it). It holds:

- the overview's facts and each file's time and size;
- every declaration (ID, kind, signatures, summary, locations);
- every reference with its kind, containing member and line of code, markup references included;
- calls into referenced assemblies, implicit constructor calls, and the upward type hierarchy.

At the next start, `dotnet_find_symbols`, `dotnet_find_references`, `dotnet_symbol`, `dotnet_outline`, `dotnet_hierarchy`, `dotnet_call_hierarchy` and `dotnet_overview` answer from the index while the load runs. Each answer opens with when the index was written and which files changed since (results in them are marked), and the structured content carries the same in `index`. Any index error sends the call to the load instead; a failed load is reported, never hidden behind index answers.

The index is rewritten in the background while the workspace changes, on a quarter of the processors, no more often than ten times its write time and at least every 30 minutes. An index unused for 30 days is deleted; `Farol:Index=false` turns it off. Known limits: files added since the index are not listed as changed, and `dotnet_find_symbols` scans names (no substring index).

---

## 5. Structured Output & the MCP Registry

- Every tool declares an `outputSchema` and returns `structuredContent` built from the same results as its text. The schemas are part of the `mcp-surface.json` snapshot: adding a field is compatible; removing or renaming one needs a new major version.
- The MCP Registry lists Farol as `io.github.yuriafp/farol`. [`registry.yml`](https://github.com/yuriafp/Farol/blob/main/.github/workflows/registry.yml) publishes `server.json` with GitHub OIDC when a GitHub release is published, retrying while nuget.org indexes the package; CI validates `server.json` against the Registry's schema on every run.

---

## 6. Exit Criteria

| Criterion | Result |
|---|---|
| Benchmarks meet the new targets and the old ones | Met on Umbraco CMS 18.2.0 and DNN Platform 10.3.3 — see [Benchmarks & Evals](10-Benchmarks-and-Evals) |
| An eval round with the new tools against grep + build | Claude Haiku 5.5, 42 runs: 100% success in both arms, 20% fewer tokens for Farol; the agent did not reach for the refactoring tools on its own ([report](https://github.com/yuriafp/Farol/blob/main/evals/results/2026-11-25-phase2-haiku.md)) |
| A release smoke test on Linux with a legacy solution | CI's Linux job packs the candidate, installs it from that folder only and loads the legacy fixture heuristically |
