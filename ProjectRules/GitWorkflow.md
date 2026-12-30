# Git workflow

DrsXrProject follows [`Conventions/GitWorkflow.md`](../Conventions/GitWorkflow.md), and adds:

## Scopes

| Scope | Area |
|---|---|
| `config`, `content` | `Config/` and `Content/` |
| `metaxr` | The `Plugins/MetaXR` submodule |
| `picoopenxr` | The `Plugins/PICOOpenXR` submodule |

## Syncs from DrsXrTestProject

- **A PR that brings changes over from DrsXrTestProject** ends both its commit message and its description with the DrsXrTestProject commit it matches, on a line of its own:

  ```
  Synced-From: DrsXrTestProject@<sha>
  ```

  The next sync starts from that commit, so leave the line out of every other PR.
- To get the line, run this from a DrsXrTestProject checkout next to this project, before committing. Use the line it prints only if it reports the pointers in step and no drift; otherwise ask.

  ```
  python -I .claude/skills/sync-xr-project/scripts/compare.py --worktree
  ```

## Breaking changes

- The project follows DrsXrFramework's version (see `Plugins/DrsXrFramework/ProjectRules/GitWorkflow.md`).

## Merging

- The MetaXR fork takes Meta's releases into its `drs` branch with a merge commit, not a squash; see [`Plugins/MetaXR/README.md`](../Plugins/MetaXR/README.md). The PICO OpenXR fork does the same with PICO's releases; see [`Plugins/PICOOpenXR/README.md`](../Plugins/PICOOpenXR/README.md).
