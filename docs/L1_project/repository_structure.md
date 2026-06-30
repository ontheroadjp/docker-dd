# Repository Structure

```
docker-dd/
├── docker-dd-common.fnc    # Container/image management functions (DD* prefix)
├── docker-dd-network.fnc   # Network management functions (DDn* prefix)
├── docker-dd-volume.fnc    # Volume management functions (DV* prefix)
├── README.md               # User-facing setup and command reference
├── .gitignore              # Ignores: .DS_Store, bk_* backups, *.zwc (zsh compiled)
└── docs/                   # AI-maintained project documentation (added by /init-docs)
    ├── .ai/
    │   └── repo.profile.json
    ├── L0_concept/
    │   ├── concept.md
    │   └── policy.md
    ├── L1_project/
    │   ├── project_overview.md
    │   └── repository_structure.md  ← this file
    ├── L2_development/
    │   ├── operation_model.md
    │   └── consistency_checks.md
    └── L3_implementation/
        └── specification_summary.md
```

## Flat structure rationale

The project is a single-purpose shell library with three files. There are no subdirectories, no build artifacts, and no configuration directories. The `.fnc` extension signals that these files are meant to be sourced (not executed), matching the installation instructions in `README.md:21-28`.

## File naming convention

- `docker-dd-*.fnc` — The `docker-dd-` prefix namespaces all source files. The `*.fnc` extension is used consistently, though it is not a standard POSIX extension; it is a project convention indicating "function library to be sourced."
- `docs/` — Added by `/init-docs` to hold AI-maintained documentation. Not part of the original repository structure.

## No-build-artifact policy

There is no `dist/`, `build/`, or `bin/` directory. The source files ARE the deliverable — users source them directly from their shell profile. Source: `README.md:21-28`.
