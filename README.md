# unreal-actions

GitHub Actions for Unreal Engine projects, grouped by what they work on.

`plugin/` covers code plugins sold on Fab: it checks a plugin against Fab's requirements, builds
its source zip the way Epic does, on Windows and a Mac, runs its tests, releases it, publishes its
docs, and keeps its README badges current.
`commits/` checks commit messages and works out version numbers from them. `game/` runs in a game
repository: it brings in private plugins' releases.

## Plugins

`.github/workflows/ci.yml` in the plugin's repository:

```yaml
name: CI

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.event_name }}-${{ github.ref }}
  # Pushes to main run to the end: the one that merges the release pull request makes the release.
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  plugin:
    uses: KhaosSystems/unreal-actions/.github/workflows/plugin.yml@v1
    permissions:
      contents: write # releases and badges
      issues: write # release-please's labels
      pull-requests: write # the release pull request
    with:
      engine-versions: '["5.8"]'
      release-please: true
    secrets:
      discord-webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
```

With `release-please-config.json` beside it, at the repository root:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "release-type": "simple",
  "include-component-in-tag": false,
  "pull-request-title-pattern": "chore: release ${version}",
  "changelog-sections": [
    { "type": "feat", "section": "Added" },
    { "type": "fix", "section": "Fixed" },
    { "type": "perf", "section": "Changed" },
    { "type": "revert", "section": "Changed" }
  ],
  "packages": {
    ".": { "extra-files": [{ "type": "json", "path": "MyPlugin.uplugin", "jsonpath": "$.VersionName" }] }
  }
}
```

and `.release-please-manifest.json` with the latest release, `{ ".": "1.1.0" }`, or `0.0.0` before
the first.

The plugin needs a `PlatformAllowList` on every module, a `Config/FilterPlugin.ini`, a copyright
notice with the year and the descriptor's `CreatedBy` on the first line of every source file (such as
`// Copyright 2026 Example Studio. All Rights Reserved.`), and tests named `<Plugin>.<Area>.<Case>`.
The first run says what is missing.

**Warnings fail the build**, on Windows and on the Mac: Fab's review wants a plugin that builds with
no consequential warnings, and its Mac build turns many of them into errors that MSVC never raises.
Every warning in the plugin's own sources is an annotation on the line; `allow-warnings: true` in
`with:` lets them through. Fab builds for every platform a module's `PlatformAllowList` allows, so a
plugin whose modules allow Mac is built on the Mac machine too; `mac-build-runner: ''` turns that off.

