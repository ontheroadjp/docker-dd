# CLAUDE.md — AI Guidance for docker-dd

This is the single source of truth for AI agents working in this repository.
`AGENTS.md` is a symlink to this file.

## Project Summary

docker-dd is a three-file shell function library (`*.fnc`) that wraps Docker CLI commands with interactive container/image/network/volume selection via peco. Users source the files into their shell profile. There is no build step, no package manager, and no CI/CD.

## Custom / Command の使い分け（AI向けルール）

- `task.md`: ドキュメント変更を伴う実装に特化。issue 自動生成〜実装〜ドラフト PR 作成まで。docs/* は変更しない。
- `patch.md`: ドキュメント変更を伴わない軽微な修正に特化。issue/PR 不要。branch + commit → ユーザーが main へマージ。スコープが広がった場合は /task へエスカレーション。
- `docs-sync.md`: git diff を事実として docs を最小更新し、ドラフト PR を公開する。HARD STOP 時は /init-docs を要求して終了する。
- `init-docs.md`: repo の実態把握と設計ドキュメント再構築。重い初期化。docs-sync が説明不能になった時点でここに戻る。

## Local Tooling Environment

Observed by /init-docs on 2026-07-01:
- gh: 2.95.0 (`/usr/bin/gh`)
- gh auth: logged in to github.com as `ontheroadjp` (keyring). Active account: true. SSH protocol.
- node: v24.16.0 (managed by mise)
- npm: 11.13.0 (managed by mise)
- Node runtime manager hints: mise detected via node binary path. No `mise.toml`, `.nvmrc`, `.node-version`, or `.tool-versions` in project root.

Notes:
- If `gh` operations fail with API schema or compatibility errors, check `gh --version` first. Prefer upgrading `gh` when possible; if upgrading is impossible, use an equivalent `gh api` REST call or GitHub Web UI for the affected operation.
- Before npm operations, run `node --version` and `npm --version` to confirm Node.js and npm are available in the current shell. This also initializes Node.js in lazy-loaded runtime manager environments such as mise.
- Do not install or upgrade `gh`, Node.js, or npm automatically without explicit user confirmation.

## Key Constraints

- **No build or test commands exist.** Verification is manual: source the modified `.fnc` file and test the function against a running Docker daemon.
- **Shell compatibility**: Files use `function` keyword syntax, which requires bash or zsh. Strict POSIX sh (dash) will reject them despite the `#!/bin/sh` shebang.
- **Network function naming discrepancy**: Documented as `DN*` but implemented as `DDn*`. Do not "fix" this without explicit user instruction — it is a known issue recorded in `docs/L0_concept/policy.md`.

## Key Documentation Paths

| Document | Purpose |
|---|---|
| `docs/L0_concept/concept.md` | Why this project exists; design constraints |
| `docs/L0_concept/policy.md` | Design policy; known naming discrepancies |
| `docs/L1_project/project_overview.md` | Full verified function list with line references |
| `docs/L2_development/consistency_checks.md` | Where docs vs. implementation diverge |
| `docs/L3_implementation/specification_summary.md` | Function patterns and special behaviors |
