# docker-dd-network.fnc

## Purpose

Network operations for docker-dd. Provides display and interactive management of Docker networks. Sourced into the user's shell alongside the other `.fnc` files.

## Functions

| Function | Type | Description | Line |
|---|---|---|---|
| `DDn` | display | Raw `docker network ls` | `7` |
| `DDnid` | selector | fzf over `docker network ls` → returns network ID (field 1) | `11` |
| `DDnrm` | action | Remove selected network (`docker network rm`) | `17` |
| `DDninspect` | action | Inspect selected network (`docker network inspect`) | `24` |
| `DDngateway` | action | Print Gateway IPv4 via `docker network inspect -f` | `31` |
| `DDnsubnet` | action | Print Subnet IPv4 via `docker network inspect -f` | `37` |
| `DDnnode` | action | List containers connected to selected network | `43` |

## Core Pattern

All action functions call `DDnid` to obtain the network ID, then guard with `[ ! -z "$id" ]`:

```sh
function DDnrm() {
    id=$(DDnid)
    if [ ! -z "$id" ] ; then
        docker network rm $1 ${id}
    fi
}
```

`DDnid` itself pipes `docker network ls | tail -n +2 | fzf | awk '{print $1}'`.

## Naming Note

Help text in `docker-dd-common.fnc` documents these functions as `DN*` (e.g., `DNrm`, `DNinspect`). The actual implementations use `DDn*` prefix. This is a known discrepancy recorded in `docs/L0_concept/policy.md` — do not "fix" without explicit user instruction.

## Runtime Dependency

Requires `fzf` installed in `$PATH` for `DDnid` (and all functions that delegate to it). Without it, selection returns empty and the Docker command is silently skipped.

## 変更履歴（git log より自動生成）

- cc76934 feat(#2): replace peco with fzf as interactive selector
- 0e49638 initial
