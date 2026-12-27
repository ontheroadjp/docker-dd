# Project Overview

## Purpose

docker-dd is a shell function library that wraps Docker CLI commands with interactive container/image/volume/network selection via [fzf](https://github.com/junegunn/fzf). It eliminates the need to manually copy-paste IDs before running Docker operations.

Source: `README.md:1-8`, `docker-dd-common.fnc:6-59` (help text).

## Technology Stack

| Item | Value | Source |
|---|---|---|
| Language | POSIX sh (sourced as bash/zsh functions) | `docker-dd-common.fnc:1`, `docker-dd-network.fnc:1`, `docker-dd-volume.fnc:1` |
| Package manager | None | No manifest file in repo |
| Runtime dependencies | Docker, fzf | `README.md:12-13` |
| CI/CD | PR gate with zero registered jobs | `.github/workflows/ci-gate.yml` |
| Tests | None | No test files in repo |

## Source Files

| File | Responsibility |
|---|---|
| `docker-dd-common.fnc` | Container and image management (DD* prefix); also includes the help function |
| `docker-dd-network.fnc` | Docker network operations (DDn* prefix in implementation) |
| `docker-dd-volume.fnc` | Docker volume operations (DV* prefix) |

## Implemented Commands (verified from source)

### Container management (`docker-dd-common.fnc`)

| Function | Docker equivalent | Line |
|---|---|---|
| `DD` | `docker ps -a` with color-coded status groups | :64 |
| `DDimages` | `docker images` formatted | :111 |
| `DDi` | `docker images` raw | :123 |
| `DDps` | `docker ps` | :131 |
| `DDpsa` | `docker ps -a` | :135 |
| `DDstart` | `docker start <id>` | :139 |
| `DDstop` | `docker stop <id>` | :146 |
| `DDstopa` | `docker stop $(docker ps -a -q)` | :153 |
| `DDrm` | `docker rm <id>` | :157 |
| `DDrma` | Remove all stopped/dead/exited containers | :164 |
| `DDdown` | `docker stop <id> && docker rm <id>` | :179 |
| `DDkill` | `docker rm -f <id>` (dead/restarting) | :188 |
| `DDid` | Returns selected container ID | :195 |
| `DDrmi` | `docker rmi <id>` | :205 |
| `DDrmia` | `docker rmi $(docker images -q)` | :212 |
| `DDnone` | Remove `<none>` images | :216 |
| `DDidi` | Returns selected image ID | :220 |
| `DDrun` | `docker run -v $(pwd):/root/DIR -itd <id>` | :230 |
| `DDzsh` | `docker exec -it <id> /bin/zsh` | :236 |
| `DDbash` | `docker exec -it <id> /bin/bash` | :242 |
| `DDsh` | `docker exec -it <id> /bin/sh` | :248 |
| `DDmysql` | `docker exec -it <id> mysql -u root -proot` | :254 |
| `DDmongo` | `docker exec -it <id> mongo -u root -p` | :260 |
| `DDmyadmin` | Run phpmyadmin container connected to selected container | :266 |
| `DDstats` | `docker stats <id>` | :276 |
| `DDtop` | `docker top <id>` | :281 |
| `DDlogs` | `docker logs <id>` | :287 |
| `DDhistory` | `docker history <id>` | :293 |
| `DDinspect` | `docker inspect <id>` | :299 |
| `DDip` | Show IP address of selected container | :305 |
| `DDhosts` | `docker exec -it <id> cat /etc/hosts` | :325 |
| `DDenv` | `docker exec -it <id> env` | :332 |

### Network management (`docker-dd-network.fnc`)

| Function | Docker equivalent | Line |
|---|---|---|
| `DDn` | `docker network ls` | :7 |
| `DDnid` | Returns selected network ID | :11 |
| `DDnrm` | `docker network rm <id>` | :17 |
| `DDninspect` | `docker network inspect <id>` | :24 |
| `DDngateway` | Show Gateway IP of selected network | :31 |
| `DDnsubnet` | Show Subnet of selected network | :37 |
| `DDnnode` | List containers connected to selected network | :43 |

### Volume management (`docker-dd-volume.fnc`)

| Function | Docker equivalent | Line |
|---|---|---|
| `DV` | `docker volume ls` | :7 |
| `DVid` | Returns selected volume name | :11 |
| `DVrm` | `docker volume rm <name>` | :17 |
| `DVrma` | `docker volume rm $(docker volume ls -q)` | :24 |
| `DVinspect` | `docker volume inspect <name>` | :27 |
| `DVmp` | Show mountpoint path of selected volume | :34 |
