# docker-dd-volume.fnc

## Purpose

Volume operations for docker-dd. Provides display and interactive management of Docker volumes. Sourced into the user's shell alongside the other `.fnc` files.

## Functions

| Function | Type | Description | Line |
|---|---|---|---|
| `DV` | display | Raw `docker volume ls` | `7` |
| `DVid` | selector | fzf over `docker volume ls` → returns volume name (field 2) | `11` |
| `DVrm` | action | Remove selected volume (`docker volume rm`) | `17` |
| `DVrma` | action | Remove ALL volumes (`docker volume rm $(docker volume ls -q)`) — no fzf, destructive | `24` |
| `DVinspect` | action | Inspect selected volume (`docker volume inspect`) | `27` |
| `DVmp` | action | Show Mountpoint of selected volume via `docker volume inspect -f` | `33` |

## Core Pattern

Action functions call `DVid` to obtain the volume name, then guard with `[ ! -z "$id" ]`:

```sh
function DVrm() {
    id=$(DVid)
    if [ ! -z "$id" ] ; then
        docker volume rm $1 ${id}
    fi
}
```

`DVid` pipes `docker volume ls | tail -n +2 | fzf | awk '{print $2}'` — field 2 is the volume name (field 1 is the driver).

## DVrma

Bypasses fzf entirely: `docker volume rm $(docker volume ls -q)`. Destructive — removes all volumes unconditionally with no confirmation guard.

## Runtime Dependency

Requires `fzf` installed in `$PATH` for `DVid` (and all functions that delegate to it). Without it, selection returns empty and the Docker command is silently skipped.

## 変更履歴（git log より自動生成）

- cc76934 feat(#2): replace peco with fzf as interactive selector
- 0e49638 initial