**Commits** are [conventional commits](https://www.conventionalcommits.org), such as
`fix: crash when saving` or `feat(ui): outline panel`; every pull request and push checks them.

**Release:** once `main` passes, [release-please](https://github.com/googleapis/release-please)
opens or updates the release pull request, `chore: release X.Y.Z`. It sets `VersionName` in the
.uplugin and puts the version's section at the top of `CHANGELOG.md`, one line per commit subject:
`feat` under Added and a minor version, `fix` under Fixed and a patch, a breaking change (`feat!:`,
or a `BREAKING CHANGE:` footer) a major version. Commits of other types are left out. Edit the
lines in the pull request just before merging it; a later push to `main` rewrites them. Merging it
builds and tests that commit, tags it, and publishes the release with that section as its notes;
the run summary has the project file link and version notes to paste into the Fab publisher portal.
`Version` in the zips is worked out from `VersionName`. The pull request runs no checks of its own:
it is made with the run's token, whose pull requests start no workflows.

Without `release-please`, a release is Actions > CI > Run workflow on `main` with `release: ${{
inputs.release == true }}` in `with:` and a *Release the next version* input; the version comes from
the commits the same way. Pushing a `vX.Y.Z` tag yourself works either way.

| Action | |
| --- | --- |
| [`plugin/package`](plugin/package/action.yml) | Fab checks, then the source zip Fab is given, per engine version. |
| [`plugin/build`](plugin/build/action.yml) | BuildPlugin on that zip against a Launcher-installed engine, on Windows or a Mac, plus a strict-includes pass. Fails on any warning in the plugin. |
| [`plugin/test`](plugin/test/action.yml) | The plugin's automation tests in a headless editor. |
| [`plugin/release`](plugin/release/action.yml) | GitHub release, the `release` branch games follow, and the Fab checklist. |
| [`plugin/docs`](plugin/docs/action.yml) | Builds `Docs` into a docs bundle and checks it; for a release, zips it. |
| [`plugin/publish-docs`](plugin/publish-docs/action.yml) | Pushes a docs bundle to `KhaosSystems/docs-content`, which deploys the docs site. |
| [`plugin/badges`](plugin/badges/action.yml) | Tests, engine versions, lines of code and the Windows and Mac builds, for the README. Public repositories only. |
| [`commits/check`](commits/check/action.yml) | Fails when a commit message is not a conventional commit. |
| [`commits/next-version`](commits/next-version/action.yml) | The next semver version from the commits since the last release. |
| [`game/update-plugin`](game/update-plugin/action.yml) | In a game: a pull request that updates its copy of a private plugin to the latest release. |

[`plugin.yml`](.github/workflows/plugin.yml) chains them; they can also be used one by one, as
`KhaosSystems/unreal-actions/<group>/<action>@v1`.

### Docs

A plugin's docs live in `Docs/`, beside the `.uplugin`. `Config/FilterPlugin.ini` must list them:

```ini
[FilterPlugin]
/Docs/...
```

Khaos Docs shows `Docs/` in its documentation window, so buyers need it too. BuildPlugin, which
builds what Fab buyers download, ships it only when `FilterPlugin.ini` lists it, so packaging fails
without that line. Docs left in `Content/Docs` are no longer read; CI says to move them. A plugin
with no content ships without `Content/`: Fab declines an empty folder. Set `CanContainContent` to
`false` in its `.uplugin`.

With `publish-docs`, each release also publishes `Docs/` to
[docs.khaos.systems](https://docs.khaos.systems):

```yaml
    with:
      publish-docs: true
    secrets:
      docs-token: ${{ secrets.KHAOS_DOCS_TOKEN }}
```

The release builds a docs bundle from the released commit and checks it before publishing
anything. It attaches the bundle as `<Repo>-<version>-docs.zip` with a `.sha256`. Then the `docs`
job pushes it to `KhaosSystems/docs-content`, which deploys the site. That repository's README is
the contract.

`KHAOS_DOCS_TOKEN` is an organization secret: a fine-grained token owned by KhaosSystems, with
*Contents* read and write on `KhaosSystems/docs-content` and *Actions* read and write on
`KhaosSystems/website`. Create it before any plugin opts in. Two steps see it: the push, and on a
release the token check before the build. A release whose token is missing or expired fails there.

Every run checks the docs against the contract's rules: errors with `publish-docs`, warnings
without.

If the push fails, re-run the failed jobs. The release is left alone: the `docs` job pushes the same
bundle and replaces only that version's folder. `notify` runs again too, and posts only the docs
result.

To preview docs on the site, build a bundle from a checkout into the website's bundles folder:

```powershell
.\plugin\docs\New-DocsBundle.ps1 -PluginDir ..\MyPlugin -OutDir ..\website\docs\src\content\bundles -EngineVersions 5.8
```

It writes `unreal/<slug>/preview/` and prints any problems. If you set `DOCS_BUNDLES` for the site,
use that folder as `-OutDir`. The website's `docs/README.md` has the details.

### Badges

```markdown
[![CI](https://github.com/OWNER/REPO/actions/workflows/ci.yml/badge.svg)](https://github.com/OWNER/REPO/actions/workflows/ci.yml)
![Tests](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/OWNER/REPO/badges/tests.json)
![Unreal Engine](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/OWNER/REPO/badges/unreal.json)
![Lines of code](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/OWNER/REPO/badges/loc.json)
[![Release](https://img.shields.io/github/v/release/OWNER/REPO)](https://github.com/OWNER/REPO/releases)
[![Windows](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/OWNER/REPO/badges/windows.json)](https://github.com/OWNER/REPO/actions/workflows/ci.yml)
[![macOS](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/OWNER/REPO/badges/macos.json)](https://github.com/OWNER/REPO/actions/workflows/ci.yml)
```

The Windows and macOS badges list the engine versions that build, or the ones that failed in red.

### Using a plugin in a game

Add it as a submodule tracking its `release` branch, which only ever holds released, tested
versions:

```bash
git submodule add -b release https://github.com/OWNER/PLUGIN Plugins/PLUGIN
```

and let Dependabot open a pull request when it moves, in the game's `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: gitsubmodule
    directory: /
    schedule:
      interval: daily
    allow:
      - dependency-name: Plugins/MyStudio* # your plugins; third-party submodules stay put
```

A private plugin cannot be a submodule of a game whose builds and people cannot all read it. The
game keeps a copy in `Plugins/PLUGIN` instead and pulls each stable release as a pull request that
replaces the copy with the release's source package, in `.github/workflows/plugins.yml`:

```yaml
name: Plugin updates

on:
  schedule:
    - cron: '0 5 * * *'
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

jobs:
  update:
    runs-on: [self-hosted, Windows]
    strategy:
      fail-fast: false
      matrix:
        plugin: [OWNER/PLUGIN]
    steps:
      - uses: KhaosSystems/unreal-actions/game/update-plugin@v1
        with:
          plugin: ${{ matrix.plugin }}
          token: ${{ secrets.PLUGINS_TOKEN }}
```

`PLUGINS_TOKEN` is a fine-grained token for the plugins' owner with read-only *Contents* on the
plugin repositories. The game's own token opens the pull requests, so its repository must allow
GitHub Actions to create pull requests (Settings > Actions > General). The plugin repositories
know nothing of the games that use them.

## Build machine

Windows with the engine versions from the Epic Games Launcher, Visual Studio's C++ tools, and Git
and the GitHub CLI installed for all users (`winget install --id GitHub.cli --scope machine`).
Every job runs on it except the Mac build, so nothing runs on GitHub-hosted machines. Set up a
runner from an elevated PowerShell (`-WhatIf` first shows what it would do):

```powershell
.\runner\Install-BuildRunner.ps1 -Target my-org -Name unreal -RunnerGroup unreal -RunnerName gh-runner-windows-unreal-01
```

It runs the runner as a service under its own account, kept out of other runners' folders and
SteamCMD. Builds keep their caches in the runner's own workspace, never in the engine's
machine-wide defaults. `.\runner\Get-DiskReport.ps1` shows what is using the disk.

A Mac runner needs:

- the same engine versions from the Epic Games Launcher, installed by the user the runner runs as or
  in the default `/Users/Shared/Epic Games` (or `UE_ROOT_5_8` and so on pointing at them);
- Xcode, opened once to accept its license, and selected with `sudo xcode-select -s /Applications/Xcode.app`
  (the command line tools alone are not enough for UnrealBuildTool);
- PowerShell 7 (`brew install powershell`) as `pwsh`; run `./env.sh` in the runner's folder
  afterwards, so the runner service's `PATH` has it;
- the labels `self-hosted`, `macOS` and `unreal`, and a runner group that allows public repositories,
  since some plugins are public.

Its caches stay in the runner's workspace too, out of the default `~/.epic` folder.

For public repositories, require approval for workflows from all outside contributors (the
organization's Settings > Actions > General), and read a pull request before approving it. Both build
machines run code from a pull request once it is approved.

## Changing this repository

Callers use `@v1`; move that tag once a change has run on a real project. `plugin.yml` calls the
actions at `@v1` too, so a project pointed at `plugin.yml@my-branch` still runs the old actions. To
try a branch, also change each `KhaosSystems/unreal-actions/...@v1` in `plugin.yml` to `@my-branch`
(or to a temporary tag such as `v1-next`) in a commit, and revert it before merging.

`tests\Invoke-SelfTest.ps1` runs without an engine, under Windows PowerShell 5.1 and under
PowerShell 7 on a Mac; CI runs it on both. Scripts stay ASCII and Windows PowerShell 5.1 compatible,
and what the Mac build uses also runs under PowerShell 7, with paths built by `Join-Paths`.
