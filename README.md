# qazwsx-overlay

Personal Gentoo overlay (`repo-name = qazwsx`, masters `gentoo`).

## Usage

`/etc/portage/repos.conf/qazwsx.conf`:

```ini
[qazwsx]
location = /var/db/repos/qazwsx
sync-type = git
sync-uri = git@github.com:dimid/qazwsx-overlay.git
auto-sync = yes
```

The repository is private, so the user running `emaint sync` (normally root)
needs an SSH key with read access to it.

## Packages

### app-containers/containerd

Gentoo's containerd plus a patch that lets the btrfs snapshotter read snapshot
usage from btrfs quota accounting (simple quotas, Linux 6.7+) instead of
recursively walking every snapshot on every stats pass
([containerd#13967](https://github.com/containerd/containerd/issues/13967)).

Overlay revisions start at `-r100` (bumped as `-r101`, ...) so they always win over the matching `::gentoo`
revision. `containerd --version` shows the revision as `<git sha>+qgroup1`,
where `PATCHSET_ID` is bumped whenever the patch changes.

Enable in `/etc/containerd/config.toml`:

```toml
[plugins."io.containerd.snapshotter.v1.btrfs"]
  usage_mode = "auto"   # auto | qgroup | walk | none
```

and on the filesystem: `btrfs quota enable --simple <mountpoint>`.

Migrated from `cono/gentoo-portage` @ 3718ed9.

## Conventions

- Thin manifests (DIST only): `ebuild <pkg>.ebuild manifest` or `pkgdev manifest`.
- Check before pushing: `pkgcheck scan --net`.
