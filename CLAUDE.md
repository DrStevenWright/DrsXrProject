# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

DrsXrProject is a UE 5.8 project built on **DrsXrFramework**, an XR framework (Meta Quest over Link and standalone Android), included as a submodule at `Plugins/DrsXrFramework`. Almost all real code is there; this repo holds content, config and an empty game module. **For the framework's architecture and layer rules, see `Plugins/DrsXrFramework/CLAUDE.md`.**

- `Plugins/MetaXR` is the private MetaXR fork, a submodule on its `drs` branch ([DrStevenWright/MetaXR](https://github.com/DrStevenWright/MetaXR)). Clones without access don't fetch it, and everything builds and runs without it. The `.uproject` lists `OculusXR` disabled by default (enable it there or in the editor's Plugins window) and `Optional`, so an enabled entry is skipped when the fork is missing. It is integrated with DrsXrFramework's XR arbiter, so its modules load only when the arbiter picks Meta. DrsXrFramework must never depend on it.
- `Plugins/PICOOpenXR` is the private PICO OpenXR fork, a submodule on its `drs` branch ([DrStevenWright/PICOOpenXR](https://github.com/DrStevenWright/PICOOpenXR)). Like MetaXR, clones without access don't fetch it, and the `.uproject` lists `PICOOpenXR` disabled by default and `Optional`. It is integrated with the XR arbiter, so its modules load only when the arbiter picks Pico. DrsXrFramework must never depend on it. How the fork is kept is in [`Plugins/PICOOpenXR/README.md`](Plugins/PICOOpenXR/README.md).
- The project enables only `DrsCore`, which enables the rest of the framework through its `.uplugin`.
- `Config/DefaultEngine.ini` sets `/DrsCore/BP_DrsGameMode` as the global game mode and `/DrsCore/BP_DrsGameInstance` as the game instance, and holds the XR rendering and Android/Quest packaging settings, with `Config/Android/AndroidEngine.ini`. Those follow `Plugins/DrsXrFramework/Docs/ProjectSettings.md`, which says which ones the framework needs; only the package and display names are this project's own.

## Commands

From the project root in PowerShell. Bootstrap fetches submodules, finds the engine from `EngineAssociation` (launcher install or registered source build), generates project files and builds `DrsXrProjectEditor` Win64 Development. Options: `-EngineDir <path>`, `-SkipSubmodules`, `-ProjectFile <path>`.

```
powershell -ExecutionPolicy Bypass -File Plugins/DrsXrFramework/Tools/Bootstrap.ps1 -Build
```

To rebuild without regenerating project files:

```
& "<EngineDir>\Engine\Build\BatchFiles\Build.bat" DrsXrProjectEditor Win64 Development -Project="<root>\DrsXrProject.uproject" -WaitMutex
```

The framework's test and layer-check commands are under Commands in `Plugins/DrsXrFramework/CLAUDE.md`; use `DrsXrProject.uproject` as the host, and run the checks inside `Plugins/DrsXrFramework`.

## Conventions

The shared conventions are [DevConventions](https://github.com/DrStevenWright/DevConventions), a submodule at `Docs/Conventions/`, with the brand values in [`Branding.json`](Branding.json). New conventions go there unless they name something only this project has; see "Where a new rule goes" in [`Docs/Conventions/README.md`](Docs/Conventions/README.md). Ask when unsure.

- **Code style:** [`Docs/Conventions/UnrealCpp.md`](Docs/Conventions/UnrealCpp.md). In short: Epic's standard with the `Drs` prefix, except that arguments and locals are camelCase with no `b`, and every code file starts with the MIT copyright line.
- **Assets:** [`Docs/Conventions/UnrealAssets.md`](Docs/Conventions/UnrealAssets.md). In short: Epic's type prefixes (`BP_`, `M_`, `T_`), no `Drs` in an asset name, except a Blueprint named for its parent class (`BP_DrsPawn` for `ADrsPawn`).
- **Git:** [`Docs/GitWorkflow.md`](Docs/GitWorkflow.md), which builds on [`Docs/Conventions/GitWorkflow.md`](Docs/Conventions/GitWorkflow.md). In short: Conventional Commits (`feat(core): summary`), no breaking-change markers while the framework's major version is 0, no AI attribution, squash merges. Framework changes go in the submodule first, with their own PR; the pointer here moves only after that PR merges, to its squash commit on DrsXrFramework `main`.

## The MetaXR fork

How the fork is kept (its `main` and `drs` branches, `DRS:` patches and Meta upgrades) is in [`Plugins/MetaXR/README.md`](Plugins/MetaXR/README.md). In short: every change on `drs` carries a `DRS:` comment, patches are squash merged, and Meta's releases are merged with a merge commit; after an upgrade, update the submodule pointer here.

With DrsXrFramework:

- The fork never loads OVRPlugin (a `DRS:` patch in `FOculusXRHMDModule::PreInit`), since it runs on Epic's OpenXR only (`XrApi=NativeOpenXR`).
- `OculusXRShaders` is its unarbitrated module that maps its shader directory (see "Vendor shaders" in `Plugins/DrsXrFramework/Platform/DrsXrPlatform/CLAUDE.md`).
- It doesn't set the Android manifest entries that DrsXrPlatform's `DrsXrPlatform_UPL.xml` adds.
