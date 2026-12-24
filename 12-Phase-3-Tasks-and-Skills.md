# Phase 3: MCP Tasks & Skills

Phase 3 ([spec 003](https://github.com/yuriafp/Farol/blob/main/docs/specs/003-phase-3.md), [plan](https://github.com/yuriafp/Farol/blob/main/docs/plans/phase-3.md)) shipped in **0.3.0**. It does two things:

- The long operations (build, test, workspace load and project conversion) run as MCP tasks, so a client does not have to hold a call open for minutes.
- The playbook moves out of the Claude Code plugin. The server serves it as three skills to every client.

---

## 1. Long Operations as Tasks

A legacy solution can take minutes to build, test or load. Before tasks, the call blocked until it ended, and a client's own timeout could drop the result. With tasks (MCP specification 2025-11-25), a client that asks for one gets a task id at once and follows it:

```text
tools/call {name: "dotnet_build", task: {}}      -> {task: {taskId, status: "working", ttl, pollInterval}}
tasks/get {taskId}                                -> {status: "working", statusMessage: <the build's last progress message>}
tasks/cancel {taskId}                             -> {status: "cancelled"}   (the build's process tree is stopped)
tasks/result {taskId}                             -> the result a synchronous call returns
```

Four tools support tasks (0.7.0 added `dotnet_upgrade_package`, which cancels as `dotnet_convert_project` does):

| Tool | As a task |
|---|---|
| `dotnet_build` | Progress is the build's own; cancel stops MSBuild and its child processes. |
| `dotnet_test` | Progress is the test run's; cancel stops the test host within 5 s. |
| `dotnet_workspace` | A `load` task reports each evaluation step. A load task started during a load already running (the autoload's, for one) follows that load, and cancelling the task leaves the load running. |
| `dotnet_convert_project` | With `apply=true`, a cancel after the first write puts every file back and reloads the workspace. `tasks/result` names any file it could not restore. |

Rules that keep tasks safe:

- **Admission after the checks.** A call becomes a task only once it passes the checks of its synchronous form: arguments, `--read-only`, trusted paths and the workspace being free. A refused call gets the same answer it would get without `task`, and no task is created.
- **One writer per workspace.** While a build, test or convert task holds a workspace, another build or test of it, task or not, is refused with `conflict`, naming the task (`Task 3f…(dotnet_test) is building, testing or converting Legacy.sln`). Synchronous calls still wait for each other, as in 0.2.0.
- **Cancelled stays cancelled.** A terminal status never changes, as the MCP specification requires. If a convert's cancel cannot undo everything, the task stays `cancelled`, and its status message and result say what is left.
- **Retention.** Results stay in memory only. An ended task is kept for `Farol:TaskRetentionMinutes` (default 60), or for the client's `ttl` when that is shorter. Each session keeps at most 100 ended tasks, and a dropped task answers "expired". At shutdown, running tasks are cancelled and get up to 10 s to end.

The implementation is described in the [Tools layer, section 6](07-Tools-Layer-and-MCP-Contract): message filters over the C# SDK 2.4.0, which has no task types.

### Which clients use them

Claude Code 2.1.312 speaks MCP **2026-07-28**, where tasks are an extension (`io.modelcontextprotocol/tasks`) with a different shape:

- the server decides which calls become tasks;
- the result comes inline in `tasks/get`;
- `tasks/result` and `tasks/list` no longer exist.

Claude Code declares that extension. It does not use the 2025-11-25 tasks Farol serves, so it calls the four tools synchronously, exactly as before. No client in hand at the release used 2025-11-25 tasks, so the protocol is covered by an end-to-end test over the host's stdio instead. Farol 0.4.0 added the 2026-07-28 extension ([spec 004](https://github.com/yuriafp/Farol/blob/main/docs/specs/004-tasks-extension.md); [Tools Layer, section 7](07-Tools-Layer-and-MCP-Contract)).

---

## 2. Skills Served by the Server

Up to 0.2.0 the playbook was one `farol` skill, shipped only in the Claude Code plugin. Phase 3 splits it into three skills by job:

- **`modernize`**: from .NET Framework to modern .NET: inventory, portability, `web.config`, the migration plan, then `dotnet_convert_project`, checked step by step.
- **`maintain-legacy`**: changing code that stays on .NET Framework (WebForms, WCF, packages.config, VB) without breaking its build.
- **`refactor`**: renames, signatures, moves, extractions and, since 0.7.0, inlining, new variables and parameters, interfaces and base classes through Farol's write path, then `dotnet_check` and the tests.

There is one source, `plugins/farol/skills/<name>/SKILL.md`. The plugin loads it as a Claude Code skill, and the server embeds it and serves it two ways:

- as the resource `farol://skills/<name>` (`text/markdown`, byte for byte);
- as the prompt `skill_<name>` (the body, without the front matter).

So Visual Studio, VS Code and Antigravity users get the same playbook. The four earlier prompts (`explore`, `verify_changes`, `upgrade_package`, `modernize`) are unchanged.

---

## 3. Exit Results

| Criterion | Result |
|---|---|
| Task protocol, end to end (AC-72 to AC-81) | Tests over in-memory pipes and over the host's stdio: creation, progress, cancel, result, expiry, conflict and read-only, for all four tools. |
| Task targets in the benchmarks | A task is created in p95 **11 ms / 8 ms** (target 200 ms), and `tasks/get` answers in p95 **24 ms / 13 ms** (target 50 ms), on Umbraco and DNN. Every Phase 1 and Phase 2 target is still met ([Benchmarks](10-Benchmarks-and-Evals)). |
| Eval without the plugin (AC-85) | The server alone matched the plugin: 100% success in both arms, the same tokens (284k per task), and close tool choices. No run read a skill in either arm ([report](https://github.com/yuriafp/Farol/blob/main/evals/results/2026-12-02-skills-without-plugin-haiku.md)). |
| Real client with tasks (AC-86) | None in hand: Claude Code uses the 2026-07-28 tasks extension instead. |
