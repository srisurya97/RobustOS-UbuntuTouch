# What a release consists of

Folder `build/release-<version>/`, beside the repositories, kept after the release:

| File | From | On GitHub |
|---|---|---|
| `RobustOS-UbuntuTouch-<version>.zip` | the tested zip of `build.sh` | attached |
| `RobustOS-UbuntuTouch-<version>.zip.sha256` | `shasum -a 256 <zip> > <zip>.sha256`, inside the folder so that it holds only the name | attached |
| `RobustOS-UbuntuTouch-<version>-notes.md` | [release-notes.md](release-notes.md) | as the release's text |
| `telegram-RobustOS-UbuntuTouch-<version>.txt` | [telegram.txt](telegram.txt) | no: the owner posts it |

Tag `v<version>`; title `RobustOS-UbuntuTouch <version>`, marked as pre-release. GitHub takes files up to 2 GiB.

Changed at the same time: `VERSION`, `changelog.txt`, README's version table, `site/index.html`, the main page's link.
Facts only; every phone says "tried" or "not tried". No pictures from a camera, no addresses, positions or Wi-Fi names.
