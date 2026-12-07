# LARP Plus builds

This repository is a public fork of [larpcity/larp](https://github.com/larpcity/larp)
(GPL-3.0-or-later). It publishes **LARP Plus** builds: an official larp release plus
fixes that are not (yet) in the official build, so players of the
[LARP Launcher Plus](https://github.com/LightzzN0C0DE/larp-launcher-plus) get them early.

## Branches and tags

| Branch | Based on | Tags |
|---|---|---|
| `plus` | official NVIDIA/main releases (`vX.Y.Z`) | `vX.Y.Z-plus.N` |
| `plus-amd` | official AMD releases (`vX.Y.Z-amd.N`) | `vX.Y.Z-amd.N-plus.N` |

Each Plus branch starts at an official tag and carries only the extra commits. When a
new official release comes out, the branch is rebased onto it.

## How a build is made

`.github/workflows/plus-release.yml` builds `larp.exe` on GitHub Actions from the tagged
commit, runs the workspace tests, and publishes:

- `larp-<tag>-windows[-amd]-UPDATE.zip` with `Larp/bin/larp.exe` and `Larp/BUILD.txt`;
- `SHA256SUMS.txt` and a build provenance attestation
  (`gh attestation verify <file> -R LightzzN0C0DE/larp-1`).

It is an UPDATE only: it goes over an official FULL install of the same base. Nothing
else from the official package is redistributed. Every push to `plus` / `plus-amd`
also builds a test artifact (14 days) without a release.

The release notes list the commits on top of the official base and whether the shader
cache is rebuilt.
