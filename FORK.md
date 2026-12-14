# T3 Code Luca (fork)

Personal fork of [pingdotgg/t3code](https://github.com/pingdotgg/t3code). It ships its own Windows
desktop app, **T3 Code Luca**, which installs and runs side by side with the official T3 Code.

## What differs from upstream

Every fork-specific line is marked with a `// fork` comment (`git grep -n "// fork"`).

| What | Official | This fork |
| --- | --- | --- |
| App ID / Windows AppUserModelId | `com.t3tools.t3code` | `com.lucazilio.t3code` |
| Product and executable name | `T3 Code (Beta)` | `T3 Code Luca` |
| Install folder | `%LOCALAPPDATA%\Programs\t3code` | `%LOCALAPPDATA%\Programs\t3code-luca` |
| Electron profile | `%APPDATA%\t3code-v2` | `%APPDATA%\t3code-luca` |
| T3 home (settings, DB, logs, sign-in) | `~\.t3` | `~\.t3-luca` |
| CLI command on Windows | `t3` | `t3luca` |
| Updates | pingdotgg releases | this repository's releases |

## Releasing

Versions are `X.Y.Z-luca.N`: `X.Y.Z` is the upstream version in `apps/desktop/package.json` that the
fork is based on, and `N` counts fork releases on that base (restart at 1 after merging a new
upstream version).

```sh
git tag v0.1.15-luca.1
git push origin v0.1.15-luca.1
```

`.github/workflows/fork-release.yml` builds the Windows x64 installer on GitHub Actions and
publishes it, with the auto-update feed, on a GitHub Release. Installed apps pick up the new
version on their own. To build without publishing, run the workflow by hand (Actions → Fork
release → Run workflow) and download the installer from the run's artifacts.

The installer is unsigned, so Windows SmartScreen warns about an unknown publisher on first run
("More info" → "Run anyway").

Upstream workflows are disabled in this repository's Actions settings; only `Fork release` runs.

## Staying up to date with upstream

```sh
git fetch upstream
git merge upstream/main
```

Conflicts, if any, are on the `// fork` lines above.

## Known limits

- SSH remote environments download the server matching the app version from the official
  releases, which have no `-luca` versions, so remote-over-SSH setup does not work with this build.
- `t3 service install` (background service) uses the same Windows task name as the official app;
  do not install the service from both.
