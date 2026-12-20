# Americium

Package recipes for Protactinium, used by Thorium (`th`).

Americium is the separate recipe repository in Protactinium's element-inspired project naming scheme, and Thorium downloads its recipes from here.

## Recipe format

One file per package, `recipes/<name>.recipe`, `key=value` per line, `#` for comments.

| key | meaning |
|---|---|
| `name` | package name, must match the file name |
| `version` | upstream version |
| `source` | upstream tarball, or one raw file for `type=file` (HTTPS preferred) |
| `sha256` | SHA-256 of the exact downloaded source, 64 lowercase hex characters |
| `deps` | space-separated package names that must be installed first |
| `type` | build type: `autotools` (default), `meson`, `make`, `wheel`, or `file` |
| `configure` | arguments passed to `./configure` for Autotools recipes |
| `meson_options` | extra arguments passed to `meson setup` |
| `make_args` | extra arguments passed to `make` and `make install` |
| `install_path` | for `type=file`, relative destination path inside `$TH_ROOT` |

Get the hash from the upstream's published checksum or signature, not from your own download.

Meson, Make, and Autotools builds install into Thorium's staging directory. A `wheel` recipe uses `python3 -m pip install` to build and stage a Python package from its extracted source tree; Python, pip, and the package's build backend must be available in the build environment. Meson recipes need Meson and Ninja.


A `type=file` recipe downloads a single raw source file, verifies its SHA-256, and stages it at
`install_path` with mode 0644. It does not unpack an archive or run a build system. Use it for
upstream-published data files such as CA bundles, and take the hash from the publisher's checksum.

The `ca-certificates` recipe installs curl's dated Mozilla-derived PEM bundle at
`/etc/ssl/certs/ca-certificates.crt`. Curl's published bundle is MPL-2.0. It contains the CA
signatures extracted from Mozilla's store but does not preserve Firefox's CA name constraints.
