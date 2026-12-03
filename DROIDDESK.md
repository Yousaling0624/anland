# DroidDesk maintenance branch

This fork tracks [SuperTurtleDev/anland](https://github.com/SuperTurtleDev/anland)
`main` (Anland 6.x). DroidDesk builds its Linux-window integration against 6.x,
so this branch exists to publish pinned, stably signed artifacts alongside
DroidDesk releases.

- Branch: `droiddesk`
- Workflow: `.github/workflows/droiddesk-build.yml`
- Rolling release: `droiddesk-latest` (prerelease)
- Artifacts: `anland-wayland.apk`, `anland-awl.zip`, `anlandx.tar.gz`,
  `anland-awllib.aar`, `ANLAND_VERSION.txt`, `SHA256SUMS.txt`

The Anland sources are kept as close to upstream as possible; this branch only
adds the packaging/signing workflow. Functional Anland changes belong upstream
or in a clearly documented patch commit here.

## Updating from upstream

```sh
git fetch upstream main
git checkout droiddesk
git rebase upstream/main
git push --force-with-lease origin droiddesk
```

(Pushing to `droiddesk` rebuilds and refreshes `droiddesk-latest`.)

If `upstream` is not configured:

```sh
git remote add upstream https://github.com/SuperTurtleDev/anland.git
```

## Signing

`app/debug.keystore` is not committed. CI restores it from the
`ANLAND_KEYSTORE_BASE64` repository secret (alias/password `anland`, matching
the upstream Makefile defaults) so `com.anlandnext` upgrades keep the same
signature. Keep that secret backed up; losing it forces users to uninstall and
reinstall the host APK.

## License

Anland is GPL-3.0. Binary artifacts are published together with the exact
source commit in `ANLAND_VERSION.txt`; the corresponding source is this public
branch at that commit.
