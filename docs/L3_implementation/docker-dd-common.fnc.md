# docker-dd-common.fnc

## Purpose

Main function library for docker-dd. Provides interactive and bulk operations on containers and images, plus a help display. Sourced directly into the user's shell (bash or zsh).

## Function Overview

### Display functions (no fzf, run unconditionally)

| Function | Description |
|---|---|
| `DDh` / `DDhelp` | Print command reference (EOF heredoc) |
| `DD` | List containers grouped by status with ANSI color (Up / Exited / Created / Dead / Restarting) via AWK |
| `DDimages` | Color-aligned image list via AWK |
| `DDi` | Raw `docker images` minus header |
| `DDps` | Raw `docker ps` minus header |
| `DDpsa` | Raw `docker ps -a` minus header |
| `DDstopa` | Stop ALL running containers (`docker stop $(docker ps -a -q)`) — no fzf, no guard |
| `DDrma` | Remove all stopped/paused/exited/dead containers via `--filter` flags — no fzf, guarded by `[ ! -z ${containers} ]` |
| `DDrmia` | Remove ALL images — no fzf, destructive |
| `DDnone` | Remove only `<none>`-tagged images via AWK filter |

### ID selector functions (call fzf, return one ID)

| Function | Queries | Returns | Line |
|---|---|---|---|
| `DDid` | `docker ps` (running) | Container ID (field 1) | `196` |
| `DDidi` | `docker images` | Image ID (field 3) | `221` |

### Interactive action functions (call DDid / DDidi, or call fzf directly)

| Function | fzf source | Docker command | Line |
|---|---|---|---|
| `DDstart` | `docker ps -a` filtered for `Exited` | `docker start` | `139` |
| `DDstop` | `docker ps` | `docker stop` | `146` |
| `DDrm` | `docker ps -a` filtered for Created/Dead/Exited | `docker rm` | `157` |
| `DDdown` | `docker ps` | `docker stop` + `docker rm` | `179` |
| `DDkill` | `docker ps -a` filtered for Dead/Restarting | `docker rm -f` | `188` (undocumented) |
| `DDrmi` | `docker images` | `docker rmi` | `205` |
| `DDlogs` | `docker ps -a` | `docker logs` | `288` |
| `DDhistory` | `docker images` | `docker history` | `294` |
| `DDinspect` | `docker ps -a` | `docker inspect \| less` | `300` |
| `DDrun` | via `DDidi` | `docker run -v $(pwd):/root/DIR -itd` | `230` (undocumented) |
| `DDzsh` | via `DDid` | `docker exec -it … /bin/zsh --login` | `236` (undocumented) |
| `DDbash` | via `DDid` | `docker exec -it … /bin/bash --login` | `242` |
| `DDsh` | via `DDid` | `docker exec -it … /bin/sh --login` | `248` |
| `DDmysql` | via `DDid` | `docker exec -it … mysql -u root -proot` | `254` |
| `DDmongo` | via `DDid` | `docker exec -it … mongo -u root -p` | `260` |
| `DDmyadmin` | via `DDip` | `docker run … phpmyadmin/phpmyadmin` on port 8080 | `266` |
| `DDstats` | via `DDid` | `docker stats` | `276` |
| `DDtop` | via `DDid` | `docker top` | `282` |
| `DDip` | via `DDid` | Two-step IP resolution (see below) | `306` |
| `DDhosts` | via `DDid` | `docker exec -it … cat /etc/hosts` | `325` |
| `DDenv` | via `DDid` | `docker exec -it … env` | `332` |

## Core Pattern

Every interactive function follows this guard:

```sh
id=$(... | fzf | ...)
if [ ! -z "$id" ] ; then
    docker <command> ${id}
fi
```

If the user cancels fzf (Esc / Ctrl-C), `$id` is empty and the Docker command is skipped.

## Special Behaviors

### DDip (line 306)
Two-step IP resolution:
1. Try `{{ .NetworkSettings.IPAddress }}` (default bridge)
2. If empty, resolve via `{{ .HostConfig.NetworkMode }}` → `{{ .NetworkSettings.Networks.<mode>.IPAddress }}`

Handles containers in custom networks where the default IPAddress field is empty.

### DDrm (line 157)
Pre-filters `docker ps -a` for `Created | Dead | Exited` before fzf — prevents accidental removal of running containers.

### DDkill (line 188)
Pre-filters for `Dead | Restarting`, then force-removes with `docker rm -f`. Not listed in `DDh` help output (undocumented).

## Commented-Out Function

`DDvol` (lines 319–324) — was intended to list volumes of a container. Commented out; README still mentions it.

## Shell Compatibility

Declares `#!/bin/sh` but uses `function` keyword syntax — requires bash or zsh. Sourcing under strict POSIX sh (dash) will fail.

## Runtime Dependency

Requires `fzf` to be installed and available in `$PATH` for all interactive selection functions. Without it, fzf produces no output and the Docker command is silently skipped by the guard.

## 変更履歴（git log より自動生成）

- cc76934 feat(#2): replace peco with fzf as interactive selector
- 0e49638 initial
