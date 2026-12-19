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
| `configure` | arguments passed to `./configure` |

Get the hash from the upstream's published checksum or signature, not from your own download.
