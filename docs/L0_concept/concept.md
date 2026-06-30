# Product Concept

## Purpose

docker-dd is a shell function library that eliminates the need to manually obtain container/image/network/volume IDs before running Docker commands.

Root problem: Almost all Docker subcommands require specifying a container ID or image ID as an argument. Users must run `docker ps` or `docker images` first, copy the ID, then run the actual command — a two-step flow for every operation.

docker-dd solves this by integrating [peco](https://github.com/peco/peco) (an interactive filter/selection tool) into each function. Instead of passing an ID argument, the user is presented with an interactive picker that queries the Docker daemon in real time.

Source: `docker-dd-common.fnc:140-145` (DDstart), `docker-dd-common.fnc:147-152` (DDstop) — both call `peco` on `docker ps` output to let the user select a container interactively.

## Target Users

Docker users who work from the shell and want to avoid the copy-paste friction of raw `docker` commands. Typical scenario: local development environments with multiple containers running simultaneously.

## Design Constraints

- **Shell-only, no runtime dependency**: The library is three plain `.fnc` files sourced into the user's shell. No build step, no package manager, no compiled binary.
- **Requires peco**: Every interactive selection function depends on `peco`. Without it, the selection step silently produces no output and the Docker command is skipped (guarded by `if [ ! -z "$id" ]`).
- **POSIX sh shebang, bash function syntax**: Files open with `#!/bin/sh` but use `function` keyword syntax. In practice, the library is designed to be sourced into an interactive bash or zsh session, not executed directly.
- **No installation script**: Users manually add `source` lines to `.bash_profile` or `.bashrc` (README.md:21-28).
- **Scope is local shell sessions only**: There is no daemon, no server, no network service. All functions are ephemeral helpers that invoke `docker` CLI.
