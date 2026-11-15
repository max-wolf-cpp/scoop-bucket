# Max Wolf's Scoop bucket

Scoop manifests for tools by Max Wolf. Packages use prebuilt Windows releases
from each project's official GitHub repository.

## Install

With [Scoop](https://scoop.sh/) and Git installed, add this bucket and install
Commander Wolf:

```powershell
scoop bucket add max-wolf https://github.com/max-wolf-cpp/scoop-bucket
scoop install max-wolf/cwolf
```

Launch the file manager from a terminal:

```powershell
cwolf
```

The complete release includes Fox Media Term and its native runtime libraries.
A Nerd Font is recommended for the default icons.

## Packages

| Package | Application | Platform | Command |
|---|---|---|---|
| [cwolf](bucket/cwolf.json) | [Commander Wolf](https://github.com/max-wolf-cpp/commander-wolf) — a dual-pane terminal file manager with Vim-style controls, Lua configuration, and rich previews | Windows x64 | `cwolf` |

## Update

Refresh the buckets and update Commander Wolf:

```powershell
scoop update
scoop update cwolf
```

## Uninstall

```powershell
scoop uninstall cwolf
```

## Maintenance

Manifests provide `checkver` and `autoupdate` metadata for Scoop's maintainer
utilities. For Commander Wolf, these track stable GitHub releases and obtain the
Windows archive hash from the published `SHA256SUMS.txt` file. Manifest updates
must still be checked, tested, committed, and pushed to this bucket before users
receive them through `scoop update`.

When adding another tool, place its manifest in `bucket/` and add it to the
package table above. Keep version-specific download URLs and verified hashes.

## License

The manifests and documentation in this repository are covered by the
[MIT license](LICENSE). Packaged applications and their dependencies retain
their own licenses.
