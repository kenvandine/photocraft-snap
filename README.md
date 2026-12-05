# photocraft-snap

Snap packaging for [PhotoCraft](https://getartcraft.com/apps/photocraft), an image editor for photos and layered Photoshop (PSD) documents,
from the open-source [ArtCraft](https://getartcraft.com/) Crafting Apps.
Upstream: <https://github.com/storytold/photocraft>.

The snap repackages the official upstream Linux release tarball
(checksum-verified against the release's `SHA256SUMS.txt`) for amd64 and arm64.

```sh
sudo snap install photocraft
photocraft          # desktop app
photocraft.cli      # headless CLI / MCP server
```

### Memory detection for large files

PhotoCraft checks the memory limits of its cgroup and its ancestors before
opening large files. Both the desktop app and CLI use the read-only
`sys-fs-cgroup` plug to read those limits without bypassing them. If the plug is
disconnected on a revision that provides it, connect it and verify access on a
cgroup v2 system:

```sh
sudo snap connect photocraft:sys-fs-cgroup
snap run --shell photocraft -c 'cat /sys/fs/cgroup/cgroup.controllers /sys/fs/cgroup/cgroup.subtree_control'
```

## Workflows

- **Build and publish** (`build.yml`): builds the snap on amd64 and arm64 for
  every push and pull request. Pushes to `main` release to `candidate`; a manual run
  can pick any channel (leave it empty to only build).
- **Check upstream release** (`check-upstream.yml`): runs every 6 hours, and when
  a newer upstream release exists it bumps `version` in `snap/snapcraft.yaml`,
  commits to `main` and releases a new build to `candidate`.

## Setup

1. Register the name: `snapcraft register photocraft`.
2. Export store credentials and save them as the `STORE_LOGIN`
   repository secret:
   `snapcraft export-login --snaps photocraft --channels edge,candidate,beta,stable --acls package_access,package_push,package_release -`
3. Before publishing a revision with `sys-fs-cgroup`, request Snap Store
   approval for the `system-files` plug (read-only `/sys/fs/cgroup`) and
   auto-connection so memory detection works without manual setup.
