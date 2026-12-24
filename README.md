# unypkg/pollen

> *The pollen: immutable, reproducible vendored source tarballs.*

Vendored upstream source archives for [unypkg/tree](https://github.com/unypkg/tree), published as GitHub Release assets and indexed in [harvest/pollen.idx](https://github.com/unypkg/tree/blob/main/harvest/pollen.idx) (signed with `harvest/pollen.idx.minisig`).

## Release & Asset Layout

Each packaged source version is published with a deterministic, fully vendored tarball so `bloom/*/*/flower.sh` builds can execute completely offline:

| Asset | Contents |
| :--- | :--- |
| `<pkg>-<ver>-pollen.tar.zst` | Deterministic source archive including vendored dependencies declared in `pollen.sh`. |

Direct download URL (no GitHub API calls required):

```text
https://github.com/unypkg/pollen/releases/download/<tag>/<pkg>-<ver>-pollen.tar.zst
```

## Ecosystem

| Repository                                            | Role                                                                                                                    |
| :---------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------- |
| [`unypkg/root`](https://github.com/unypkg/root)       | _The roots_: bootstrap toolchain and `/uny` base rootfs (`seedling`, `sapling`, `trunk`).                               |
| [`unypkg/tree`](https://github.com/unypkg/tree)       | _The branches & bloom_: split package recipes (`bloom/`), build/DAG tooling (`tend/`), and signed indices (`harvest/`). |
| [`unypkg/pollen`](https://github.com/unypkg/pollen)   | _The pollen_: immutable, reproducible vendored source tarballs (GitHub Releases archive).                               |
| [`unypkg/fruits`](https://github.com/unypkg/fruits)   | _The harvest_: centralized, immutable split `.tar.zst` binary packages and `.sha256` checksums.                         |
| [`unypkg/unypkg`](https://github.com/unypkg/unypkg)   | _The gardener_: pure POSIX `sh` package manager (`unyp`) and chroot runner (`unyc`).                                    |
| [`unypkg/.github`](https://github.com/unypkg/.github) | _Org profile_: GitHub organization banner and profile README.                                                           |
