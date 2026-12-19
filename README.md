# Americium

Package recipes for Protactinium, used by Thorium (`th`).

Americium is the separate recipe repository in Protactinium's element-inspired project naming scheme, and Thorium downloads its recipes from here.

## Recipe format

One file per package, `recipes/<name>.recipe`, `key=value` per line, `#` for comments.

| key | meaning |
|---|---|
| `name` | package name, must match the file name |
| `version` | upstream version |
| `source` | upstream tarball URL (HTTPS preferred) |
| `sha256` | SHA-256 of that tarball, 64 lowercase hex characters |
| `deps` | space-separated package names that must be installed first |
| `type` | build type: `autotools` (default), `meson`, `make`, or `wheel` |
| `configure` | arguments passed to `./configure` for Autotools recipes |
| `meson_options` | extra arguments passed to `meson setup` |
| `make_args` | extra arguments passed to `make` and `make install` |

Get the hash from the upstream's published checksum or signature, not from your own download.

Meson, Make, and Autotools builds install into Thorium's staging directory. A `wheel` recipe uses `python3 -m pip install` to build and stage a Python package from its extracted source tree; Python, pip, and the package's build backend must be available in the build environment. Meson recipes need Meson and Ninja.
