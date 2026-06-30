# Implementation Specification Summary

## Architecture

docker-dd is a three-file shell function library. Each file corresponds to a Docker resource category:

| File | Resource | Function prefix (actual) |
|---|---|---|
| `docker-dd-common.fnc` | Containers + Images + Help | `DD` |
| `docker-dd-network.fnc` | Networks | `DDn` |
| `docker-dd-volume.fnc` | Volumes | `DV` |

## Core Pattern

Every interactive function follows this pattern:

```sh
function DDxxx() {
    id=$(DDid)                    # or DDidi / DDnid / DVid — calls peco
    if [ ! -z "$id" ] ; then     # guard: skip if user cancelled peco
        docker <command> ${id}
    fi
}
```

The ID-selection functions call `peco` on `docker ps` / `docker images` / etc. output. If the user cancels (Ctrl-C or Esc in peco), `$id` is empty and the outer function does nothing. Source: `docker-dd-common.fnc:139-145`.

## ID Selector Functions

These return a single ID/name and are called by action functions:

| Selector | Queries | Returns | File:line |
|---|---|---|---|
| `DDid` | `docker ps` (running) | Container ID | `common.fnc:195` |
| `DDidi` | `docker images` | Image ID | `common.fnc:220` |
| `DDnid` | `docker network ls` | Network ID | `network.fnc:11` |
| `DVid` | `docker volume ls` | Volume name | `volume.fnc:11` |

## Display Functions (no peco)

These run unconditionally and format output with ANSI colors:

- `DD` (`common.fnc:64`) — Groups containers by status: Up / Stopped (Exited) / Stopped (Created) / Dead / Restarting. Uses AWK with ANSI escape sequences.
- `DDimages` (`common.fnc:111`) — Lists images with tab-aligned color-coded columns.
- `DDi` (`common.fnc:123`) — Raw `docker images` output.
- `DDps` (`common.fnc:131`) — Raw `docker ps` output.
- `DDpsa` (`common.fnc:135`) — Raw `docker ps -a` output.
- `DDstopa` (`common.fnc:153`) — Stops ALL running containers (no peco, no guard).
- `DDrma` (`common.fnc:164`) — Removes all stopped/paused/exited/dead containers (no peco).
- `DDrmia` (`common.fnc:212`) — Removes ALL images (no peco, destructive).
- `DDnone` (`common.fnc:216`) — Removes only `<none>` tagged images.
- `DV` (`volume.fnc:7`) — Raw `docker volume ls`.
- `DVrma` (`volume.fnc:24`) — Removes ALL volumes (no peco, destructive).
- `DDn` (`network.fnc:7`) — Raw `docker network ls`.

## Special Behaviors

### DDip (`common.fnc:305`)
Two-step IP resolution:
1. Try `{{ .NetworkSettings.IPAddress }}` (default bridge mode)
2. If empty, resolve via `{{ .HostConfig.NetworkMode }}` then `{{ .NetworkSettings.Networks.<mode>.IPAddress }}`

This handles containers in custom networks where the default IPAddress field is empty.

### DDmyadmin (`common.fnc:266`)
Calls `DDip` to get the selected container's IP, then runs `phpmyadmin/phpmyadmin` image with `PMA_HOST` set to that IP on port 8080.

### DDrm (`common.fnc:157`)
Filters `docker ps -a` for `Created`, `Dead`, or `Exited` status before showing peco — prevents accidentally removing running containers.

### DDkill (`common.fnc:188`)
Filters for `Dead` or `Restarting` status, then force-removes with `docker rm -f`. Not shown in help text or README (undocumented function).

### DDrma (`common.fnc:164`)
Uses `--filter` flags to collect containers in restarting/paused/exited/dead state, then removes them. Guards with `[ ! -z ${containers} ]`.

## Undocumented Functions (implemented, not in help/README)

| Function | Description | Line |
|---|---|---|
| `DDkill` | Force-remove dead/restarting containers | `common.fnc:188` |
| `DDzsh` | `docker exec -it <id> /bin/zsh --login` | `common.fnc:236` |
| `DDrun` | `docker run -v $(pwd):/root/DIR -itd <id>` | `common.fnc:230` |
| `DDrma` (bulk) | Scoped bulk remove (filter-based) | `common.fnc:164` |

## Commented-Out Functions

- `DDvol` (`common.fnc:319-324`) — Was going to list volumes of a container. The comment in README says "List volumes of a container mounted" but the implementation is commented out.

## Shell Compatibility Note

Files declare `#!/bin/sh` but use `function` keyword syntax (`function DDxxx() { ... }`), which is not POSIX sh syntax. This works in bash and zsh. Sourcing these files in a strict `/bin/sh` (e.g., dash) will fail. Source: `docker-dd-common.fnc:1`, `docker-dd-common.fnc:3`.
