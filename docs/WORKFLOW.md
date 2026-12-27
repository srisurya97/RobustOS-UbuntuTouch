# Workflow: from a change to a release

One branch: **`main`**. Every change is committed there and pushed when it works; releases are tags on it.

## Where does the change go?
| Change | Repository |
|---|---|
| packages, settings, services, repairs, installer, web page | here |
| a driver, a device tree, a kernel option | [RobustBoot-linux](https://github.com/srisurya97/RobustBoot-linux/blob/robustboot-mainline/Documentation/robustboot/WORKFLOW.md), branch `robustboot-mainline-7.4`; then build the zip with that kernel |
| the install screen, the boot menu | [RobustBoot](https://github.com/srisurya97/RobustBoot/blob/main/docs/WORKFLOW.md) |

## Rules
1. A commit says what changed, why, and whether it was tried on a phone.
2. `changelog.txt` gets a line with each change a user notices, under "Next version (not released)".
3. **Never in a commit:** firmware, calibration, serial numbers, Wi-Fi names, addresses, positions, keys, a phone's logs.
4. A repair must survive `apt` ([HOW-TO.md](HOW-TO.md)).
5. The modem's partitions (`modemst1`, `modemst2`, `fsg`) and `persist` are never written: `rmtfs` sees copies only.
6. Inside the system Ubuntu's names stay; ours are on the repository, the zip and the boot entry.
7. Tags never move, released files never change.

## A usual change
```sh
git pull --ff-only
#   try the change on the phone first, over adb: it is faster than a build
#   then put it into rootfs/, fixes.sh, packages.list or patches/
./build.sh <kernel folder> <RobustBoot image> <firmware folder> <out folder>
git commit && git push
```

## Release
Only when the owner says so. Names and texts: [templates/RELEASE-FILES.md](templates/RELEASE-FILES.md).

| # | Step | Done when |
|---|---|---|
| 1 | `VERSION` and `changelog.txt` have the number and date; committed | `git status` is empty |
| 2 | Build. **From here on the zip is not built again** | copied to `build/release-<version>/` |
| 3 | **Install that very zip with RobustBoot**, as a new system, by touch | it installs without an error |
| 4 | Start it twice: the assistant, touch, keyboard, Wi-Fi, sound, both cameras, screen off and on | `systemctl --failed` is empty |
| 5 | Notes and Telegram text from the templates, with the sha256 and the kernel's commit | says what is not tried |
| 6 | `git tag -a v<version> -m "... sha256 ..."`, `git push origin v<version>` | |
| 7 | `gh release create v<version> --prerelease --title "RobustOS-UbuntuTouch <version>" --notes-file <notes> <zip> <zip.sha256>` | downloaded again, same sha256 |
| 8 | `site/index.html` and the main page link to it; README's version table; [TODO.md](TODO.md) | live, links work |
| 9 | The owner posts the Telegram text | |

The web page (`site/`) goes live by itself when it changes on `main`. Look at the live page first; a changed picture gets a new file name.
