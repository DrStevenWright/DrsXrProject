# Git workflow

DrsXrProject follows [`Conventions/GitWorkflow.md`](../Conventions/GitWorkflow.md), and adds:

## Scopes

| Scope | Area |
|---|---|
| `config`, `content` | `Config/` and `Content/` |
| `metaxr` | The `Plugins/MetaXR` submodule |
| `picoopenxr` | The `Plugins/PICOOpenXR` submodule |

## Breaking changes

- The project follows DrsXrFramework's version (see `Plugins/DrsXrFramework/Docs/GitWorkflow.md`).

## Merging

- The MetaXR fork takes Meta's releases into its `drs` branch with a merge commit, not a squash; see [`Plugins/MetaXR/README.md`](../Plugins/MetaXR/README.md). The PICO OpenXR fork does the same with PICO's releases; see [`Plugins/PICOOpenXR/README.md`](../Plugins/PICOOpenXR/README.md).
