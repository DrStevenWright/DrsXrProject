# DrsXrProject

An XR project built on [DrsXrFramework](https://github.com/DrStevenWright/DrsXrFramework),
on Unreal Engine 5.8. The framework is included as the `Plugins/DrsXrFramework` submodule.

## Getting started

Requires Unreal Engine 5.8 (launcher install, or a registered source build such as 5.8-drs).

```
git clone --recurse-submodules https://github.com/DrStevenWright/DrsXrProject.git
cd DrsXrProject
powershell -ExecutionPolicy Bypass -File Plugins/DrsXrFramework/Tools/Bootstrap.ps1 -Build
```

Then open `DrsXrProject.uproject`.

If you use Claude Code, it needs version 2.1.277 or later. Earlier versions don't load the project's guidance for AI
assistants.

## Running the framework tests

In the editor: Tools > Session Frontend > Automation, filter on `Drs`. Or from the command line:

```
UnrealEditor-Cmd.exe <path>/DrsXrProject.uproject -ExecCmds="Automation RunTests Drs; Quit" -unattended -nullrhi -nosplash
```

## Documentation

See the [DrsXrFramework documentation](https://github.com/DrStevenWright/DrsXrFramework/blob/main/Docs/Documentation.md).

## Licence

MIT. See [LICENSE](LICENSE).
