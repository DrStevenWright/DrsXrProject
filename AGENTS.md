# AGENTS.md

Guidance for AI assistants working in this repository. **Before working in a folder, plugins included, read its `AGENTS.md` and those of the folders above it,** if your tool has not loaded them already.

## What this repo is

DrsXrProject is a UE 5.8 project built on **DrsXrFramework**, an XR framework (Meta Quest over Link and standalone Android), included as a submodule at `Plugins/DrsXrFramework`. Almost all real code is there; this repo holds content, config and an empty game module. **For the framework's architecture and layer rules, see `Plugins/DrsXrFramework/AGENTS.md`.**

- `Plugins/MetaXR` is the private MetaXR fork, a submodule on its `drs` branch ([DrStevenWright/MetaXR](https://github.com/DrStevenWright/MetaXR)). Clones without access don't fetch it, and everything builds and runs without it. The `.uproject` lists `OculusXR` disabled by default (enable it there or in the editor's Plugins window) and `Optional`, so an enabled entry is skipped when the fork is missing. It is integrated with DrsXrFramework's XR arbiter, so its modules load only when the arbiter picks Meta. DrsXrFramework must never depend on it.
- `Plugins/PICOOpenXR` is the private PICO OpenXR fork, a submodule on its `drs` branch ([DrStevenWright/PICOOpenXR](https://github.com/DrStevenWright/PICOOpenXR)). Like MetaXR, clones without access don't fetch it, and the `.uproject` lists `PICOOpenXR` disabled by default and `Optional`. It is integrated with the XR arbiter, so its modules load only when the arbiter picks Pico. DrsXrFramework must never depend on it. How the fork is kept is in [`Plugins/PICOOpenXR/README.md`](Plugins/PICOOpenXR/README.md).
- The project enables only `DrsCore`, which enables the rest of the framework through its `.uplugin`.
- `Config/DefaultEngine.ini` sets `/DrsCore/BP_DrsGameMode` as the global game mode and `/DrsCore/BP_DrsGameInstance` as the game instance, and holds the XR rendering and Android/Quest packaging settings, with `Config/Android/AndroidEngine.ini`. Comments there say which ones the framework depends on, and why; keep them when you change a setting. Only the package and display names are this project's own.

## Commands

From the project root in PowerShell. Bootstrap fetches submodules, finds the engine from `EngineAssociation` (launcher install or registered source build), generates project files and builds `DrsXrProjectEditor` Win64 Development. Options: `-EngineDir <path>`, `-SkipSubmodules`, `-ProjectFile <path>`.

```
powershell -ExecutionPolicy Bypass -File Plugins/DrsXrFramework/Tools/Bootstrap.ps1 -Build
```

To rebuild without regenerating project files:

```
& "<EngineDir>\Engine\Build\BatchFiles\Build.bat" DrsXrProjectEditor Win64 Development -Project="<root>\DrsXrProject.uproject" -WaitMutex
```

The framework's check commands are under Commands in `Plugins/DrsXrFramework/AGENTS.md`, and its test command is in `Plugins/DrsXrFramework/ProjectRules/Testing.md`; use `DrsXrProject.uproject` as the host, and run the checks inside `Plugins/DrsXrFramework`.

## Conventions

The shared conventions are [DevConventions](https://github.com/DrStevenWright/DevConventions), a submodule at `Conventions/`, with the brand values in [`Branding.json`](Branding.json). New conventions go there unless they name something only this project has; see "Where a new rule goes" in [`Conventions/README.md`](Conventions/README.md). Ask when unsure.

- **Code style:** [`Conventions/UnrealCpp.md`](Conventions/UnrealCpp.md). In short: Epic's standard with the `Drs` prefix, except that arguments and locals are camelCase with no `b`, and every code file starts with the MIT copyright line.
- **Assets:** [`Conventions/UnrealAssets.md`](Conventions/UnrealAssets.md). In short: Epic's type prefixes (`BP_`, `M_`, `T_`), no `Drs` in an asset name, except a Blueprint named for its parent class (`BP_DrsPawn` for `ADrsPawn`).
- **Git:** [`ProjectRules/GitWorkflow.md`](ProjectRules/GitWorkflow.md), which builds on [`Conventions/GitWorkflow.md`](Conventions/GitWorkflow.md). In short: Conventional Commits (`feat(core): summary`), no breaking-change markers while the framework's major version is 0, no AI attribution, squash merges. Framework changes go in the submodule first, with their own PR; the pointer here moves only after that PR merges, to its squash commit on DrsXrFramework `main`.

## The MetaXR fork

How the fork is kept (its `main` and `drs` branches, `DRS:` patches and Meta upgrades) is in [`Plugins/MetaXR/README.md`](Plugins/MetaXR/README.md). In short: every change on `drs` carries a `DRS:` comment, patches are squash merged, and Meta's releases are merged with a merge commit; after an upgrade, update the submodule pointer here.

With DrsXrFramework:

- The fork never loads OVRPlugin (a `DRS:` patch in `FOculusXRHMDModule::PreInit`), since it runs on Epic's OpenXR only (`XrApi=NativeOpenXR`).
- `OculusXRShaders` is its unarbitrated module that maps its shader directory (see "Vendor shaders" in `Plugins/DrsXrFramework/Platform/DrsXrPlatform/AGENTS.md`).
- It doesn't set the Android manifest entries that DrsXrPlatform's `DrsXrPlatform_UPL.xml` adds.
