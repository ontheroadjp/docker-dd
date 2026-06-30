# Consistency Checks

## Overview

Because this project has no automated tests or CI, consistency must be checked manually. This document defines the key areas where divergence can occur.

## 1. Help text vs. implemented functions

**Where to check:**
- `docker-dd-common.fnc:6-59` — `DDh()` help text
- `docker-dd-common.fnc:64-339` — actual function implementations
- `docker-dd-network.fnc:7-48` — network implementations
- `docker-dd-volume.fnc:7-39` — volume implementations

**Known inconsistencies (as of initial commit):**

| Help text shows | Actual function name | Status |
|---|---|---|
| `DN` | `DDn` | Mismatch |
| `DNrm` | `DDnrm` | Mismatch |
| `DNinspect` | `DDninspect` | Mismatch |
| `DNgateway` | `DDngateway` | Mismatch |
| `DNsubnet` | `DDnsubnet` | Mismatch |
| `DNnode` | `DDnnode` | Mismatch |
| `DNid` | `DDnid` | Mismatch |
| `DDvol` | (commented out at :319) | In help, absent in code |
| `DDkill` | `DDkill` (:188) | In code, absent from help |
| `DDzsh` | `DDzsh` (:236) | In code, absent from help |
| `DDrun` | `DDrun` (:230) | In code, absent from help |

## 2. README vs. implemented functions

**Where to check:**
- `README.md:40-84` — command table
- Actual `.fnc` files

**Known inconsistencies:**
- README uses `DN*` prefix for network commands; actual functions use `DDn*`
- `DDvol` listed in README table but commented out in code
- `DVrma` implemented in `docker-dd-volume.fnc:24` but not in README table

## 3. Sourcing order dependency

`DDmyadmin` (common.fnc:266) calls `DDip`, which calls `DDid`. These are all in `docker-dd-common.fnc`, so sourcing order within that file matters. Current order is correct.

No cross-file function dependencies were found (network and volume files do not call functions from common.fnc).

## Consistency Check Procedure

When adding or renaming a function:
1. Update the function name in `docker-dd-*.fnc`
2. Update `DDh()` in `docker-dd-common.fnc:6-59`
3. Update the README command table
4. Update `docs/L1_project/project_overview.md` (function list)
5. Update `docs/L3_implementation/specification_summary.md` if behavior changes
