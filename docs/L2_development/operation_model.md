# Operation Model

## Installation

This is a shell function library, not an executable. There is no build step.

```bash
# Step 1: Clone the repository anywhere
git clone https://github.com/ontheroadjp/docker-dd.git

# Step 2: Add to your shell profile (.bash_profile, .bashrc, or .zshrc)
source /path/to/docker-dd/docker-dd-common.fnc
source /path/to/docker-dd/docker-dd-network.fnc
source /path/to/docker-dd/docker-dd-volume.fnc

# Step 3: Restart or reload the shell
source ~/.bashrc   # or ~/.bash_profile / ~/.zshrc
```

Source: `README.md:17-32`.

## Runtime Requirements

| Requirement | Purpose |
|---|---|
| Docker | The underlying engine all DD* functions call |
| fzf | Interactive fuzzy selector used in every interactive function |

Without `fzf`, any function that requires ID selection will silently skip execution (the `fzf` pipe returns empty, guarded by `if [ ! -z "$id" ]`).

## Development Workflow

There is no build, compile, or test command. The development workflow is:

1. Edit a `.fnc` file
2. Re-source it: `source docker-dd-common.fnc` (or restart shell)
3. Test manually by running the affected functions in a shell with a running Docker daemon

## Verifying Changes

Because there are no automated tests, verification is manual:
- Start a Docker container (`docker run -d nginx` etc.)
- Source the modified `.fnc` file
- Run the affected function and confirm the fzf picker appears and the correct Docker command is executed

## Pull request gate

GitHub Actions runs `.github/workflows/ci-gate.yml` on pull requests. The gate passes with zero registered jobs. Verify product behavior locally.
