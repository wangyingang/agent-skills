---
name: sbvm
description: Manage local sing-box versions with the installed `sbvm` CLI. Use when Codex needs to inspect remote `SagerNet/sing-box` releases, install a precompiled release into `~/.sbvm`, list installed versions, run an installed release directly from `~/.sbvm` without changing the active global binary, switch the active `sing-box` binary in `~/.local/bin`, or remove an installed version.
---

# sbvm

Verify the command exists before using the skill:

```bash
command -v sbvm
```

For installation, PATH or connectivity issues, run:

```bash
sbvm --json doctor
```

This checks the local directories, PATH state, GitHub API reachability, and whether `GITHUB_TOKEN` is available. Public release reads work without auth. Set `GITHUB_TOKEN` only if a higher GitHub API rate limit is needed.

Use this command to discover remote versions:

```bash
sbvm --json ls-remote
```

Use `--limit` and `--release` when you want a narrower list:

```bash
sbvm --json ls-remote --limit 20 --release
```

Use this command to inspect the current active version:

```bash
sbvm --json current
```

For local versions use `sbvm --json ls` or `sbvm --json current`. Query `ls-remote` only for remote release information.

Use this install and switch path when the user explicitly wants a version change:

1. Run `sbvm --json install <release>`.
2. Run `sbvm --json ls`.
3. Run `sbvm --json use <release>`.
4. Optionally run `~/.local/bin/sing-box version` to verify the activated binary.

Use this direct-run path when the user needs a different installed release for repo-local validation, migration checks, or one-off comparisons, but does not want to change the active global binary:

1. Run `sbvm --json ls`.
2. If needed, run `sbvm --json install <release>`.
3. Find the installed binary under `~/.sbvm/versions/<release>/`.
4. Run that binary directly for the task instead of `sbvm use`.

Example:

```bash
find "$HOME/.sbvm/versions/v1.13.9" -type f -name sing-box
"$HOME/.sbvm/versions/v1.13.9/sing-box-v1.13.9-darwin-arm64/sing-box" version
```

Behavior notes:

- `sbvm install <release>` downloads only a precompiled release asset and stores it under `~/.sbvm/versions/<release>/`.
- Each installed release keeps its own `sing-box` binary under a platform-specific subdirectory inside `~/.sbvm/versions/<release>/`.
- `sbvm ls-remote` shows up to `20` versions by default.
- `sbvm ls-remote --limit <N>` changes the number of versions shown.
- `sbvm ls-remote --release` excludes prereleases.
- `sbvm install latest` resolves GitHub's latest non-prerelease release.
- `sbvm use <release>` copies the installed binary into `~/.local/bin/sing-box` by default.
- `sbvm use <release> --link` creates a symlink instead of copying.
- `sbvm uninstall <release>` removes an installed version, but refuses to remove the currently active one.

Use the raw escape hatch only when a high-level command is missing:

```bash
sbvm --json request /repos/SagerNet/sing-box/releases/latest
```

Do not do these actions without explicit user approval:

- Run `sbvm use <release>` just to borrow another version for a single repo-local check when a direct binary run would do.
- Run `sbvm use <release> --force` when `~/.local/bin/sing-box` is not already managed by `sbvm`.
- Run `sbvm uninstall <release>` for a version the user may still rely on.
- Replace a user-managed `sing-box` binary just to "sync" local state.

Examples:

```bash
sbvm --json doctor
sbvm --json ls-remote
sbvm --json install v1.13.9
```

```bash
sbvm --json ls-remote --limit 20 --release
sbvm --json ls
sbvm --json use v1.13.9
~/.local/bin/sing-box version
```

```bash
sbvm --json ls
find "$HOME/.sbvm/versions/v1.13.9" -type f -name sing-box
"$HOME/.sbvm/versions/v1.13.9/sing-box-v1.13.9-darwin-arm64/sing-box" version
```

```bash
sbvm --json current
sbvm --json request /repos/SagerNet/sing-box/releases/tags/v1.13.9
sbvm --json uninstall v1.12.8
```
