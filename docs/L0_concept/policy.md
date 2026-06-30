# Design Policy

## Technology Selection

- **Shell functions over scripts**: Implemented as sourced functions (not standalone scripts) so they share the user's shell session, enabling interactive `peco` selection without spawning subshells.
- **peco as the only interactive UI**: Rather than building a custom menu system, docker-dd delegates all interactive selection to peco. This keeps the codebase minimal and leverages an established tool.
- **No external package manager**: The project has no `package.json`, `go.mod`, `requirements.txt`, or any other dependency manifest. The only runtime dependencies are Docker (the target system) and peco (the selector).

## Safety Conventions

- All functions that need a container/image/volume/network ID first call a sub-function (`DDid`, `DDidi`, `DVid`, `DDnid`) that returns the selected ID. The outer function guards with `if [ ! -z "$id" ]` before executing any Docker command, so if the user cancels the peco picker, nothing is executed.
- Source: pattern observed in `docker-dd-common.fnc:139-145`, `docker-dd-common.fnc:157-163`, `docker-dd-volume.fnc:17-21`.

## Prohibited Patterns

- Do not add runtime dependencies beyond Docker and peco.
- Do not convert the library into standalone executables — the shell function model (shared session, interactive picker) is the core design.
- Do not add a build or compile step.

## Known Discrepancies (document-level facts, not aspirational)

The following inconsistencies exist between the documented interface and the actual implementation as of the initial commit:

| Documented name | Actual function name | Location |
|---|---|---|
| `DN` | `DDn` | `docker-dd-network.fnc:7` |
| `DNrm` | `DDnrm` | `docker-dd-network.fnc:17` |
| `DNinspect` | `DDninspect` | `docker-dd-network.fnc:24` |
| `DNgateway` | `DDngateway` | `docker-dd-network.fnc:31` |
| `DNsubnet` | `DDnsubnet` | `docker-dd-network.fnc:38` |
| `DNnode` | `DDnnode` | `docker-dd-network.fnc:43` |
| `DNid` | `DDnid` | `docker-dd-network.fnc:11` |
| `DDvol` | (commented out) | `docker-dd-common.fnc:319-324` |

Additionally, the following functions are implemented but absent from the help text (`DDh`) and README:
- `DDkill` (`docker-dd-common.fnc:188`) — force-removes dead/restarting containers
- `DDzsh` (`docker-dd-common.fnc:236`) — exec into container with `/bin/zsh`
- `DDrun` (`docker-dd-common.fnc:230`) — runs a container from a selected image

These are recorded here as facts. Resolution (rename implementation or rename docs) is a future decision for the project owner.
